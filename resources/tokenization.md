# Tokenization: From Text to Symbols

These notes follow the video through approximately 12:00: combining prepared text, representing it as bytes, and using BPE to create token sequences. The final sections preserve my initial motivation for learning text patterns; further details will be added as I reach them.

## 1. Concatenate the text

After collecting and cleaning documents, we can concatenate them: join their contents into a long sequence for training. Document boundaries can be marked with a special separator so unrelated documents are not silently treated as one continuous article.

For example, two documents could be represented conceptually as:

```text
The cat sat on the mat. <end-of-document> The dog ran outside.
```

This is an illustration, not a required literal separator. Concatenation organizes existing text; it does not discover patterns or train anything by itself. The long sequence is used in manageable chunks rather than passed to the network all at once.

## 2. Decide how to represent the text

> Here we decide how we are going to represent this text.

Now that we have the text, the next question is how to put it into a form a neural network can process. The text contains the patterns we want to learn, but we need a numerical representation of it to use as the network's input. This introduces the next concept: tokenization. The sections below build up that representation step by step.

### One-dimensional means one ordered sequence

Even if text wraps across rows on a screen, it has a single sequence of positions: first item, second item, third item, and so on. Reading left to right and then continuing on the next line is a way to display that order. The screen layout does not make the underlying sequence two-dimensional; other writing directions can also form an ordered sequence.

### UTF-8, bytes, and bits

UTF-8 encodes Unicode text as bytes. Each byte contains exactly **8 bits**, and each bit is either `0` or `1`. The “8” refers to its 8-bit encoding units, not a limit of eight bits for every character.

- **ASCII** defines 128 values, enough for basic English letters, digits, punctuation, and control characters. It does not cover every language or symbol.
- **UTF-8** uses **1–4 bytes per Unicode code point**. The ASCII range uses one byte; characters beyond that range need more. A visible character can sometimes contain multiple code points.
- Eight bits have 256 possible combinations; ASCII's 128 values require only seven bits and use a leading zero when encoded in a UTF-8 byte.

For example:

```text
A → 01000001                   (1 byte)
é → 11000011 10101001          (2 bytes)
```

If we view the encoded bytes as bits, the text becomes one long ordered sequence of zeros and ones. This satisfies the idea of a finite symbol set—just two possible bit symbols—and a one-dimensional sequence. It is one possible representation, not a claim that a GPT-style model must receive individual bits as its input tokens.

