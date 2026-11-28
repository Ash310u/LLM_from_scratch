# Neural Network Internals

These notes cover the neural network internals introduced around 20:00–23:00: token inputs, adjustable parameters, and the mathematical computation that produces predictions.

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

## 4. What does “a large mathematical expression” mean?

A neural network takes numerical inputs, performs a defined series of calculations, and produces numerical outputs. The nested formula in the screenshot illustrates this: inputs and weights combine through operations such as multiplication, addition, division, and exponentiation (`exp`). It is an illustration, not the full formula for a production language model.

### What are x and w?

- **x means input:** At the diagram's boundary, this is the token sequence representing the current context. Inside a language model, token IDs are converted into numerical vectors. In a small illustrative formula, `x₁` and `x₂` can stand for numerical input features, not raw token IDs treated as meaningful quantities.
- **w means weights:** These are learned numerical parameters that control the calculation. A model uses the same shared parameters across different input sequences; training updates their values.
- **b means bias:** An adjustable offset that is also a model parameter. It can be written separately or included among the parameters labeled `w`, as in the screenshot's illustrative formula.

### A small worked example

Consider this much simpler formula, rather than reproducing the screenshot's long expression:

```text
y = ReLU(w₁ × x₁ + w₂ × x₂ + b)
```

`ReLU` keeps a positive result and replaces a negative result with zero. It is one example of a nonlinear operation; the screenshot instead uses expressions involving `exp`.

Suppose the inputs are `x₁ = 2`, `x₂ = 3`, and the parameters are `w₁ = 0.5`, `w₂ = -0.2`, `b = 0.1`:

```text
y = ReLU(0.5 × 2 + (-0.2) × 3 + 0.1)
  = ReLU(1 - 0.6 + 0.1)
  = 0.5
```

If an update changes `w₁` to `0.6`, keeping the other values unchanged:

```text
y = ReLU(0.6 × 2 + (-0.2) × 3 + 0.1)
  = ReLU(1.2 - 0.6 + 0.1)
  = 0.7
```

The same input now gives a different output because a weight changed. These are made-up values to demonstrate the mechanism; the change from `0.5` to `0.7` is not itself evidence of a better prediction. Whether an update helps depends on the training target.

### From this example to a language model

A large network connects many calculations, feeding intermediate results into further calculations. Our toy formula produces one number; the language model ultimately produces a score for each possible next token, then converts those scores into probabilities.

Karpathy compares parameters to knobs on a DJ mixer: changing their settings changes the output. Training repeatedly adjusts these settings so predictions better reflect the training data. **Architecture defines how the calculations connect; training adjusts the parameter values within that structure.** Researchers seek structures that can represent useful patterns, can be optimized effectively, and can run efficiently in parallel.

*Video reference: [Deep Dive into LLMs like ChatGPT, parameter settings and mathematical expressions around 21:00–23:00](https://www.youtube.com/watch?v=7xTGNNLPyMI&t=1260s).*

Previous: [Neural network training](neural-network-training.md).
