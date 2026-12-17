# Matchinmo

[Explore the map](https://matchinmo.com) · [Read the engineering case study](https://www.carlos-arancibia.com/case-studies/matchinmo)

Matchinmo helps people find homes in Bolivia. Visitors can search the map for properties for sale, for rent or available under *anticrético*, a local arrangement in which the tenant provides a refundable lump sum. They can contact the listing agent through WhatsApp without creating an account.

## One property, two views

| Public search | Agent workspace |
| --- | --- |
| Find a property by location and transaction type | Maintain the listing and track follow-ups |
| View published property details | Record client preferences and private notes |
| Contact the agent | Review potential matches |

## Engineering

I built Matchinmo with Next.js, TypeScript, Supabase and PostgreSQL. I tested access policies with different roles in an isolated environment to check that a public listing could be viewed without exposing private notes.

I coordinate AI coding agents using requirements and decisions recorded in Obsidian. I review their changes and check the resulting workflows before release.

Public search is live. The agent workspace is being prepared for a pilot. This repository contains the project overview only. Application code and operational data are private.

[More work by Carlos Arancibia](https://www.carlos-arancibia.com)
