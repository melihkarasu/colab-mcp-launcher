# colab-mcp-launcher

An agent skill that automates launching **HuggingFace models** or **GitHub projects** on a **Google Colab GPU** runtime via [`googlecolab/colab-mcp`](https://github.com/googlecolab/colab-mcp) and exposing web UIs or APIs through a temporary **Cloudflare Quick Tunnel** (`trycloudflare.com`).

## Features

- **Auto-installs & configures `colab-mcp`:** If `colab-mcp` is not yet set up on your machine, the skill installs `uv` (if missing), merges the `colab-mcp` entry into `~/.gemini/config/mcp_config.json`, pre-warms the `uvx` cache, and guides you to reload and connect.
- **Mandatory GPU check:** Runs `!nvidia-smi` before installing anything and halts if the Colab runtime is still on CPU (so switching runtimes doesn't waste installs).
- **Smart stack selection:**
  - **HuggingFace models:** Supports Ollama/GGUF (installing `zstd` first), vLLM (using `--dtype half` on Tesla T4), and custom Python/Gradio/FastAPI/Diffusers stacks.
  - **GitHub projects:** Clones into `/content/<repo>`, installs dependencies, runs servers in the background, and verifies readiness before exposing a tunnel.
- **Cloudflare Quick Tunnel:** Downloads `cloudflared` and prints a temporary public `https://*.trycloudflare.com` URL without blocking the notebook cell.
- **No secrets in notebooks:** Gated HuggingFace repos read `HF_TOKEN` from Colab Secrets (`google.colab.userdata`) or `getpass`.

## Installation

Copy `SKILL.md` into your agent's global or workspace skills folder:

- **Global (Antigravity / Gemini):**
  ```bash
  mkdir -p ~/.gemini/config/skills/colab-mcp-launcher
  curl -fsSL https://raw.githubusercontent.com/melihkarasu/colab-mcp-launcher/main/SKILL.md \
    -o ~/.gemini/config/skills/colab-mcp-launcher/SKILL.md
  ```
- **Workspace-scoped:**
  ```bash
  mkdir -p .agents/skills/colab-mcp-launcher
  curl -fsSL https://raw.githubusercontent.com/melihkarasu/colab-mcp-launcher/main/SKILL.md \
    -o .agents/skills/colab-mcp-launcher/SKILL.md
  ```

## Example Prompts

- *"Run `https://huggingface.co/...` on Colab GPU and give me the tunnel URL."*
- *"Deploy `https://github.com/<owner>/<repo>` on Colab with T4 GPU."*
- *"`https://github.com/...` projesini colab'da GPU ile çalıştır ve erişim linkini paylaş."*

## Security Note

Temporary `trycloudflare.com` Quick Tunnel URLs are public and unauthenticated unless the underlying app enforces authentication. Do not expose sensitive API keys or private data.
