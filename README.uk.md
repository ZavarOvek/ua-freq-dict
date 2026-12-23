[English](README.md) | **Українська**

[![CI](https://github.com/ZavarOvek/ua-freq-dict/actions/workflows/ci.yml/badge.svg)](https://github.com/ZavarOvek/ua-freq-dict/actions/workflows/ci.yml)
[![Python 3.10+](https://img.shields.io/badge/python-3.10%2B-blue)](https://www.python.org/downloads/)
[![License: MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE)
[![Ruff](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/astral-sh/ruff/main/assets/badge/v2.json)](https://github.com/astral-sh/ruff)

# freqdict — Частотні словники для української мови

Інструмент командного рядка та Python-бібліотека для побудови
частотного словника з сирого українського тексту: **словоформи, леми,
розподіл частин мови та n-грами** з розбивкою частот по підвибірках
для статистичного аналізу (дисперсія, хі-квадрат, t-критерій).

Проєкт виріс із моєї курсової роботи з прикладної лінгвістики в
Київському національному університеті імені Тараса Шевченка (корпус 20 000
токенів, 20 підвибірок, методика за В. Перебийніс).

## Можливості

- Українська токенізація: нормалізація апострофів (`м’ята` = `м'ята`),
  внутрішньослівні дефіси (`будь-хто`), латиниця й цифри відфільтровуються;
  слова з літерами, яких немає в українській абетці (`ы`, `э`, `ъ`, `ё`),
  відкидаються цілком
- Лематизація та розмітка частин мови через `pymorphy3` з кешуванням
- Три частотні таблиці (словоформи, леми, частини мови) з налаштовуваними
  колонками підвибірок, звичний формат для статистики в квантитативній
  лінгвістиці
- N-грами на рівні токенів будь-якого розміру (за замовчуванням біграми й
  триграми) у межах речення; порожній рядок теж завершує речення, тож
  заголовок не склеюється з текстом під ним
- Експорт у CSV (UTF-8 BOM, сумісний з Excel), багатоаркушевий XLSX та SQLite

## Встановлення

```bash
pip install .
```

## Використання

```bash
freqdict examples/sample_franko.txt -o out/ --subsamples 4
```

Вивід:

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

Для більшого корпусу:

```bash
freqdict input.txt -o out/ --limit 20000 --subsamples 20 --ngrams 2 3 --xlsx --sqlite
```

![Вивід freqdict і фрагмент lemmas.csv](docs/screenshot.png)

Фрагмент `lemmas.csv` (Іван Франко, *«Захар Беркут»*, суспільне надбання):

| item     | total | sub_1 | sub_2 | sub_3 | sub_4 |
|----------|-------|-------|-------|-------|-------|
| і        | 5     | 3     | 0     | 1     | 1     |
| однаково | 3     | 0     | 2     | 1     | 0     |
| вона     | 3     | 0     | 2     | 1     | 0     |

## Як бібліотека

```python
from freqdict import build_all, tokenize_sentences

sentences = tokenize_sentences(open("input.txt", encoding="utf-8").read())
tokens = [t for s in sentences for t in s]
tables = build_all(tokens, n_subsamples=20, ngram_sizes=(2, 3), sentences=sentences)
tables["lemmas"].head()
```

## Обмеження

- Контекст слова не враховується: береться перший розбір `pymorphy3`. Через це
  омоніми зводяться не завжди правильно. У прикладі вище «вона» тричі виникла з
  присвійного «її».
- Скорочення з крапкою («р.», «м.») теж завершують речення, тож n-грами через них
  не рахуються.

## Тестування

```bash
pip install -e '.[dev]'
pytest
ruff check .
```

## Ліцензія

MIT
