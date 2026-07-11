# Sentiment Classification using PyTorch Embeddings

A beginner-friendly NLP project that classifies short text into positive or negative sentiment using an Embedding layer followed by a Feed Forward Neural Network.

---

## Project Overview

This project demonstrates the complete workflow of a simple Natural Language Processing (NLP) model:

- Text preprocessing
- Vocabulary creation
- Integer encoding
- Sequence padding
- Embedding layer
- Neural Network classifier
- Training with PyTorch
- Experiment tracking using Weights & Biases (WandB)

> Note: Although the project processes sequences, it does **not** use an RNN, LSTM, or GRU. The embedded tokens are flattened and passed through fully connected layers.

---

## Dataset

The dataset contains manually written positive and negative sentences.

Example:

Positive

- I am so happy right now
- I got my new posting
- Having a great day

Negative

- I got sad because they beat me up
- I have a stressful day
- Why are you sad?

Labels

- 0 → Positive
- 1 → Negative

---

## Workflow

```
Sentence
      ↓
Text Cleaning
      ↓
Tokenization
      ↓
Vocabulary Building
      ↓
Integer Encoding
      ↓
Padding
      ↓
Embedding Layer
      ↓
Flatten
      ↓
Fully Connected Network
      ↓
Prediction
```

---

## Text Preprocessing

The preprocessing pipeline performs:

- Convert text to lowercase
- Remove punctuation
- Split sentence into words

Example

Input

```
"I am Happy!!"
```

Output

```
["i","am","happy"]
```

---

## Vocabulary

Each unique word receives an integer ID.

Example

| Word    | Index |
| ------- | ----: |
| `<pad>` |     0 |
| i       |     1 |
| am      |     2 |
| happy   |     3 |

---

## Model Architecture

```
Embedding
    ↓
Flatten
    ↓
Linear(10 × MaxLength → 32)
    ↓
ReLU
    ↓
Linear(32 → 64)
    ↓
ReLU
    ↓
Linear(64 → 2)
```

---

## Loss Function

CrossEntropyLoss

---

## Optimizer

Adam

Learning Rate

```
0.001
```

---

## Libraries Used

- PyTorch
- TorchInfo
- WandB
- String

---

## Training

The model is trained using:

- DataLoader
- CrossEntropyLoss
- Adam Optimizer
- Backpropagation

Metrics logged:

- Loss
- Accuracy

using

```
wandb.log()
```

---

## Future Improvements

- Replace Flatten with RNN
- Use LSTM
- Use GRU
- Add Train/Test split
- Increase dataset size
- Add prediction function
- Save trained model
- Build a Streamlit or Gradio interface

---

## Author

Debajyoti Hazra
# Sentimental-Analysis-using-RNN
