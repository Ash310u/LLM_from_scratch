# Pre-training

These notes cover the first part of pre-training: obtaining useful text for the model to learn from. **Data preparation produces the training text; pre-training also includes training the neural network on that text.** Cleaning the data alone does not train a model.

## Step 1: Download and preprocess the internet

1. [FineWeb: decanting the web for the finest text data at scale — Hugging Face](https://huggingface.co/spaces/HuggingFaceFW/blogpost-fineweb-v1) — Explains how Hugging Face built FineWeb, a large text dataset for LLM pre-training, by extracting, filtering, and removing duplicate text from Common Crawl web data, and how it evaluated data quality.

![FineWeb preprocessing pipeline: URL filtering, text extraction, language filtering, Gopher filtering, MinHash deduplication, C4 filters, custom filters, and PII removal.](images/fineweb-pipeline.png)

*Diagram redrawn from the supplied learning reference.*

## Understanding the preprocessing steps

The supplied diagram shows eight stages in the FineWeb data preparation pipeline:

1. **URL filtering:** Exclude pages from unwanted sites or URL categories before keeping their content.
2. **Text extraction:** Pull the main readable text out of webpage HTML, leaving behind as much navigation, markup, and boilerplate as possible.
3. **Language filtering:** Keep text in the intended language; FineWeb focuses on English.
4. **Gopher filtering:** Apply quality rules inspired by the Gopher dataset preparation approach to reject noisy or excessively repetitive text.
5. **MinHash deduplication:** Detect and remove near-duplicate documents so repeated web content does not dominate the dataset.
6. **C4 filters:** Apply additional text-cleaning rules inspired by the C4 dataset to remove unwanted content.
7. **Custom filters:** Apply further rules developed for FineWeb to improve the remaining text quality.
8. **PII removal:** Remove or mask certain personally identifiable information, such as email and IP addresses; this does not guarantee that all personal information is removed.

These steps aim to produce a more useful training corpus—a collection of text documents. “Good text” here means text selected for the training goal, rather than a guarantee that every statement is accurate.

*Explanation based on the [FineWeb report](https://huggingface.co/spaces/HuggingFaceFW/blogpost-fineweb-v1); the diagram is a simplified view of its processing pipeline.*

## My starting point

I can start with the already prepared FineWeb data available through Hugging Face instead of building the entire collection and cleaning pipeline myself. Later, I can build my own dataset and make my own filtering choices. Preparing a dataset and training a model are separate pieces of work.

Next: [From prepared text to learning patterns](text-to-patterns.md).
