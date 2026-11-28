# Neural Network Internals

These notes introduce the diagram shown around 20:00–21:00 in the video: the token inputs, the network's parameters, and its output.

![Karpathy's neural network internals diagram: token sequence x and weights w enter a giant mathematical expression that outputs 100,277 numbers.](images/neural-network-internals.png)

*Screenshot supplied from Andrej Karpathy's Deep Dive into LLMs like ChatGPT.*

## 1. Input: a sequence of token IDs

The input, labeled **x**, is the context token sequence. The screenshot uses four token IDs: `[91, 860, 287, 11579]`. These are symbol labels, not numerical quantities describing the text.

The network accepts sequences up to its chosen **maximum context length**. Karpathy uses roughly 8,000 tokens as an example. Very long sequences are expensive to process, so we set a practical limit; 8,000 is not a universal limit for all models.

## 2. Parameters: the network's adjustable numbers

The parameters, also called **weights** and labeled **w**, are numerical values used inside the network's computation. The diagram shows six example values, such as `0.2`, `-0.5`, and `1.6`, while modern large models can have billions of parameters. At the start of training, the parameters are randomly initialized.

Unlike token IDs, these values are quantities that affect the calculation. Training adjusts them; it does not change the input token IDs.

## 3. A mathematical computation produces the output

The central box combines the input **x** with the weights **w** through a large mathematical computation. Its output supplies a number for each possible next token—**100,277** in this tokenizer's example—used to obtain the next-token probabilities discussed in the training notes.

The key distinction is: **the context supplies the current text; the weights control how the network transforms that context into predictions.** This section begins explaining the internals; further details will be added as I reach them.

*Video reference: [Deep Dive into LLMs like ChatGPT, neural network internals around 20:12](https://www.youtube.com/watch?v=7xTGNNLPyMI&t=1212s).*

Previous: [Neural network training](neural-network-training.md).
