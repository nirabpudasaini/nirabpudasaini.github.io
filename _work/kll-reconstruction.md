---
layout: page
title: "Data collection for 1 million households"
order: 2
employer: "Kathmandu Living Labs, 2013 to 2018"
summary: "The Android data collection app and pipeline behind Nepal's National Housing Reconstruction Program survey."
featured: true
featured_summary: "Nepal's National Housing Reconstruction Program needed a damage survey of a million households, collected by engineers in the field and usable by government. I led the team that built the Android data collection app and the pipeline behind it."
---

*Kathmandu Living Labs, Nepal's National Housing Reconstruction Program.*

## The problem

After the 2015 earthquake, Nepal's National Housing Reconstruction Program needed to survey damage across 1 million households, house by house, so reconstruction support could reach the right families. The survey was carried out by civil engineers in the field, many working far from Kathmandu with limited connectivity. Paper forms would have been slow, inconsistent and hard to check. The program needed field data that arrived structured, validated and ready for government analysis.

## What I owned

I led the Kathmandu Living Labs tech team that built the data collection system. The Android app was built on Open Data Kit (ODK), so form design, offline collection and sync workflows were proven technology adapted to this program rather than invented from scratch.

The system had three parts: the app engineers used on Android tablets in the field, the training that put it in their hands, and an ETL pipeline that turned collected records into data the government could analyse. More than 2,500 engineers were trained to collect housing data with the app. Related KLL Collect work supported damage assessment, relief distribution tracking and reconstruction monitoring with government departments and partners including the World Bank.

## The outcome

The app was used by more than 2,500 engineers to collect data for 1 million households in the reconstruction program. Field records flowed through the pipeline into government analysis instead of sitting in district offices as paper.

## What it taught me

Field data quality is decided before anyone reaches the field. Form design, validation rules and training determine whether a million records are an asset or a cleanup project. It also taught me the value of building on a platform with a living ecosystem: ODK's form standards and community meant our small team could focus on the program's needs instead of maintaining form infrastructure. The same judgement, build on the platform and spend your effort on the workflow, has guided my product work since.

## Further reading

- [National Housing Reconstruction Program](https://www.youtube.com/watch?v=PJef2qB4wyc), video from the program.
- [QuakeMap: a feedback loop for earthquake reports]({{ site.baseurl }}/work/quakemap/), the crisis system that came before the reconstruction survey.

[Back to all work stories]({{ site.baseurl }}/work/)
