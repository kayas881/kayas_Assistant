# Kayas AI Assistant

[![CI](https://github.com/kayas881/kayas_Assistant/actions/workflows/ci.yml/badge.svg)](https://github.com/kayas881/kayas_Assistant/actions/workflows/ci.yml)

A Windows desktop agent I started in 2024 after a diploma chatbot and a long JARVIS itch. It lives on the machine: CLI, optional GUI, voice, and a set of executors that can drive native UI, a browser, or a few APIs.

One setup I used sends reasoning to a remote **Qwen3-32B-AWQ** served by vLLM on a Kaggle GPU. The code also has Groq, Ollama, and Hugging Face backends. The configured backend determines where inference runs. Windows clicks and typing are carried out on the desktop.

<div align="center">
  <video src="https://github.com/user-attachments/assets/84f3ddf8-f055-472e-9134-be1e9cbe1cfa" width="60%"> </video>
</div>

A recorded walkthrough of selected Windows tasks. Also on [YouTube](https://youtu.be/nnDcUl4WiPE).

![Kayas CLI session](docs/cli.jpg)

This is personal software, still in motion. Automation quality depends on the target app, screen state, and Windows permissions. It is not a finished product.

## What it actually does

- [ReAct loop](src/agent/react.py): ask the model for a tool call, run it, then pass the observation back into the next step. The [direct agent](src/voice/direct_agent.py) selects the model backend and wires up the tools.
- [Desktop perception](src/executors/perception_engine.py): a click can use pywinauto, app-specific handlers, OpenCV templates, or Tesseract OCR. Reading and typing use their own subsets of those methods. A useful way to read the code is to compare `smart_click` and `smart_read` for a control with no accessible label.
- [Voice](src/voice/wake_word.py): wake-word handling has optional recognition paths. Whisper often hears “Kayas” as “guys,” so that mapping is intentional. Speech input and [Edge TTS](src/voice/edge_tts.py) depend on the selected path and installed packages.
- Memory: [SQLite history](src/memory/sqlite_memory.py) plus optional [Chroma search](src/memory/vector_memory.py).
- Extra surfaces: `index.html` local GUI, system tray, `--cognitive` loop (experimental)

Executors in `src/executors/` cover WhatsApp Web, browser/Playwright, Explorer, Spotify, GitHub, Slack, calendar, and more. Treat those as working drafts, not “complete integrations.”

## Layout

```
kayas.py              CLI / voice / GUI entry
kayas_cognitive.py    older cognitive entry
index.html            local GUI
src/agent/            LLM clients, planner, safety
src/executors/        desktop, browser, apps
src/voice/
src/memory/
src/server/
brain_training/       LoRA notes and tokenizer bits
demo/                 recorded walkthrough
```

## Run

This is a Windows project. Python 3.11 is the version used for the repository’s Linux syntax job. The full dependency set mixes Windows, desktop, voice and model packages, and the current pins conflict at install time: `ollama==0.3.3` requires `httpx<0.28`, while this file pins `httpx==0.28.1`. The commands below show the intended layout. A compatible lockfile is needed for a clean install. Install the [Tesseract executable](https://github.com/UB-Mannheim/tesseract/wiki) if you plan to use OCR. Playwright needs a Chromium browser for browser actions.

```powershell
git clone https://github.com/kayas881/kayas_Assistant.git
cd kayas_Assistant
py -3.11 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python -m playwright install chromium
```

[Backend configuration](src/agent/config.py) reads process environment variables and the local agent profile. Set `KAYAS_BACKEND=groq` and provide `GROQ_API_KEY` through your local environment for Groq. For vLLM, set `KAYAS_BACKEND=vllm`, `VLLM_API_URL` to your endpoint, and `VLLM_MODEL` to the model name served there. Keep credentials out of Git. The CLI also checks for a Groq key during startup.

```bash
python kayas.py                 # CLI, voice on if deps work
python kayas.py --no-voice      # text only
python kayas.py --continuous    # keep listening
python kayas.py --gui
python kayas.py --cognitive     # experimental
```

The walkthrough shows a recorded session. The [CI job](.github/workflows/ci.yml) compiles and lints Python on Linux. It does not exercise Windows clicks, the microphone, or a remote model. For a first interactive check, use text mode and an empty window before connecting any accounts.

Related: [kayas-browser-agent](https://github.com/kayas881/kayas-browser-agent).
