---
name: travel-watches
description: Manage Seatchirp flight price watches and hotel price watches — watch one-way fares on an airport route or a specific flight, watch nightly prices at a named hotel or across a city or area for fixed or flexible dates, and list, inspect, change, resume or stop (pause) those watches. Use when the user mentions Seatchirp together with flights, airfare, hotels or stays, or asks to be alerted when a flight or hotel price drops under a limit.
---

# Seatchirp flight and hotel watches

Seatchirp watches one-way flight fares and hotel nightly prices and emails the
user when a result matches their watch. The `seatchirp` MCP server in this plugin
acts only on the connected user's own Seatchirp account. The first time a tool
runs, Claude asks the user to sign in to Seatchirp and approve the connection.

**This plugin creates price watches. It never books flights or hotels.** Never
say a ticket was bought, a seat or room was held, or a reservation was made, and
never ask for card or payment details. If the user wants to book, explain that
Seatchirp sends an email when a price matches and they book it themselves.

Restaurant alerts are covered by the `restaurant-alerts` skill. `get_account`
works for both.

## Tools

| Tool | Use it to |
| --- | --- |
| `get_account` | Check the connected account, its timezone and current time, and whether its subscription allows creating or resuming watches. |
| `list_flight_watches` | List the user's flight watches. Optional `status`: `active` or `paused`. Keep following `next_cursor` until it is null. |
| `get_flight_watch` | Read one flight watch's saved settings and latest scan. |
| `create_flight_watch` | Create a one-way flight price watch. |
| `update_flight_watch` | Change a flight watch, or resume a paused one with `changes: {"status": "active"}`. |
| `pause_flight_watch` | Stop monitoring a flight watch. The watch is kept, not deleted. |
| `find_hotels` | Look up a named hotel. Returns matching properties, each with a `hotel_selection_id`. |
| `list_hotel_watches` | List the user's hotel watches. Optional `status`: `active` or `paused`. Keep following `next_cursor` until it is null. |
| `get_hotel_watch` | Read one hotel watch's saved settings and latest scan. |
| `create_hotel_watch` | Create a named-hotel or area price watch. |
| `update_hotel_watch` | Change a hotel watch, or resume a paused one with `changes: {"status": "active"}`. |
| `pause_hotel_watch` | Stop monitoring a hotel watch. The watch is kept, not deleted. |

If a travel tool isn't available, or a call returns `travel_unavailable`,
flight and hotel watches aren't enabled for this account yet. Say so, and don't
try to imitate a travel watch with restaurant tools.

## Dates

All travel dates are absolute local `YYYY-MM-DD` dates. Resolve "tomorrow",
"next Friday" or "30 days from today" from the current date `get_account`
returns, and state the exact dates you used. Dates can't be in the past or more
than 330 days ahead. If the user gives only a month or "sometime next month",
ask for exact dates.

## Creating a flight watch

1. **Get every required detail.** You need the departure and arrival airports,
   one or more departure dates (up to 10), the cabin (`economy`,
   `premium_economy`, `business` or `first`) and a price cap in whole US dollars.
   Ask for anything that's missing. Don't guess a cabin or a price cap.
2. **Use exact airports.** `origin` and `destination` are three-letter IATA
   codes. If the user names a city with more than one major airport ("New York",
   "London", "Chicago"), ask which airport they want. Don't pick one for them.
3. **Choose the mode.** Use `mode: "route"` for any flight between the two
   airports. Use `mode: "flight"` only when the user names a specific flight,
   and pass it as `flight` (airline code plus number, such as `UA123`), still
   with `origin` and `destination`.
4. **Optional settings.** `adults` is 1–9 (default 1). `nonstop_only` defaults
   to `true`; set it to `false` only if the user accepts connections. Add a
   short `label` such as "JFK–LAX Jan 12".
5. **Create it** with `create_flight_watch` and a new `idempotency_key`. Each
   watch is one-way. For a round trip, create a second watch for the return.
   Don't ask for an extra confirmation when the request is already clear.
