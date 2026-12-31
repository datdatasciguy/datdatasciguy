# Hey, I'm Ed

I work in data science, mostly fraud modeling and data engineering. Away from
work, I play tennis and piano, take photos, and build little tools for things I
want to understand better.

## Projects

### [Ministry Search RAG](https://github.com/datdatasciguy/ministry-rag-lab)

A local reading assistant for a collection you supply. Search books, Bible
verses, footnotes, and songs, then read the passages behind an answer or open
more context around a citation. A local model can draft answers and run longer
research sessions with checkpoints. Citation and exact-quote checks catch some
mistakes; you still need to read the evidence.

The repo has code, [pipeline notes](https://github.com/datdatasciguy/ministry-rag-lab/blob/main/docs/model_and_retrieval.md),
and [desktop installer previews](https://github.com/datdatasciguy/ministry-rag-lab/releases).
Books, lyrics, indexes, and model weights stay local. I integrated pretrained
models with retrieval; I did not train or fine-tune them.

### [Transaction Sequence Lab](https://github.com/datdatasciguy/transaction-sequence-lab)

Licensed public HMRC spending rows feed two small causal models: one summarizes
each supplier day, and the other treats earlier transaction rows as tokens
without assuming a same-day order. Both predict the next expense category and
report results beside simple frequency baselines on a later 2025 slice. This is
not a fraud detector; the CSVs and model weights stay out of the repo.

### [Tennis Match Lab](https://github.com/datdatasciguy/tennis-match-lab)

Compare serve and return rates from volunteer-charted matches with date and
surface filters. The same filters can show shot-code features and gaps between
players.
Sample counts and missing data stay next to the rates, so a thin grass-court
sample does not get treated like a verdict.

### [Photo Select Lab](https://github.com/datdatasciguy/photo-select-lab)

Group similar photos, review them on a contact sheet, and save Keep, Reject, or
Unsure choices locally. A small preference ranker learns from reviewed choices.
The [local video studio](https://github.com/datdatasciguy/photo-select-lab#local-video-studio)
helps inspect clip ranges, masks, contact sheets, and side-by-side results. It
reviews and measures edits; it does not run an edit model.

### [Tools](https://github.com/datdatasciguy/tools)

Older standalone scripts for exploratory analysis, command-line tuning,
dataset downloads, and fixed-width text. A toolbox rather than one package.
