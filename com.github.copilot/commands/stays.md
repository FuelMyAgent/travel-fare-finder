---
description: "Find hostels and hotel ratings at a destination, with rating, review count, price range shown and link"
argument-hint: "<destination> [hostels | hotels] [filters such as rating 8+, near the old town] [count]"
---

Find places to stay using the `stay-finder` skill from this plugin for: $ARGUMENTS

Work out the destination, the kind of stay (hostels from Hostelz, hotel ratings from Tripadvisor, or both), the filters and the count (default 10). Always send the place and the cap; for Tripadvisor name the place after "in" and turn reviews off. Before the first paid run in this conversation, name the Actor, say it is a paid Actor published by this plugin's author and billed to the user's Apify account, give the estimate from the price table and wait for a yes. Then run, wait, read the rows, and present the tables with ratings and review counts, the fetched time, the note that the listings show no prices for the user's dates and nothing has been booked, and the Apify cost line. If no destination was given, ask for it.
