---
title: "An RPKI certificate published 15 minutes early broke validation for Routinator users"
description: "On Nov 18 the RIPE NCC trust anchor certificate reached validators before it was valid. Cloudflare and RIPE NCC looked at what BGP did next: invalid routes became visible, 85 valid prefixes vanished at most, and some networks created needless churn."
pubDate: 'Dec 21 2026 09:00'
imageHeadline: '15 minutes early broke RPKI validation'
imageTag: 'RPKI'
imageExpression: 'point'
heroImage: '../../assets/post-images/rpki-certificate-published-15-minutes-early.png'
imageTheme: 'blue'
---

[Cloudflare's Bryton Herdes and RIPE NCC's Ties de Kock published an analysis](https://blog.cloudflare.com/bgp-during-rpki-outage/) (Dec 18) of what BGP looked like during the Nov 18 RPKI incident. The trigger was small: a certificate that was visible before it was valid. The BGP effects are the more useful part, because they show what failing open does and what some networks do that makes it worse.

## What happened

RPKI is the system that lets routers check whether a network is allowed to originate a prefix. Validators (relying parties) start from a trust anchor certificate. The RIPE NCC's renewed certificate had a validity start of 14:25:43 UTC on Nov 18, but it entered the publication process at 14:10:02 UTC. Relying parties could therefore download it up to 15 minutes before it was valid.

The article says the trust anchor certificate was the only object in RPKI with no "failed-fetch" behavior (RFC 9286). For a manifest, a validator keeps using the last good one. For the root certificate it has nothing to fall back on, and if it fails, everything under that trust anchor disappears from the validation result.

The mitigation, tiebreaking rules for not-yet-valid certificates, was disclosed to validator developers in February 2022. It became RFC 10097, published on Nov 18, the day of the incident. rpki-client had been patched since version 9.1 (June 2024). Routinator, which the authors say has the biggest market share, had not implemented it yet, so validation broke for many networks running it.

## What BGP showed

The authors used RIPE RIS route collector data, only from BGP sessions that were stable all day, and compared against a pre-incident snapshot of validated ROA payloads.

**Invalid routes became visible.** Thousands of additional RPKI Invalid announcements appeared. Many had the correct origin AS but an incorrect maxLength. The authors say some may be traffic engineering and some accidents, but either way, routes that validation would normally hide were able to spread. They call this an expected side effect of failing open.

**A few valid prefixes disappeared.** With no ROAs, Valid routes become NotFound. Most networks accept NotFound, so nothing should change. But at most 85 previously Valid prefixes became invisible, which means some upstream networks reject NotFound routes.

**Churn from tagging.** BGP UPDATE volume was far above the surrounding hours and above the ten days before and after. Some of it is expected convergence. Some came from networks that tag RPKI state into BGP communities: prefixes lost the community when they went to NotFound and regained it when they became Valid again, in two visible waves.

## What the authors recommend

- Fail open: accept both Valid and NotFound. Rejecting NotFound means an RPKI failure, or just RTR sessions going down on routers, takes traffic down.
- Don't store RPKI validation state in routes propagated to eBGP neighbors, per RFC 10102 (BCP 250). For Valid-to-NotFound, they say there should have been zero churn.
- Implement RFC 10097 and run diverse validator implementations, which they say would soften similar incidents.

## Limits

This is route collector data from RIPE RIS only, with stable sessions only, so it is a sample of the Internet rather than all of it. The 85 is a ceiling ("at most"), not a count of outages customers felt. The article focuses on Routinator and says other validators may have been affected too, without measuring them.

*This post summarizes the Cloudflare article. I haven't run any of this myself.*
