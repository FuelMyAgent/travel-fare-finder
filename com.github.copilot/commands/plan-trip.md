---
description: "Plan a trip - fares there and back, stays, restaurants, events, EV charging and disaster alerts - in one dated plan with a fares CSV"
argument-hint: "<origin> to <destination> <dates> [passengers] [parts to include] [budget in USD]"
---

Plan a trip using the `trip-planner` skill from this plugin for: $ARGUMENTS

Work out the origin, destination, dates, passenger counts, how the user travels and which parts they want (default: fares there and back, stays, restaurants, events and GDACS alerts; trails and EV charging when relevant). Show the run plan as a table (part, Actor, input in short, rows, runs, estimated cost) with the total, say that the Actors are paid Actors published by this plugin's author and billed to the user's Apify account, and wait for a yes; never exceed the budget the user gives. After the runs finish, write `trip-<destination>-<YYYY-MM-DD>.md` and `fares-<origin>-<destination>-<YYYY-MM-DD>.csv` in the working folder when a file is wanted, or answer in chat, with the fetched times, the note that prices are snapshots and nothing has been booked or paid for, and the Apify cost line. Never book or pay, and never ask for names, passport or payment details. For an unattended or scheduled plan, hand the approved plan and budget to the `trip-report-writer` agent.
