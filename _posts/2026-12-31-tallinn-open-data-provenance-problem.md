---
layout: post
title: Tallinn's open data has a provenance problem, not a data problem
---

*An audit of 10 Tallinn and Estonia open datasets, scored for machine readiness. The full data, methodology and evidence will be published in an open repository and linked here.*

On the last morning of the year, I checked whether Tallinn's Old Town gate sensors are still alive.

On paper, the dataset looks useful. Sixteen medieval gates, eighteen sensors, counting people in and out, with temperature and humidity. The national portal describes it as continuously updated. If you were building a digital twin of the Old Town, this is exactly the kind of feed you would ground it on.

I expected to see the latest data from the sensors. I downloaded the CSV, opened the table link and the API portal link. What I found was old data, poorly documented, with bad metadata. It takes some digging to find the newest data, and it is still very old for a dataset that claims hourly temporal resolution. The newest record is from 8 January 2025.

![Timeline of the Old Town sensor feed. The first API page returns November 2022 rows, CSV files end in early 2024, the newest sensor record is 8 January 2025, the portal record was last modified 7 March 2025, and at the December 2026 audit the portal still describes the feed as continuous. No new records for 23 months.](/assets/images/tallinn-audit/sensor-timeline.png)

*Figure 1: The portal describes the feed as continuous. The newest record is from 8 January 2025. Finding it took paging to the end of the API, because the API has no descending sort, no working date filter, and no total count.*

The sensor feed shows the pattern that runs through this audit. The data exists. The metadata around it does not tell the truth about its age or status, and a machine grounded on this catalogue has no cheap way to notice.

## Why a stopped feed matters

Provenance answers four questions about any dataset: who collected it, when, how, and what changed since. Without those answers, nobody can judge whether the data is fit for the decision at hand.

The real harm is silent failure. When provenance is missing, the machine does not complain. It answers with confidence, or does not answer, and you cannot tell which one you got.

![Flow diagram of silent failure. An agent asking how busy the Old Town is now either cannot find the dataset, because catalogue search returns zero results, or finds a page claiming continuous updates whose API returns 2022 rows and rejects date filters. Either way there is no warning, only a wrong answer or no answer.](/assets/images/tallinn-audit/silent-failure-flow.png)

*Figure 2: An agent asking how busy the Old Town is right now gets no warning that the feed stopped in January 2025.*

I kept finding the same thing. A good GTFS feed labelled "OTHER". Licence links that return 404. A planning endpoint with no licence and an owner called "siteadmin". The data may be fine. The catalogue just cannot say so in a way a machine can use.

![Two panels. Machine readable means a parser can read the format, for example JSON instead of a scanned PDF. Machine ready adds catalogue discovery, a working documented access route, an explicit data vintage, a licence a machine can parse, spatial coverage as geometry, and a named owner with a traceable history.](/assets/images/tallinn-audit/readable-vs-ready.png)

*Figure 3: Machine readable is only the format. Machine ready adds discovery, working access, explicit vintage, a parseable licence, geometry, and a traceable owner and history.*

The common label for that broader property is AI readiness. I use machine ready as the plainer term, because search indexes, ML pipelines, and ordinary software need it too. A chatbot is only a consumer interface on top of the data supply. Put a chatbot on top of data like this and the silent failure starts talking. It sounds more sure of itself, not less.

This is not only about machines. A services map that claims daily updates, when its record has not moved since March 2025, sends real people to the wrong place at the wrong time. Accountability is a separate problem: Estonia's spatial data licence requires reusers to cite source and data age, and without provenance fields they cannot comply, while the public body cannot show its working when a decision is challenged. Trust follows from both. People act on a twin, or let an assistant act for them, when they can see where a number came from and how old it is.

People say, just get fresher data. But without provenance you cannot tell the data is stale. Provenance is how you know you need new data in the first place.

## What I did

Tallinn and Estonia list hundreds of open datasets. I sampled 10, one per type a digital twin or agent reasons with: transport, sensors, budget, accessibility, addresses, cadastre, orthophotos, services, statistics, and spatial plans. I chose depth over breadth. This is a sample, and the limits at the end say what it cannot claim. The full sampling rules will be in the repository methodology.

Each dataset was scored 0 to 2 on metadata, licence, freshness, API access, spatial coverage, owner, and provenance. Maximum 14. I scored what primary publisher pages show, and treated portal "last modified" dates as record dates, never as proof the data changed.

![Heatmap of audit scores for ten datasets across seven variables, each scored 0 to 2. National spatial datasets score highest: cadastre 12 of 14, orthophotos 11, addresses 9. Transport scores 8. The Old Town sensors, budget, accessibility, services catalogue, statistics and spatial plans each score 6.](/assets/images/tallinn-audit/scores-heatmap.png)

