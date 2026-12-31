# Travel Fare Finder: Train, Bus & Flight Fares and Trip Plans

Compare train, bus and flight fares and plan trips from your AI agent. Ask for a route and a date and get the departures from the right operators side by side, with times, changes, the fare and its basis, seats where shown, a link to the operator, and the time each price was fetched. Find the cheapest day over a week or two, then add hostels and hotel ratings, restaurants, events on your dates, hikes and attractions, EV chargers along a road trip, and GDACS disaster alerts for the destination, all in one dated trip plan with a fares CSV. The plugin covers **six rail operators** (Deutsche Bahn, SNCF, Trenitalia, Italo, National Rail, SJ), **buses** on FlixBus, Greyhound and Megabus (with Amtrak timetables), **flights** on Google Flights and Momondo's published deals, and **Hostelz, Tripadvisor, OpenTable, Tabelog, Eventbrite, Google event listings, AllTrails, Open Charge Map and GDACS**.

It works in Claude (chat, Cowork and Claude Code) and installs as a native plugin in OpenAI Codex, Gemini CLI, GitHub Copilot, Grok, Cursor, Hermes Agent and OpenCode, with the skills usable in many more agents (see [Other AI agents](#other-ai-agents-codex-gemini-cli-copilot-and-more)). There are no developer accounts to set up. Searches run as pay-per-result Apify Actors on your own Apify account, and you only pay for results that come back plus a small start fee per run.

The Actors are published on Apify Store by the plugin's author (FuelMyAgent; the Store lists the publisher as Muhammad Afzal, user `muhammadafzal`), who is paid when they run. Before the first paid run in a conversation, the agent names the Actor, shows the estimated cost and waits for your yes. You can also check every operator and site by hand on its own pages, without Apify.

## Find and compare only: no booking

This plugin **finds and compares**. It never books, reserves, holds or pays for a ticket, seat, room, bed, table, event or charging session, never signs in to an operator, airline, booking or review site, and never enters or asks for names, birth dates, passport or ID numbers, email addresses, phone numbers, loyalty or railcard numbers, or card or bank details. Passengers are counts only. When you want to book, the agent gives you the operator's own link and you book there yourself.

Every fare, price or availability note it shows carries **when it was fetched** and a plain statement that the price is a snapshot from the operator's site, **not a booking or a guarantee**: fares change and sell out, so check the price on the operator's site before you buy.

## What you can ask

- "Train or bus from Berlin to Munich on 20 December, leaving in the morning?"
- "Cheapest way to get from London to Manchester next Friday, two adults, coming back Sunday."
- "Frecciarossa or Italo from Milan to Rome on 9 January?"
- "Compare the TGV with flights from Paris to Marseille on 3 February."
- "Stockholm to Gothenburg by train on 12 January, first class."
- "Greyhound or Megabus from New York to Boston next Saturday?"
- "Flights from SFO to Chicago on 15 January, non-stop only."
- "What's the cheapest day next week to take the FlixBus from Berlin to Prague?"
- "When is it cheapest to fly from New York to London in March?"
- "Hostels in Lisbon rated 8 or higher."
- "Italian restaurants in Chicago under $50." / "Ramen near Shibuya on Tabelog."
- "What's on in London this weekend?" / "Easy hikes in Zion National Park."
- "Fast CCS chargers between Denver and Salt Lake City."
- "Any disaster alerts for Japan before I fly next week?"
- "Plan a weekend in Munich from Berlin on 14 to 16 March, with hostels and events."
- "What would a cheapest-day scan on SNCF cost?"

The agent picks the operators that cover the route, runs them, waits for the results and shows one comparison, with the Apify cost worked out from the published prices. It says which operators were searched and which modes are not covered, so the cheapest fare it shows is the cheapest among those operators, not a claim about the whole market.

## Sources covered

Every source below is an Apify Actor published by FuelMyAgent under the `muhammadafzal` account. Prices are in [Pricing](#pricing).

**Trains** (`fare-compare`, `flexible-dates`)

| Country | Operator | Actor | What it adds |
|---|---|---|---|
| Germany | Deutsche Bahn | `deutsche-bahn-train-tickets-connections-scraper` | connections with legs, changes, fare offers and seat-load hints |
| France | SNCF Connect | `sncf-train-ticket-connection-scraper` | TGV INOUI, OUIGO, Intercités and TER, fares by class |
| Italy | Trenitalia | `trenitalia-train-ticket-connection-scraper` | Frecce, Intercity and Regionale, fare offers by class, return in the same run |
| Italy | Italo | `italo-scraper` | one row per train and class, with fare type |
| Great Britain | National Rail | `national-rail-train-ticket-connection-scraper` | every operator on the journey planner, cheapest fare and ticket name, return in the same run |
| Sweden (and SJ routes abroad, such as Oslo) | SJ | `sj-train-tickets-connections-scraper` | "from" prices and partner trains SJ sells |

**Buses** (`fare-compare`, `flexible-dates`)

| Need | Operator | Actor | What it adds |
|---|---|---|---|
| Buses in the FlixBus network | FlixBus | `flixbus-route-price-scraper` | fares with and without FlixBus's fee, seats left, up to 14 dates in one run |
| US intercity buses and trains | Greyhound and Megabus (fares), Amtrak (timetable only) | `us-intercity-rail-bus-scraper` | several providers and dates in one run |

**Flights and airports** (`fare-compare`, `flexible-dates`)

| Need | Source | Actor |
|---|---|---|
| Live flight search for a date (one-way, round trip, multi-city) | Google Flights | `google-flights-scraper-api` |
| Cheapest published deals on a route over a date window | Momondo | `momondo-flight-prices-scraper` |
| Airport codes when the user is unsure | OurAirports | `ourairports-global-airport-database-scraper` |

**Stays, food and things to do** (`stay-finder`, `restaurant-finder`, `activity-finder`)

| Need | Source | Actor |
|---|---|---|
| Hostels worldwide, with rating out of 10 and the price range shown | Hostelz | `hostelz-hostel-listings-scraper` |
| Hotel, restaurant and attraction ratings (rating, review count, star breakdown) | Tripadvisor | `tripadvisor-review-hospitality-leads` |
| Restaurants with ratings, cuisine and price band | OpenTable | `opentable-scraper` |
| Restaurants in Japan with lunch and dinner budgets and hours | Tabelog | `tabelog-japan-restaurant-scraper` |
| Events on your dates with times, venue and lowest ticket price | Eventbrite | `eventbrite-event-scraper` |
| Event listings where Eventbrite has few | Google event cards | `google-events` |
| Hikes and trails with length, elevation gain, difficulty and closures | AllTrails | `alltrails-scraper` |

**Road trips and alerts** (`ev-charging-check`, `trip-planner`)

| Need | Source | Actor |
|---|---|---|
| Public EV chargers near each stop, with connectors, power and status | Open Charge Map | `openchargemap-ev-station-scraper` |
| Earthquake, cyclone, flood, volcano, drought and wildfire alerts for the destination | GDACS | `gdacs-disaster-alerts-scraper` |

Not covered: trains in Spain, Portugal, the Netherlands, Belgium, Switzerland, Austria, Poland, Czechia, Norway (except SJ routes), Denmark, Japan, India and elsewhere; cross-border trains other than SJ's routes (the agent offers a small test run on the departure country's operator and says the coverage is not documented); Amtrak fares; ferries, car rental, taxis and ride hailing; hotel room prices and availability for dates; airline and low-cost carrier sites searched directly; visas, entry rules and government travel advice. Facebook events were considered and left out (its search takes no place or date and returns individual hosts' names). The agent says so instead of guessing.

## How to set it up

1. Install the plugin. In Claude Code (2.1.292 or newer), one command adds the FuelMyAgent marketplace and installs it:

   ```bash
   claude plugin install travel-fare-finder --marketplace FuelMyAgent/fuelmyagent
   ```

   On an older version, run `claude plugin marketplace add FuelMyAgent/fuelmyagent`, then `claude plugin install travel-fare-finder@fuelmyagent`. Claude Code downloads plugins with Git, so Git must be installed.

   If you installed the plugin earlier from this repository, remove that copy first so it does not load twice; the [changelog](CHANGELOG.md) has the command.

   In the Claude app (chat and Cowork), [open the plugin in Claude](https://claude.ai/customize/plugins/new?marketplace=FuelMyAgent%2Ffuelmyagent&plugin=travel-fare-finder). The **Add marketplace** window comes up with the address filled in: press **Sync**, then **Add** on the plugin. To do it by hand, open **Customize > Plugins**, choose **Add > Add marketplace > Add from a repository** and enter `FuelMyAgent/fuelmyagent`, then choose the plugin and press **Add**.
2. Connect Apify. In Claude Code the plugin brings its own **travel-data** server; connect it with `/mcp` as described below this list. In the Claude app (chat and Cowork), add the FuelMyAgent connector once: open **Customize > Connectors**, choose **Add custom connector**, name it `FuelMyAgent` and paste `https://mcp.apify.com/?tools=call-actor,fetch-actor-details`. On a Team or Enterprise plan, an owner adds it once for the organization in **Organization settings > Connectors**, and each member then presses **Connect**. That one connector serves every FuelMyAgent plugin, and Apify's own connector can stay on beside it. Both are Apify's official MCP server (`mcp.apify.com`): the plugin's server is limited to its 20 Actors. The FuelMyAgent connector has no such limit: it can start any Actor on Apify, and the plugin's skills tell your AI to use only FuelMyAgent's. A browser window opens for you to sign in or create a free Apify account. Free accounts include monthly usage credit, so you can try it without adding a card. Claude may note that the server is not a separately registered directory connector; that is expected, because it is Apify's hosted server rather than one FuelMyAgent runs. If the plugin's page in Claude shows an Apify connector under **Connectors**, its **Connect** button may lead to Apify's general connector, which cannot start these Actors: add the FuelMyAgent connector as described above.

   In the browser, click your account on the page **Sign in with Apify**, then **Allow access** on the next page. Both pages ask for full access to your Apify account. This access goes to your AI app, not to FuelMyAgent, and you can remove it at any time in Apify, under **Settings > API & Integrations**. With Claude Code, the second page has an orange notice that Apify has not verified the application. It is about Claude Code, not about this plugin.
3. Ask for fares, the cheapest day, stays, restaurants, things to do, chargers or a trip plan.

In Claude Code, connect the server with `/mcp`: choose **travel-data**, then **Authenticate**. Before the sign-in, `/mcp` can show "couldn't load tools" beside it; that is normal. `/travel-fare-finder:compare-fares Berlin to Munich on 20 December` runs a comparison directly.

## Other AI agents: Codex, Gemini CLI, Copilot and more

The skills and the **travel-data** server are the same in every app; only the manifest each app reads differs. Every app signs you in to Apify in the browser, and searches are billed to your own Apify account exactly as in Claude.

| App | Install | What loads |
|---|---|---|
| Claude (chat, Cowork, Claude Code) | [How to set it up](#how-to-set-it-up) | skills, commands, trip-report-writer agent, travel-data server |
| OpenAI Codex (CLI and app) | [OpenAI Codex](#openai-codex) | skills, travel-data server |
| Gemini CLI (and Qwen Code) | [Gemini CLI](#gemini-cli) | skills, commands, trip-report-writer subagent, travel-data server |
| GitHub Copilot CLI and VS Code | [GitHub Copilot](#github-copilot-cli-and-vs-code) | skills, commands, trip-report-writer agent, travel-data server |
| Grok Build | [Grok Build](#grok-build) | skills, commands, trip-report-writer agent, travel-data server |
| Cursor and Grok Bot | [Grok Bot and Cursor](#grok-bot-and-cursor) | skills, commands, trip-report-writer agent, travel-data server |
| Hermes Agent | [Hermes Agent](#hermes-agent) | skills, travel-data server |
| OpenCode | [OpenCode](#opencode) | skills, commands, trip-report-writer subagent, travel-data server |
| Antigravity, Kiro, Devin, Factory Droid, Augment, Junie, Mistral Vibe | [More agents](#more-agents) | skills and travel-data server, plus commands and agent where the app supports them |
| Any other agent with skills support | [More agents](#more-agents) | skills, plus the server URL added by hand |

Version 1.0.3 passes the plugin validators of Claude Code 2.1.358 and Hermes Agent 1.0.3. On 2026-12-23 the install commands for Claude Code, Codex, GitHub Copilot CLI, Grok Build and Qwen Code were run with version 1.0.2, and the plugin installed in each. They have not changed since. The commands for the other apps follow each app's published plugin format and were not run.

### OpenAI Codex

Needs Codex CLI 0.142 or newer (`codex update`). The Codex app uses the same settings, so the plugin appears there too.

```bash
codex plugin marketplace add FuelMyAgent/fuelmyagent
```

```bash
codex plugin add travel-fare-finder@fuelmyagent
```

```bash
codex mcp login travel-data
```

The last command opens Apify's sign-in page in your browser. You can also call a skill by name, for example `$fare-compare`. Codex loads the skills and the travel-data server, but not the commands or the trip-report-writer agent, so ask for a trip plan in plain words there.

### Gemini CLI

```bash
gemini extensions install https://github.com/FuelMyAgent/travel-fare-finder
```

When Gemini CLI first connects to the travel-data server it opens Apify's sign-in page in your browser; if it does not, run `/mcp auth travel-data` inside Gemini CLI. The extension adds the skills, the `/compare-fares`, `/cheapest-day`, `/stays`, `/restaurants`, `/things-to-do`, `/ev-charging` and `/plan-trip` commands and the trip-report-writer subagent. Update it later with `gemini extensions update travel-fare-finder`.

Qwen Code installs the same extension: `qwen extensions install FuelMyAgent/travel-fare-finder:travel-fare-finder`.

### GitHub Copilot CLI and VS Code

```bash
copilot plugin marketplace add FuelMyAgent/fuelmyagent
```

```bash
copilot plugin install travel-fare-finder@fuelmyagent
```

In a Copilot CLI session, run `/mcp auth travel-data` to sign in to Apify. The plugin adds the skills, the seven commands, the trip-report-writer agent and the travel-data server.

In VS Code, turn on the `chat.plugins.enabled` setting, run **Chat: Install Plugin from Source** from the Command Palette and enter `FuelMyAgent/travel-fare-finder`.

### Grok Build

```bash
grok plugin install FuelMyAgent/travel-fare-finder --trust
```

`--trust` confirms that you trust the plugin; without it, Grok installs nothing. Then open `/mcps`, select **travel-data** and press `i` to sign in to Apify.

### Grok Bot and Cursor

The plugin is not listed in their marketplaces yet. Once it is, add it from the marketplace and sign in to Apify when the travel-data server asks.

On grok.com you can use the Actors today without the skills: open Connectors, add a custom connector and paste the server URL below.

### Hermes Agent

Needs Hermes 0.21.6 or newer, which loads Agent Plugins packages (a root `plugin.json`).

```bash
hermes plugins install FuelMyAgent/travel-fare-finder --enable
```

The package declares the travel-data server, but Hermes signs in to a remote server only when your own configuration asks for it. Register the server under the same name with browser sign-in, so Hermes uses your Apify account for it. Run this in a terminal, not from a script, because Hermes starts the sign-in only when it can talk to you:

```bash
hermes mcp add travel-data --auth oauth --url "https://mcp.apify.com/?tools=muhammadafzal/deutsche-bahn-train-tickets-connections-scraper,muhammadafzal/sncf-train-ticket-connection-scraper,muhammadafzal/trenitalia-train-ticket-connection-scraper,muhammadafzal/italo-scraper,muhammadafzal/national-rail-train-ticket-connection-scraper,muhammadafzal/sj-train-tickets-connections-scraper,muhammadafzal/flixbus-route-price-scraper,muhammadafzal/us-intercity-rail-bus-scraper,muhammadafzal/google-flights-scraper-api,muhammadafzal/momondo-flight-prices-scraper,muhammadafzal/ourairports-global-airport-database-scraper,muhammadafzal/hostelz-hostel-listings-scraper,muhammadafzal/tripadvisor-review-hospitality-leads,muhammadafzal/opentable-scraper,muhammadafzal/tabelog-japan-restaurant-scraper,muhammadafzal/eventbrite-event-scraper,muhammadafzal/google-events,muhammadafzal/alltrails-scraper,muhammadafzal/openchargemap-ev-station-scraper,muhammadafzal/gdacs-disaster-alerts-scraper"
```

Hermes opens Apify's consent page in your browser. After you allow access it lists the server's tools (the 20 Actors plus the run, dataset and record tools); press Enter to enable them all. `hermes mcp test travel-data` confirms the connection, and `hermes mcp login travel-data` signs in again later if the access is ever revoked.

Every search is a paid Actor run on your Apify account, so the package marks the server `untrusted`: Hermes asks before each call and refuses them in unattended runs. Your own server entry replaces the package's entry, including that setting; add `trust: untrusted` under `mcp_servers.travel-data` in `~/.hermes/config.yaml` to keep the prompts.

To install only one skill instead of the whole package: `hermes skills install FuelMyAgent/travel-fare-finder/skills/fare-compare`. The travel-data server still has to be added as above, and the other skills' reference files that this skill reads (for example `../stay-finder/references/stay-contracts.md`) are then missing, so install the whole package when you can.

### OpenCode

OpenCode has no plugin bundle, so the skills, the server and the extras are added separately:

```bash
npx skills add FuelMyAgent/travel-fare-finder -a opencode -g
```

```bash
opencode mcp add travel-data --url "https://mcp.apify.com/?tools=muhammadafzal/deutsche-bahn-train-tickets-connections-scraper,muhammadafzal/sncf-train-ticket-connection-scraper,muhammadafzal/trenitalia-train-ticket-connection-scraper,muhammadafzal/italo-scraper,muhammadafzal/national-rail-train-ticket-connection-scraper,muhammadafzal/sj-train-tickets-connections-scraper,muhammadafzal/flixbus-route-price-scraper,muhammadafzal/us-intercity-rail-bus-scraper,muhammadafzal/google-flights-scraper-api,muhammadafzal/momondo-flight-prices-scraper,muhammadafzal/ourairports-global-airport-database-scraper,muhammadafzal/hostelz-hostel-listings-scraper,muhammadafzal/tripadvisor-review-hospitality-leads,muhammadafzal/opentable-scraper,muhammadafzal/tabelog-japan-restaurant-scraper,muhammadafzal/eventbrite-event-scraper,muhammadafzal/google-events,muhammadafzal/alltrails-scraper,muhammadafzal/openchargemap-ev-station-scraper,muhammadafzal/gdacs-disaster-alerts-scraper"
```

```bash
opencode mcp auth travel-data
```

For the commands and the trip-report-writer subagent, copy the `opencode/commands` and `opencode/agents` folders of this repository into `~/.config/opencode/`.

### More agents

| App | How to install |
|---|---|
| Google Antigravity | `agy plugin install https://github.com/FuelMyAgent/travel-fare-finder` |
| Kiro | Powers panel, **Add Custom Power**, **Import power from GitHub**, then `https://github.com/FuelMyAgent/travel-fare-finder` |
| Devin (formerly Windsurf) | `devin plugins install FuelMyAgent/travel-fare-finder` |
| Factory Droid | `droid plugin marketplace add FuelMyAgent/fuelmyagent`, then `droid plugin install travel-fare-finder@fuelmyagent --scope user` |
| Augment (Auggie CLI) | `auggie plugin marketplace add FuelMyAgent/fuelmyagent`, then enable the plugin in `/plugins` |
| JetBrains Junie CLI | `/extensions marketplace add FuelMyAgent/travel-fare-finder`, then `/extensions install travel-fare-finder` |
| Mistral Vibe | clone this repository into `~/.vibe/plugins/travel-fare-finder`, run `/reload-plugins`, then `/mcp login travel-data` |
| Cline, Kilo Code, Amp, Goose and other agents that read Agent Skills | `npx skills add FuelMyAgent/travel-fare-finder` installs the skills; then add the server URL below as a remote MCP server with OAuth in that app |

### Server URL

Any MCP client can use the Actors directly by adding this URL as a remote (streamable HTTP) server with OAuth:

```
https://mcp.apify.com/?tools=muhammadafzal/deutsche-bahn-train-tickets-connections-scraper,muhammadafzal/sncf-train-ticket-connection-scraper,muhammadafzal/trenitalia-train-ticket-connection-scraper,muhammadafzal/italo-scraper,muhammadafzal/national-rail-train-ticket-connection-scraper,muhammadafzal/sj-train-tickets-connections-scraper,muhammadafzal/flixbus-route-price-scraper,muhammadafzal/us-intercity-rail-bus-scraper,muhammadafzal/google-flights-scraper-api,muhammadafzal/momondo-flight-prices-scraper,muhammadafzal/ourairports-global-airport-database-scraper,muhammadafzal/hostelz-hostel-listings-scraper,muhammadafzal/tripadvisor-review-hospitality-leads,muhammadafzal/opentable-scraper,muhammadafzal/tabelog-japan-restaurant-scraper,muhammadafzal/eventbrite-event-scraper,muhammadafzal/google-events,muhammadafzal/alltrails-scraper,muhammadafzal/openchargemap-ev-station-scraper,muhammadafzal/gdacs-disaster-alerts-scraper
```

## Pricing

The plugin itself is free. Each result is billed by Apify on your account at the Actor's pay-per-event price, plus a start fee per run (none for Open Charge Map). Prices below are the Apify Store prices on the FREE tier as of 2026-12-28; paid Apify plans pay the same or less (on the top tiers, about 20 to 30 percent less per result for most Actors, half for Deutsche Bahn, 60 percent less for Trenitalia and SJ, two thirds less for the US intercity Actor and 80 percent less for National Rail). A search that finds nothing normally charges only the start fee.

| Source | Actor | Per result | Per run start | Example |
|---|---|---|---|---|
| Deutsche Bahn | `deutsche-bahn-train-tickets-connections-scraper` | USD 0.004 | USD 0.005 | 10 connections: about USD 0.05 |
| SNCF | `sncf-train-ticket-connection-scraper` | USD 0.012 | USD 0.005 | 5 connections: about USD 0.07 |
| Trenitalia | `trenitalia-train-ticket-connection-scraper` | USD 0.005 | USD 0.005 | 10 connections: about USD 0.06 |
| Italo | `italo-scraper` | USD 0.004 per train and class | USD 0.049 | 10 fare rows: about USD 0.09 |
| National Rail | `national-rail-train-ticket-connection-scraper` | USD 0.005 | USD 0.005 | 10 connections: about USD 0.06 |
| SJ | `sj-train-tickets-connections-scraper` | USD 0.005 | USD 0.005 | 10 connections: about USD 0.06 |
| FlixBus | `flixbus-route-price-scraper` | USD 0.0065 | USD 0.0005 | 10 trips: about USD 0.07 |
| Greyhound, Megabus, Amtrak times | `us-intercity-rail-bus-scraper` | USD 0.003 | USD 0.10 | 20 trips: about USD 0.16 |
| Google Flights | `google-flights-scraper-api` | USD 0.01 | USD 0.006 | 10 fares: about USD 0.11 |
| Momondo | `momondo-flight-prices-scraper` | USD 0.01 | USD 0.008 | 10 deals: about USD 0.11 |
| OurAirports | `ourairports-global-airport-database-scraper` | USD 0.002 | USD 0.006 | 5 airports: about USD 0.02 |
| Hostelz | `hostelz-hostel-listings-scraper` | USD 0.0175 | USD 0.006 | 10 hostels: about USD 0.18 |
| Tripadvisor | `tripadvisor-review-hospitality-leads` | USD 0.004 | USD 0.0145 | 10 listings: about USD 0.05 |
| OpenTable | `opentable-scraper` | USD 0.01 (each review USD 0.003 more) | USD 0.00005 | 10 restaurants: about USD 0.10 |
| Tabelog | `tabelog-japan-restaurant-scraper` | USD 0.01 | USD 0.006 | 10 restaurants: about USD 0.11 |
| Eventbrite | `eventbrite-event-scraper` | USD 0.0028 | USD 0.006 | 20 events: about USD 0.06 |
| Google event cards | `google-events` | USD 0.005 | USD 0.006 | 10 events: about USD 0.06 |
| AllTrails | `alltrails-scraper` | USD 0.015 | USD 0.005 | 5 trails: about USD 0.08 |
| Open Charge Map | `openchargemap-ev-station-scraper` | USD 0.001 | none | 20 stations: about USD 0.02 |
| GDACS | `gdacs-disaster-alerts-scraper` | USD 0.01 | USD 0.006 | up to 5 alerts: at most about USD 0.06 |

A route compared on three modes (for example Deutsche Bahn, FlixBus and Google Flights at 10 options each) costs about USD 0.22. A cheapest-day scan over 7 dates costs about USD 0.18 to 0.62, depending on the operator (SNCF about USD 0.46 at 5 connections a day; FlixBus covers the 7 dates in one run for about USD 0.46 at 10 trips a day). A full trip plan with fares there and back on three modes, 10 hostels, 10 restaurants, 20 events, 5 trails and the alerts costs about USD 0.90. Before the first paid run in a conversation, and again before anything estimated above USD 0.50, the agent tells you the estimate and waits for your yes. Ask "what will this cost" to get an estimate without running anything.

## Data and privacy

- Your request (a route, dates, passenger counts, a place, an interest) is sent to Apify's hosted MCP server (`mcp.apify.com`), which runs the Actor on your Apify account. The Actors read public pages and APIs of the operators and sites listed in [Sources covered](#sources-covered). No Actor signs in to an account, and the plugin never sends names, contact, passport or payment details anywhere.
- Results are stored in your Apify account's datasets for your plan's retention period, where you can download them as CSV, Excel or JSON. The plugin stores nothing itself and sends nothing to any other service. The `/plan-trip` command and the `trip-report-writer` agent write the trip plan and fares CSV only to your working folder.
- **Prices are snapshots.** Every fare and price shows when it was fetched and is not a booking or a guarantee. Momondo rows are deals Momondo had already published, Hostelz prices are ranges without dates, and OpenTable, Tabelog and Eventbrite return no live availability.
- **People in the data.** Tripadvisor returns the newest reviews with reviewer display names unless turned off, OpenTable reviews carry diner names, initials and locations, OpenTable profiles can name the chef, and Eventbrite returns organizer names. The skills turn Tripadvisor and OpenTable reviews off by default and Eventbrite organizers off always, and never show reviewer, organizer or staff names; when you ask what reviewers say, they summarize a few reviews without names. Fields an Actor returns still land in the run's dataset in your Apify account. The plugin does not look up or track people.
- **Safety information.** GDACS alerts are what GDACS publishes; they are not official warnings, forecasts or travel advice. Open Charge Map is a crowd-sourced registry without live availability. Check official travel advice, local authorities and the charging network's own app.
- Listings, fares, reviews and event details belong to the sites that publish them: use them for your own trip planning.
- You authorize Apify through OAuth in your app's connector or MCP settings. The plugin itself holds no Apify account details.
- Questions and requests: https://github.com/FuelMyAgent/travel-fare-finder/issues

## Frequently asked questions

**Is this an official tool of these operators or sites?** No. The plugin and the Actors are independent and not affiliated with Deutsche Bahn, SNCF, Trenitalia, Italo, National Rail, SJ, FlixBus, Greyhound, Megabus, Amtrak, Google, Momondo, OurAirports, Hostelz, Tripadvisor, OpenTable, Tabelog, Eventbrite, AllTrails, Open Charge Map, GDACS, or with Apify.

**Can it book the ticket for me?** No. It finds and compares only. It gives you the operator's link, and you book and pay there yourself.

**Why is the price different on the operator's site?** Fares change and sell out, and some sources show a "from" price or a price before fees. The agent shows when each price was fetched and its basis; the operator's site is always the final word.

**Does it cover Eurostar, Spain or Switzerland?** Not with a dedicated source. See [Sources covered](#sources-covered); for those routes the agent compares FlixBus and flights and says that rail is not covered.

**Why no Amtrak fares?** The US intercity Actor returns Amtrak timetables without fares. Greyhound and Megabus come with fares.

**Why no hotel prices for my dates?** None of the sources returns room prices for dates. Hostelz shows the price range on its pages, Tripadvisor shows ratings and a price level; check prices on the property's or a booking site's own page.

**Do I need API keys?** No. Apify signs you in through your browser, and the Actors need no other keys. The plugin never sends an Open Charge Map key.

## Skills and commands in this plugin

- **fare-compare**: train, bus and flight fares for a route and date across the operators that cover it, in one table with the fare basis and fetched time.
- **flexible-dates**: the cheapest day to travel over a range of dates, as a calendar.
- **stay-finder**: hostels from Hostelz and hotel ratings from Tripadvisor.
- **restaurant-finder**: restaurants from OpenTable, Tabelog (Japan) and Tripadvisor.
- **activity-finder**: Eventbrite events on your dates, Google event listings as a fallback, AllTrails hikes and Tripadvisor attractions.
- **ev-charging-check**: public EV chargers near each stop of a road trip from Open Charge Map.
- **trip-planner**: fares there and back, stays, food, things to do, charging and GDACS alerts in one dated plan with a fares CSV.
- **travel-cost-estimate**: the Apify cost of any of the above before running it.
- **/travel-fare-finder:compare-fares**, **/travel-fare-finder:cheapest-day**, **/travel-fare-finder:stays**, **/travel-fare-finder:restaurants**, **/travel-fare-finder:things-to-do**, **/travel-fare-finder:ev-charging** and **/travel-fare-finder:plan-trip** commands (Claude Code, Cowork, Gemini CLI, Copilot, Grok Build, OpenCode; without the prefix outside Claude).
- **trip-report-writer** agent (Claude Code, Cowork, Gemini CLI, Copilot, Grok Build, OpenCode): unattended trip plans and fare reports within the budget you approve (USD 3 by default, never above USD 10 without an explicit budget), with a Markdown report and a fares CSV on disk.

Codex and Hermes Agent load the skills and the travel-data server only; there, ask for a trip plan in plain words. In Codex the skills can also be called by name, for example `$fare-compare`.

## Source and support

Source: https://github.com/FuelMyAgent/travel-fare-finder. Changes in each version: [CHANGELOG.md](CHANGELOG.md). Issues and feature requests: https://github.com/FuelMyAgent/travel-fare-finder/issues. The Actors are published on Apify Store under the `muhammadafzal` account.

Last verified: 2026-12-28 for prices and 2026-12-17 for everything else. On 2026-12-28 every price was read again from the live Apify listings, and only SNCF's start fee had changed, from USD 0.09 to USD 0.005 per run. On 2026-12-17 every Actor's input schema, output fields and price were read from its live Apify listing (and, where the listing returned only a README summary, from the Actor's full public README and build schema on the Apify API). Version 1.0.1 adds a paid live smoke test, also on 2026-12-17: every Actor was run once, with the input its contract describes and a result cap of 1, on busy routes and cities for mid-January 2027. 19 of the 20 returned a row with the fields the plugin reads (Tabelog on a second try, after its first run met a challenge page). Google Flights returned no fares on two busy US routes (JFK to LAX, SFO to ORD), so until that Actor is fixed the flight column can be empty; the fare skill then offers Momondo's published deals. Only one row per Actor was checked, and no other station name, URL form or route was checked on the operators' own sites. Known gaps from that reading: Hostelz does not say whether its price range is per bed or per room; Tabelog's rating scale is not documented, and Tabelog search URLs need Tabelog's own area codes; Google event cards have no time zone and an inferred year; Open Charge Map rows have no fetched-at field (the run's finish time is used) and its operator, connector and status ID lists are not in the schema; what Hostelz and Open Charge Map do when no place is given is not documented; Italo's start fee is about USD 0.05 per run, so a scan over dates costs more than its per-row price suggests. Facebook events (`facebook-events-scraper`) was reviewed and left out. Version 1.0.3 passes the plugin validators of Claude Code 2.1.358 and Hermes Agent 1.0.3.
