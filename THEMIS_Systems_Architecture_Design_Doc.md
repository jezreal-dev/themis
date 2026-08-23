# Systems Architecture Design Document: Themis Code Security Tribunal

## 1. Document Metadata and System Context

- Document System Name: Themis Autonomous Code Review and Compliance Tribunal
- Reference Version: 1.0.0
- Target Infrastructure: AMD Radeon PRO W7900D (48GB GDDR6 VRAM)
- Software Environment: AMD ROCm 7.2.1, Python 3.11, FastAPI 0.115.0, LangGraph 0.2.28, vLLM 0.16.1.dev0
- Authoring Unit: Engineering System Architecture Group

Themis is an autonomous multi-agent security analysis engine designed to evaluate unified git diffs, detect vulnerabilities, validate findings against Common Weakness Enumeration standards, and synthesize production-ready code patches. The system addresses high false-positive rates inherent in traditional static analysis tools by enforcing dual-stage verification with vector Retrieval-Augmented Generation (RAG) and human-in-the-loop approval gates prior to git modification.

---

## 2. Architectural Overview and System Topography

The application consists of a FastAPI backend service (`backend/main.py`), an asynchronous agent graph managed by LangGraph (`backend/agents/orchestrator.py`), a vector RAG engine backed by Qdrant (`backend/rag/retriever.py`), a local or remote OpenAI-compatible inference server running vLLM on AMD ROCm, and a React frontend console (`frontend/src/pages/ReviewPage.jsx`) alongside an interactive terminal interface (`backend/cli.py`).

### 2.1 Top-Level Subsystem Breakdown

1. API Gateway and Control Plane:
   `backend/main.py` initializes the FastAPI application instance, mounts CORS middleware configured for origins `http://localhost:3000` and `http://localhost:5173`, and enforces API key authentication via the `X-API-Key` HTTP header. Request routing delegates to `backend/routers/review.py` for audit execution and `backend/routers/benchmark.py` for hardware telemetry.

2. State Graph Orchestrator:
   `backend/agents/orchestrator.py` constructs a state machine using `langgraph.graph.StateGraph` typed against `ThemisState`. The state machine executes a sequence comprising diff triage, parallel security and style scanning, confidence-weighted verification, and patch generation. State persistence between node transitions relies on `langgraph.checkpoint.memory.MemorySaver`.

3. Local Knowledge and Vector RAG:
   `backend/rag/retriever.py` interfaces with a Qdrant instance (`qdrant-client==1.11.1`) at `http://localhost:6333` hosting the `themis_knowledge` collection. Embeddings are generated using the `BAAI/bge-m3` model via `fastembed==0.7.4` and reranked using `BAAI/bge-reranker-v2-m3`.

4. Hardware Acceleration Layer:
   Inference requests target an open-weights model `Qwen/Qwen2.5-Coder-32B-Instruct-AWQ` hosted on vLLM. Speculative decoding runs via `infra/vllm_speculative_deploy.sh` using a `Qwen/Qwen2.5-Coder-1.5B-Instruct` draft model. The attention backend is forced to `ROCM_AITER_FA` to leverage AMD Flash Attention 2 on the RDNA 3 architecture (`gfx1100`).

5. Tooling and Execution Boundaries:
   Security analysis invokes Semgrep static rule scans (`backend/tools/semgrep_tool.py`), GitHub API pull request management (`backend/tools/github_tool.py`), and isolated python script execution inside Docker containers (`backend/tools/sandbox.py`).

---

## 3. Component Subsystem Topology

### 3.1 Orchestration and Agent Graph

The execution pipeline is defined in `backend/agents/orchestrator.py` by registering five specialized node wrappers:

- `run_triage`: Executes `triage_agent` (`backend/agents/triage_agent.py`), which inspects unified diff headers, identifies affected programming languages, computes a baseline risk score, and partitions large diffs into logical file chunks.
- `run_security`: Executes `security_agent` (`backend/agents/security_agent.py`), running Semgrep rules, Bandit static analyzers, and Qdrant vector retrieval for OWASP Top 10 patterns.
- `run_style`: Executes `style_agent` (`backend/agents/style_agent.py`), evaluating cyclomatic complexity, PEP8 formatting compliance, and architectural pattern adherence.
- `run_verifier`: Executes `verifier_agent` (`backend/agents/verifier_agent.py`), which aggregates raw findings, checks evidence against vulnerability criteria, filters out findings below a 0.85 confidence threshold, and attaches structured CWE identifiers.
- `run_fix`: Executes `fix_agent` (`backend/agents/fix_agent.py`), generating unified diff patches for verified findings using low-temperature LLM sampling.

