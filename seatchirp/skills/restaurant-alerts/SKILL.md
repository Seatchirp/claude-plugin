---
name: restaurant-alerts
description: Manage Seatchirp restaurant availability alerts — find supported restaurants, create an alert for a party size, dates and dinner window, list or inspect saved searches, change them, resume them, or stop (pause) them. Use when the user mentions Seatchirp, wants to be notified when a restaurant table opens up, or asks to watch, track, change, stop or cancel a restaurant reservation alert.
---

# Seatchirp restaurant alerts

Seatchirp watches supported restaurants and emails the user when a table that
matches their alert opens up. The `seatchirp` MCP server in this plugin acts only
on the connected user's own Seatchirp account. The first time a tool runs, Claude
asks the user to sign in to Seatchirp and approve the connection.

**This plugin creates notification alerts. It never books a table.** Never say a
reservation was made or held, and never ask for card or payment details. If the
user wants to book, explain that Seatchirp sends an email when a table opens and
they book it themselves.

Flight and hotel price watches are covered by the `travel-watches` skill.

## Tools

| Tool | Use it to |
| --- | --- |
| `get_account` | Check the connected account and whether its subscription allows creating or resuming alerts. |
| `find_restaurants` | Look up supported restaurants. Returns the restaurant `id`, `timezone` and current `local_date`. |
| `list_searches` | List the user's alerts. Optional `status`: `active` or `paused`. Keep following `next_cursor` until it is null. |
| `get_search` | Read one alert's saved settings and monitoring status. |
| `create_search` | Create a new notification alert. |
| `update_search` | Change an alert, or resume a paused one with `changes: {"status": "active"}`. |
| `pause_search` | Stop monitoring an alert. The alert is kept, not deleted. |

## Creating an alert

1. **Find the restaurant first.** Call `find_restaurants` with the name, and the
   city if the user gave one. Use only the `id` values it returns. Never invent
   or guess an ID. If several restaurants match, ask the user which one they
   mean. If none match, say the restaurant isn't supported yet. Don't substitute
   a different restaurant.
2. **Make sure you have all the details.** You need a party size, the dates (or a
   weekly recurrence), and a dinner window. Ask for anything that is missing or
   unclear. Don't fill gaps with guesses. "2p" means 2 people.
3. **Use the restaurant's timezone for dates.** Work out "tomorrow", "this
   Friday" and similar from the restaurant's `local_date`, not from your own
   clock. Tools take absolute `YYYY-MM-DD` dates and 24-hour `HH:MM` times in the
   restaurant's local time ("6 to 8pm" → `{"start": "18:00", "end": "20:00"}`).
4. **Create it.** Call `create_search` with `restaurant_ids`, `party_size`,
   `time_window`, either `dates` or `date_mode: "recurrence"` with a
   `recurrence`, and a new `idempotency_key`. Set `seating_preference` only if the
   user asked for indoor or outdoor seating; otherwise it's `both`. Add a short
   `label` such as "Carbone Dallas – Fri dinner". Don't ask for an extra
   confirmation when the request is already clear.
5. **Confirm what was saved:** the search ID, restaurant, party size, the exact
   date (not just "tomorrow"), the time window, the timezone, and whether
   monitoring is active or queued. Remind the user it is an alert, not a booking.

Weekly recurrence: `{"frequency": "weekly", "weekday": "friday", "start_date": "2026-11-20", "count": 4}`.
`count` can be 1 to 12.

## Changing, resuming or stopping an alert

1. **Identify the alert.** Call `list_searches` and follow every `next_cursor`.
   If more than one alert could match, ask which one. Never pick one yourself.
2. **Read it.** Call `get_search` before you change anything.
3. **Change only what the user asked for.** In `update_search`, send only the
   fields that change and keep every other setting.
   - To resume a paused alert, use `update_search` with `{"status": "active"}`.
   - If the user says "stop", "end", "cancel" or "turn off", use `pause_search`.
     Nothing can be deleted through this plugin. Tell the user the alert is
     paused and still saved, so they can resume it later.
   - If the request doesn't say what to change (for example, "change my Carbone
     search"), ask what they want changed before you call any write tool.
4. **Confirm** the alert's ID and its new settings or status.

Automatic-booking alerts that were set up on the Seatchirp website can be read
and paused here. They can't be edited or resumed here; send the user to the
website for that.

## Idempotency keys

Every write (`create_search`, `update_search`, `pause_search`) needs an
`idempotency_key` of 8–128 characters. Generate a new one for each new request,
for example `claude-` followed by a random UUID. If a call times out or fails
partway and you retry the **same** request, reuse the **same** key with the same
arguments, so the alert isn't created or changed twice.

## Accounts, subscriptions and errors

- These tools can only see the account the user signed in with. You can't use an
  email address or another person's details to reach someone else's alerts.
  Never ask for anyone's password.
- Creating or resuming an alert needs an active Seatchirp subscription. Any
  account can list, inspect and pause alerts. If a write fails because the
  subscription isn't eligible, tell the user and give them the `account_url`
  from `get_account`. Don't offer to buy, upgrade or change billing.
- `insufficient_scope` means the user needs to reconnect Seatchirp and grant all
  the requested permissions.
- `validation_error` usually means a field is wrong or missing. Fix it from the
  user's request or ask them. Don't retry with guessed values.
- Users can disconnect Claude at any time under **Account → Connected apps** on
  seatchirp.com.
