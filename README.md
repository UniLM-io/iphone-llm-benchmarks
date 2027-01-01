# LLM benchmarks on an iPhone: measured tokens per second

15 entries: language models you can run on an iPhone without internet, with download size, speed, six small tasks and 38 questions about documents.

**[Full table, method and limits](https://pockelo.com/benchmarks/)** · [results.csv](results.csv) · [Hugging Face dataset](https://huggingface.co/datasets/pockelo/pockelo-iphone-model-measurements)

| Model | Download | Answers with a checked source (of 38) | Made up (of 10) | Tokens per second | Small tasks solved (of 6) | Model licence |
|---|---|---|---|---|---|---|
| Gemma 4 E2B | 2.84 GB | 30 | 2 | 22 | 6 | Apache-2.0 |
| Qwen3 4B 2507 | 2.50 GB | 26 | 1 | 16 | 6 | Apache-2.0 |
| Llama 3.2 3B | 2.02 GB | 26 | 2 | 13 | 6 | Llama-3.2-Community |
| Gemma 4 E4B | 4.59 GB | 26 | 1 | 13 | 6 | Apache-2.0 |
| Gemma 3 4B | 2.49 GB | 28 | 8 | 15 | 6 | Gemma |
| Phi-4 mini | 2.49 GB | 28 | 10 | 8 | 6 | MIT |
| SmolLM3 3B | 1.92 GB | 22 | 7 | 19 | not measured | Apache-2.0 |
| Qwen3 4B Thinking 2507 | 2.50 GB | 7 | not measured | 16 | not measured | Apache-2.0 |
| LFM2.5 1.2B | 0.73 GB | 6 | 4 | 43 | 6 | LFM-Open-License-1.0 |
| Gemma 3 1B | 0.81 GB | not measured | not measured | 35 | 6 | Gemma |
| Qwen3 4B | 2.50 GB | not measured | not measured | 10 | 6 | Apache-2.0 |
| Llama 3.2 1B | 0.81 GB | not measured | not measured | 34 | 5 | Llama-3.2-Community |
| Qwen3 1.7B | 1.11 GB | not measured | not measured | 22 | not measured | Apache-2.0 |
| SmolLM2 135M | 0.14 GB | not measured | not measured | 149 | 3 | Apache-2.0 |
| Qwen3.5 2B | 1.28 GB | 28 | 9 | 18 | 6 | Apache-2.0 |

## How it was measured

- **Speed and small tasks:** on one iPhone 15 Pro Max. Speed is the writing speed in tokens per second, timed on the phone and not estimated from the chip. The CSV calls it `word_pieces_per_second`. The CSV gives the day for each model.
- **Answers about documents:** the same model files on a MacBook Pro, 24 and 25 December 2026, one run each. 38 questions have an answer in the sample papers. Ten more have none, and "made up" counts how often the model answered them anyway.
- **Checked source** means the answer names a passage that passed the check in the test. It does not mean that the answer is right.
- **Qwen3 4B Thinking 2507** ran out of room in 25 of its 38 answers, so its low count says little about the model.
- Qwen3.5 2B gave no usable answer with our older software. Its answers come from a newer version.
- The CSV names the quantisation and the source of each model file.

## Limits

One phone, one run for the answers, small test sets. Two or three questions more or less can be chance. This is not a ranking of the models in general. An empty cell means not measured.

## Use and cite

The table is free under [CC BY 4.0](LICENSE). Name Pockelo and link to https://pockelo.com/benchmarks/. To cite the data set: [doi.org/10.5281/zenodo.25865555](https://doi.org/10.5281/zenodo.25865555) (always the newest version). Each model keeps its own licence.

Made by the team of [Pockelo](https://pockelo.com/), an iPhone app in development. Found a mistake? Open an issue.
