# Takakia 𖧧

A command-line AI chat interface optimized for older or low-spec hardware. Designed for an immediate, ready-to-use experience: open a terminal, type a prompt, and get an answer.

By minimizing external dependencies and using direct, stateless HTTP streaming adapters, it delivers a responsive terminal chat experience while keeping memory and CPU footprint exceptionally low.

The project intentionally prioritizes simplicity and efficiency. As a result, it currently does not support file or image attachments, and conversation history is limited to a bounded sliding window to keep resource usage predictable on modest systems.

## Profiles

Profiles are Markdown files with system prompts optional system prompts.

The built-in profiles optimize responses for the terminal context (lack of support for math formatting systems, for example).

To disable profiles, switch to the `disabled` profile with the `/profile` command.

To create a custom profile without reinstalling the application, add your `.md` file to your local configuration directory:
> * **Linux & macOS:** `~/.config/takakia/profiles/`
> * **Windows:** `%APPDATA%\takakia\profiles\`
Or you can place your custom profiles inside the `src/takakia/profiles/` directory in the source folder before running the installation script.

## Commands

* `/help` - Displays the command syntax mapping ledger.
* `/clear` - Wipes conversational history and resets the terminal screen.
* `/new` - Starts a fresh conversation thread (clears AI context) while preserving terminal scrollback.
* `/cls` - Clears the physical terminal screen without wiping AI memory.
* `/provider` - Lists, switches, adds, or removes saved AI providers (`list`, `switch <name>`, `add`, `remove <name>`).
* `/model` - Views active AI endpoints or switches to another cached model.
* `/profile` - Lists or changes the current system prompt persona dynamically.
* `/refresh` - Forces a manual online discovery scan of vendor model listings.
* `/setup` - Reruns the interactive wizard to reconfigure your setup.
* `/exit` / `/quit` - Closes the application cleanly.

> [!TIP]
> * `ALT + ENTER`: insert a new line in your input
> * `CTRL + C`: abort the current operation
> * `CTRL + SHIFT + C` and `CTRL + SHIFT + V`: copy and paste text (works in most terminals)

## Technology

* Python 3.9+
* HTTPX
* Rich
* Prompt Toolkit
* Platformdirs

## About

Modern web-based LLM interfaces impose heavy memory and CPU overhead on very old, low-spec machines, **Takakia** aims to solve this, providing an accessible AI chat interface directly from the terminal (with some limitations).

This project was originally built as a personal tool to support my workflow on an old laptop.

---

## How to Run and Test

### Prerequisites
* **Python 3.9 or higher** installed.
* An AI provider API key (e.g., OpenRouter, OpenAI, or Google Gemini).

### Step 1: Clone the Project (or download it)
Open your terminal or PowerShell and run:
```bash
git clone https://github.com/j46-txt/takakia.git
cd takakia
```
*(If you downloaded and extracted the ZIP file from GitHub instead, just open your terminal and cd into the extracted folder).*

### Step 2: Install (or update)
Run the automated installation script for your platform. The installer automatically handles background virtual environment isolation to bypass PEP 668 restrictions.

#### Linux & macOS
Open your **Terminal**, ensure you are inside the cloned `takakia` folder, and execute the installation script:
```bash
chmod +x install.sh && ./install.sh
```
> [!NOTE]
> If you don't have Python's core environment utilities installed, the script will detect it and prompt you to add them:
> ```bash
> sudo apt update && sudo apt install python3-venv python3-pip
> ```

#### Windows
Open **PowerShell**, ensure you are inside the cloned `takakia` folder, and execute the installer bypassing the execution policy:
```powershell
powershell -ExecutionPolicy Bypass -File .\install.ps1
```
*(Or run `.\install.ps1` directly if your system's execution policy already permits it).*

### Step 3: Launch
Run the global command in your terminal from anywhere:
```bash
takakia
```
*On the first run, an interactive wizard will guide you through setting up interface language, API key, and preferred model.*

---

### Uninstalling

If you need to cleanly remove `takakia`, its virtual environment, executable wrappers, and system `PATH` entries, run the uninstaller script from the project folder:

#### Linux & macOS
```bash
chmod +x uninstall.sh && ./uninstall.sh
```

#### Windows
```powershell
powershell -ExecutionPolicy Bypass -File .\uninstall.ps1
```
