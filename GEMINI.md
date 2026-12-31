# Travel Fare Finder: Train, Bus & Flight Fares and Trip Plans

This extension compares travel fares and plans trips with FuelMyAgent's Actors on Apify: train fares and timetables from Deutsche Bahn, SNCF, Trenitalia, Italo, National Rail and SJ; FlixBus, Greyhound and Megabus buses (with Amtrak times); Google Flights and Momondo deals; Hostelz hostels and Tripadvisor ratings; OpenTable and Tabelog restaurants; Eventbrite and Google event listings; AllTrails trails; Open Charge Map EV chargers; and GDACS disaster alerts. The full instructions live in the extension's skills. The extension brings the `travel-data` MCP server, which gives each Actor its own tool; another connected Apify server that offers `call-actor` works too, as each skill's "How to start an Actor" section says. Activate the matching skill before you start any Actor:

- `fare-compare`: train, bus and flight fares for a route and date across the operators that cover it.
- `flexible-dates`: the cheapest day to travel over a range of dates.
- `stay-finder`: hostels and hotel ratings at a destination.
- `restaurant-finder`: restaurants from OpenTable, Tabelog (Japan) and Tripadvisor.
- `activity-finder`: events on the travel dates, hikes and attractions.
- `ev-charging-check`: public EV chargers near each stop of a road trip.
- `trip-planner`: fares, stays, food, things to do, charging and alerts in one dated plan.
- `travel-cost-estimate`: the Apify cost of any of the above before running it.

The extension finds and compares only. Never book, reserve or pay for anything, never sign in to an operator or booking site, and never enter or ask for names, birth dates, passport, contact, loyalty or payment details; passengers are counts only. Every fare or price shown carries the time it was fetched and the note that it is a snapshot, not a booking or a guarantee. Never show reviewer, organizer or staff names.

Every Actor run, through its own tool or `call-actor`, is a paid run on the user's own Apify account, and the Actors are published by this extension's author. Before the first paid run in a conversation, name the Actor, say it is the author's paid Actor, give the estimate from the skill's price table and wait for the user's yes; a request for fares is not a yes. Always send the origin and destination (or place), the date, a time where the Actor takes one, and the result cap, because almost every Actor's defaults are billed sample searches. Wait for each run to finish, never quote a cost from a run's usage figures, and never invent a fare, departure or listing.

If the travel-data tools are missing, the server is not signed in yet: ask the user to run `/mcp auth travel-data` and approve Apify's sign-in page in the browser.

Commands: `/compare-fares`, `/cheapest-day`, `/stays`, `/restaurants`, `/things-to-do`, `/ev-charging`, `/plan-trip`. Subagent for unattended trip plans and fare reports that leave files on disk: `trip-report-writer`.
