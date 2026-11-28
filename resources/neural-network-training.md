# Neural Network Training

After preparing and tokenizing the text, the next step is to train a neural network to learn how tokens follow one another. These notes cover the introduction reached around 15:17–16:00, alongside my earlier intuition about learning patterns.

## 1. What patterns are we trying to learn?

Text contains regularities: spelling, grammar, common phrases, and relationships between ideas. For example, “The cat sat on the” makes some continuations more plausible than others. There can be several reasonable continuations, rather than one universal answer.

The goal is to learn these statistical relationships so the model can produce plausible continuations, including combinations it has not seen exactly before.

## 2. Train a neural network to model those patterns

My initial intuition is: **we have text with patterns, and we want a neural network to learn to mimic those patterns.** More precisely, a GPT-style model learns to predict the next token from the preceding tokens. Token IDs identify the text pieces described in the tokenization notes.

During training, the network makes predictions, compares them with the actual next tokens in the training text, and adjusts its internal numerical parameters to improve future predictions. Repeating this across many examples is how it learns patterns; concatenating text alone does not make that happen.

This is the learning part of pre-training, following data preparation. It aims to model how text continues, although models can also memorize some training examples.

*Technical clarification checked against [Hugging Face’s causal language modeling documentation](https://huggingface.co/docs/transformers/v4.40.0/tasks/language_modeling), which describes next-token prediction and grouping concatenated token sequences into training blocks.*

## 3. Take windows from the token sequence

The dataset is an enormous sequence of token IDs. A **token window** is a smaller, consecutive section taken from that sequence as a training example.

- **Sample different sections:** Choose windows from different places in the dataset, fairly randomly. The selection is random; the tokens inside each window stay in their original order.
- **Learn relationships:** These examples help the network learn the statistical patterns of how tokens follow one another.
- **Limit the window length:** We choose a maximum number of tokens per window because processing very long sequences is computationally expensive. Around this point, Karpathy introduces 8,000 tokens as an illustrative window size, rather than a universal requirement.

Think of choosing a passage from a huge book: study a manageable stretch of consecutive text rather than the entire book at once. Further training details will be added as I reach them in the video.

*Video reference: [Deep Dive into LLMs like ChatGPT, training introduction around 15:17](https://www.youtube.com/watch?v=7xTGNNLPyMI&t=917s).*

Previous: [Tokenization](tokenization.md).