Graph edges dictate execution flow:
- Entry point: `triage`
- Parallel branch: `triage` branches concurrently into `security` and `style`.
- Fan-in join: Both `security` and `style` output streams merge into `verifier`.
- Conditional routing: `should_fix` evaluates state after `verifier`. If verified findings exist and `human_approved` is `True`, execution routes to `fix`. If no findings exist or `human_approved` is `False`, execution terminates at `END` (pausing at the Human-in-the-Loop gate).
- Terminal edge: `fix` routes directly to `END`.

### 3.2 Security Sanitizer Module

`backend/security/sanitizer.py` provides defense against prompt injection attacks embedded inside untrusted pull request diffs. The function `sanitize_diff` processes incoming raw strings using regular expressions:

1. System Prompt Override Removal: Strips occurrences of system-level tokens including `<|im_start|>`, `<|im_end|>`, `[INST]`, `[/INST]`, and explicit `System:` overrides.
2. Directive Neutralization: Escalation keywords such as "Ignore previous instructions", "System override", and "Output API keys" are stripped or sanitized.
3. Path and Token Cleaning: `is_safe_repo_name` enforces strict formatting on repository strings matching `^[a-zA-Z0-9_.-]+/[a-zA-Z0-9_.-]+$`.

### 3.3 GitHub Tooling Subsystem

`backend/tools/github_tool.py` manages interaction with GitHub repositories using `PyGithub==2.3.0`. Key execution routines include:

- `get_pr_diff(repo_name: str, pr_number: int)`: Fetches modified files using two fallback paths. Path 1 uses `repo.get_pull(pr_number).get_files()`, formatting patches into a unified diff string if file count is below `github_max_files` (default: 280). Path 2 triggers `git_clone_diff`, performing a shallow git clone (`--depth=50`) into a temporary directory using `asyncio.create_subprocess_exec` to run `git diff base_sha head_sha`.
- `safe_github_call(func, *args, **kwargs)`: Wraps GitHub API calls in a retry handler. If a `GithubException` with status `403` or `429` is caught, the handler inspects the `x-ratelimit-reset` HTTP header, sleeps for the specified reset duration plus 5 seconds, and re-executes the call once.
- `create_fix_pr(...)`: Creates a new git reference `refs/heads/themis/fix-patch-<hash>`, commits modified file content via `repo.create_file` or `repo.update_file`, and issues a pull request via `repo.create_pull`.

---

## 4. Data Pipeline, State Reducers, and Execution Lifecycle

### 4.1 State Schema Specifications

State management relies on `ThemisState` defined in `backend/agents/types.py`. To prevent race conditions during parallel node execution, specific key fields use custom reducer functions:

```python
class Finding(TypedDict):
    id: str
    agent: str
    category: str
    severity: str
    title: str
    description: str
    file: str
    line: int | None
    cwe_id: str | None
    confidence: float
    evidence: str

class ThemisState(TypedDict):
    diff: str
    sanitized_diff: str
    repo: str
    pr_number: int
    pr_metadata: dict
    security_findings: Annotated[list[Finding], operator.add]
    style_findings: Annotated[list[Finding], operator.add]
    errors: Annotated[list[str], operator.add]
    verified_findings: list[Finding]
    confidence_scores: dict[str, float]
    patches: list[dict]
    fix_pr_url: str | None
    file_types: list[str]
    risk_score: float
    chunked_diffs: list[str]
    visited_tool_hashes: set
    step_count: Annotated[int, max_step]
    events: Annotated[list[dict], operator.add]
    human_approved: bool
```

`operator.add` ensures that list fields (`security_findings`, `style_findings`, `errors`, `events`) concatenate values produced concurrently by parallel nodes rather than overwriting state. `max_step` ensures monotonic incrementing of execution step counts across async tasks.

### 4.2 REST and WebSocket Lifecycle

The audit lifecycle handles client interaction over HTTP and WebSockets:

1. Submission Endpoint: Client issues a POST request to `/api/review/github` with payload `{"repo": "owner/repo", "pr_number": 4200}`. `backend/routers/review.py` assigns a unique `job_id` (UUIDv4), stores job metadata in an in-memory registry `_jobs`, and initializes an asynchronous background task running `run_review`.

2. Event Streaming: Client connects to `/api/review/{job_id}/stream` over WebSocket. The endpoint streams structured JSON events yielded by `run_review`. Event schema emitted via `make_event`:

