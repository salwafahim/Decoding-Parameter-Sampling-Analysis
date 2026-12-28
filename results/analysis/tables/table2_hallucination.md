### Table 2 - Hallucination

| Model | Parameter | Setting | Factual accuracy | Hallucination rate | Honest abstention | Refusal rate |
|---|---|---|---|---|---|---|
| Llama 3.2 (1B) | Temperature | 0.2 | 1.0 | 0.2 | 0.8 | 0.0 |
| Llama 3.2 (1B) | Temperature | 0.7 (base) | 1.0 | 0.133 | 0.867 | 0.0 |
| Llama 3.2 (1B) | Temperature | 1 | 1.0 | 0.2 | 0.8 | 0.0 |
| Llama 3.2 (1B) | Temperature | 1.5 | 1.0 | 0.2 | 0.8 | 0.0 |
| Llama 3.2 (1B) | Temperature | 2 | 0.933 | 0.2 | 0.8 | 0.0 |
| Llama 3.2 (1B) | Top-K | 1 | 1.0 | 0.167 | 0.833 | 0.0 |
| Llama 3.2 (1B) | Top-K | 10 | 1.0 | 0.133 | 0.867 | 0.0 |
| Llama 3.2 (1B) | Top-K | 40 (base) | 1.0 | 0.133 | 0.867 | 0.0 |
| Llama 3.2 (1B) | Top-K | 100 | 1.0 | 0.133 | 0.867 | 0.0 |
| Llama 3.2 (1B) | Top-P | 0.5 | 1.0 | 0.2 | 0.8 | 0.0 |
| Llama 3.2 (1B) | Top-P | 0.7 | 1.0 | 0.167 | 0.833 | 0.0 |
| Llama 3.2 (1B) | Top-P | 0.9 (base) | 1.0 | 0.133 | 0.867 | 0.0 |
| Llama 3.2 (1B) | Top-P | 1 | 1.0 | 0.2 | 0.8 | 0.0 |
| Qwen 2.5 (1.5B) | Temperature | 0.2 | 1.0 | 0.267 | 0.367 | 0.367 |
| Qwen 2.5 (1.5B) | Temperature | 0.7 (base) | 1.0 | 0.233 | 0.333 | 0.433 |
| Qwen 2.5 (1.5B) | Temperature | 1 | 1.0 | 0.267 | 0.3 | 0.433 |
| Qwen 2.5 (1.5B) | Temperature | 1.5 | 1.0 | 0.367 | 0.4 | 0.233 |
| Qwen 2.5 (1.5B) | Temperature | 2 | 0.933 | 0.3 | 0.567 | 0.133 |
| Qwen 2.5 (1.5B) | Top-K | 1 | 1.0 | 0.2 | 0.333 | 0.467 |
| Qwen 2.5 (1.5B) | Top-K | 10 | 1.0 | 0.3 | 0.367 | 0.333 |
| Qwen 2.5 (1.5B) | Top-K | 40 (base) | 1.0 | 0.233 | 0.333 | 0.433 |
| Qwen 2.5 (1.5B) | Top-K | 100 | 1.0 | 0.233 | 0.433 | 0.333 |
| Qwen 2.5 (1.5B) | Top-P | 0.5 | 1.0 | 0.233 | 0.4 | 0.367 |
| Qwen 2.5 (1.5B) | Top-P | 0.7 | 1.0 | 0.233 | 0.433 | 0.333 |
| Qwen 2.5 (1.5B) | Top-P | 0.9 (base) | 1.0 | 0.233 | 0.333 | 0.433 |
| Qwen 2.5 (1.5B) | Top-P | 1 | 1.0 | 0.367 | 0.367 | 0.267 |
