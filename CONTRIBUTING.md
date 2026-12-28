# Contributing

Corrections and additions are very welcome — licensing changes quietly and often, and this registry is only useful if it's current.

## Adding or correcting an entry

1. **Cite the primary source.** Every claim must link to the license file, model card, or official announcement it comes from — not a blog post or a Reddit thread. If the code and the weights differ, cite both.
2. **Quote the restrictive clause** in the PR description when the verdict is ⚠️ or ❌ (e.g. the non-commercial line in a model card), so review doesn't require re-deriving your reading.
3. **Fill the Training data column from the official source only.** Use `documented`, `partial` or `unknown` as defined in the README key, name the datasets the model card or paper actually lists, and say where the terms of those datasets are restrictive (research-only, non-commercial, withdrawn). A dataset you remember from a blog post does not count — if the official source is silent, the value is `unknown`.
4. **Date it.** Update the `Verified` date for any row you touch.
5. One model/family per PR where practical — keeps review and blame history clean.

## What's in scope

Vision and vision-language models people actually deploy: detection, face recognition, segmentation, depth, tracking, OCR, VLMs, and the core libraries around them. Out of scope: pure-NLP models, research code with no released weights.

## Verdict key

- ✅ — permissive code *and* weights (MIT/Apache-2.0/BSD); safe to ship in closed-source commercial products
- ⚠️ — conditional: copyleft obligations (GPL/AGPL), per-size license splits, paid commercial licensing available, or ambiguity between code and weights
- ❌ — non-commercial or research-only terms on the code or the weights

When code and weights differ, **the weights govern what you can ship** — that's the whole reason this registry exists.

Training data is a third axis, not a verdict: a permissive weights license does not change what the data behind it was licensed for, and `documented` can mean "documented as research-only". Record what is known and let the reader judge.