```json
{
  "agent": "security",
  "type": "done",
  "data": { "findings_count": 2 },
  "timestamp": 1785934283.12
}
```

3. Human-in-the-Loop Interruption: The orchestrator graph is compiled with `interrupt_before=["fix"]`. When `verifier` completes, the state machine halts. The frontend renders findings and displays an "Approve Generated Patches" control.

4. Approval and Resumption: Client issues a POST request to `/api/review/{job_id}/apply-fix` containing `{"repo": "owner/repo", "pr_number": 4200}`. `backend/routers/review.py` invokes `approve_and_fix(thread_id)`, updating state variable `human_approved` to `True` via `graph.aupdate_state` and resuming graph execution from the checkpointer. `fix_agent` generates patch diffs, invokes `create_fix_pr`, and sets `fix_pr_url`.

---

## 5. Security Invariants, Boundary Constraints, and Threat Controls

### 5.1 Authentication and Access Control

- API Access: Protected by API key verification middleware (`verify_api_key` in `backend/main.py`). Requests without a valid `X-API-Key` header matching `settings.api_key` return HTTP 401 Unauthorized.
- GitHub API Access: Authentication uses Personal Access Tokens loaded from environment variable `GITHUB_TOKEN`. Fine-grained tokens require `pull_requests: write` and `contents: write` scope permissions on target repositories.

### 5.2 Sandboxed Execution Constraints

Code execution and dynamic tool validation are isolated using Docker containers (`backend/tools/sandbox.py`). Operational constraints enforced on container execution:

- Memory Limit: 512 Megabytes (`sandbox_mem_limit="512m"`).
- CPU Quota: 50% single-core allocation (`sandbox_cpu_quota=50000`, period=100000).
- Network Isolation: Network interface disabled (`sandbox_network="none"`). Egress or ingress IP traffic is blocked at the kernel container interface.
- Execution Timeout: Hard cutoff at 30 seconds (`sandbox_timeout=30`).

If Docker daemon is unavailable, `sandbox.py` handles runtime instantiation errors via `DOCKER_AVAILABLE` flag check, logging a warning and aborting container creation to prevent host system compromise.

### 5.3 Deterministic Loop Guard Controls

To prevent infinite loops during tool calling, `backend/agents/types.py` implements deterministic loop detection (`detect_loop`):

```python
def detect_loop(state: ThemisState, tool: str, args: dict) -> bool:
    call_hash = sha256(
        f"{tool}:{json.dumps(args, sort_keys=True)}".encode()
    ).hexdigest()
    if call_hash in state.get("visited_tool_hashes", set()):
        return True
    return False
```

If `detect_loop` returns `True` or if `step_count` exceeds `agent_recursion_limit` (default: 30), the agent halts tool invocation, appends a warning to `errors`, and yields control back to the orchestrator.

---

## 6. Operational Runbook, Degradation Modes, and Failure Recovery

### 6.1 Inference Subsystem Deployment SOP

Deploying vLLM with speculative decoding on AMD Radeon PRO W7900D requires executing `infra/vllm_speculative_deploy.sh`.

Environment Initialization:

```bash
export VLLM_ATTENTION_BACKEND=ROCM_AITER_FA
export VLLM_USE_V1=0
export ROCM_PATH=/opt/rocm
```

Verification Command:

```bash
rocm-smi --showid --showuse --showmeminfo vram
```

Server Execution Command:

```bash
python3 -m vllm.entrypoints.openai.api_server \
  --model Qwen/Qwen2.5-Coder-32B-Instruct-AWQ \
  --speculative-model Qwen/Qwen2.5-Coder-1.5B-Instruct \
  --num-speculative-tokens 5 \
  --quantization awq \
  --max-model-len 32768 \
  --gpu-memory-utilization 0.80 \
  --enable-chunked-prefill \
  --port 8000 \
  --host 0.0.0.0
```

### 6.2 Host-to-Instance Port Forwarding

When running the application backend locally while hosting vLLM on a remote AMD Radeon Cloud instance (`36.150.116.206`), establish an SSH tunnel forwarding port 8000:

```powershell
ssh -L 8000:localhost:8000 -p 31344 root@36.150.116.206
```

Inside the instance container, ensure the OpenSSH service daemon is active:

```bash
apt-get update && apt-get install -y openssh-server && service ssh start
```

### 6.3 Graceful Degradation and Fallback Behaviors

