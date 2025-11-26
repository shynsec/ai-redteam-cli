# AI Red Team CLI

A command-line tool for testing local AI/LLM models against common red-team attacks such as prompt injection, jailbreaks, and safety bypasses.

## Features

- Run curated attack prompts
- Score model responses
- Log results to JSON
- CLI interface
- Works with local models (TinyLlama, etc.)

## Installation

```bash
git clone https://github.com/<shynsec>/ai-redteam-cli.git
cd ai-redteam-cli
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
