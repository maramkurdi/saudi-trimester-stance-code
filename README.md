# Stance Detection in Arabic Tweets on Saudi Arabia's Three-Semester Education System

This repository contains the code used to analyze stance toward Saudi Arabia's three-semester education system in Arabic tweets.

| File                         | Description                                                                     |
| ---------------------------- | ------------------------------------------------------------------------------- |
| `01_arabert_training.ipynb`  | Fine-tune and evaluate AraBERTv0.2-Twitter                                      |
| `02_marbert_training.ipynb`  | Fine-tune and evaluate MARBERT                                                  |
| `03_llm_benchmarks.ipynb`    | Evaluate zero-shot LLMs and few-shot prompting                                  |
| `04_arabert_inference.ipynb` | Apply AraBERT to the full corpus and combine predictions with human annotations |

## Running the Notebooks

Replace `data/` with the directory containing your input files. Hydrate the tweet IDs from Dataverse to retrieve the tweet text.

## Dataset

The associated [Harvard Dataverse dataset](https://doi.org/10.7910/DVN/0LZT9N) contains tweet identifiers, metadata, human stance annotations, and thematic coding.
