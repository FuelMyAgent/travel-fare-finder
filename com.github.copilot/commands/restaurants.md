---
description: "Find restaurants at a destination from OpenTable, Tabelog (Japan) or Tripadvisor, with ratings, cuisine and price band"
argument-hint: "<destination> [cuisine] [budget] [count] [Tabelog search URL for Japan]"
---

Find restaurants using the `restaurant-finder` skill from this plugin for: $ARGUMENTS

Work out the destination, cuisine, budget and count (default 10), and choose the source with the skill's table: OpenTable where it has coverage, Tabelog in Japan (ask the user for a Tabelog search URL, since the Actor takes URLs only), or Tripadvisor anywhere. Keep reviews off unless asked. Before the first paid run in this conversation, name the Actor, say it is a paid Actor published by this plugin's author and billed to the user's Apify account, give the estimate from the price table and wait for a yes. Then run, wait, read the rows, and present one table per source with the fetched time, the note that no table has been booked, and the Apify cost line. If no destination was given, ask for it.
