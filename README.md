# Tweet Sentiment Analysis

A Python project for processing and analyzing tweet data for sentiment classification.

## Features

- Tweet preprocessing (removes hashtags, hyperlinks, stock tickers, stopwords, punctuation)
- Text tokenization and stemming using NLTK
- Frequency dictionary building for sentiment analysis

## Installation

This project uses `uv` for dependency management.

```bash
uv sync
```

## Requirements

- Python >= 3.11.14

## Dependencies

- `ipykernel` - Jupyter kernel support
- `matplotlib` - Data visualization
- `nltk` - Natural language processing
- `numpy` - Numerical operations

## Usage

### Process a Tweet

```python
from utils import process_tweet

tweet = "This is a great product! #awesome $STOCK https://example.com"
tokens = process_tweet(tweet)
print(tokens)
```

### Build Frequency Dictionary

```python
from utils import build_freqs

tweets = ["Great product!", "Terrible experience."]
labels = [1, 0]  # 1 = positive, 0 = negative
freqs = build_freqs(tweets, labels)
```

## Running the Application

```bash
python main.py
```

## Project Structure

```
.
├── main.py              # Main entry point
├── utils.py             # Tweet processing utilities
├── pyproject.toml       # Project configuration
└── README.md            # This file
```
