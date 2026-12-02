---
title: "Byte-Pair Encoding, Explained with Khmer"
date: 2026-12-02
author: "Samith Va"
categories:
- llm
- tokenization
description: "How BPE tokenization is trained and applied, worked through on Khmer text instead of English."
url: "/posts/llm/2026-12-02-bpe-khmer/"
showToc: true
draft: false
---

Most tokenizer tutorials use English, where words are separated by spaces and every letter is one byte. That makes the algorithm look simpler than it is. In this post I walk through Byte-Pair Encoding (BPE), the tokenizer family behind GPT-2, GPT-4, LLaMA and many others, using Khmer (ភាសាខ្មែរ) instead. Khmer breaks almost every convenient assumption that English allows, so it is a good way to see what each step of BPE is really doing.

This post follows the same path as the [Hugging Face LLM course chapter on BPE](https://huggingface.co/learn/llm-course/chapter6/5): the idea, a hand-sized training example, how a trained tokenizer splits new text, byte-level BPE, and finally a from-scratch implementation.

## What BPE does, in one paragraph

BPE starts from the smallest units of text (characters, or bytes) and learns a list of **merges**. Each merge says "these two symbols appear next to each other very often, so from now on treat them as one symbol." Training repeats this until the vocabulary reaches a chosen size. Frequent words end up as a single token, rare words get split into smaller pieces, and nothing is ever completely out of vocabulary if the base units cover everything.

Training has four steps:

1. **Normalize and pre-tokenize** the corpus into words, and count how often each word appears.
2. **Build the base vocabulary** from all characters that appear.
3. **Count every adjacent pair** of symbols, weighted by word frequency.
4. **Merge the most frequent pair** into a new symbol, add it to the vocabulary, and go back to step 3.

## Why Khmer is a good stress test

Three properties of Khmer matter for tokenization.

**No spaces between words.** A Khmer sentence such as សិស្សរៀននៅសាលារៀន ("students study at school") is written as one unbroken run. Spaces in Khmer mark phrase or clause boundaries, not words. English tokenizers lean on whitespace for pre-tokenization, and that step simply does nothing here.

**One visible syllable is several code points.** Khmer stacks consonants with a special sign called **coeng** (U+17D2, ្), which makes the next consonant appear as a small subscript form underneath. Vowels are mostly *dependent* signs that attach above, below, before or after a consonant. What a reader sees as one cluster is a sequence of code points:

```python
import unicodedata
for word in ["សិស្ស", "ខ្មែរ"]:
    print(word, "->", len(word), "code points")
    for ch in word:
        print(f"  U+{ord(ch):04X}  {unicodedata.name(ch)}")
```

```text
សិស្ស -> 5 code points
  U+179F  KHMER LETTER SA
  U+17B7  KHMER VOWEL SIGN I
  U+179F  KHMER LETTER SA
  U+17D2  KHMER SIGN COENG
  U+179F  KHMER LETTER SA
ខ្មែរ -> 5 code points
  U+1781  KHMER LETTER KHA
  U+17D2  KHMER SIGN COENG
  U+1798  KHMER LETTER MO
  U+17C2  KHMER VOWEL SIGN AE
  U+179A  KHMER LETTER RO
```

The word សិស្ស (student) has three ស, and the last one is written as a subscript because it follows the coeng. The vowel ែ in ខ្មែរ is drawn *before* the consonant cluster but stored *after* it. BPE only sees the stored order.

**Each character is 3 bytes in UTF-8.** The Khmer block lives at U+1780 to U+17FF, so every Khmer code point takes three bytes. We will come back to this in the byte-level section, because it changes what the first merges look like.

{{< notice kind="note" >}}
When a combining sign such as ្ or ា is shown on its own in the outputs below, your browser may draw it on a dotted circle (◌្). That is normal. It is a code point that is meant to attach to a consonant.
{{< /notice >}}

## A toy training run

Let's start with a corpus so small we can follow every step. Pretend pre-tokenization already gave us these words and counts:

| Word | Meaning | Count |
|---|---|---|
| រៀន | to learn | 8 |
| សាលា | school | 5 |
| សាលារៀន | school ("hall of learning") | 6 |
| សិស្ស | student | 4 |
| ភាសា | language | 4 |

The base vocabulary is every code point that appears:

```text
base vocabulary: ['ន', 'ភ', 'រ', 'ល', 'ស', 'ា', 'ិ', 'ៀ', '្'] 9
```

Notice that ្ (coeng), ា and ិ are in the vocabulary as standalone symbols even though no Khmer reader would think of them as "letters" on their own.

Now count adjacent pairs, weighting by word frequency. The top pairs are:

```text
('ស','ា') 15   ('រ','ៀ') 14   ('ៀ','ន') 14   ('ា','ល') 11   ('ល','ា') 11   ('ា','រ') 6
```

The pair ស + ា occurs in សាលា (5), សាលារៀន (6) and ភាសា (4), so 15 times in total. That becomes the first merge. Here is the full run for six merges:

```python
from collections import Counter

word_freqs = {"រៀន": 8, "សាលា": 5, "សាលារៀន": 6, "សិស្ស": 4, "ភាសា": 4}
splits = {w: list(w) for w in word_freqs}

def count_pairs(splits):
    pairs = Counter()
    for word, freq in word_freqs.items():
        s = splits[word]
        for a, b in zip(s, s[1:]):
            pairs[(a, b)] += freq
    return pairs

def merge(a, b, splits):
    for word, s in splits.items():
        i, out = 0, []
        while i < len(s):
            if i < len(s) - 1 and s[i] == a and s[i + 1] == b:
                out.append(a + b); i += 2
            else:
                out.append(s[i]); i += 1
        splits[word] = out

for step in range(1, 7):
    (a, b), n = count_pairs(splits).most_common(1)[0]
    merge(a, b, splits)
    print(f"step {step}: merge ({a!r}, {b!r}) seen {n}x -> {a+b!r}")
```

```text
step 1: merge ('ស', 'ា') seen 15x -> 'សា'
step 2: merge ('រ', 'ៀ') seen 14x -> 'រៀ'
step 3: merge ('រៀ', 'ន') seen 14x -> 'រៀន'
step 4: merge ('សា', 'ល') seen 11x -> 'សាល'
step 5: merge ('សាល', 'ា') seen 11x -> 'សាលា'
step 6: merge ('សាលា', 'រៀន') seen 6x -> 'សាលារៀន'
```

After six merges the splits look like this:

```text
រៀន      -> ['រៀន']
សាលា     -> ['សាលា']
សាលារៀន  -> ['សាលារៀន']
សិស្ស    -> ['ស', 'ិ', 'ស', '្', 'ស']
ភាសា     -> ['ភ', 'ា', 'សា']
```

A few things are worth noticing:

- **Frequent words collapse into one token**, and a compound (សាលារៀន) is built from tokens that were learned earlier (សាលា + រៀន). This is exactly how BPE reuses pieces.
- **Rare words stay in pieces.** សិស្ស appears only 4 times and none of its pairs won, so it is still five symbols, including a bare coeng.
- **Ties are broken by order.** At step 2, ('រ','ៀ') and ('ៀ','ន') both have 14. Python's `most_common` returns whichever pair it counted first. Real implementations also need a deterministic tie-break, and different libraries choose differently.
- **Merges do not respect Khmer syllables.** BPE has no idea what a syllable is. It can happily create a token like ខ្ (consonant + coeng, with the subscript consonant missing), as we will see below.

## Tokenizing new text

Training produces two things: the vocabulary and the **ordered list of merges**. To tokenize a new word we:

1. Pre-tokenize the text into words.
2. Split each word into base symbols, replacing any symbol not in the vocabulary with `[UNK]`.
3. Apply the learned merges **in the order they were learned**.

The order matters. A merge learned at step 5 can only fire if the merges it depends on (steps 1 and 4 here) already ran.

With the toy merges above, ភាសា ends up as `['ភ', 'ា', 'សា']`, because only ស + ា was ever learned. A word containing a character the training data never saw, for example the ព in កុំព្យូទ័រ (computer), would get `[UNK]` for every unseen character. The byte-level variant below removes that problem.

## Pre-tokenization without spaces

In English, pre-tokenization is basically "split on spaces and punctuation." In Khmer that gives you the whole sentence back:

```text
whitespace split : ['សិស្សរៀននៅសាលារៀន']
khmer-nltk split : ['សិស្ស', 'រៀន', 'នៅ', 'សាលារៀន']
```

There are a few ways to deal with this:

- **Use a word segmenter**, such as [khmer-nltk](https://github.com/VietHoang1512/khmer-nltk), which uses a CRF model. This is what the code below does. The segmenter's mistakes become your tokenizer's word boundaries.
- **Use zero-width spaces.** Some Khmer text contains U+200B (ZERO WIDTH SPACE) between words, which is invisible but splittable. Whether your data has them depends on who typed it.
- **Skip word splitting entirely** and train on raw text, as SentencePiece does. Then merges can cross word boundaries, which is often fine for languages like Khmer and Chinese.

The segmenter also makes a judgement call: it keeps ការសិក្សា ("study", literally "the act of studying") as one word instead of ការ + សិក្សា. A different segmenter could disagree, and that would change which merges are learned.

## Implementing BPE from scratch

Now let's put it together on a slightly bigger corpus of eight short sentences, written without spaces as Khmer normally is.

```python
from collections import Counter
from khmernltk import word_tokenize   # pip install khmer-nltk

corpus = [
    "ខ្ញុំរៀនភាសាខ្មែរ",            # I learn Khmer
    "សិស្សរៀននៅសាលារៀន",           # Students study at school
    "ការសិក្សាជាការងារសំខាន់",       # Studying is important work
    "សិស្សសិក្សាភាសាអង់គ្លេស",       # Students study English
    "ខ្ញុំចូលចិត្តការសិក្សា",         # I like studying
    "សាលារបស់ខ្ញុំធំ",              # My school is big
    "គ្រូបង្រៀនសិស្សនៅសាលា",        # The teacher teaches students at school
    "ខ្ញុំស្រឡាញ់ភាសាខ្មែរ",          # I love the Khmer language
]
```

**Step 1: pre-tokenize and count words.**

```python
word_freqs = Counter()
for text in corpus:
    word_freqs.update(word_tokenize(text))
print(dict(word_freqs))
```

```text
{'ខ្ញុំ': 4, 'រៀន': 2, 'ភាសា': 3, 'ខ្មែរ': 2, 'សិស្ស': 3, 'នៅ': 2, 'សាលារៀន': 1,
 'ការសិក្សា': 2, 'ជា': 1, 'ការងារ': 1, 'សំខាន់': 1, 'សិក្សា': 1, 'អង់គ្លេស': 1,
 'ចូលចិត្ត': 1, 'សាលា': 2, 'របស់': 1, 'ធំ': 1, 'គ្រូបង្រៀន': 1, 'ស្រឡាញ់': 1}
```

**Step 2: base vocabulary.** Every code point in the corpus, plus an `[UNK]` token for anything unseen.

```python
alphabet = sorted({ch for word in word_freqs for ch in word})
vocab = ["[UNK]"] + alphabet
print(len(vocab))   # 30

splits = {word: list(word) for word in word_freqs}
```

Thirty symbols are enough to spell this whole corpus. For comparison, the whole Khmer Unicode block has only 128 slots, a fraction of what you need for Chinese, where the base vocabulary would contain thousands of characters.

**Step 3: count pairs and merge.**

```python
def compute_pair_freqs(splits):
    pair_freqs = Counter()
    for word, freq in word_freqs.items():
        symbols = splits[word]
        for pair in zip(symbols, symbols[1:]):
            pair_freqs[pair] += freq
    return pair_freqs

def merge_pair(a, b, splits):
    for word, symbols in splits.items():
        i, merged = 0, []
        while i < len(symbols):
            if i + 1 < len(symbols) and symbols[i] == a and symbols[i + 1] == b:
                merged.append(a + b)
                i += 2
            else:
                merged.append(symbols[i])
                i += 1
        splits[word] = merged
    return splits
```

**Step 4: repeat until the vocabulary is big enough.**

```python
vocab_size = 60
merges = {}
while len(vocab) < vocab_size:
    pair_freqs = compute_pair_freqs(splits)
    if not pair_freqs:
        break
    best = max(pair_freqs, key=pair_freqs.get)
    splits = merge_pair(*best, splits)
    merges[best] = best[0] + best[1]
    vocab.append(best[0] + best[1])
```

The first ten merges:

```text
'ស' + 'ា' -> 'សា'
'ខ' + '្' -> 'ខ្'
'ស' + 'ិ' -> 'សិ'
'ា' + 'រ' -> 'ារ'
'ខ្' + 'ញ' -> 'ខ្ញ'
'ខ្ញ' + 'ុ' -> 'ខ្ញុ'
'ខ្ញុ' + 'ំ' -> 'ខ្ញុំ'
'ៀ' + 'ន' -> 'ៀន'
'ស' + '្' -> 'ស្'
'រ' + 'ៀន' -> 'រៀន'
```

Look at merges 2 and 9: ខ + ្ and ស + ្. These are a consonant followed by a dangling coeng, a fragment that cannot be rendered as a proper syllable on its own. BPE learned it because coeng almost always follows a consonant, so the pair is very frequent. Merges 5 to 7 then rebuild ខ្ញុំ ("I"), the most frequent word in the corpus, one code point at a time.

**Tokenizing new text.** Split into words, map unknown characters to `[UNK]`, then replay the merges in order:

```python
def tokenize(text):
    words = word_tokenize(text)
    splits = [[ch if ch in vocab else "[UNK]" for ch in word] for word in words]
    for (a, b), new in merges.items():
        for idx, symbols in enumerate(splits):
            i = 0
            while i < len(symbols) - 1:
                if symbols[i] == a and symbols[i + 1] == b:
                    symbols = symbols[:i] + [new] + symbols[i + 2:]
                else:
                    i += 1
            splits[idx] = symbols
    return sum(splits, [])

print(tokenize("សិស្សរៀនភាសាខ្មែរ"))
print(tokenize("សិស្សរៀនកុំព្យូទ័រ"))
```

```text
['សិស្ស', 'រៀន', 'ភាសា', 'ខ្មែរ']
['សិស្ស', 'រៀន', 'ក', 'ុ', 'ំ', '[UNK]', '្', '[UNK]', 'ូ', '[UNK]', '[UNK]', 'រ']
```

The first sentence, "students learn Khmer," was never in the corpus, but every word was, so each becomes one token. The second, "students learn computers," ends with កុំព្យូទ័រ, a word the corpus never contains. Its letters ព, យ and ទ and the sign ័ never appeared in training, so each becomes `[UNK]` and the information is lost. The rest of the word stays as single characters, because no merges cover it.

## Byte-level BPE

GPT-2 fixed the `[UNK]` problem by running BPE on **bytes** instead of characters. The base vocabulary is just the 256 possible byte values, so any string in any language can be encoded. Nothing is ever unknown.

The cost shows up immediately in Khmer:

```python
for text in ["ក", "សិស្ស", "student", "学生"]:
    b = text.encode("utf-8")
    print(f"{text!r}: {len(text)} code points -> {len(b)} bytes: {b.hex(' ')}")
```

```text
'ក': 1 code points -> 3 bytes: e1 9e 80
'សិស្ស': 5 code points -> 15 bytes: e1 9e 9f e1 9e b7 e1 9e 9f e1 9f 92 e1 9e 9f
'student': 7 code points -> 7 bytes: 73 74 75 64 65 6e 74
'学生': 2 code points -> 6 bytes: e5 ad a6 e7 94 9f
```

Every Khmer code point is three bytes, and they all start with `e1 9e` or `e1 9f`. Before byte-level BPE can learn anything about Khmer *words*, it has to spend merges just to rebuild Khmer *characters*. If we run the same training loop on bytes, that is exactly what happens. The only change is how words are split at the start, and that the base vocabulary is all 256 bytes:

```python
splits = {w: [bytes([b]) for b in w.encode("utf-8")] for w in word_freqs}
vocab = [bytes([i]) for i in range(256)]
# ...then the same compute_pair_freqs / merge_pair loop, for 40 merges
```

The first eight merges:

```text
<e1> + <9e> -> <e1 9e>
<e1> + <9f> -> <e1 9f>
<e1 9e> + <9f> -> 'ស'
<e1 9e> + <b6> -> 'ា'
<e1 9f> + <92> -> '្'
<e1 9e> + <9a> -> 'រ'
'ស' + 'ា' -> 'សា'
'្' + <e1 9e> -> <e1 9f 92 e1 9e>
```

(Hex in angle brackets is a byte sequence that is not valid UTF-8 on its own.) The first two merges are the shared Khmer prefixes, the next four rebuild the most common characters, and only at merge 7 do we get a real piece of a word. Merge 8 is a coeng glued to the first two bytes of whatever consonant comes next, which is not a character at all.

Tokenizing the same two sentences:

```text
សិស្សរៀនភាសាខ្មែរ -> 6 tokens
   'សិស្ស' | 'រៀន' | 'ភាសា' | <e1 9e 81 e1 9f 92 e1 9e 98 e1 9f> | <82> | 'រ'

សិស្សរៀនកុំព្យូទ័រ -> 17 tokens
   'សិស្ស' | 'រៀន' | 'ក' | <e1 9e> | <bb> | 'ំ' | <e1 9e> | <96> | <e1 9f 92 e1 9e> | <99> | <e1 9e> | <bc> | <e1 9e> | <91> | <e1 9f> | <90> | 'រ'
```

Two lessons here:

- **No more `[UNK]`.** ព, យ, ទ and ័ were never seen, but they still encode, as byte-level tokens (for example ព is `<e1 9e> <96>`). The model can, in principle, still learn something from it.
- **Tokens can end in the middle of a character.** The token for ខ្មែរ stops after `e1 9f`, and the last byte of the vowel ែ (`82`) is a separate token. Decoding a single token on its own can give invalid UTF-8. This is why streaming LLM output in Khmer or Chinese sometimes shows a broken character (�) for a moment before the next token arrives.

Real tokenizers trained mostly on English have far fewer merges that cover Khmer, so Khmer text tends to cost several times more tokens than an English sentence with the same meaning. That means less text fits in the context window and each sentence costs more to process.

## Seeing the tokens

Lists of merges are hard to picture, so I built a small token viewer in the same spirit as the GPT-2 tokenizer playgrounds: every token gets its own colour, and the token ids are listed beside the text. It runs two tokenizers trained on the same 18 Khmer sentences with 150 merges each:

- **Character BPE with byte fallback.** The base vocabulary is the Khmer characters seen in training. A character it never saw, such as the Khmer full stop ។ or any Latin letter, falls back to its UTF-8 bytes instead of becoming `[UNK]`. This is what SentencePiece does for models like LLaMA.
- **Byte-level BPE**, as in GPT-2.

The training code is the same pair-counting loop as above, with one change: the text is not split into words at all (Khmer runs are kept whole, the SentencePiece approach), so merges can cross word boundaries.

<iframe src="/demos/khmer-token-viewer.html" width="100%" height="620" style="border:0" title="Khmer token viewer"></iframe>

If the embed does not load, here is what it shows. With character BPE, the Khmer splits into readable pieces such as សិស្ស, ខ្មែរ and ភ្នំពេញ. The full stop ។ never appeared in training, so it falls back to its three bytes (`e1 9f 94`) and is drawn with a dashed outline. The English line was never seen either, so every letter is a single byte token. Because the corpus is tiny, some tokens also run across words, such as រៀនភាសា ("learn language"):

![Character-level BPE splitting a Khmer sentence into coloured tokens](viewer-char.png)

With byte-level BPE, the same 150 merges give 26 tokens instead of 22, and many tokens start or end in the middle of a character. The highlighted token (id 320) is the last byte of ខ followed by ្មែរ, so it is not valid UTF-8 on its own:

![Byte-level BPE on the same sentence, with tokens that cut characters in half](viewer-byte.png)

Drag the **Merges used** slider to 0 to see the base vocabulary, and move it up to watch tokens grow. Because BPE training is greedy, using only the first *k* merges gives exactly the tokenizer you would get by training with *k* merges.

## Switching languages

Nothing in the code is Khmer-specific except the `corpus` list and the `word_tokenize` function. To try Chinese, swap the corpus for Chinese sentences and use a segmenter such as `jieba.lcut`. You will notice two differences: the character-level base vocabulary grows very quickly (thousands of Hanzi instead of about a hundred Khmer code points), and in byte-level BPE each Chinese character is also three bytes but the lead bytes are spread across many values instead of two.

## Summary

- BPE learns an **ordered list of merges** from pair frequencies, and tokenizes new text by replaying those merges in order.
- Khmer has **no spaces**, so pre-tokenization needs a segmenter or must be skipped.
- Khmer clusters are **several code points** (consonant, coeng, subscript consonant, dependent vowel), and BPE happily learns fragments like ខ្ that do not respect syllables.
- **Byte-level BPE** removes `[UNK]`, but every Khmer character is 3 bytes, so early merges are spent rebuilding characters, and tokens can split a character in half.

## References

- Hugging Face LLM Course, [Byte-Pair Encoding tokenization](https://huggingface.co/learn/llm-course/chapter6/5)
- Sennrich, Haddow and Birch (2016), [Neural Machine Translation of Rare Words with Subword Units](https://arxiv.org/abs/1508.07909)
- Radford et al. (2019), *Language Models are Unsupervised Multitask Learners* (GPT-2, byte-level BPE)
- [Unicode Khmer block chart (U+1780 to U+17FF)](https://www.unicode.org/charts/PDF/U1780.pdf)
- [khmer-nltk](https://github.com/VietHoang1512/khmer-nltk)
