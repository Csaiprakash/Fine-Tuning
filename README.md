# Fine-Tuning – Fine-Tuned Java & Spring Boot Interview Assistant

## Overview

This is an experimental AI project that fine-tunes an open-source Large Language Model to answer Java and Spring Boot interview questions.

The project uses Supervised Fine-Tuning (SFT), LoRA, and QLoRA to adapt the Qwen2.5-0.5B-Instruct model using a curated dataset of Java and backend development questions.

The objective is to explore parameter-efficient fine-tuning and understand how a pretrained LLM can be adapted to a specific technical domain.

## Project Objectives

- Understand the end-to-end LLM fine-tuning workflow.
- Fine-tune an open-source model using QLoRA.
- Prepare instruction-based conversational datasets.
- Apply LoRA adapters to a quantized model.
- Generate answers to Java and Spring Boot questions.
- Explore model inference and evaluation.

## Technology Stack

- Python
- PyTorch
- Hugging Face Transformers
- Hugging Face Datasets
- Hugging Face TRL
- PEFT
- Unsloth
- LoRA
- QLoRA
- Supervised Fine-Tuning (SFT)
- Kaggle Notebooks

## Base Model

Qwen2.5-0.5B-Instruct

## Fine-Tuning Approach

1. Prepared 100 Java and backend development question-answer examples.
2. Converted examples into conversational format using the Qwen chat template.
3. Split the dataset into 90 training and 10 validation examples.
4. Loaded the pretrained model using 4-bit quantization.
5. Applied LoRA adapters to selected model layers.
6. Configured SFTTrainer for supervised fine-tuning.
7. Trained the model for two epochs.
8. Saved the trained LoRA adapter.
9. Tested the fine-tuned model using new questions.

## Training Configuration

| Parameter | Value |
|---|---|
| Base Model | Qwen2.5-0.5B-Instruct |
| Quantization | 4-bit |
| Fine-Tuning | QLoRA + LoRA |
| Training Method | SFT |
| GPU | NVIDIA Tesla T4 |
| Training Examples | 90 |
| Validation Examples | 10 |
| Epochs | 2 |
| Batch Size | 2 |
| Gradient Accumulation | 4 |
| Learning Rate | 0.0002 |
| Maximum Sequence Length | 1024 |

## Training Results

| Metric | Result |
|---|---:|
| Training Loss | 1.889 |
| Training Runtime | 40.26 seconds |
| Samples per Second | 4.471 |
| Steps per Second | 0.596 |

Note: These are initial experimental results. Training loss alone does not establish answer quality or generalization. Further evaluation is required.

## Repository Structure

```text
Fine-Tuning/
│
├── BackendPrep_AI_QLoRA.ipynb
├── backendprep_100.jsonl
├── training_metrics.txt
└── README.md
```

## How to Run

1. Open the notebook in Kaggle.
2. Enable GPU acceleration.
3. Install the required dependencies.
4. Execute the notebook cells in order.
5. Prepare the dataset.
6. Load the Qwen base model.
7. Configure LoRA adapters.
8. Start supervised fine-tuning.
9. Save and test the trained adapter.

## Future Improvements

- Expand the training dataset with more high-quality Java and Spring Boot examples.
- Improve technical accuracy and response consistency.
- Compare base-model and fine-tuned-model performance.
- Build a dedicated evaluation dataset.
- Publish the trained LoRA adapter on Hugging Face.
- Develop an API to integrate the model into an application.

## Learning Outcomes

Through this project, I explored:

- Large Language Models (LLMs)
- Supervised Fine-Tuning
- Parameter-Efficient Fine-Tuning
- LoRA and QLoRA
- 4-bit quantization
- Tokenization and chat templates
- Hugging Face Transformers and TRL
- Model inference
