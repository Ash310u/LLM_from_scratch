# Neural Network Training

After preparing and tokenizing the text, the next step is to train a neural network to learn how tokens follow one another. These notes cover the video from around 15:17–20:00, alongside my earlier intuition about learning patterns.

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

Think of choosing a passage from a huge book: study a manageable stretch of consecutive text rather than the entire book at once.

*Video reference: [Deep Dive into LLMs like ChatGPT, training introduction around 15:17](https://www.youtube.com/watch?v=7xTGNNLPyMI&t=917s).*

## 4. Context goes in; next-token probabilities come out

The tokens preceding a prediction are its **context**. Karpathy uses four context tokens as a small example. The network outputs a probability for every possible next token—100,277 possibilities for the tokenizer in his example—rather than returning only one answer.

Initially, the network's parameters are random, so its predictions have not yet learned the dataset's patterns. Because the context comes from existing text, we know the actual next token. That token is the **target**, also called the label.

## 5. Use the actual next token to improve predictions

Training compares the predicted probabilities with the target and mathematically adjusts the network's shared parameters. The aim is to give the actual next token a higher probability. In Karpathy's illustration, its probability rises from about 3% to 4% after an update; these are example numbers, not a fixed rate of improvement.

The correct token does not have to become the highest-probability choice after one update. The model is learning a probability distribution, and the probabilities across all possible next tokens sum to 100%. Increasing one therefore reduces the total probability available to the others, though each other token need not decrease individually.

The update changes the neural network's parameters, not the token IDs or the training text.

*Video reference: [Deep Dive into LLMs like ChatGPT, context, predictions, and updates around 16:22–19:00](https://www.youtube.com/watch?v=7xTGNNLPyMI&t=982s).*

## 6. Does training happen across the window or the whole document?

Karpathy clarifies just after 19:00 that training uses **many next-token predictions across sampled windows**, often processing a batch of windows together. It does not process the entire document or dataset in a single update.

For an illustrative token sequence `[A, B, C, D]`, several training targets can come from the same sequence:

```text
Context [A]       → target B
Context [A, B]    → target C
Context [A, B, C] → target D
```

Each position predicts the next token using only its preceding context; it cannot look ahead at the answer. Training combines the prediction errors across the selected positions and windows to update the same shared network parameters.

So “adjusting all the tokens” means learning from many token positions. It does not mean changing the tokens themselves or assigning one permanent probability to each token. Probabilities depend on the context. Across many batches, the network learns from different parts of the dataset.

*Clarification reference: [Karpathy's explanation of parallel training around 19:23](https://www.youtube.com/watch?v=7xTGNNLPyMI&t=1163s).*

## 7. Repeat batch updates to learn the dataset's patterns

Around 19:00–20:00, Karpathy connects the small prediction example to the overall training process:

1. **Learn from many positions:** Each sampled window supplies multiple next-token prediction exercises, rather than only one prediction after four context tokens.
2. **Process batches in parallel:** Calculate many predictions together across a batch of windows, then combine their errors to update the shared network parameters.
3. **Repeat the updates:** Across training, the predicted probabilities become more consistent with the statistical patterns of how tokens follow one another in the dataset.

Think of practising many questions together, learning from the mistakes, and repeating. The dataset contributes through many batches over time—not all in a single update. This is how repeated small adjustments build a model of the text's patterns.

*Video reference: [Deep Dive into LLMs like ChatGPT, parallel training and repeated updates around 19:23–20:00](https://www.youtube.com/watch?v=7xTGNNLPyMI&t=1163s).*

Previous: [Tokenization](tokenization.md).

Next: [Neural network internals](neural-network-internals.md).
