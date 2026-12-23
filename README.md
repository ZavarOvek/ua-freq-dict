**English** | [Українська](README.uk.md)

[![CI](https://github.com/ZavarOvek/ua-freq-dict/actions/workflows/ci.yml/badge.svg)](https://github.com/ZavarOvek/ua-freq-dict/actions/workflows/ci.yml)
[![Python 3.10+](https://img.shields.io/badge/python-3.10%2B-blue)](https://www.python.org/downloads/)
[![License: MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE)
[![Ruff](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/astral-sh/ruff/main/assets/badge/v2.json)](https://github.com/astral-sh/ruff)

# freqdict — Frequency Dictionaries for Ukrainian Text

A command-line tool and Python library that builds a frequency
dictionary from raw Ukrainian text: **wordforms, lemmas, part-of-speech
distribution and n-grams**, with frequencies broken down by subsample for
statistical analysis (variance, chi-squared, t-tests).

It grew out of my applied-linguistics coursework at Taras Shevchenko National
University of Kyiv (corpus of 20,000 tokens, 20 subsamples,
methodology after V. Perebyinis).

## Features

- Ukrainian tokenization: apostrophe normalization (`м’ята` = `м'ята`),
  in-word hyphens (`будь-хто`), Latin/digits filtered out; words with
  letters absent from Ukrainian (`ы`, `э`, `ъ`, `ё`) are dropped whole
- Lemmatization and POS tagging via `pymorphy3`, with a cache
- Three frequency tables (wordforms, lemmas, POS) with configurable subsample
  columns, the usual input for quantitative-linguistics statistics
- Token-level n-grams of any size (bigrams and trigrams by default), counted
  within a sentence; a blank line also ends a sentence, so headings don't run
  into the text below
- Export to CSV (UTF-8 BOM, Excel-friendly), multi-sheet XLSX and SQLite

## Install

```bash
pip install .
```

## Usage

```bash
freqdict examples/sample_franko.txt -o out/ --subsamples 4
```

Output:

```
tokens: 48
unique wordforms: 37
unique lemmas:    37
written:
  out/wordforms.csv
  out/lemmas.csv
  out/pos.csv
  out/ngrams_2.csv
  out/ngrams_3.csv
```

For a larger corpus:

```bash
freqdict input.txt -o out/ --limit 20000 --subsamples 20 --ngrams 2 3 --xlsx --sqlite
```

![freqdict CLI output and lemmas.csv sample](docs/screenshot.png)

Sample of `lemmas.csv` (Ivan Franko, *Zakhar Berkut*, public domain):

| item     | total | sub_1 | sub_2 | sub_3 | sub_4 |
|----------|-------|-------|-------|-------|-------|
| і        | 5     | 3     | 0     | 1     | 1     |
| однаково | 3     | 0     | 2     | 1     | 0     |
| вона     | 3     | 0     | 2     | 1     | 0     |

## As a library

```python
from freqdict import build_all, tokenize_sentences

sentences = tokenize_sentences(open("input.txt", encoding="utf-8").read())
tokens = [t for s in sentences for t in s]
tables = build_all(tokens, n_subsamples=20, ngram_sizes=(2, 3), sentences=sentences)
tables["lemmas"].head()
```

## Limitations

- Word context is ignored: the first `pymorphy3` parse is used, so homonyms are
  not always lemmatized correctly. In the sample above, «вона» ("she") comes
  from the possessive «її» ("her") all three times.
- Abbreviations with a full stop («р.», «м.») also end a sentence, so n-grams
  across them are not counted.

## Testing

```bash
pip install -e '.[dev]'
pytest
ruff check .
```

## License

MIT
