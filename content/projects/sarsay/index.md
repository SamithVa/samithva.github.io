---
title: "Sarsay: A Pinyin-Style Khmer Keyboard"
date: 2026-12-02
author: "Samith Va"
categories: [nlp, khmer]
tags: [Sarsay, Khmer, input-method, language-model, Rust, macOS]
summary: "A Mac keyboard that turns romanized Khmer, typed without spaces, into Khmer sentences. Runs offline at about 0.3 ms per key."
showToc: true
draft: false
cover:
  image: demo.gif
  alt: "Typing romanized Khmer in Sarsay and picking a Khmer sentence from the candidates."
  relative: true
  hiddenInSingle: true
---

## Overview

**Sarsay** (សរសេរ, "to write") is a pinyin-style keyboard for Khmer. You type Khmer the way it sounds in Latin letters, with no spaces, and pick the Khmer sentence from a short list of candidates.

![Typing romanized Khmer in Sarsay and picking candidates.](demo.gif)

```
knhomjongtovphsar  →  ខ្ញុំចង់ទៅផ្សារ
otmeanwifite       →  អត់មានwifiទេ
```

- **No spaces needed.** The engine segments the input into words itself.
- **Loose spelling is fine.** `knhom` and `kyom` both give ខ្ញុំ.
- **English passes through.** Words like `wifi` stay as they are.
- **Offline.** The Mac keyboard uses a 21.5 MB model and answers in about 0.3 ms per key.

[Source code on GitHub](https://github.com/SamithVa/Sarsay)

## How it works

On every key press, the typed Latin text is turned into a **lattice** of possible Khmer pieces: exact spellings, looser phonetic matches (with a penalty), numbers, punctuation, and raw Latin words. A **beam search** over the lattice, scored by a syllable 4-gram **language model**, gives the top full sentences for the candidate bar.

- **Lexicon:** Khmer syllables in about 1.78M romanized sentence pairs are aligned to their Latin spellings with EM, giving about 1M spelling entries plus dictionary words.
- **Language model:** a Kneser-Ney 4-gram over Khmer syllables, trained on about 190M syllables of Khmer text plus chat-style sentences.
- **Engines:** the Python engine is used for research and the web playground; a Rust port runs inside the macOS input method. An optional neural reranker reorders the top candidates.

## Results

Measured on [samdei-type-bench](https://huggingface.co/datasets/samdei/samdei-type-bench), 2,094 sentences typed without spaces.

| Engine | Character error rate | Size | ms / key (p95) |
|---|---|---|---|
| Mac keyboard (Rust) | 0.073 | 21.5 MB | 0.3 |
| Python | 0.068 | 467 MB | 3.4 |
| Python + neural reranker | 0.065 | + 25M params | 15.4 (GPU) |

The Rust engine trades a little accuracy for a model about 20 times smaller and fast enough to run on every key press.

## Using it

Sarsay installs as a macOS input source (**System Settings → Keyboard → Text Input → Khmer → Sarsay**). `Space` or `Enter` commits the highlighted candidate, `1`–`9` picks one, and `Caps Lock` switches between English and Sarsay. Build steps are in the [repository README](https://github.com/SamithVa/Sarsay#install-macos).
