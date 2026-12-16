---
description: "Find the cheapest day to travel on a route over a range of dates, by train, bus or flight"
argument-hint: "<origin> to <destination> [between <date> and <date> | week of <date>] [mode or operator]"
---

Find the cheapest day using the `flexible-dates` skill from this plugin for: $ARGUMENTS

Work out the route, the date range (default 7 days from the first date given), the mode or operator and the passenger counts. Pick the cheapest way to scan the dates with the skill's table (FlixBus up to 14 dates in one run, the US intercity Actor in one run, Momondo's deal window, otherwise one run per date), give the estimate from the price table, say the Actors are paid Actors published by this plugin's author and billed to the user's Apify account, and wait for a yes before the first paid run. Then run, wait, read the rows and present the cheapest fare per day as a calendar table, with the fetched time, the note that prices are not a booking or a guarantee, and the Apify cost line. Never book or pay. If the route is missing, ask for it.
