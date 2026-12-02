---
title: "Sarsay: Typing Khmer Like Pinyin"
date: 2026-12-02
author: "Samith Va"
categories:
- llm
- khmer
description: "How a pinyin-style Khmer keyboard turns knhomjongtovphsar into ខ្ញុំចង់ទៅផ្សារ: a learned lexicon, a word lattice, a syllable n-gram model and beam search, step by step."
url: "/posts/llm/2026-12-02-sarsay-khmer-ime/"
showToc: true
draft: false
---

Khmer has no spaces between words, and most people already type it in Latin letters when they chat: `knhom jong tov phsar`. I built **Sarsay** (សរសេរ, "write") so you can keep typing that way, even without the spaces, and get proper Khmer script. It is a pinyin-style keyboard, the same idea Chinese input methods use. In this post I walk through how it works, one step at a time. The code is on GitHub: [SamithVa/Sarsay](https://github.com/SamithVa/Sarsay).

![Typing romanized Khmer in Sarsay and picking candidates](demo.gif)

## The big picture

There are two halves. Before anything runs, we **learn** two things from data: how Khmer
syllables are usually spelled in Latin, and which Khmer syllables tend to follow each other.
At typing time we **search**: each key adds to a graph of possible words, and the language
model picks the most likely path through it.

```mermaid
flowchart LR
    subgraph Learn["Learned once, from data"]
        P["1.78M romanized ↔ Khmer<br/>sentence pairs"] --> L["Lexicon<br/>Latin spelling → Khmer word"]
        C["Khmer text corpus<br/>190M syllables"] --> M["Language model<br/>syllable 4-grams"]
    end
    subgraph Type["On every keystroke"]
        K["Keys typed<br/>knhomjong…"] --> G["Word lattice"]
        G --> B["Beam search"]
        B --> O["Candidates<br/>ខ្ញុំចង់…"]
    end
    L --> G
    M --> B
```

## Step 1: learn how people spell Khmer in Latin

There is no single standard romanization. The same word ខ្ញុំ shows up as `knhom`, `khnhom`,
`kyom` or `nhom`. Instead of writing rules by hand, I let Sarsay learn the spellings from 1.78
million sentence pairs, each with a romanized version and the Khmer original.

Each Khmer sentence is cut into syllables, and each syllable is lined up with a piece of the
Latin sentence. A simple rule-based romanization gives the first guess, and then an
expectation-maximization loop refines it: count which Latin pieces each syllable got, re-align
using those counts, and repeat.

```mermaid
flowchart LR
    S["knhom jong tov phsar"] --- A1["knhom"] & A2["jong"] & A3["tov"] & A4["phsar"]
    A1 --> K1["ខ្ញុំ"]
    A2 --> K2["ចង់"]
    A3 --> K3["ទៅ"]
    A4 --> K4["ផ្សារ"]
```

The result is the **lexicon**: a table from typed spellings to Khmer words, each with a cost,
`-log P(spelling | word)`. Common spellings are cheap and rare ones are expensive. Dictionary
words (38k) are added by spelling them through the learned syllable table. The lexicon is
stored in a **trie**, so finding every word that starts at a given position is fast.

## Step 2: learn which Khmer comes next

Spelling alone is ambiguous. `jong` could be ចង់ ("want"), ចង ("tie") or ចុង ("end"). Context
decides, so I train a **language model** on a 4.9-million-line Khmer corpus.

The model works on syllables, not words, because Khmer word boundaries are themselves
uncertain. It is a 4-gram model with Kneser-Ney smoothing: it scores each syllable given the
three before it. After ខ្ញុំ, the syllable ចង់ is far more likely than ចង.

## Step 3: build a lattice as you type

Every key you press adds one position to a **lattice**, a graph where each edge is a possible
Khmer word covering part of what you typed. Here is part of the lattice for
`knhomjongtovphsar`:

```mermaid
flowchart LR
    n0((0)) -- "knhom → ខ្ញុំ" --> n5((5))
    n0 -- "kn → ក" --> n2((2))
    n2 -- "hom → ហុំ" --> n5
    n5 -- "jong → ចង់" --> n9((9))
    n5 -- "jong → ចង" --> n9
    n5 -- "jong → ចុង" --> n9
    n9 -- "tov → ទៅ" --> n12((12))
    n12 -- "phsar → ផ្សារ" --> n17((17))
    n12 -- "phsa → ផ្សា" --> n16((16))
```

Edges come from several places:

- **exact spellings** from the lexicon,
- **loose spellings** (`kh`/`k`, `ou`/`u`, `ea`/`e` and so on) at a small penalty, so typos
  and personal styles still work,
- **numbers and punctuation** (`.` becomes ។),
- **English passthrough**, so `wifi` stays `wifi` (a capitalized word gets a bonus, because
  Shift means "I want this literally"),
- **completions** at the end, so you see ផ្សារ before you finish typing `phsar`.

The lattice grows by one position per key; nothing before it is rebuilt.

## Step 4: search for the best sentence

Each path from the start to the end of the lattice is one possible sentence. Its score adds
up two things for every word on it:

```
cost = spelling cost (from the lexicon) + weight × language-model cost (from the 4-gram)
```

The weights were tuned on a held-out dev set. Trying every path would explode, so Sarsay keeps
a **beam** of the best 10 partial paths at each position. Paths that end in the same last three
syllables are merged, because the 4-gram model can no longer tell them apart. On each key,
only the edges into the new position are scored, which is why it stays under a millisecond.

```mermaid
flowchart LR
    A["ខ្ញុំ"] --> B1["ខ្ញុំចង់ ✓<br/>likely after ខ្ញុំ"]
    A --> B2["ខ្ញុំចង<br/>less likely"]
    A --> B3["ខ្ញុំចុង<br/>unlikely"]
    B1 --> C1["ខ្ញុំចង់ទៅ ✓"]
    B2 --> C2["ខ្ញុំចងទៅ"]
    C1 --> D1["ខ្ញុំចង់ទៅផ្សារ ✓"]
```

## Step 5: show candidates you can commit piece by piece

The candidate window shows:

1. the **top 3 full sentences** for everything you typed, and
2. **shorter word candidates** for the beginning of the buffer.

If the full sentence is wrong, pick a shorter word. Sarsay commits just that word, keeps the
rest of your typing, and decodes it again. Long sentences never get stuck on one bad guess.

## Step 6: run it offline in the Mac keyboard

The research engine is in Python and keeps a 391 MB language model in memory, which is too much
for a keyboard. So I ported the engine to Rust (`engine-rs/`), and the model is shrunk:

- rare 4-grams are **pruned**, removing those that barely change the probabilities,
- the remaining scores are **quantized** to 8 bits,
- everything is packed into one 21.5 MB file, `sarsay.bin`.

Accuracy is nearly unchanged (CER 0.073 vs 0.071 for the full model), and a keystroke takes
about 0.3 ms on an Apple M1.

The Mac keyboard is an InputMethodKit app written in Swift. It links the Rust engine as a
static library through a small C API:

```mermaid
sequenceDiagram
    participant You
    participant App as Any Mac app
    participant IME as Sarsay (Swift)
    participant Eng as Rust engine + sarsay.bin
    You->>App: press "j"
    App->>IME: key event
    IME->>Eng: sarsay_decode("knhomj")
    Eng-->>IME: candidates (~0.3 ms)
    IME->>App: show "knhomj" underlined + candidate window
    You->>App: press Space
    IME->>App: insert "ខ្ញុំចង់…"
```

## How good is it?

On [samdei-type-bench](https://huggingface.co/datasets/samdei/samdei-type-bench) (2,094
sentences, typed without spaces), the Mac keyboard gets a character error rate of 0.073. That
means about 7 wrong characters per 100. Most remaining errors are missing or odd spellings in
the lexicon, not ranking. A neural reranker on top only lowered the error to 0.074 for the
Python engine, so better candidate generation is the next step.

## Read more

- [Engine details and how to rebuild the data](https://github.com/SamithVa/Sarsay/blob/main/docs/engine.md)
- [Rust engine and model sizes](https://github.com/SamithVa/Sarsay/blob/main/engine-rs/README.md)
- [Mac keyboard](https://github.com/SamithVa/Sarsay/blob/main/macos/README.md)
- [Neural reranker experiment](https://github.com/SamithVa/Sarsay/blob/main/docs/reranker.md)
