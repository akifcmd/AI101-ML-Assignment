# Task C1 — Dataset

**Dataset**: OPUS-100 (en-ur config)  
**Source**: HuggingFace — Helsinki-NLP/opus-100  
**Citation**: M. Zhang et al., "OPUS-100", 2020  
**Pretrained Model**: Helsinki-NLP/opus-mt-en-ur

## How to Get the Data

The dataset downloads automatically via HuggingFace datasets:

```python
from datasets import load_dataset
ds = load_dataset("Helsinki-NLP/opus-100", "en-ur")
```

Requires internet connection on first run (~50 MB download).  
Data is cached in `data/cache/` after first download.

## Pretrained Model

The opus-mt-en-ur model downloads automatically via HuggingFace transformers:
```python
from transformers import MarianMTModel, MarianTokenizer
model = MarianMTModel.from_pretrained("Helsinki-NLP/opus-mt-en-ur")
```
Model size: ~300 MB. Cached in HuggingFace default cache (~/.cache/huggingface/).

## Data Description
- OPUS-100: multilingual parallel corpus, 100 language pairs
- en-ur subset: 1M+ English–Urdu sentence pairs
- We use 1,200 train / 200 val / 200 test (seed=42)
- Source: English (Latin script), Target: Urdu (Arabic/Nastaliq script)
