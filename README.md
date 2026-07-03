# EDS 6397 Financial RAG Challenge

A Retrieval-Augmented Generation (RAG) system that answers financial questions
from U.S. Treasury Bulletins, built for the EDS 6397 Self Discovery Lab.

## What it does
Given a question like "What was the total public debt at year-end 2022?", the
system searches a corpus of Treasury Bulletins, retrieves the most relevant
passages, and generates a grounded answer from them. I built two versions, a
naive Baseline and an Engineered version, then measured the difference.

## Data
Databricks OfficeQA benchmark (U.S. Treasury Bulletins), transformed TXT format,
years 2010 to 2025, filtered to 40 questions fully answerable from that window.

## Architecture
- Vector database: ChromaDB
- Embeddings: all-MiniLM-L6-v2 (sentence-transformers)
- Chunking: 512-word chunks; Baseline uses no overlap, Engineered uses 128-word overlap
- Metadata: every chunk tagged with year and month, used to filter retrieval by date
- Generator: local Flan-T5-large (swapped in after hitting API free-tier quota limits)

## Results
| Metric | Baseline | Engineered |
|---|---|---|
| Hit Rate@5 | 32.5% | 32.5% |
| MRR | 0.20 | 0.25 |
| Recall@5 | 19.0% | 23.6% |
| Groundedness | 0.0% | 50.0% |
| Factual Accuracy | 0.0% | 0.0% |
| Hallucination Rate | 100.0% | 50.0% |

## Key finding
Retrieval was the bottleneck. A 32.5% Hit Rate means the correct page reached the
generator only a third of the time, which caps everything downstream. The metadata
filter improved ranking (MRR) and recall. The generation metrics are depressed
partly by a metric-model mismatch: the small local model often answered with no
numbers, and the numeric-based scorer cannot grade answers that contain no digits.
