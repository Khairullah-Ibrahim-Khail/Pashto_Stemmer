<div align="center">

# 🌿 Pashto Stemmer

### A Grammar-Driven Rule-Based Stemmer for Pashto

*No machine learning anywhere in it. 118 affix rules taken from published
grammars, each carrying its source, its productivity, and an explicit decision
about whether it may be applied at all, and a scoring step that chooses
between competing analyses.*

[![Python](https://img.shields.io/badge/python-3.8%2B-blue.svg)](https://www.python.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Tests](https://img.shields.io/badge/tests-76%20passing-brightgreen.svg)](tests/)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25643188.svg)](https://doi.org/10.5281/zenodo.25643188)
[![Pashto](https://img.shields.io/badge/language-پښتو-orange.svg)](#)

</div>

---

## Contents

[Why this exists](#why-this-exists) ·
[Quick start](#quick-start) ·
[Stemming a dataset](#stemming-a-dataset) ·
[Options](#options) ·
[Results](#results) ·
[Reproducing the paper](#reproducing-the-paper) ·
[Stemming or lemmatization](#stemming-or-lemmatization) ·
[How it works](#how-it-works) ·
[The five yeh letters](#the-five-yeh-letters) ·
[Repository layout](#repository-layout) ·
[Data](#data) ·
[Limitations](#limitations)

## Why this exists

Pashto has around forty million speakers and almost no stemming tools. The one
dedicated prior system, Aslamzai & Saad (2015), applies nine fixed affix rules
with no lexicon and no way to choose between analyses. On our test data it
leaves most words untouched and damages many of the ones it does change.

This project takes a different route and stays entirely rule-based:

- **108 suffix rules and 10 prefix rules**, 112 of them located in Tegey &
  Robson or Penzl by chapter or section. Each records the grammar it came
  from, whether it is inflectional or derivational, a minimum surviving stem
  length, the part of speech it signals, its productivity, a confidence level,
  and whether it may be stripped at all. **29 of the 118 are documented and
  deliberately never applied**, recording an affix and refusing to strip it is
  not the same as omitting it, because the inventory is also a description of
  the language.
- **Generation separated from selection.** Every rule that fits is applied and
  all the results compete, so a shallower analysis can displace a deeper one.
  The lexicon informs that choice; it never blocks a strip, because the output
  of a stemmer does not have to be a dictionary word.
- **A dictionary of 38 irregular verbs** (315 surface forms): the strong verbs, whose present stem
  cannot be derived from the infinitive (`لیدل → وین`, `تلل → ځ`). It returns a
  **lemma**, which is lemmatization rather than stemming, so it is **off by
  default**. See [Stemming or lemmatization](#stemming-or-lemmatization).

## Quick start

```bash
git clone https://github.com/Khairullah-Ibrahim-Khail/Pashto_Stemmer
cd Pashto_Stemmer
pip install -e .
python examples/quickstart.py
```

One function. Give it a word, a sentence or a list, and you get back the same
shape:

```python
from pashto_stemmer import PashtoStemmer
st = PashtoStemmer()

st.stem("کورونه")                      # 'کور'
st.stem("د کورونو خبرونه")              # 'د کور خبر'
st.stem(["کورونه", "خبرونه"])           # ['کور', 'خبر']
```

A few words worth seeing, because they show where the line is drawn:

```python
st.stem("افغانستان")   # 'افغان'    ‑ستان is an affix like any other
st.stem("پوهنتون")     # 'پوهن'     a stem need not be a word
st.stem("روغتیا")      # 'روغ'
st.stem("لوبغاړی")     # 'لوبغاړ'   agent ‑غاړی, stopping before the bare root
st.stem("کورس")        # 'کورس'     a loanword, left alone
```

Every decision can be inspected:

```python
r = st.stem_word("بېکاره")
r.stem, r.confidence, r.rules_applied     # 'بېکار', 0.65, ('+ه',)
```

From the shell:

```bash
pashto-stem کورونه خبرونه افغانستان
pashto-stem --file article.txt
pashto-stem کورونه --trace
```

## Stemming a dataset

A stemmer takes a word. The usual input is a column of words: a vocabulary, a
frequency list, the output of a tokeniser.

```bash
pashto-stem --csv examples/sample_words.csv --column word --out stemmed.csv
```

```
word,frequency,word_stemmed
کورونه,1420,کور
پوهنتون,960,پوهن
کورس,388,کورس
```

Originals are never touched; the stems go in a new column beside them.

From Python, with nothing written unless you ask:

```python
from pashto_stemmer import PashtoStemmer
st = PashtoStemmer()

rows = st.stem_file("examples/sample_words.csv")              # returns the rows
rows[0]           # {'word': 'کورونه', 'frequency': '1420', 'word_stemmed': 'کور'}

st.stem_file("examples/sample_words.csv", out="stemmed.csv")
#  -> {'rows': 14, 'column': 'word_stemmed', 'out': 'stemmed.csv'}
```

So: no `out` and you get the rows back to do what you like with; an `out` and
the file is written and you get a summary of what went where.

| parameter | default | |
|---|---|---|
| `column` | `"word"` | which column to stem |
| `out` | `None` | where to write; `None` returns the rows |
| `keep_original` | `True` | `False` → only the stem column |
| `new_column` | `None` | default `<column>_stemmed` |
| `sheet` | `None` | which Excel worksheet |
| `unique` | `False` | stem each distinct value once and map it back; every row is still written |
| `trace` | `False` | add a column naming the rules that fired |
| `warn` | `True` | warn once if cells hold sentences |

Every one of those exists on the command line too, under the same name.
`.csv`, `.tsv`, `.xlsx` and `.xlsm` are read and written; a delimited file with
an `--out` is streamed, so size is not a limit. 200,000 rows takes under a
second in 21 MB.

With pandas, if you would rather hold the file yourself:

```python
df["stem"] = df["word"].apply(st.stem)
```

`stem` takes a word, a list, or a sentence, and gives back the same shape.
Repeated words are cached, so a corpus costs about as much as its vocabulary.

A worked example is [examples/stem_csv.py](examples/stem_csv.py).

## Options

Nothing here has to be set. The defaults are the configuration every number in
the paper was measured with, and they are the same from Python and from the
shell, a word gives the same answer either way.

### The five ways in

| call | takes | gives back |
|---|---|---|
| `st.stem(x)` | a word, a sentence, a list, a tuple or a set | the same shape, stems only |
| `st.stem_word(w)` | one word | a `StemResult`, the stem plus how it was reached |
| `st.stem_sentence(s)` | a sentence | a sentence of stems |
| `st.stem_text(s)` | a sentence | a `StemResult` per token |
| `st.stem_file(path, …)` | a CSV, TSV or Excel path | rows, or a written file |

`st.clear_cache()` empties the result cache. Repeated words are cached, so a
corpus costs about as much as its vocabulary; the cache holds 500,000 entries.

A `StemResult` carries six fields:

```python
r = st.stem_word("بېکاره")
r.input            # 'بېکاره'   the word as given
r.stem             # 'بېکار'
r.confidence       # 0.65       how sure the selector was, 0.0–1.0
r.attested         # False      whether the stem is in the corpus lexicon
r.rules_applied    # ('+ه',)    which rules took part
r.trace            # a readable account of the decision
```

### `stem_file` parameters

Repeated here as the single place to look:

| parameter | default | |
|---|---|---|
| `path` | none | `.csv`, `.tsv`, `.txt`, `.xlsx` or `.xlsm` |
| `column` | `"word"` | which column to stem |
| `out` | `None` | where to write; `None` returns the rows |
| `keep_original` | `True` | `False` → only the stem column |
| `new_column` | `None` | default `<column>_stemmed` |
| `sheet` | `None` | which Excel worksheet; `None` → the first |
| `unique` | `False` | stem each distinct value once and map it back; every row is still written |
| `trace` | `False` | add a `<column>_rules` column naming the rules that fired |
| `warn` | `True` | warn once if the cells hold sentences rather than words |

### Command line

```
pashto-stem [words …] [-f FILE] [-c PATH] [options]
```

With no words and no `--file`, words are read from stdin.

**Input**

| flag | |
|---|---|
| `-f`, `--file PATH` | stem every token in a UTF-8 text file |
| `-c`, `--csv`, `--excel`, `--table PATH` | stem one column of a CSV, TSV or Excel file |
| `--column NAME` | which column to stem (default `word`) |
| `--sheet NAME` | which worksheet of an `.xlsx` file |

**Output**

| flag | |
|---|---|
| `--out PATH` | where to write (default stdout) |
| `--new-column NAME` | name for the stem column |
| `--only-stems` | write just the stem column |
| `--unique` | stem each distinct value once; every row is still written |
| `-t`, `--trace` | also report the confidence and the rules that fired |
| `-q`, `--quiet` | suppress the sentences-in-cells warning |

**Behaviour**, each one changes the answer, so each is off or on exactly as
the library has it:

| flag | default | |
|---|---|---|
| `--lemmatize` | off | turn on the irregular-verb dictionary: `شو → کېدل`. This substitutes one word for another, which is lemmatization, not stemming |
| `--no-dict` | lexicon on | stop using the corpus lexicon to score candidates |
| `--no-exceptions` | on | drop stopwords, the length rules and the Arabic-plural list |
| `--no-prefixes` | on | do not strip prefixes |
| `--no-suffixes` | on | do not strip suffixes |
| `--no-derivational` | on | strip inflection only, leaving derivation in place |
| `--pos` | off | enable the part-of-speech filter |
| `--compound` | off | enable compound decomposition |
| `--max-passes N` | `1` | re-run the pipeline on its own output N times |

### Changing the behaviour from Python

The same switches, and a few more, live on `StemmerConfig`:

```python
from pashto_stemmer.stemmer import PashtoStemmer, StemmerConfig

st = PashtoStemmer(StemmerConfig(use_verb_dictionary=True))
```

The last two columns are measured, not asserted: how many of the 2,717
development types the switch changes, and what the accuracy becomes. The
default row is 80.97%.

| field | default | | types changed | accuracy |
|---|---|---|---:|---:|
| `use_suffixes` | `True` | strip suffixes | 491 | 71.73% |
| `use_exceptions` | `True` | stopwords, the length rules, Arabic plurals | 302 | 76.70% |
| `author_rules` | `True` | the length rules R1 and R2 | 213 | 79.17% |
| `use_dictionary` | `True` | score candidates against the corpus lexicon | 118 | 80.27% |
| `strip_derivational` | `True` | `False` → inflection only | 104 | 80.60% |
| `strip_final_inflection` | `True` | remove a final `ې`/`و` after stripping | 92 | 79.65% |
| `r1_max_len` | `5` | longest word R1 takes a final letter off | 88 (`99`) | 81.74% |
| `max_passes` | `1` | re-run the pipeline on its own output (`3`) | 74 | 79.98% |
| `use_verb_dictionary` | `False` | the lemmatization mode | 69 | 79.61% |
| `min_base_freq` | `3` | sightings needed before an unstripped word counts as a base (`1`) | 45 | 80.49% |
| `rebuild_derivative_infinitive` | `True` | handle the `ېدل`/`ول` derivative verbs | 42 | 79.68% |
| `freeze_proper_nouns` | `False` | `True` keeps `افغانستان` whole | 30 | 80.82% |
| `strip_stan` | `True` | strip `‑ستان` | 17 | 80.68% |
| `use_pos` | `False` | part-of-speech filtering | 16 | 81.27% |
| `author_rules_before_dictionary` | `False` | run the length rules first | 11 | 80.60% |
| `prefix_needs_attested_stem` | `True` | a prefix strip must leave a known word | 9 | 80.71% |
| `uniform_min_stem` | `3` | shortest stem the `‑توب` group may leave (`2`) | 6 | 80.82% |
| `use_compound` | `False` | compound decomposition | 6 | 80.75% |
| `keep_negation_prefixes` | `True` | `ناقانونه → ناقانون`; `False` gives `ناقان` | 3 | 80.93% |
| `use_prefixes` | `True` | strip prefixes | 2 | 80.93% |
| `r1_tail` | `"یيېۍئه"` | which final letters R1 removes | none | none |

`min_base_freq` is the one worth understanding. A word the corpus holds once or
twice is evidence that it exists, not that it is a base form, `انګلیسي`
appears once, and that sighting used to outrank a correct strip, so the word
came back whole. At `3` it gives `انګلیسي → انګلیس` and `چینایي → چینا`, and
frequent words such as `خلک` and `مور` are still safe.

Two of these look like free accuracy on the development set and are not.
`use_pos=True` gains 0.30 points on development and **loses 0.41 on held-out
text**; raising `r1_max_len` from 5 to 6 gains 0.77 and loses 0.61. That is why
the defaults are where they are, and it is the reason the held-out set exists.

Two further fields change nothing in the table above because neither applies
under the default configuration, and both are worth knowing:

| field | default | |
|---|---|---|
| `verb_target` | `"stem"` | only reached when `use_verb_dictionary=True`. `"stem"` gives `راغی → راتل`, `"infinitive"` gives `راتلل`. With the dictionary on it moves 51 development types and scores 80.60% against 79.61%, still below the 80.97% of leaving the dictionary off |
| `restore_feminine_ha` | `True` | `ښځو`, `ښځې → ښځه`, for the bases in `feminine_ha_bases` (`ښځ` alone). This is the one place a letter is **added**, which is why those rows count as lemmatization rather than stemming and sit outside the 2,717 types scored above. Restoring the `ه` wherever a three-letter word ended in `و`/`ې` was right 29 times and wrong 55, so it is a listed class and not a rule |

Normalization has its own config, and the setting worth knowing is that no yeh
letter is ever rewritten:

```python
from pashto_stemmer.normalizer import Normalizer, NormalizerConfig
nz = Normalizer(NormalizerConfig(apply_nfkc=True))   # the default
```

`apply_nfkc=True` folds Arabic presentation forms (`ﻛ` → `ک`) and is verified
safe for all five yeh letters and the nine Pashto-only consonants; set it
`False` for NFC only.

## Results

Two evaluations. The first is the one that matters.

**Held-out news words**, 499 word types drawn from a Pashto news corpus, none
of them in the development set, annotated by the same three native speakers with
the reference field initially empty, all three agreeing on the result, and never
consulted during development:

| System | Accuracy | On words needing a strip | On words to leave alone | Paice UI ↓ |
|---|:---:|:---:|:---:|:---:|
| Do nothing | 37.27% | 0.0% | 100.0% | 1.000 |
| Aslamzai & Saad (2015) | 40.48% | 16.9% | 80.1% | 0.889 |
| **This stemmer** | **72.55%** | **72.5%** | 72.6% | **0.500** |

**Development set**, 2,717 annotated word types:

| System | Accuracy | On words needing a strip | On words to leave alone | Paice UI ↓ |
|---|:---:|:---:|:---:|:---:|
| Do nothing | 47.77% | 0.0% | 100.0% | 1.000 |
| Aslamzai & Saad (2015) | 50.68% | 12.2% | 92.8% | 0.919 |
| **This stemmer** | **80.97%** | **80.6%** | 81.4% | **0.296** |

**Two external word lists**, 5,000 and 10,000 types, independently annotated,
neither produced by this project, 96% of them unseen:

| Dataset | Types | Exact | ye-folded |
|---|---:|:---:|:---:|
| External 5k | 5,000 | **72.46%** | **80.32%** |
| &nbsp;&nbsp;Aslamzai & Saad (2015) | | 51.24% | 57.36% |
| External 10k | 10,000 | **70.37%** | **77.38%** |
| &nbsp;&nbsp;Aslamzai & Saad (2015) | | 47.95% | 53.68% |

Three sets at 70–72% exact is the generalisation evidence. Both lists
ye-normalise their reference column while leaving `ي` in the word column, so a
stem is scored wrong for keeping the letter the word actually has; folding the
five ye letters for the comparison alone, the output is never rewritten,
gives the second column. The same folding is worth 1.44 points on our
development set and 0.80 on our held-out set, which are internally consistent.
They also follow a different annotation policy, agreeing with our reference on
70.8% and 64.1% of shared words. Those disagreements sort cleanly: about a
quarter are places where our reference gives a lemma no truncation reaches,
roughly half cut deeper than we do, a quarter cut less, and only two in 154 are
about the spelling of a ye. They test generalisation, not correctness under our
policy. See
[dataset/external/README.md](dataset/external/README.md).

### How to read these numbers

**Accuracy alone rewards doing nothing.** A stemmer that returns every word
unchanged already scores 37.3% on the held-out set, because a large share of
Pashto word types carry no affix. That is why both tables split the task in
two. Aslamzai & Saad reaches 40.5% overall but only **16.9%** on the words that
actually need stripping; this system reaches **72.5%** on that half, a factor
of four.

**The development set was annotated independently by three native speakers**,
the author, a Pashto-medium school principal and a university teacher of Pashto,
and adjudicated by the author. Two of the three passes are released, so the
agreement between them is recomputable, not asserted: they chose the same stem
on **96.88%** of the 2,725 types both annotated (Cohen's κ **0.969**), and
agreed on **98.24%** of the binary judgement of whether a word carries an affix
at all (κ **0.965**). Run `python experiments/agreement.py` to reproduce it.

**Both sets exclude the rows a truncating stemmer cannot reach.** Where the
reference is an Arabic broken plural or a suppletive form, `اثارو → اثر`,
`نجونو → نجلۍ`, the answer is a lemma that no affix rule can produce, and
marking a stemmer wrong there penalises it for not being a lemmatizer. That is
195 of 2,912 development types and 1 of 500 held-out types, reported
separately rather than hidden.

**87% in the prior work is not comparable with 72.55% here.** The difference is
the protocol, not the algorithm. Aslamzai & Saad show system output to native
speakers and ask whether it is acceptable; we fix the reference before seeing
any output and require an exact match. Scored their way, a stemmer that
modifies **no word at all scores 100%**, because every unchanged word is
acceptable to a judge and it produces nothing else:

| System | A: exact match | B: judged acceptable | Words modified |
|---|:---:|:---:|:---:|
| Do nothing | 37.27% | **100.00%** | 0.0% |
| Aslamzai & Saad (2015) | 40.48% | 80.76% | 37.5% |
| **This stemmer** | **72.55%** | **98.60%** | 68.9% |

This does not show the published 87% to be wrong. It shows the measurement
answers a different question.

Per-rule precision is published too, in the paper's Table XI, how often each
rule fires in a selected analysis and how often that analysis is right. Building
it retired two rules (`لو`, `لې`) that fired 31 times between them and were
never correct, worth +1.07 on the development set.

### What each component contributes

Leave-one-out, in percentage points:

| Configuration | Development | Held-out |
|---|:---:|:---:|
| **Full system** | **80.97%** | **72.55%** |
| without suffix rules | 71.73% (−9.24) | 58.72% (−13.83) |
| without the length rules | 79.17% (−1.80) | 70.34% (−2.20) |
| without the corpus lexicon | 80.27% (−0.70) | 72.55% (+0.00) |
| without the uniform-strip group | 80.71% (−0.26) | 72.34% (−0.20) |
| without prefix rules | 80.93% (−0.04) | 72.75% (+0.20) |
| *with* the verb dictionary | 79.61% (−1.36) | 71.54% (−1.00) |

The suffix inventory does most of the work. Three of these rows record
decisions taken **against** the measured score, stated rather than quietly
resolved in favour of whatever scored best:

- **Prefix rules** cost four hundredths of a point and are kept, because
  `هم‑`, `بیا‑`, `نیم‑` and `لا‑` are real Pashto prefixes and deleting the
  rules would amount to claiming the language has none. The effect is small
  partly because four of the ten prefix rules are gated off: `نا‑`, `بې‑` and
  `غیر‑` are negation prefixes the annotation policy keeps, since `ناقانونه`
  is not an instance of `قانون` but its opposite, and `سر‑` is a free noun as
  often as it is a prefix.
- **The corpus lexicon** is worth 0.70 points on development data and 0.00 on
  held-out. Its contribution is marginal now that the uniform-strip and length
  rules decide most cases before the scorer is consulted, so this system should
  **not** be described as lexicon-driven.
- **The verb dictionary** costs about a point on both sets, for the reason in
  the next section.

A fourth result is negative and reported anyway. A 257-entry list of
development-set words that should be left unchanged raises development accuracy
by 8.5 points and held-out accuracy by **zero**: of the 51 held-out types
needing the same treatment, none appear in the list. It is pure memorisation of
one sample.

### Where the errors are

| What the reference removes | Types | Accuracy |
|---|---:|---:|
| Nominal inflection | 1,116 | 88.8% |
| Verbal inflection | 41 | 95.1% |
| Derivation: nouns | 79 | 78.5% |
| Derivation: adjectives | 26 | 84.6% |
| **No affix, word left whole** | **1,347** | **78.4%** |
| **Nothing in the inventory** | **108** | **27.8%** |

Each type is filed under the group of the rule that explains the reference's
removal, using the same grouping as the inventory table above. Accuracy is high
wherever the reference removes an affix the inventory holds. The damage is in
the last two rows: 291 words stripped that should have been left alone, and 108
types the inventory cannot explain at all. Regenerate the table with
`python experiments/error_analysis.py`.

The selection score is published in full, the formula and all six weights are
in the paper's Table V, and in `pashto_stemmer/validation.py`. They were set by
hand and adjusted on the development set; none were fitted automatically and
the held-out set was never used to choose them.

### Does it help search?

Word-type accuracy says whether the analysis is right. It does not say whether
the analysis helps. So the stemmer was put through a retrieval experiment: the
same BM25 search engine over 44,814 Pashto news documents, run twice, once on
plain text and once on stemmed text, scored against 1,891 relevance judgements.
Each document was judged by three native Pashto speakers working together, who
read it, discussed whether it answered the query, and recorded a label only
when all three agreed. The pool was drawn from both runs and shuffled, so no
judge could tell which system had retrieved a document.

| | no stemming | stemmed | difference | p |
|---|---:|---:|---:|---:|
| **MAP** | 0.5785 | **0.6854** | +0.1070 | **0.001** |
| nDCG@10 | 0.7162 | 0.7583 | +0.0420 | 0.226 |
| P@10 | 0.6780 | 0.7240 | +0.0460 | 0.165 |
| **Recall@10** | 0.3011 | **0.3502** | +0.0490 | **0.042** |

Stemming improves MAP significantly (paired t = 3.60, p = 0.001; 39 of 50
queries improved, sign test p < 0.001; bootstrap 95% CI [+0.050, +0.164]), and
recall at rank 10 as well (p = 0.042). nDCG@10 and P@10 improve by a similar
margin and neither reaches significance on 50 queries, which is reported as
such rather than claimed.

**This experiment changed the stemmer.** The place-forming `‑تون` is a regular
Pashto derivation, so the inventory stripped it, which merged `روغتون`
*hospital* with `روغتیا` *health*: both reduce to `روغ`. Counting the corpus
shows why that is a one-way loss. 38% of the documents containing `روغتون`
also contain `روغتیا`, but only 13% of those containing `روغتیا` contain
`روغتون`, so conflation adds 4,681 documents about health that never mention a
hospital, and no hospital document the plain index did not already reach.
Gating the suffix improves all four measures and costs 0.22 points of
development accuracy. It is the one place where the word-level and the
retrieval evaluations disagree.

The superficially identical `‑ستان` was tested the same way and left in place,
because gating it measured slightly worse. The inventory records the
measurement in both cases rather than the generalisation.

Everything is in [ir/](ir/): `python ir/verify_integrity.py` runs 12 checks on
the collection, `ir/significance.py` reproduces the table, and
`ir/test_gating.py` reproduces the two gating decisions.

## Reproducing the paper

```bash
python experiments/reproduce_paper.py     # every results table in the paper
python experiments/evaluate_external.py   # the two external word lists
python experiments/agreement.py           # inter-annotator agreement and kappa
python experiments/audit_annotation.py    # removals matching no documented affix
python experiments/compare_stemmers.py    # the development-set comparison
python experiments/ablation.py            # a broader component sweep
python experiments/error_analysis.py      # per-rule precision and the error breakdown
```

`reproduce_paper.py` regenerates the four result tables exactly as printed, and
prints its own warning if any figure drifts. `audit_annotation.py` checks every
removal in an annotated set against the affix inventory and writes the
unresolved rows to `dataset/unsupported_removals_*.csv`; 54 of 313 removals in
the held-out reference and 108 of 1,370 in the development reference match no
documented affix, and each is either an annotation error, a gap in the
inventory, or a verbal prefix the inventory deliberately does not hold.
Note that `ablation.py` scores **all 2,912 development rows**, including the
lemma rows a truncating stemmer cannot reach, and toggles a different set of
switches, so its figures are deliberately not the paper's, and it is kept as a
wider exploration rather than as the paper's evidence.

Run the tests with:

```bash
for f in tests/test_*.py; do python "$f"; done
```

76 tests across six files: the stemmer end to end, the normalizer's treatment
of the yeh letters, the irregular-verb dictionary, Paice's metrics, and the
command line including both file modes.

## Stemming or lemmatization

These are different tasks, and the distinction decides how the system is
configured.

**Stemming removes characters.** The output is a class label, not a word.
Porter maps both *relational* and *relate* to *relat*, which is not an English
word; this system likewise produces `ښوون`, `لوبغاړ` and `پوهن`. That is
correct behaviour, not a defect.

**Lemmatization substitutes one word for another.** `شو → کېدل` and
`نجونو → نجلۍ` cannot be reached by removing characters. The irregular-verb
dictionary does exactly this, so it belongs to lemmatization: on the 2,717
stemming types it changes the output for 69 words and is right on 11 of them,
because it supplies the wrong *kind* of answer. On the 195 lemma types it
answers 51, against 8 without it. It is therefore off by default and offered
as an explicit mode:

```python
from pashto_stemmer.stemmer import PashtoStemmer, StemmerConfig

lem = PashtoStemmer(StemmerConfig(use_verb_dictionary=True))
lem.stem("شو")      # 'کېدل'  (a lemma, not a stem)
```

## How it works

```
normalize → stopwords → deterministic affix groups → length rules
          → generate every legal candidate → score and select → final trim
```

**Normalization** removes diacritics, tatweel and zero-width joiners, and
unifies the Arabic kaf, the alef-hamza forms, and the Urdu letters common in
Pashto written in Pakistan (`ٹ ڈ ڑ ے`, Persian `گ`). These are encoding
corrections, not changes of spelling.

**Deterministic affix groups** bypass the scorer. The abstract-noun and place
suffixes `تیا`, `توب`, `والی` and `تون` are long and unambiguous, so no
competing analysis exists to weigh. Leaving them arbitrated meant `روغتیا` and
`پوهنتون` came back unchanged, because `روغ` and `پوهن` are not in the lexicon.

**Candidate generation** applies every rule that fits and returns all distinct
results, including the original word with nothing removed. Selection is a
separate stage, which is what allows a shallower analysis to win.

**Selection** scores each candidate on how much affix material was removed,
whether other words in the corpus are built on the same stem, and whether the
stem itself is attested. Being attested raises a candidate's score; it is never
required. The unstripped word gets only a small bonus, it is almost always in
the corpus, and giving it the full one made inaction the default winner and
concealed every single-letter inflection.

**Guards.** A prefix is removed only when the remainder is an attested word;
without this, `لانسیټ` loses its first two letters. And a four- or five-letter
word beginning with a *removable* prefix goes to the full inventory instead of
simply losing its last letter.

## The five yeh letters

Pashto writes five distinct characters called *yeh*. They are not
interchangeable, they carry gender, number and case:

| Letter | Example | Function |
|---|---|---|
| ی | سړی | masculine singular direct |
| ي | سړي | masculine plural/oblique; 3rd person present |
| ې | ښکلې | feminine; plural |
| ۍ | نجلۍ | feminine singular, one noun class |
| ئ | ووایئ | 2nd person plural imperative |

Normalization pipelines written for Persian or Urdu routinely merge these into
one character. **This one does not**, and that is verified: no yeh character is
altered in any cell of either evaluation set. Merging them would make `سړی`
(man) and `سړي` (men) indistinguishable.

Rule *matching* is a separate question. The same suffix is written `ی` in
dictionary orthography and `ي` in news orthography, so a rule spelled one way
never fired on the other: of the 500 held-out news types 118 contain `ي`, and
of the 2,912 development types **none** do. Matching now compares a folded key
while the letters written out are never changed. On news text that is worth
1.20 points, the clearest case in the project of a defect a single-source
evaluation set could not have revealed.

## Repository layout

```
pashto_stemmer/     the library
  stemmer.py          the pipeline and its configuration
  rules.py            the AffixRule type and candidate generation
  suffixes.py         108 suffix rules
  prefixes.py          10 prefix rules
  normalizer.py       encoding repair; never merges the yeh letters
  validation.py       candidate scoring and selection
  baseline.py         Aslamzai & Saad (2015), reimplemented from the paper
  metrics.py          accuracy and Paice's under/over-stemming indices
  cli.py              command line: words, text files, CSV/TSV/Excel
dataset/            both annotated sets and the correction log
docs/               the affix inventory, annotation policy, verb dictionary
experiments/
  reproduce_paper.py  regenerates every results table in the paper
  evaluate_external.py  the two independently annotated word lists
  agreement.py        inter-annotator agreement and Cohen's kappa
  audit_annotation.py checks annotations against the affix inventory
  compare_stemmers.py the development-set comparison
  ablation.py         a wider component sweep (not the paper's table)
examples/
  quickstart.py       a sixty-second tour of the library
  stem_csv.py         stemming a word list end to end
paper/              the paper: LaTeX source, Word, PDF, and its generators
tests/              76 tests
```

## Data

| File | Contents |
|---|---|
| `dataset/pashto_gold_corrected_v2.csv` | development set, 2,912 word types (`word,stem`) |
| `dataset/test_500_news_corrected.csv` | held-out set, 500 news word types (`no,word,frequency,stem,note`) |
| `dataset/annotations/` | two of the three independent annotation passes |
| `dataset/external/` | two independently annotated word lists, 5k and 10k, not ours |
| `dataset/pashto_gold_changes(1).md` | every hand correction and the reason for it |
| `dataset/ANNOTATION_GUIDELINES.md` | what counts as a stem |

Both sets were annotated independently by three native speakers, the author, a
Pashto-medium school principal and a university teacher of Pashto, and
adjudicated by the author. The two released development-set passes agree at
96.88% on the exact stem (κ 0.969). The held-out set was annotated with the
reference field initially empty, so that nothing anchored them to any system's
output.

Both sets were audited by comparing every removal against the affix inventory.
A removal matching no documented affix is either an annotation error or
evidence that the inventory is incomplete, and inspection separates the two.
That audit caught a bad first pass of the held-out set, in which 47% of
removals corresponded to no affix at all, and it found six affixes the
inventory was missing. The procedure is cheap and we recommend it.

## Limitations

- **Native words, not loanwords, are the harder half.** We assumed borrowings
  dominated the error and measured otherwise: on the types the reference leaves
  whole we are wrong on 28.3% of certainly-native words against 18.8% of the
  rest. `خواړه`, `وړاندې`, `داسې`, `پاتې` and `یوازې` are ordinary Pashto words
  the length rules cut.
- **The final `ه` is genuinely ambiguous.** `لنډه → لنډ` is right and
  `خواړه → خواړ` is wrong, and nothing in the surface form separates them. The
  rule fires 227 times on the development set and is right 161 times; removing
  it costs 1.44 points. No reformulation conditioned on the surface form can
  help, only a lexical resource can.
- **Four rules sit below 60% precision and are kept**: `ان` (41.7%), the
  final trim (54.3%) and the two three-letter length rules (53.8%, 56.2%). Gating `ان` costs 0.40 points on
  held-out text, so the low precision reflects competition with longer analyses
  rather than a broken rule.
- **Compounds are kept whole.** That is a policy, not a solution. A splitter
  was implemented, measured and removed: across both sets it fired on seven
  types and was wrong on all seven, returning a suffix instead of a word
  (`نړۍوال → وال`, `پټرولیم → یم`).
- **The retrieval judgements are adjudicated, not independent.** Three native
  speakers agreed on every label together, which removes the variation between
  assessors but leaves no agreement coefficient for the labels themselves. 50
  queries establish the effects on MAP and recall@10, not the smaller ones on
  nDCG@10 and P@10, and the provenance of the document collection is not yet
  documented.
- **Agreement is measured on the development set.** Two of its three
  independent passes are released (κ 0.969 on the exact stem, 0.965 on the
  binary decision). The held-out set carries a single agreed reference, so no
  coefficient is computed for it.
- **15 of the 38 irregular verbs rest on the author's own judgement** as a
  native speaker rather than on a published paradigm, and each verb's source
  is recorded in [docs/03_irregular_verbs.md](docs/03_irregular_verbs.md) and
  in `paper/verbs_sources.tsv`. The affix
  citations are not in this category: 112 of 118 rules cite Tegey & Robson by
  chapter or Penzl by section and have been checked against the text, and the
  remaining six are entries the engine never applies, so no grammar is being
  appealed to for them. Every rule carries its source in the `source` column
  of `paper/inventory_rows.tsv` and in Appendix A.

## Documentation

| File | Contents |
|---|---|
| [paper/main.tex](paper/main.tex) | the paper, LaTeX source, build with XeLaTeX or LuaLaTeX |
| [paper/Pashto_Stemmer_Paper.pdf](paper/Pashto_Stemmer_Paper.pdf) | the paper, built |
| [docs/01_affix_inventory.md](docs/01_affix_inventory.md) | the linguistic background: how the affixes were surveyed, with productivity and notes. Not the authoritative list, see `paper/inventory_rows.tsv`, which is generated from the rules themselves |
| [paper/inventory_rows.tsv](paper/inventory_rows.tsv) | all 118 rules as the engine holds them, with each one's source |
| [docs/02_annotation_policy.md](docs/02_annotation_policy.md) | what counts as a stem, and why |
| [docs/03_irregular_verbs.md](docs/03_irregular_verbs.md) | how the verbs were surveyed. Not the dictionary, twelve verbs here are not implemented; see `paper/verbs_sources.tsv` |
| [paper/verbs_sources.tsv](paper/verbs_sources.tsv) | the 38 verbs the dictionary holds plus the 12 identified but not implemented, each with its source |
| [docs/Aslamzai_Saad_2015_Rules.pdf](docs/Aslamzai_Saad_2015_Rules.pdf) | the baseline's nine rules, transcribed from the paper |
| [ir/](ir/) | the retrieval evaluation: the search engine, the judging tool, the queries, the 1,891 relevance judgements and the frozen result. The 44,814-document collection itself is not tracked; `ir/data_loader.py` rebuilds it |
| [ir/docs/IR_FINDINGS.md](ir/docs/IR_FINDINGS.md) | the full record of the retrieval experiment: results, every bug found, every decision and all the limitations |

Both appendices are generated rather than written, so the documentation cannot
drift from the implementation: `paper/make_inventory_tables.py` emits the affix
tables straight from the rule objects, and `paper/make_verb_appendix.py` emits
the verb appendix from the dictionary, refusing to print a verb the code does
not hold.

## Citing

```bibtex
@mastersthesis{pashto-stemmer,
  title  = {A Grammar-Driven Rule-Based Stemmer for Pashto},
  author = {Khairullah Ibrahim Khail},
  school = {Institute of Management Sciences, Peshawar},
  year   = {2026}
}
```

## Contributing

The useful contributions are an affix with a source, or a word the stemmer
gets wrong, see [CONTRIBUTING.md](CONTRIBUTING.md). Every pull request runs
the tests and posts the effect on the published accuracy, so a rule change is
judged on what it does rather than on argument.

## License

MIT. See [LICENSE](LICENSE).
