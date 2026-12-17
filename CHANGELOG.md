# Changelog

## 1.0.1 (2026-12-17)

- Contract fixes from a paid live smoke test that ran every Actor once with a result cap of 1 (19 of 20 returned rows with the fields the plugin reads).
- US intercity: departure and arrival times carry the local UTC offset; the contract said they had none. Its `sourceUrl` is an API endpoint and is never shown.
- Trenitalia: `fareOffers[]` key names are now listed (`service`, `offer`, `price`, `availableSeats`, `status`, `refundable`, `changeable`), and an `availableSeats` of 32767 (no seat limit, as on unreserved regional trains) is never shown as seats left. `searchedAt` is UTC.
- Tripadvisor `scrapedAt` is UTC. Deutsche Bahn `ticketOffers[].conditions` is a list of text lines. National Rail times are written with `Z` in winter.
- Hostelz: `priceText` can be null; the hostel table then says "not shown".
- Tabelog: `cuisine` is a list and English pages write budgets as "JPY 1,000 - JPY 1,999".
- SNCF: Apify refuses to start it when a caller sets its own run charge limit below USD 0.25.
- Google Flights: when it returns no fares on a route that clearly has flights, the fare skill says so and offers Momondo's published deals. In the smoke test it returned no fares on two busy US routes (an Actor problem, not fixed here).

## 1.0.0 (2026-12-17)

- First release under FuelMyAgent, wrapping 20 Apify Actors through Apify's hosted MCP server (`travel-data`).
- Fare comparison by train, bus and flight: Deutsche Bahn (Germany), SNCF (France), Trenitalia and Italo (Italy), National Rail (Great Britain), SJ (Sweden and SJ routes abroad), FlixBus, Greyhound and Megabus with Amtrak timetables (US), Google Flights and Momondo's published deals, with OurAirports for airport codes.
- Cheapest-day scans over a range of dates, using one-run date ranges on FlixBus, the US intercity Actor and Momondo, and per-date runs elsewhere.
- Stays (Hostelz hostels, Tripadvisor hotel ratings), restaurants (OpenTable, Tabelog, Tripadvisor), things to do (Eventbrite events, Google event listings, AllTrails trails, Tripadvisor attractions), EV charging along a road trip (Open Charge Map) and GDACS disaster alerts for the destination.
- Trip plans that combine the parts into one dated Markdown plan with a fares CSV.
- Eight skills (fare-compare, flexible-dates, stay-finder, restaurant-finder, activity-finder, ev-charging-check, trip-planner, travel-cost-estimate), seven commands (compare-fares, cheapest-day, stays, restaurants, things-to-do, ev-charging, plan-trip) and the trip-report-writer agent.
- Finds and compares only: never books, pays or enters personal details. Every fare and price shows when it was fetched and that it is not a booking or a guarantee. Reviews and organizer names are off by default and never shown.
- Every skill names the Actor as the plugin author's paid Actor, shows the estimate and waits for a yes before the first paid run in a conversation.
- Actor inputs, outputs and prices were read from the live Apify listings on 2026-12-17; no Actor was run through the plugin before release. Facebook events was reviewed and left out.
