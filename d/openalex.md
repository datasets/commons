---
title: "OpenAlex: an open index of the world's research"
type: dataset
homepage: https://openalex.org/
publisher: OpenAlex (formerly OurResearch)
licence: CC0-1.0
licence_url: https://help.openalex.org/access/pricing/
access: [download, api, web]
formats: [jsonl, parquet]
screenshot: /assets/d/openalex-snapshot-20261128.png
collections: [bibliographic-data]
core:
cached:
status: curated
created: 2026-11-28
---

OpenAlex is an open catalogue of scholarly works and everything around them: authors, institutions, journals and other sources, topics, funders and the citation links between works. It is the main open replacement for closed indexes such as Scopus and Web of Science. As of the September 2026 release the full snapshot holds about 626 million records, including about 476 million works ([OpenAlex help](https://help.openalex.org/access/snapshot/)).

![OpenAlex snapshot documentation](/assets/d/openalex-snapshot-20261128.png)

*Screenshot of the [snapshot documentation](https://help.openalex.org/access/snapshot), taken 28 Nov 2026. openalex.org itself sends automated browsers to the API.*

## What it's good for

- How many open-access papers did a given university publish each year?
- Which topics in a field are cited most, and where do the citing papers come from?

## Getting the data

- Full snapshot: free, in the S3 bucket `openalex` under `data/`, no AWS account needed (`aws s3 sync --no-sign-request`). JSON Lines (about 745 GB compressed) or Parquet (about 770 GB). Released quarterly.
- API: [help.openalex.org/api](https://help.openalex.org/api/). It works without a key, but a free key raises the daily budget.
- Licence: CC0.

## Caveats

- The API has a daily budget and rate limits. Daily snapshots and sync filters are paid.
- The API excludes some works by default, so counts from the API and the snapshot differ.