6. **Confirm what was saved:** the watch ID, airports, exact dates, cabin,
   adults, nonstop setting, price cap and status. Remind the user it is a price
   alert, not a booking.

## Creating a hotel watch

1. **Choose the mode.**
   - **A named hotel** (`mode: "hotel"`): call `find_hotels` with the hotel name
     and city. If more than one property could be the one the user means, ask
     which one. If none match, say so; don't substitute another hotel. Pass the
     chosen match's `hotel_selection_id`. Selection IDs expire after about 15
     minutes; if you get `hotel_selection_expired`, look the hotel up again.
     Never invent a selection ID.
   - **A city or area** (`mode: "area"`): pass the place as `location`. Area
     watches require `max_nightly_usd`.
2. **Choose the dates.**
   - **Fixed** (`stay_type: "fixed"`): `check_in` and `check_out`, at most 30
     nights.
   - **Flexible** (`stay_type: "flexible"`): `window_start`, `window_end` (at
     most 30 days apart) and `nights` (1–14), which must fit inside the window.
     Use this when the user says something like "any 3 nights in March".
3. **Get the remaining details.** `adults` (1–12) is required. Ask for it if
   it's missing. Optional: `max_nightly_usd` (whole US dollars; required for
   area watches), `min_stars` (1–5), `min_rating` (`3.5`, `4` or `4.5`) and a
   short `label`. Ask for an area watch's nightly cap rather than guessing one.
4. **Create it** with `create_hotel_watch` and a new `idempotency_key`.
5. **Confirm what was saved:** the watch ID, the property or area, the exact
   dates or window and nights, adults, any price, star or rating filters, and
   status. Remind the user it is a price alert, not a booking.

## Changing, resuming or stopping a watch

1. **Identify the watch.** Call `list_flight_watches` or `list_hotel_watches`
   and follow every `next_cursor`. If more than one watch could match, ask which
   one. Never pick one yourself.
2. **Read it.** Call `get_flight_watch` or `get_hotel_watch` before you change
   anything.
3. **Change only what the user asked for.** In `update_flight_watch` or
   `update_hotel_watch`, pass `watch_id` and send only the changed fields in
   `changes`. Every other setting is kept.
   - To resume a paused watch, use `changes: {"status": "active"}`. Paused
     watches whose dates have passed can't be resumed; ask for new dates.
   - If the user says "stop", "end", "cancel" or "turn off", use
     `pause_flight_watch` or `pause_hotel_watch`. Nothing can be deleted
     through this plugin, and pausing doesn't cancel any travel. Tell the user
     the watch is paused and still saved.
   - If the request doesn't say what to change, ask before calling any write
     tool.
4. **Confirm** the watch's ID and its new settings or status.

## Idempotency keys

Every write (`create_flight_watch`, `update_flight_watch`, `pause_flight_watch`,
`create_hotel_watch`, `update_hotel_watch`, `pause_hotel_watch`) needs an
`idempotency_key` of 8–128 characters. Generate a new one for each new request,
for example `claude-` followed by a random UUID. If a call times out or fails
partway and you retry the **same** request, reuse the **same** key with the same
arguments, so the watch isn't created or changed twice.

## Accounts, subscriptions and errors

- These tools can only see the account the user signed in with. You can't use an
  email address or another person's details to reach someone else's watches.
  Never ask for anyone's password.
- Creating or resuming a watch needs an active Seatchirp subscription. Any
  account can list, inspect and pause watches. If a write fails because the
  subscription isn't eligible, tell the user and give them the `account_url`
  from `get_account`. Don't offer to buy, upgrade or change billing.
- `insufficient_scope` means the user needs to reconnect Seatchirp and grant all
  the requested permissions, including travel.
- `validation_error` usually means a field is wrong or missing. Fix it from the
  user's request or ask them. Don't retry with guessed values.
- `watch_conflict` means the watch changed since you read it. Read it again
  before retrying.
- `lookup_unavailable` means hotel lookup is temporarily down. Try once more
  later, or offer an area watch instead.
- Users can disconnect Claude at any time under **Account → Connected apps** on
  seatchirp.com.