*Encoding clarification: [Unicode’s UTF-8 FAQ](https://www.unicode.org/faq/utf_bom.html).*

### Vocabulary size versus sequence length

At around 9:00–9:40 in the video, Karpathy introduces three points:

1. **Two symbols make a very long sequence:** Representing all text using only `0` and `1` requires many individual sequence positions.
2. **Sequence positions are valuable:** A neural network has limited capacity to process long sequences, so we want to use those positions efficiently.
3. **More possible symbols can mean fewer sequence items:** Choosing larger building blocks lets us represent the same text with a shorter sequence. This trades a larger vocabulary for a shorter sequence.

Think of spelling everything letter by letter versus using a whole word:

```text
Letter-sized symbols: [h] [e] [l] [l] [o] → 5 items
Word-sized symbol:    [hello]             → 1 item
```

Both express the same text. Larger building blocks can express the same message in fewer steps, but our vocabulary must include those larger blocks. This is an analogy for the trade-off, not a claim that every token is a whole word.

*Video reference: [Deep Dive into LLMs like ChatGPT, around 9:00](https://www.youtube.com/watch?v=7xTGNNLPyMI&t=540s).*

### Group eight bits into one byte-sized symbol

The next idea is to read the UTF-8 representation one byte at a time instead of one bit at a time. UTF-8 already encodes text as bytes; we are changing which unit we treat as a sequence item.

**8 bits = 1 byte.** Each bit has two possibilities, so eight bits have `2⁸ = 256` possible combinations. We can label these combinations with integers from **0 to 255**, inclusive—not 0 to 256.

```text
Bits:       01001000  01101001
Byte IDs:   [72]      [105]
Text:       H         i
```

Reading individual bits gives 16 sequence items in this example. Reading bytes gives just 2 items. In general, a byte sequence has eight times fewer items than its bit sequence, while the possible symbol set grows from 2 to 256. The underlying text and stored information stay the same.

Treat these numbers as **unique symbol IDs**, rather than quantities: ID 105 is not “more meaningful” than ID 72. Imagine assigning a different emoji to every possible byte value—256 distinct emojis in total. Replacing each byte ID with its assigned emoji would give an equivalent ordered sequence of symbols, provided we keep the mapping.

A byte-sized symbol does not always correspond to a whole character: UTF-8 can use several bytes for one Unicode code point. The emoji analogy labels bytes; it does not mean the original text is being translated into emoji.

*Video reference: [Deep Dive into LLMs like ChatGPT, byte grouping around 9:42](https://www.youtube.com/watch?v=7xTGNNLPyMI&t=582s); the symbol-ID and emoji analogy begins around 10:20.*

### Go beyond bytes with Byte Pair Encoding (BPE)

Around 10:00–12:00, the video connects byte-sized symbols to tokenization:

1. **Start with byte IDs:** Each byte is one of 256 possible symbols, labeled `0`–`255`. These numbers identify symbols, like the unique emojis in the earlier analogy.
2. **Merge common adjacent pairs:** Byte Pair Encoding (BPE) finds frequently occurring pairs of symbols and adds a new symbol representing a selected pair. In the video's example, `[116] [32]` becomes the new symbol `[256]`. The new ID represents both original bytes; it is not itself a byte value.
3. **Repeat to build larger pieces:** Further merges can combine existing symbols, including symbols created by earlier merges. Each added symbol expands the vocabulary and can shorten sequences containing that pair, while preserving the original text.
4. **Represent text as tokens:** The resulting text pieces are called tokens, and converting text into their IDs is tokenization. Karpathy gives a GPT-4 tokenizer with **100,277 possible tokens** as an example; vocabulary size is a design choice, not a fixed requirement for every model.

For a simple illustration, suppose the pair `[116] [32]` occurs repeatedly:

```text
Before: [116] [32] [116] [32] → 4 sequence items
Merge:  [116] [32] → [256]
After:  [256] [256]           → 2 sequence items
```

The new symbol is a reusable label for the pair. The key idea stays the same: **a larger vocabulary can represent the same text with fewer sequence items**. Learning these merge rules is part of building the tokenizer; it is separate from training the neural network to predict tokens.

*Video reference: [Deep Dive into LLMs like ChatGPT, around 10:00–12:00](https://www.youtube.com/watch?v=7xTGNNLPyMI&t=600s).*

### What was missing: a fixed vocabulary and reversible mapping

The **vocabulary** is the finite set of tokens available to a particular tokenizer. Once its vocabulary and merge rules have been learned, encoding new text uses those existing rules; it does not invent fresh IDs for each new message. Different tokenizers can assign different IDs to the same text piece.

**Encoding** converts text into token IDs. **Decoding** maps those IDs back to their byte sequences and reconstructs the text. Byte-level BPE preserves the original information: fewer sequence items does not mean throwing away letters, spaces, or punctuation.

A token can represent a single byte or a larger byte sequence, such as part of a word, a whole word, or text containing spaces and punctuation. Token boundaries do not have to match word or character boundaries.

The overall path so far is: **prepared text → UTF-8 bytes → BPE token IDs**. Writing every byte out as eight binary digits helps explain the idea, but is not a separate conversion step we must perform before using a tokenizer.

*Supporting clarification: [tiktoken’s explanation of BPE](https://github.com/openai/tiktoken#what-is-bpe-anyway), including its reversible mapping and use of common text pieces.*

## 3. What patterns are we trying to learn?

Text contains regularities: spelling, grammar, common phrases, and relationships between ideas. For example, “The cat sat on the” makes some continuations more plausible than others. There can be several reasonable continuations, rather than one universal answer.

The goal is to learn these statistical relationships so the model can produce plausible continuations, including combinations it has not seen exactly before.

## 4. Train a neural network to model those patterns

My initial intuition is: **we have text with patterns, and we want a neural network to learn to mimic those patterns.** More precisely, a GPT-style model learns to predict the next token from the preceding tokens. Token IDs identify the text pieces described above.

During training, the network makes predictions, compares them with the actual next tokens in the training text, and adjusts its internal numerical parameters to improve future predictions. Repeating this across many examples is how it learns patterns; concatenating text alone does not make that happen.

This is the learning part of pre-training, following data preparation. It aims to model how text continues, although models can also memorize some training examples.

*Technical clarification checked against [Hugging Face’s causal language modeling documentation](https://huggingface.co/docs/transformers/v4.40.0/tasks/language_modeling), which describes next-token prediction and grouping concatenated token sequences into training blocks.*

## My understanding so far

Prepare useful text, combine it into sequences, decide how to represent it numerically, and train a neural network to predict how those sequences continue. The data supplies examples; training changes the network so its predictions better reflect the patterns in those examples.

Previous: [Pre-training data preparation](pre-training.md).
