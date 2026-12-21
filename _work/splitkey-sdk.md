---
layout: page
title: "Packaging the Splitkey Android SDK"
order: 5
employer: "Cybernetica"
summary: "Android SDK work for secure signing and authentication, the technology behind Smart-ID."
---

*Cybernetica.*

## The problem

Banks and service providers need strong authentication and digital signing inside their own apps, without each of them building cryptography and identity flows from scratch. Splitkey is Cybernetica's technology for secure signing and authentication, used by Smart-ID. For other developers to build on it, the Android SDK has to behave like a product: clear integration, predictable behaviour across devices, and permissions and security handling that an integrating team can trust.

## What I owned

I worked on the Splitkey Android SDK at Cybernetica, the secure signing and authentication technology behind Smart-ID. SDK work is product work with developers as the users: the integration experience, the failure modes, and the documentation decide whether teams adopt it and keep it. My focus was the parts integrating teams feel first: how the SDK behaves across devices, how it handles permissions and error states, and how clearly it communicates what it is doing when something goes wrong.

## What it taught me

An SDK is a promise made in code. Integrating teams judge it on how it behaves at the edges: permission prompts, device variation, error states, and upgrade paths. Building SDKs that other teams embed is its own discipline: the interface is the product, and every breaking change is a promise broken in public. Working on security-critical Android code sharpened how I think about trust in software generally, the same question I now ask of data platforms: can the person relying on this see why it behaved the way it did?

[Back to all work stories]({{ site.baseurl }}/work/)
