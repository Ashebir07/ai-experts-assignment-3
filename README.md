# AI Experts Assignment (Python)

This repository contains my solution for the AI Experts Python assignment.

## Run tests locally

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python -m pytest -v

## Build and run tests with Docker

docker build -t ai-experts-assignment-3 .
docker run --rm ai-experts-assignment-3