## Prerequisites

- [Ollama](https://ollama.com) (runs the local LLM that narrates predictions)
- [uv](https://docs.astral.sh/uv/) (Python package and project manager)

## Installing Ollama

**macOS / Linux**
```bash
curl -fsSL https://ollama.com/install.sh | sh
```

**Windows**

Download and run the installer from [ollama.com/download](https://ollama.com/download).

## Starting Ollama

Ollama needs to be running whenever you use the notebooks. The installer
usually starts it, but after a restart you may need to start it yourself:

- Open the Ollama app, or
- Run `ollama serve` in a terminal and leave that terminal open

To check that it's running, run `ollama list`. You'll get a connection error if it isn't.

## Downloading the Model

With Ollama running, pull the model (one time only, ~5 GB):

```bash
ollama pull llama3.1
```

## Python Setup

Install uv if you don't have it:

```bash
# macOS / Linux
curl -LsSf https://astral.sh/uv/install.sh | sh

# Windows
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

The installer adds `uv` to your PATH, but your current terminal won't pick that up automatically.  Close and reopen your terminal (on macOS/Linux you can instead run `source ~/.bashrc` or `source ~/.zshrc`) before continuing, otherwise `uv` will come back as "command not found".

Then create the environment and install dependencies:

```bash
uv sync
```