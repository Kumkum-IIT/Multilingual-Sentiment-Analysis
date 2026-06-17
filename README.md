# Multilingual Sentiment Analysis using Llama 3.1 8B + LoRA

## Overview

This project implements a multilingual sentiment classification system for Indian languages using parameter-efficient fine-tuning (LoRA) on the Llama 3.1 8B model.

The model is trained to classify text into sentiment categories such as Positive and Negative across multiple Indian languages. The project leverages Hugging Face Transformers, PEFT (LoRA), TRL, and BitsAndBytes for efficient training on limited GPU resources.

---

## Features

- Multilingual sentiment classification
- LoRA-based parameter-efficient fine-tuning
- Quantized training using BitsAndBytes
- Support for Indian languages
- Validation and performance evaluation
- Automated inference pipeline
- Competition-ready submission generation

---

## Model Architecture

### Base Model

- Meta Llama 3.1 8B

### Fine-Tuning Method

- LoRA (Low-Rank Adaptation)
- Supervised Fine-Tuning (SFT)

### Libraries Used

- Transformers
- PEFT
- TRL
- Datasets
- Accelerate
- BitsAndBytes
- Scikit-learn
- PyTorch

---

## Project Workflow

```text
Dataset
   │
   ▼
Preprocessing
   │
   ▼
Prompt Formatting
   │
   ▼
LoRA Fine-Tuning
   │
   ▼
Validation
   │
   ▼
Inference
   │
   ▼
Predictions
