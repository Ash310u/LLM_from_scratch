# Deep Dive into LLMs like ChatGPT

My learning notes from [Andrej Karpathy’s Deep Dive into LLMs like ChatGPT](https://www.youtube.com/watch?v=7xTGNNLPyMI), with resources and explanations added as I work through the video.

This is a growing record of my understanding of how language models are built, trained, and used.

## Read in learning order

1. [Overview and starting point](resources/overview.md) — The guiding video and its scope.
2. [Pre-training: prepare the data](resources/pre-training.md) — FineWeb, the preprocessing pipeline, and using an existing dataset before building my own.
3. [Tokenization: from text to symbols](resources/tokenization.md) — Concatenation, UTF-8, byte IDs, and BPE: representing text as a sequence of tokens.
4. [Neural network training](resources/neural-network-training.md) — Learning token patterns and introducing training windows.
5. [Neural network internals](resources/neural-network-internals.md) — Token inputs, adjustable weights, and the computation that produces predictions.

## My understanding so far

First, collect and clean useful text. Then combine it into sequences and decide how to represent it numerically. Train a neural network on those sequences so it learns patterns that help it predict what comes next. Data preparation and neural network training are distinct parts of the broader pre-training process.

## How these notes grow

I add resources and explanations in the order I encounter them in the video. Each resource has a short description beside its link. The notes cover my current progress and expand as I learn more.