*Figure 4: Scores by variable, checked 12 December 2026. Full scores, evidence and single fixes will be in the repository data files.*

A score of 1 means present but not machine-usable, and the city rows repeat because the catalogue template repeats: the same missing API, the same portal date standing in for a data vintage, the same prose where geometry should be. The repetition is the finding, not a shortcut.

## The pattern: a strong base, a weak city layer

The top three are national spatial infrastructure from Maa- ja Ruumiamet, Estonia's Land and Spatial Development Board. Cadastre files are regenerated nightly, with 1 January snapshots back to 2012. Orthophotos publish flight dates and ground sample distance. Addresses sit under a CC0 licence. This layer is genuinely good, and it is the layer a 3D model is built from.

The other seven are the city thematic layer: transport, and the budgets, statistics, services, plans and sensor feeds that a digital twin actually reasons with. A 3D model does not answer the questions people actually ask a twin. Is this street busy now? What did the city spend here? Which plan applies to this parcel? Those answers sit in the datasets scoring 6.

Estonia already has the standard on paper. Its spatial data licence requires reusers to cite the source and the age of the data, with examples like "Orthophoto 21.05.2024". The city layer does not meet that standard yet. The gaps are small.

## Five findings

**1. The city API cannot be discovered from itself.** It documents one operation, `GET /data/`, and its OpenAPI file lists no tables. A machine must already know the table name from somewhere else.

**2. Documentation and live API disagree.** Documented filters, descending order, and page limits are rejected or return server errors. An agent grounded on the docs generates failing calls and cannot tell why.

**3. Freshness is masked by portal dates.** Several records share a 7 March 2025 "last modified" date while claiming daily or continuous updates. Those are catalogue migration dates wearing the clothes of data dates.

**4. Discovery fails on the obvious word.** Portal search for "andurid" returns zero. The transport feed is current GTFS: 1,124 stops, 79 routes, calendars running to 1 December 2027. The portal labels it "OTHER", shows no stable URL, and the feed has no feed_info.txt, the small file that names the publisher and validity period. Good data, invisible label.

**5. Planning has two doors, neither complete.** The national record has a contact and licence but names no endpoint. The Tallinn GIS service has a real REST endpoint but no licence, blank descriptions, and owner "siteadmin". One door tells you who is responsible but gives a machine nothing to read. The other gives the machine an endpoint and no one to call.

## The fixes are small

None of these fixes requires new data. Each dataset gets one named fix, the change that would most improve its machine readiness:

| Dataset | Single fix |
|---|---|
| Cadastre | Fix the licence links from dataset pages |
| Orthophotos | Put per-tile acquisition date in the first service metadata |
| Addresses (ADS) | State CC0 and a data vintage on the dataset page |
| Transport | Label the feed GTFS, publish a stable URL, add feed_info.txt |
| Old Town sensors | Publish a latest-timestamp or status field; restart the feed or mark it ended |
| Budget | Publish the current budget as data, not only the 2023 HTML dataset |
| Accessibility | Name a machine readable access route or API |
| Services catalogue | Add an API or dated snapshot history |
| Statistics | Publish tables as CSV or API with reference dates |
| Spatial plans | Cross-link the two doors: endpoint, licence, and contact together |

Each fix costs less than rebuilding a 3D model. Each one also gives a model user a reason to trust the result. Your digital twin does not need a better 3D model. It needs provenance. Tallinn already knows how to do this; its cadastre proves it, regenerated nightly with dated snapshots back to 2012. I checked on the last morning of the year and the newest file was timestamped 01:32 that day. The work is bringing the city layer up to the standard the national layer already meets.

## Method and limits, briefly

Scores are one research pass on 12 December 2026, from primary pages read that day. I rechecked the cadastre, sensor and spatial plans records on 31 December 2026 before publishing, and the scores held. I downloaded and inspected the transport feed, paged the sensor API to its last record, and read metadata records behind dataset pages where the page itself was silent. I did not contact publishers before publishing. Scores judge the catalogue record as a machine consumer meets it, so a dataset can be excellent in substance and still score low if its record hides the format, the licence, or the vintage. That gap is the point of the audit. If a publisher fixes something, the score should go up next time. Corrections with evidence are welcome. That is the audit doing its job.

*The framework is built to travel if interest gathers. For now, Tallinn is the test case, and corrections from publishers are the fastest way to make the next version better.*
*Also published on [Substack](https://nirab.substack.com/p/tallinns-open-data-has-a-provenance), where you can subscribe for the next essay.*
