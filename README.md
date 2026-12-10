
# LSTM Next Word Prediction

A Natural Language Processing (NLP) and Deep Learning project that uses an LSTM (Long Short-Term Memory) network to predict the next word in a sentence based on the provided text.

## Overview

The model is trained on a dataset of quotes from different authors. It learns word patterns and sequential relationships to predict the next word, generating text one word at a time from a given starting phrase.

This project was built as a hands-on learning experience to understand how LSTM networks work and how they can be applied to NLP tasks.

## Tech Stack

- Python
- TensorFlow / Keras
- NumPy & Pandas
- Matplotlib & Seaborn
- Scikit-learn

## Model Architecture

- **Embedding Layer:** Converts words into dense vector representations.
- **LSTM Layer:** Learns sequential patterns and dependencies in text.
- **Dense Layer (Softmax):** Predicts the probability of the next word.

**Configuration:** 50-dimensional embeddings, 128 LSTM units, and a vocabulary of 8,978 words.

## Example

**Input:**
```text
I am the only
```

**Generated Output:**
```text
I am the only person who can give you a formula for failure try
```

## Key Learnings

- NLP text preprocessing and tokenization.
- Converting text into numerical sequences.
- Understanding word embeddings and sequence padding.
- Understanding how LSTM networks capture sequential dependencies.
- Training neural networks using TensorFlow/Keras.
- Implementing iterative next-word prediction for text generation.

## Limitations & Future Improvements

- The relatively small dataset limits vocabulary and generalization.
- Greedy prediction can produce repetitive or less diverse text.
- The model has limited contextual understanding, especially for longer sequences.

**Future improvements:** Experimenting with larger datasets, sampling strategies, GRU architectures, and Transformer-based models.

---

*This project is part of my learning journey in Deep Learning and NLP, helping me bridge theoretical concepts with practical implementation.*
