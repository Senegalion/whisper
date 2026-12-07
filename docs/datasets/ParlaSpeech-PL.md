# ParlaSpeech-PL

| | |
|---|---|
| Source | https://huggingface.co/datasets/classla/ParlaSpeech-PL |
| Version / access date | 1.0 |
| License | CC BY-SA 4.0 |
| Redistribution allowed | yes |
| Language, domain | Polish |
| Audio format | FLAC, 16kHz, mono |
| Size | 1k, 530773 utterences, 60.8 GB |
| Transcripts | string, aligned, relative timestamp |

## Preparation

It can be downloaded directly using HuggingFace on https://huggingface.co/datasets/classla/ParlaSpeech-PL or
via Python:

```python
from datasets import load_dataset

parla_speech_dataset = load_dataset("classla/ParlaSpeech-PL")
```
**Warning**, this will download **whole** dataset (60.8GB !!!). To avoid that one can use `streaming` argument:

```python
from datasets import load_dataset

parla_speech_dataset = load_dataset("classla/ParlaSpeech-PL", streaming=True)
```
This returns the dataset as a sort of iterator that can be accessed one item at a time using

```python
item = next(iter(parla_speech_dataset))
```

## Known issues
Speaker imbalance (66.2% male, 33.8% female)
