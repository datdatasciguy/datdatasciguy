# Hey, I'm Ed

I work in data science, mostly fraud modeling and data engineering. Outside
work, I play tennis and piano, take photos, and build tools for questions I keep
running into.

## Projects

### [Ministry Search RAG](https://github.com/datdatasciguy/ministry-rag-lab)

A local reader for books, Bible verses, footnotes, and songs you supply. It
combines keyword and embedding search, shows the passages behind each answer,
and lets you open more context around a citation. A local model can answer from
those passages or run a longer, checkpointed research pass. I added checks for
citations and quotations, but they cannot prove every claim is supported.
[Desktop installer previews](https://github.com/datdatasciguy/ministry-rag-lab/releases)
are available. The repo contains code and
[pipeline notes](https://github.com/datdatasciguy/ministry-rag-lab/blob/main/docs/model_and_retrieval.md),
not the books, lyrics, indexes, or model weights. This is retrieval and local
model integration; I did not train the answer model.

### [Tennis Match Lab](https://github.com/datdatasciguy/tennis-match-lab)

Compare serve and return rates from volunteer-charted matches, then look at
point-code style features and gaps between players. The reports keep sample
counts and missing data in view, because a sparse grass-court sample should not
settle a tennis argument.

### [Photo Select Lab](https://github.com/datdatasciguy/photo-select-lab)

Group similar photos, review them on a contact sheet, and save your choices
locally. There is also a small preference-ranker workflow and a
[local video studio](https://github.com/datdatasciguy/photo-select-lab#local-video-studio)
for clip ranges, masks, contact sheets, and side-by-side result checks. The
studio is a viewer and measurement tool today; it does not run an edit model.

### [Tools](https://github.com/datdatasciguy/tools)

Older standalone scripts for exploratory analysis, command-line tuning,
dataset downloads, and fixed-width text. They are a toolbox, not one package.
