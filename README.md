# Deep Research System Project

This project is a hands-on notebook-based lab for building reasoning-focused LLM workflows and a minimal deep research agent.

The core notebook is `deep_research.ipynb`.

## Learning Objectives

- Apply inference-time scaling methods:
  - zero-shot and few-shot Chain-of-Thought (CoT)
  - self-consistency
  - sequential revision
  - Tree-of-Thoughts (ToT)
- Build intuition for training reasoning-capable models using STaR-style workflows
- Build a minimal deep-research agent that combines reasoning with live web search
- Extend the approach to a multi-agent research pipeline

## Project Roadmap

1. Environment setup
2. Inference-time scaling
3. Training concepts for reasoning models
4. Deep-research agent
5. Optional multi-agent extension
6. Optional deployment with FastAPI + Chainlit

## Repository Contents

- `deep_research.ipynb`: Main project notebook with guided exercises
- `environment.yaml`: Conda environment definition
- `requirements.txt`: Python dependencies
- `deploy/`: Optional deployment app files

## Getting Started

1. Create an environment:
   - Conda: `conda env create -f environment.yaml`
   - or pip/venv: `pip install -r requirements.txt`
2. Register a Jupyter kernel (optional but recommended):
   - `python -m ipykernel install --user --name=deep_research --display-name "deep_research"`
3. Start model serving:
   - `ollama serve`
4. Pull required local models:
   - `ollama pull llama3.2:3b`
   - `ollama pull deepseek-r1:1.5b`
   - `ollama pull qwen2.5:3b-instruct`
5. Open and run `deep_research.ipynb`.

## Notes

- This project is designed for experimentation and learning.
- Some sections are optional and intended for deeper exploration.
