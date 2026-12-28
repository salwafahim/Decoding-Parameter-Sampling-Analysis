# Decoding Parameter and Sampling Analysis

## Project Overview
This project evaluates how the Temperature, Top-K and Top-P decoding parameters affect the outputs of Large Language Models (LLMs).

The experiments focus on:
- Output determinism
- Hallucination
- Output structure and formatting
- Response time and length

## Models
- Llama 3.2 1B (`llama3.2:1b`)
- Qwen 2.5 1.5B (`qwen2.5:1.5b`)

Both models run locally with Ollama. Small models were chosen because of hardware limits (8 GB RAM, CPU only).

## Methodology
The prompt set contains 14 prompts: 3 factual, 6 unanswerable, 2 creative and 3 JSON-format prompts. Each prompt is run 5 times per setting on both models. One parameter is changed at a time while the others stay at the baseline.

| Experiment | Temperature | Top-K | Top-P | Runs |
|---|---|---|---|---|
| Baseline | 0.7 | 40 | 0.9 | 140 |
| Temperature | 0.2, 1.0, 1.5, 2.0 | 40 | 0.9 | 560 |
| Top-K | 0.7 | 1, 10, 100 | 0.9 | 420 |
| Top-P | 0.7 | 40 | 0.5, 0.7, 1.0 | 420 |

Total: 1540 runs.

## Project Files
- `prompts/prompts.json`: prompt set
- `common.py`: shared settings and functions
- `baseline.py`: baseline experiment
- `temperature.py`: temperature experiments
- `top_k.py`: Top-K experiments
- `top_p.py`: Top-P experiments
- `analyze.py`: results analysis and visualization
- `results/`: raw results, tables and figures
- `requirements.txt`: Python dependencies

## Libraries
ollama, pandas, numpy, matplotlib, tqdm, openpyxl

## Installation
Install Python and [Ollama](https://ollama.com/download), then run:
```
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
ollama pull llama3.2:1b
ollama pull qwen2.5:1.5b
```

## Usage
Quick test:
```
python baseline.py --test
```
Full experiments:
```
python baseline.py
python temperature.py
python top_k.py
python top_p.py
```
Successful runs already saved in `results/` are skipped.

Analysis:
```
python analyze.py
```
Tables and figures are saved in `results/analysis/`.

## Limitations
Hallucination labels are assigned by rule-based heuristics and should be verified manually.

## Report
See the PDF report in this repository for the methodology, results, graphs and conclusion.