---
title: "OpenCitations: open citation data for scholarly works"
type: dataset
homepage: https://opencitations.net/
publisher: Research Centre for Open Scholarly Metadata, University of Bologna
licence: CC0-1.0
licence_url: https://opencitations.net/
access: [download, api, web]
formats: [csv, rdf, n-triples, scholix]
screenshot: /assets/d/opencitations-downloads-20261128.png
collections: [bibliographic-data]
core:
cached:
status: curated
created: 2026-11-28
---

OpenCitations publishes who-cites-whom for the scholarly literature as open data. It has two parts. The **Index** holds citation links between works, gathered from sources such as Crossref: about 2.56 billion citations in the July 2026 dump. **Meta** holds the bibliographic records behind them: over 147 million works, 422 million authors and 2.3 million venues in the June 2026 dump ([downloads](https://download.opencitations.net/)). It is run as community-guided open infrastructure by a research centre at the University of Bologna.

![OpenCitations data downloads page](/assets/d/opencitations-downloads-20261128.png)

*Screenshot of [download.opencitations.net](https://download.opencitations.net/), taken 28 Nov 2026.*

## What it's good for

- What cites a given paper (by DOI), and what does it cite?
- How many citations does a journal receive, and from which other journals?

## Getting the data

- Bulk dumps: [download.opencitations.net](https://download.opencitations.net/), hosted on Zenodo, Figshare and the Internet Archive. Index as CSV (about 36 GB zipped), N-Triples, Scholix or RDF; Meta as CSV (about 8.4 GB) or RDF.
- API: [api.opencitations.net/index/v2](https://api.opencitations.net/index/v2). No key is needed, but an access token is encouraged.
- Licence: data CC0; website text and API docs CC BY 4.0.

## Caveats

- The API allows 180 requests a minute per IP address. Use the dumps for anything large.
- Coverage depends on the sources it ingests, so works from publishers that don't share references are missing.
