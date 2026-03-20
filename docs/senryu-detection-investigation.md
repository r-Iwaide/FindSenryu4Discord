# Senryu detection investigation

## Current detection flow

1. `main.go` initializes the `go-haiku` dictionary with `kagome-dict/uni`.
2. When a Discord message arrives, the bot calls `haiku.Find(m.Content, []int{5, 7, 5})`.
3. If `Find` returns at least one match, the first match is split into `上句 / 中七 / 下句` and stored as a detected senryu.

## How Japanese is interpreted

The repository itself does not implement mora counting directly. Instead, it delegates that work to `github.com/mattn/go-haiku`, which internally uses Kagome's Japanese tokenizer and the UniDic-based pronunciation field.

The external library logic was inspected from the module cache (`github.com/mattn/go-haiku@v0.0.44`). The relevant behavior is:

- punctuation such as `「」『』、。？！[]` is normalized away before tokenization
- text is tokenized with Kagome
- whitespace / symbol-only tokens are skipped
- each token is evaluated using its pronunciation (`PronunciationIndex`) when available
- the pronunciation must be Katakana-only, otherwise the candidate is rejected
- small kana (`ァィゥェォャュョ`) are ignored when counting mora-like units
- `ッ` and `ー` are treated as ambiguous in `Find`, allowing matches that would otherwise be off by one during intermediate scanning
- the start and end of each 5 / 7 / 5 phrase are constrained by part-of-speech heuristics (`isWord`, `isEnd`)

## Why some valid-looking 5-7-5 strings are missed

### 1. Detection depends on morphological analysis, not raw character counting

A message is not split purely by visible characters. It is first tokenized into words, and the reading of each token is used. If Kagome chooses an unexpected segmentation, the mora counts can shift and the sentence may stop matching 5-7-5.

Example observed during inspection:

- `ディスコードで川柳読んだら褒められた`
  - tokenized roughly as `ディス / コード / で / 川柳 / 読ん / だら / 褒め / られ / た`
  - this does **not** yield a 5-7-5 match in the current detector

### 2. Non-Japanese-style tokens can break the whole candidate

If a token's interpreted reading is not Katakana-only, the library resets or rejects the candidate. This makes mixed-language text fragile.

Examples observed during inspection:

- `AIくん今日も元気にバグを生む`
  - tokenized as `A / I / くん / 今日 / も / 元気 / に / バグ / を / 生む`
  - readings are split across alphabet tokens, so the detector does not find a match
- `C++覚える猫は眠らない`
  - `+` tokens do not produce a Katakana pronunciation, so the candidate is rejected

### 3. Phrase boundaries must look grammatically plausible

Even if the mora counts line up, the library also checks whether the 5-mora and 7-mora cut points occur at acceptable token boundaries. If a phrase ends in a token that `isEnd` considers incomplete, or starts in a token that `isWord` considers invalid, the match is rejected.

### 4. Unknown words / custom nouns depend on the dictionary

Because the detector relies on UniDic pronunciations, dictionary coverage matters. New slang, product names, proper nouns, stylized spellings, or unusual orthography can fail if their token readings are missing or segmented awkwardly.

## What this means for the reported issue

If a message uses a specific word and is not detected despite looking like 5-7-5, the most likely causes are:

1. the word is segmented into unexpected tokens
2. one of those tokens does not have a Katakana-only pronunciation acceptable to `go-haiku`
3. the 5/7/5 boundary lands on a token that the grammar heuristics reject

## Reproduction notes

A quick local inspection produced these representative results:

- detected: `古池や蛙飛び込む水の音`
- detected: `スーパーでプリンを買って帰るだけ`
- not detected: `ディスコードで川柳読んだら褒められた`
- not detected: `AIくん今日も元気にバグを生む`
- not detected: `C++覚える猫は眠らない`

## Suggested next step

To diagnose a concrete false negative, add a small debug command or test helper that logs:

- each Kagome token surface form
- its pronunciation
- the running 5 / 7 / 5 count
- the point where `go-haiku` rejects the candidate

That would make it much easier to explain why a specific word causes misses and whether the best fix is:

- preprocessing / normalization before `haiku.Find`
- a user dictionary for Kagome
- replacing `go-haiku` boundary heuristics
- or implementing custom 5-7-5 detection in this repository
