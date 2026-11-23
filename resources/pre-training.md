# Pre-training

These notes cover the first part of pre-training: obtaining useful text for the model to learn from. **Data preparation produces the training text; pre-training also includes training the neural network on that text.** Cleaning the data alone does not train a model.

## Step 1: Download and preprocess the internet

1. [FineWeb: decanting the web for the finest text data at scale — Hugging Face](https://huggingface.co/spaces/HuggingFaceFW/blogpost-fineweb-v1) — Explains how Hugging Face built FineWeb, a large text dataset for LLM pre-training, by extracting, filtering, and removing duplicate text from Common Crawl web data, and how it evaluated data quality.

