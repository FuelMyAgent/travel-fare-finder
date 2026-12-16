---
description: "Find events on your travel dates, hikes and attractions at a destination, with times, prices and links"
argument-hint: "<destination> [dates] [interests such as live music, hiking, museums]"
---

Find things to do using the `activity-finder` skill from this plugin for: $ARGUMENTS

Work out the destination, the travel dates and the interests. Use Eventbrite for events on the dates (Google Events only as a fallback where Eventbrite has few), AllTrails for hikes and Tripadvisor for attractions, with the place, the date window and the cap in every input (Eventbrite `startUrls: []` and organizers off). Before the first paid run in this conversation, name the Actors, say they are paid Actors published by this plugin's author and billed to the user's Apify account, give the estimate from the price table and wait for a yes. Then run, wait, read the rows, keep events on the travel dates, and present the events by date, the trails and the attractions, with the fetched time, the note that nothing has been bought or booked, and the Apify cost line. If no destination was given, ask for it.
