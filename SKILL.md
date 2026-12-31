---
name: colab-mcp-launcher
description: >-
  Provisions and runs HuggingFace models or GitHub projects on a Google Colab GPU runtime via
  `colab-mcp` (auto-installing and configuring `colab-mcp` first if missing) and exposes web UIs
  or APIs publicly through a temporary Cloudflare Quick Tunnel (`trycloudflare.com`). Use when the
  user asks to launch, deploy, test, or spin up a model or repository on Colab with GPU (e.g.,
  "colabta çalıştır", "colab'da gpu ile kur", "huggingface modelini colab'a kur", "github projesini
  colab'da çalıştır", "run on colab gpu").
---

# Colab MCP Launcher

Runbook for auto-configuring `colab-mcp` if needed, setting up HuggingFace models or GitHub projects on an active Google Colab GPU notebook, and exposing the service via a Cloudflare Quick Tunnel.

## 1. Prerequisites & Auto-Install `colab-mcp`

First check whether the `colab-mcp` MCP server is already active in your available tools (e.g., `open_colab_browser_connection`).

If `colab-mcp` is **not** available:

1. **Check / install `uvx`:**
   - Check whether `uvx` is on `PATH`.
   - If missing, install `uv`:
     - **Windows (PowerShell):** `pip install uv`
     - **macOS / Linux:** `curl -LsSf https://astral.sh/uv/install.sh | sh`
   - Verify `uvx` is available on `PATH`.
2. **Configure `colab-mcp` in MCP settings:**
   - Read `~/.gemini/config/mcp_config.json` first (if it exists) so you preserve any existing MCP servers.
   - Merge/add the following entry under `mcpServers`:
     ```json
     {
       "mcpServers": {
         "colab-mcp": {
           "command": "uvx",
           "args": ["git+https://github.com/googlecolab/colab-mcp"]
         }
       }
     }
     ```
3. **Pre-warm the `uvx` cache:**
   - Run `uvx git+https://github.com/googlecolab/colab-mcp --help` once so packages are cached and the MCP server does not time out on first start.
4. **Prompt the user to reload & connect:**
   - Ask the user to refresh MCP servers (**Additional Options (`...`) → MCP Servers** or restart the app), open a Google Colab notebook in their browser with a GPU runtime (**T4 / L4 / A100**), and reply when ready.
   - Once reloaded, proceed to Section 2.

## 2. Connect via `colab-mcp`

1. Read tool schemas under `~/.gemini/antigravity/mcp/colab-mcp/` if needed (`open_colab_browser_connection`, `add_text_cell`, `add_code_cell`, `update_cell`, `run_code_cell`, `get_cells`).
2. Call `call_mcp_tool` with `ServerName: "colab-mcp"` and `ToolName: "open_colab_browser_connection"`.
3. If the connection fails, ask the user to open a Google Colab notebook in their browser and retry.
4. Remember: `colab-mcp` has no save tool. At the end of the workflow, always remind the user to press **`Ctrl+S`** (or **File → Save**) in Colab to persist the notebook to Google Drive.

## 3. Title & Mandatory GPU Check (Cells 0–1)

Always inspect hardware **before** installing anything (switching runtimes in Colab wipes the VM).

1. **Cell 0 (Markdown via `add_text_cell`):** Add a concise title describing the model/project, GPU runtime, and tunnel access.
2. **Cell 1 (Code via `add_code_cell`):**
   ```python
   !nvidia-smi
   ```
3. Execute Cell 1 with `run_code_cell`.
4. **Gate:** If output shows `nvidia-smi: command not found` (CPU runtime), **STOP immediately** and ask the user to switch **Runtime → Change runtime type → T4 / L4 / A100 GPU**, then continue once switched.

## 4. Analyze Target & Choose Stack

Before writing install cells, inspect the provided HuggingFace model or GitHub repository (via `search_web` or documentation) to identify:
- Required VRAM and model architecture / quantization
- Entrypoint, default HTTP port, and health endpoint
- Python/system dependencies (and whether gated HuggingFace auth is needed)

### HuggingFace Models

- **Ollama / GGUF (simplest, fast OpenAI-compatible API at `http://127.0.0.1:11434/v1`):**
  1. Install `zstd` **before** Ollama (Colab Ubuntu images lack it):
     ```python
     import subprocess, time, urllib.request

     !apt-get update -qq && apt-get install -y -qq zstd
     !curl -fsSL https://ollama.com/install.sh | sh

     subprocess.Popen(
         ["ollama", "serve"],
         stdout=open("/tmp/ollama.log", "w"),
         stderr=subprocess.STDOUT,
     )
     for _ in range(30):
         try:
             urllib.request.urlopen("http://127.0.0.1:11434/api/tags", timeout=2)
             print("Ollama is running!")
             break
         except Exception:
             time.sleep(1)

     !ollama pull <MODEL_TAG>
     !ollama list
     ```
- **vLLM (native HuggingFace weights, high-throughput OpenAI-compatible API):**
  - Install: `!pip install -q vllm`
  - **Tesla T4 (15 GB VRAM, compute capability 7.5) rule:** Always pass `--dtype half` (T4 does not support native `bf16` in vLLM).
  - Run `vllm serve` in background via `subprocess.Popen` logging to `/tmp/vllm.log`, and poll `http://127.0.0.1:8000/v1/models` until ready.
- **Custom Python / Gradio / FastAPI / Diffusers / Transformers:**
  - Install only required packages (`pip install -q ...`) and spawn the server in background logging to `/tmp/app.log`.
- **Gated HuggingFace models:**
  - **NEVER** hardcode `HF_TOKEN` in a notebook cell. Read it from Colab Secrets (`from google.colab import userdata; token = userdata.get('HF_TOKEN')`) or prompt securely with `getpass.getpass()`.

### GitHub Projects

1. Clone into `/content/<repo>`:
   ```python
   import os, subprocess, time, urllib.request

   REPO_URL = "https://github.com/<owner>/<repo>.git"
   REPO_DIR = "/content/<repo>"
   PORT = 8088  # match project's port

   if not os.path.exists(REPO_DIR):
       !git clone -q {REPO_URL} {REPO_DIR}

   %cd {REPO_DIR}
   !pip install -q .  # or: !pip install -q -r requirements.txt
   ```
2. Spawn the server in background with `subprocess.Popen` (redirecting `stdout` to `/tmp/app.log` and `stderr=subprocess.STDOUT`) so the cell finishes cleanly.
3. Poll the health or root URL (`http://127.0.0.1:<PORT>/health` or `/`) up to 30–60s and print the response status to verify readiness before opening the tunnel.

## 5. Expose via Cloudflare Quick Tunnel (Final Cell)

Add and run a reusable tunnel cell pointing to the verified local port:

```python
import re, subprocess

PORT = 8088  # set to the service port

!wget -q -O /usr/local/bin/cloudflared https://github.com/cloudflare/cloudflared/releases/latest/download/cloudflared-linux-amd64
!chmod +x /usr/local/bin/cloudflared

proc = subprocess.Popen(
    ["cloudflared", "tunnel", "--url", f"http://127.0.0.1:{PORT}"],
    stdout=subprocess.PIPE,
    stderr=subprocess.STDOUT,
    text=True,
)

url = None
for _ in range(40):
    line = proc.stdout.readline()
    m = re.search(r"https://[a-z0-9-]+\.trycloudflare\.com", line)
    if m:
        url = m.group(0)
        break

if url:
    print(f"\nPublic HTTPS URL: {url}\n")
else:
    print("Tunnel URL not found yet; check /tmp/app.log or process output.")
```

> **Security notice:** Always remind the user that `trycloudflare.com` Quick Tunnel URLs are public and unauthenticated unless the application itself enforces authentication. Avoid exposing sensitive API keys or private data.

## 6. Verification & Known Colab Pitfalls

- **Always run cells sequentially and inspect output** (use `get_cells` with `includeOutputs: true` if a cell errors or truncates).
- **Ollama fails without `zstd`:** Always run `apt-get install -y -qq zstd` before `ollama.com/install.sh`.
- **vLLM on Tesla T4:** Use `--dtype half` (not `bfloat16`) and constrain `--max-model-len` so weights + KV cache fit in 15 GB VRAM.
- **Non-blocking servers:** Never run `ollama serve`, `uvicorn`, `vllm serve`, or `cloudflared` with blocking `!cmd`; always use `subprocess.Popen` so subsequent cells execute.
- **Ready check before tunnel:** Always verify the local port answers (e.g., `/health`, `/v1/models`, or HTTP 200) before printing the tunnel URL.
- **Persistence:** Remind the user to press `Ctrl+S` in Colab after creating cells so work is saved to Google Drive.
