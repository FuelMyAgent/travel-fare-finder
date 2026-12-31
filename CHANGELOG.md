# Changelog

## 1.0.4 (2026-12-31)

- Works with one shared Apify connector. In the Claude app (chat and Cowork) you add the FuelMyAgent connector once, `https://mcp.apify.com/?tools=call-actor,fetch-actor-details`, and sign in to Apify; on a Team or Enterprise plan an owner adds it once for the organization and each member presses Connect. That one connector serves every FuelMyAgent plugin, and Apify's own connector can stay on beside it. The README's set-up step says how. In Claude Code and the other apps nothing changes: the plugin brings its Apify server as before.
- Every skill has a new section, "How to start an Actor": it starts each Actor with the Actor's own tool where the plugin's server is connected, and otherwise with `call-actor` on any connected Apify connector. The texts no longer depend on one named server or on the plugin's Connectors tab.
- The skills tell your AI to use only this plugin's Actors: never to search the Apify Store for another Actor and never to run another publisher's Actor, even when a connector's own instructions say to search the Store first. When no connected tool can start an Actor, they give you the FuelMyAgent connector link.
- A run started with `call-actor` gets a spending limit (`maxTotalChargeUsd`): its estimate plus the price of two more results. With an Actor's own tool, the input fields that cap the work are always sent.
- When Apify refuses a spending limit below an Actor's lowest allowed one, the skill starts the run once more at that limit. A run that returned everything asked for is complete, even when it says it stopped at the maximum charge limit. The reason why a run's own usage figures are never quoted as its cost now holds for every account.
- Each run is started once. A skill reads a run that has started with `get-actor-run`, `get-dataset-items` and `get-key-value-store-record`, and never starts the Actor again to read, wait for or check it. Several inputs still mean several runs, and a failed run may be tried once more.
- Skill descriptions also match "use Apify" and "with Apify". 2 descriptions were shortened to make room; their trigger phrases, names and prices are unchanged.

## 1.0.3 (2026-12-28)

- SNCF: the start fee fell from USD 0.09 to USD 0.005 per run, on every Apify plan. Five connections now cost about USD 0.07 instead of USD 0.15, and a cheapest-day scan over 7 dates about USD 0.46 instead of USD 1.05. The price table, the estimates and the cost advice use the new fee.
- SNCF: the Actor's own limit of USD 0.25 per run now fits about 20 connections instead of 13, so the skills may ask for up to 20 in one run instead of 10. The default stays at 5.
- For a cheapest-day scan with one run per date, Italo is now the most expensive source (about USD 0.62 for 7 dates), not SNCF.
- Every other price was read again on Apify on 2026-12-28 and has not changed.

## 1.0.2 (2026-12-23)

- Every FuelMyAgent plugin now installs from one marketplace, `FuelMyAgent/fuelmyagent`. In Claude Code it takes one command: `claude plugin install travel-fare-finder --marketplace FuelMyAgent/fuelmyagent`. The README has the new steps for the Claude app (a link opens it with the marketplace filled in), Codex, GitHub Copilot CLI, Factory Droid and Augment too. A plugin installed as `travel-fare-finder@fuelmyagent-travel` keeps working and updating. To switch, first run `claude plugin marketplace remove fuelmyagent-travel`, which removes that copy, and then the new command. The server may ask you to sign in to Apify again.
- Corrected install commands in the README: Grok Build needs `--trust` and installs nothing without it, Qwen Code no longer asks you to pick the plugin from a list, and Factory Droid gets the marketplace name it knows. Hermes Agent now installs and enables the plugin with one command.
- The skills, commands and prices are unchanged.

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
