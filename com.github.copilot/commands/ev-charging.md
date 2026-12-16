---
description: "Check public EV chargers near each stop of a road trip, with connectors, power, status and last-verified date"
argument-hint: "<start> to <end> [via <stops>] [connector such as CCS] [fast only] [range]"
---

Check EV charging using the `ev-charging-check` skill from this plugin for: $ARGUMENTS

Work out the route, the stops where the user would charge, the connector and whether only fast chargers matter. Work out approximate coordinates for each stop (or ask the user), and run one radius search per stop with an explicit `maxResults`; never send an Open Charge Map API key. Before the first paid run in this conversation, name the Actor, say it is a paid Actor published by this plugin's author and billed to the user's Apify account, give the estimate from the price table (USD 0.001 a station, no start fee) and wait for a yes. Then run, wait, read the rows, filter by connector and power, and present one table per stop with the fetched time (the run's finish time), the note that Open Charge Map has no live availability or prices and nothing has been reserved, and the Apify cost line. If the route is missing, ask for it.
