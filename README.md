# FlightBrief

FlightBrief brings aviation messages, weather, live aircraft activity, and VATSIM network information into Discord.

## What FlightBrief offers

- **ACARS alerts:** See published and unpublished messages, organized into alert categories such as Emergency, Crew / Ops, Ride Reports, Weather, Funny, and Top Shelf.
- **Alert preferences:** Choose which categories to follow. Quiet Hours can pause personal alert pings while messages remain visible in their channels.
- **Aviation weather:** Look up METARs, TAFs, and other available aviation weather products.
- **Live aircraft activity:** View aircraft near a location, likely arrivals, and likely departures. These results depend on aircraft broadcasts and receiver coverage.
- **Flight watch:** Request private updates for a flight and stop the watch at any time.
- **VATSIM status:** Browse online controllers and ATIS positions by facility type, search, and page through results.
- **Server tools:** Create radio-style announcements, check Zulu time, and turn short text into ASCII art.

## Get started

1. Add FlightBrief to your Discord server using its application install link.
2. Ask a server administrator to run `/setup`.
3. Use the alert buttons in **FlightBrief Getting Started** to choose the alerts you want.
4. Run `/help` for the command guide. Use `/quiet-hours` to set a personal alert pause schedule.

Server administrators can use `/acars-channel` to choose the general ACARS destination and `/acars-category-channel` to choose a destination for a specific category. Custom announcement access can be assigned to server roles with `/announce-access`.

## Commands

| Command | What it does |
| --- | --- |
| `/help` | Show the command guide. |
| `/setup` | Create or refresh FlightBrief channels, alert roles, and the Getting Started panel. |
| `/metar` and `/taf` | Get current airport weather observations and forecasts. |
| `/awc-data` | Browse available aviation weather and airport information products. |
| `/overhead` | View aircraft reported near a US ZIP code or Canadian postal code. |
| `/arrivals` and `/departures` | View likely inbound and outbound aircraft near an airport. |
| `/track`, `/my-tracks`, `/untrack` | Start, review, or stop a private flight watch. |
| `/vatsim` | Browse live VATSIM controller and ATIS positions. |
| `/quiet-hours`, `/quiet-hours-status`, `/quiet-hours-off` | Set, check, or disable personal quiet hours. |
| `/announce` and `/announce-access` | Send custom server announcements and manage who can use them. |
| `/zulu-time` | Show the current time in UTC, also known as Zulu time. |
| `/ascii` | Turn short text into large ASCII lettering. |

## Important information

FlightBrief presents aviation information for awareness and community use. ACARS messages may be delayed or redacted. Aircraft coverage can be incomplete, and arrival or departure results are estimates from observed aircraft positions. Do not use FlightBrief for navigation, dispatch decisions, or real-world flight operations.

## Policies

- [Privacy Policy](https://devdesired.github.io/flightbrief/privacy.html)
- [Terms of Service](https://devdesired.github.io/flightbrief/terms.html)

## Updates

See [`CHANGELOG.md`](CHANGELOG.md) for the latest update and the [`changelogs`](changelogs/) folder for dated daily archives.

© DevDesired 2026
