---
description: "Compare train, bus and flight fares for a route and date, with times, changes, fare basis and when each price was fetched"
argument-hint: "<origin> to <destination> on <date> [time window] [passengers] [return <date>]"
---

Compare fares using the `fare-compare` skill from this plugin for: $ARGUMENTS

Work out the origin, destination, date, time window, passenger counts and whether it is a return trip. Choose the operators with the skill's routing file (national rail operators, FlixBus, US intercity buses, Google Flights) and say which modes are not covered. Send the stations, the date, a time, the passenger counts and the cap in every input. Before the first paid run in this conversation, name the Actors, say they are paid Actors published by this plugin's author and billed to the user's Apify account, give the estimate from the price table and wait for a yes. Then run, wait for every run to finish, read the datasets, and present the cheapest-by-mode table and the options table with each fare's basis, the fetched time, the note that prices are not a booking or a guarantee, and the Apify cost line. Never book or pay, and never ask for names or payment details. If the origin, destination or date is missing, ask for it.
