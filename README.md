# LangGraph Quick Start

This project contains examples for experimenting with LangGraph and the LangChain ecosystem. Follow the steps below to recreate the local Python environment that backs the scripts.

## Environment

- Python 3.12.8 (verify with `python3 --version` on macOS/Linux or `python --version` on Windows after activation)
- Package list captured in `requirements.txt` (generated with `pip freeze` from the virtual environment)

## Setup (macOS / Linux)

1. Ensure you have Python 3.12 available. If the system Python is older, install one with Homebrew (`brew install python@3.12`) or a version manager like `pyenv`.
2. Create the virtual environment (only needed once):
   ```bash
   python3 -m venv .venv
   ```
3. Activate the virtual environment for your shell session:
   ```bash
   source .venv/bin/activate
   ```
   - For `fish`, run `source .venv/bin/activate.fish`.
   - For `csh`/`tcsh`, run `source .venv/bin/activate.csh`.
4. (Optional) upgrade pip inside the environment:
   ```bash
   python -m pip install --upgrade pip
   ```
5. Install the dependencies:
   ```bash
   pip install -r requirements.txt
   ```
6. Create your environment file and provide API keys:
   ```bash
   cp .env.sample .env
   ```
   - `OPENAI_API_KEY`: create or view at https://platform.openai.com/account/api-keys
   - `TAVILY_API_KEY`: generate at https://www.tavily.com/

## Setup (Windows PowerShell)

1. Create the virtual environment:
   ```powershell
   python -m venv .venv
   ```
2. Activate it:
   ```powershell
   .\.venv\Scripts\Activate.ps1
   ```
3. Upgrade pip (optional) and install packages:
   ```powershell
   python -m pip install --upgrade pip
   pip install -r requirements.txt
   ```
4. Copy the sample environment file and set required keys:
   ```powershell
   copy .env.sample .env
   ```
   - `OPENAI_API_KEY`: from https://platform.openai.com/account/api-keys
   - `TAVILY_API_KEY`: from https://www.tavily.com/

Once activated you can run any example script with:

```bash
python 1-basic.py
```

To refresh `requirements.txt` after adding new packages, run `pip freeze > requirements.txt` with the virtual environment still active. Deactivate the environment when finished with `deactivate`.
