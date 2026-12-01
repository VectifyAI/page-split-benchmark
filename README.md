# Page Split on PoliTax-Split

[Page Split API](https://pageindex.ai/split) scores **76.0 document F1** on [PoliTax-Split](https://huggingface.co/datasets/Extend-AI/PoliTax-Split). That is above every system in [Extend's published results](https://www.extend.ai/resources/document-splitting-benchmark), the best of which scores 72.5.

PoliTax-Split is Extend's benchmark of 30 U.S. presidential tax returns. Each return is a single PDF that bundles many forms and statements: 3,311 pages and 1,152 documents in all. A system must cut each PDF into its documents and label each one with one of the benchmark's types.

## Results

| System | Document F1 | Precision | Recall |
|---|---|---|---|
| **Page Split** | **76.0** | 80.5 | 73.3 |
| Extend + Claude Opus 4.6 | 72.5 | 69.1 | 73.8 |
| Extend + Gemini 3.1 Pro | 72.3 | 72.5 | 71.4 |
| Extend + GPT-5.4 | 72.3 | 79.3 | 67.6 |
| Gemini 3.1 Pro alone | 64.1 | 68.3 | 50.3 |
| GPT-5.4 alone | 45.9 | 55.3 | 31.7 |
| Claude Opus 4.6 alone | 44.1 | 44.8 | 34.8 |

Page Split's boundary F1, which counts first pages only, is 85.9.

## How the scores are counted

- **Document F1.** A predicted document counts only when its first page, its last page and its type all match a document in the answer.
- **Averaging.** Page Split's scores are computed for each PDF, then averaged over the 30 PDFs.
- **Extend's rows.** They are copied from Extend's page. Extend publishes no evaluation code and does not say how its figures are averaged.

## How Page Split was called

Each PDF went to Page Split with the benchmark's `taxonomy.json` as the caller's input, through the same two parameters the [Page Split API](https://pageindex.ai/docs/split/quick-start) takes:

- **`types`:** the benchmark's types, each with its description.
- **`rules`:** the benchmark's splitting instructions.

Nothing else about the benchmark was given. Each PDF was run once. Page Split costs \$5 per 1,000 pages.

## What is here

- [`scores.csv`](scores.csv): the score on each PDF.
- [`predictions/`](predictions/): Page Split's output for each PDF, each document's first page, last page and type.
- [`evaluate.py`](evaluate.py): the scoring. It needs only the predictions and the benchmark's answer, so you can check every figure above, or score your own predictions in the same format.

```bash
# annotations.jsonl from huggingface.co/datasets/Extend-AI/PoliTax-Split
python evaluate.py --annotations annotations.jsonl
```

## Caveats

**One PDF contradicts the benchmark's own rules.** `trump_business_2019_DJT Holdings Managing Member LLC 2019 - 2` scores 0.

- All 192 of its pages are the same "Supplemental Information Statement", with the same header.
- The answer splits it into 96 documents, one for each entity it reports on.
- The benchmark's instructions say to group such pages into one supplement "even if they reference different entities". Page Split follows the instructions and returns one document.
- Without this PDF, Page Split's document F1 is 78.7.

**The answer's identifiers are not consistent.** Some name the filer, others the entity, others the parent form. The scores use only pages and types, not identifiers.

PoliTax-Split is released by Extend under CC0 1.0.