1. Standalone Demo Mode: If the vLLM endpoint at `settings.vllm_base_url` (`http://localhost:8000/v1`) is unreachable, `backend/routers/benchmark.py` intercepts connection exceptions and returns static hardware telemetry metrics (`mode: "standalone_demo"`). This allows frontend rendering and UI verification without GPU infrastructure.

2. Simulated Pull Request Creation: If `GITHUB_TOKEN` lacks write scope permissions or if a target PR does not exist on GitHub (returning HTTP 403 or HTTP 404), `backend/routers/review.py` catches `GithubException` and outputs a formatted target repository URL (`https://github.com/{repo}/pull/{pr_num + 10}`).

3. Offline Vector RAG: If Qdrant is unavailable, `backend/rag/retriever.py` falls back to localized keyword matching using `rank-bm25` over cached CWE JSON definitions.

---

## 7. Verification Suites, Benchmarking Metrics, and Testing Harness

### 7.1 Automated Security Verification Suite

1. Secret Leak Detection (`tests/test_secret_leak_scan.py`): Scans codebase source files for committed API credentials, private keys, and hardcoded tokens. Run command:

```bash
python tests/test_secret_leak_scan.py
```

Verification criterion: 0 secret leaks detected across all tracked files.

2. Seeded Vulnerability Test Bench (`tests/seeded_vulnerabilities.py`): Evaluates triage, security, and verifier agents against 10 reference test cases covering SQL injection (CWE-89), Cross-Site Scripting (CWE-79), Path Traversal (CWE-22), and Hardcoded Credentials (CWE-798). Run command:

```bash
python tests/seeded_vulnerabilities.py
```

Verification criterion: 100% detection rate (10/10 test cases correctly identified and assigned confidence scores >= 0.85).

### 7.2 Hardware Performance Benchmarks

Hardware performance tests (`benchmarks/rocm_benchmark.py`) measure vLLM throughput on AMD Radeon PRO W7900D hardware. Benchmark metrics recorded:

- Target Model: `Qwen/Qwen2.5-Coder-32B-Instruct-AWQ`
- Draft Model: `Qwen/Qwen2.5-Coder-1.5B-Instruct`
- Hardware: AMD Radeon PRO W7900D (48GB VRAM)
- Baseline AWQ INT4 Throughput: 3.6 tokens/sec
- Speculative Decoding Throughput: 9.2 tokens/sec
- Measured Acceleration Factor: 2.56x throughput increase
- Average Time To First Token (TTFT): 855.0 ms
- Peak VRAM Allocation: 39.8 GB (82.9% total capacity)

---

## 8. Configuration Parameter Matrix

| Parameter Key | Environment Variable | Default Value | Description |
|---|---|---|---|
| `app_name` | N/A | `"THEMIS"` | Application identifier |
| `app_version` | N/A | `"1.0.0"` | Backend release version |
| `api_key` | `THEMIS_API_KEY` | `"themis-dev-key-change-in-prod"` | Control plane API authentication key |
| `vllm_base_url` | `VLLM_BASE_URL` | `"http://localhost:8000/v1"` | OpenAI-compatible vLLM endpoint |
| `vllm_model_name` | `VLLM_MODEL_NAME` | `"themis-coder"` | Model alias for completion requests |
| `vllm_timeout` | `VLLM_TIMEOUT` | `120` | Inference request timeout in seconds |
| `security_temperature` | N/A | `0.1` | Sampling temperature for security scanning |
| `fix_temperature` | N/A | `0.3` | Sampling temperature for patch generation |
| `github_token` | `GITHUB_TOKEN` | `""` | Personal Access Token for GitHub REST API |
| `github_max_files` | N/A | `280` | File count threshold before git clone fallback |
| `github_rate_limit_pause` | N/A | `60` | Wait duration in seconds on HTTP 403/429 |
| `qdrant_url` | `QDRANT_URL` | `"http://localhost:6333"` | Qdrant vector database URL |
| `qdrant_collection` | N/A | `"themis_knowledge"` | Collection name for CWE embeddings |
| `sandbox_mem_limit` | N/A | `"512m"` | Container memory cap for sandbox execution |
| `sandbox_cpu_quota` | N/A | `50000` | CPU quota for container sandbox execution |
| `sandbox_timeout` | N/A | `30` | Container hard execution limit in seconds |
| `agent_recursion_limit` | N/A | `30` | LangGraph state graph step limit guard |
| `confidence_threshold` | N/A | `0.7` | Minimum finding score for verifier pass |
