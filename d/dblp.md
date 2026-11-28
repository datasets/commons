---
title: "dblp: the computer science bibliography"
type: dataset
homepage: https://dblp.org/
publisher: Schloss Dagstuhl – Leibniz Center for Informatics (dblp team)
licence: CC0-1.0
licence_url: https://www.dagstuhl.de/en/dblp/news/2019/license-change-to-cc0
access: [download, api, web]
formats: [xml]
screenshot: /assets/d/dblp-releases-20261128.png
collections: [bibliographic-data]
core:
cached:
status: curated
created: 2026-11-28
---

dblp is the standard index of computer science publications: journal articles, conference papers and books, with their authors, venues and links to the full text. It started at the University of Trier with a focus on databases and logic programming (hence the name) and now covers all of computer science. Schloss Dagstuhl has run it since 2018. In 2023 it listed over 6.5 million publications by more than 3 million authors ([Dagstuhl](https://www.dagstuhl.de/en/dblp)). Author records are curated by hand, which makes dblp unusually good at telling people with the same name apart.

![dblp monthly snapshot releases on Dagstuhl's publishing site](/assets/d/dblp-releases-20261128.png)

*Screenshot of the [monthly snapshot release page](https://drops.dagstuhl.de/entities/collection/10.4230/dblp.xml), taken 28 Nov 2026. dblp.org itself blocks automated browsers.*

## What it's good for

- Who has a given researcher published with, and at which venues?
- How has the number of papers at a conference or in a subfield changed over the years?

## Getting the data

- Full dump: [dblp.org/xml/](https://dblp.org/xml/): `dblp.xml.gz` (about 1 GB compressed, updated continuously) plus its DTD.
- Citable monthly snapshots with DOIs: [drops.dagstuhl.de](https://drops.dagstuhl.de/entities/collection/10.4230/dblp.xml) (for example `10.4230/dblp.xml.2026-11-01`).
- Search API and web interface: [dblp.org](https://dblp.org/).
- Licence: CC0 1.0 since November 2019 (it was ODC-By 1.0 from 2011). dblp asks users to credit it and link to dblp.org, though CC0 doesn't require that.

## Caveats

- Computer science only, and metadata only: no abstracts and no citation links. For citations, see [OpenCitations](/collections/d/opencitations) or [OpenAlex](/collections/d/openalex).
- dblp.org blocks bots, so scripts should use the dumps.
