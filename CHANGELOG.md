# FlightBrief: Daily Update · December 15, 2026

Today’s update adds more control over ACARS alert notifications.

## Quiet Hours
- Set a daily quiet-hours window with `/quiet-hours`, using your local time zone.
- Check or turn off your schedule with `/quiet-hours-status` and `/quiet-hours-off`.
- ACARS messages still appear in their channels during quiet hours; FlightBrief pauses your personal pings and resumes them when the window ends.

## Server Setup
- Custom `/announce` posts can now include an optional image URL shown as a picture inside the embed.
- Cross-server `/broadcast` announcements can also include an optional image in the embed.
- Slash-command registration now runs in the background, so Discord rate limits do not hold up the bot's gateway connection.
- Routine holding and diversion updates no longer become Emergency solely because they mention a hold or diversion destination. Clear distress, medical, fire, and failure wording still routes to Emergency.
- Previously delivered messages can move to their corrected category when they are still in the API's recent results and FlightBrief has their delivery record. The correction does not repeat alert pings.
- Run `/setup` to refresh the pinned Getting Started guide with the new commands.
- Added a **Report a Bug** button to the Getting Started panel. It opens a form for the issue, reproduction steps, and an optional Imgur screenshot link, then sends the report privately.
- Added support for separate one-off announcements across servers alongside changelog updates.
- The `#changelog` channel now has a pinned embed explaining what updates and announcements appear there.
- The old **Air Traffic Data** category is now called **FlightBrief Channels**, with `#changelog` at the top.
- The signup panel now has a **DM Command Guide** button. This keeps all commands available without exceeding Discord's combined embed-size limit. `/help` remains available in the server.
- Added a clickable link to the FlightBrief website in the Getting Started panel.
- Fixed `/setup` failing when the command and alert guides together exceeded Discord's 6,000-character embed limit.
- Shortened the alert-role descriptions to make the signup panel easier to scan.

## Automatic Updates
- FlightBrief checks this file at midnight Pacific time and shares it with every server when its contents have changed.
- If a server is temporarily unavailable, FlightBrief retries there without reposting to servers that already received the update.
- Daily changelogs are now published to GitHub, with a dated archive copy for each day. The current and dated copies stay in sync.

## Bot Activity
- FlightBrief now displays **Watching ACARS, VATSIM, and Aviation Weather** while it is online.

## ACARS Routing
- Expanded fallback routing for uncategorized messages across Emergency, Funny, Weather, Ride Reports, and Crew / Ops, using clear alert terms and operating phrases.
- Improved message context checks: emergency lighting and equipment troubleshooting, QRH/caution reports, and dispatch safety decisions route to Crew / Ops. Moderate turbulence shorthand such as `MOD FL290` routes to Ride Reports.
- Dangerous-goods notices and damaged or leaking cargo reports now route to Crew / Ops.
- Ballast-fuel allocation and usable-fuel planning messages route to Crew / Ops, even when the feed applies a weather tag.
- Invalid-weight notices, final weight checks, and returns to the gate/block route to Crew / Ops.
- Missing-arrival-fuel requests route to Crew / Ops, including messages asking for fuel through ACARS.
- Departure timing instructions such as “stand by, do not leave early” route to Crew / Ops.
- Feed-tagged `badpax` messages and passenger misconduct, including onboard smoking and police requests, now route to Crew / Ops instead of Funny.
- When a message is tagged as both Ride Reports and Weather, clear ride-condition wording now routes to Ride Reports.
- Clear playful crew thank-yous, such as `dey da bestest`, can route to Funny even when the feed labels them as Crew / Ops.
- Recognizes the obvious `STAR departure` on-time-push joke as Funny.
- Messages with a broad emergency/failure feed tag are checked against their full text before being marked as an emergency. An emergency-light reference alone does not trigger the Emergency route.
- If the feed adds or changes a message category after FlightBrief first posts it, FlightBrief moves the post to the correct channel, updates the embed, and alerts members opted in to the new category.
- Top Shelf remains reserved for messages the feed specifically curates. The ACARS Alerts guide now explains the categories and example terms, and inferred categories appear in message embeds.
- Red coats, violation cards, and violation wording now route to Crew / Ops.
- Added standalone LOL, haha, and related clear laughter wording to Funny fallback routing.
- Emergency embeds now use red so they stand out, whether the message is published or unpublished.
- When the feed combines its emergency-failure and WTF tags, non-emergency wording now routes to Funny instead of being marked as an emergency.
- If the API later changes a message's `isPublished` value, FlightBrief updates its existing embed and color instead of leaving the original status in place.

> **Bug Fix**
> Added recognition for `PANPAN` written as one word and medical distress signs such as an ill or fainting crew member, heartbeat issues, and medical diversions. These now route to Emergency instead of General ACARS.
> Suppress identical ACARS text repeated from different stations within one hour, so one message does not fill each server's channels with copies.

## Flight Watch
- Choose an update interval from 15 to 180 minutes with `/track`.
- Tracking DMs now include a **Stop Tracking This Flight** button. Clicking it stops only your updates for that aircraft. The button works from a DM and stays available in future updates.
- ADS-B report age now uses Discord's live relative timestamp, which counts up automatically.
- FlightBrief stops tracking after it sees the aircraft airborne and then receives two consecutive ADS-B reports showing it on the ground.
- Use `/my-tracks` to review your flights or `/untrack` to stop early.

> **Bug Fix**
> Fixed flight watches continuing without a clear ending notice after repeated checks found no matching ADS-B signal. FlightBrief now stops after two consecutive successful checks and explains that missing data does not confirm landing.