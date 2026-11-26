# From Prepared Text to Learning Patterns

These notes capture my current understanding after preparing the pre-training data. They stop at the idea of combining text and teaching a neural network its patterns; later video concepts will be added as I reach them.

## 1. Concatenate the text

After collecting and cleaning documents, we can concatenate them: join their contents into a long sequence for training. Document boundaries can be marked with a special separator so unrelated documents are not silently treated as one continuous article.

For example, two documents could be represented conceptually as:

```text
The cat sat on the mat. <end-of-document> The dog ran outside.
```

This is an illustration, not a required literal separator. Concatenation organizes existing text; it does not discover patterns or train anything by itself. The long sequence is used in manageable chunks rather than passed to the network all at once.

## 2. Decide how to represent the text

> Here we decide how we are going to represent this text.

Now that we have the text, the next question is how to put it into a form a neural network can process. The text contains the patterns we want to learn, but we need a numerical representation of it to use as the network's input. This introduces the next concept: tokenization. Details will be added as I reach them in the video.

## 3. What patterns are we trying to learn?

Text contains regularities: spelling, grammar, common phrases, and relationships between ideas. For example, “The cat sat on the” makes some continuations more plausible than others. There can be several reasonable continuations, rather than one universal answer.

The goal is to learn these statistical relationships so the model can produce plausible continuations, including combinations it has not seen exactly before.

## 4. Train a neural network to model those patterns

My initial intuition is: **we have text with patterns, and we want a neural network to learn to mimic those patterns.** More precisely, a GPT-style model learns to predict the next token from the preceding tokens. Tokens are numerical representations of pieces of text; their details belong in a later note.

During training, the network makes predictions, compares them with the actual next tokens in the training text, and adjusts its internal numerical parameters to improve future predictions. Repeating this across many examples is how it learns patterns; concatenating text alone does not make that happen.

This is the learning part of pre-training, following data preparation. It aims to model how text continues, although models can also memorize some training examples.

*Technical clarification checked against [Hugging Face’s causal language modeling documentation](https://huggingface.co/docs/transformers/v4.40.0/tasks/language_modeling), which describes next-token prediction and grouping concatenated token sequences into training blocks.*

## My understanding so far

Prepare useful text, combine it into sequences, decide how to represent it numerically, and train a neural network to predict how those sequences continue. The data supplies examples; training changes the network so its predictions better reflect the patterns in those examples.

Previous: [Pre-training data preparation](pre-training.md).
