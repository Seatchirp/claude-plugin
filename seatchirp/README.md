# Seatchirp for Claude

Seatchirp watches supported restaurants, one-way flight fares and hotel prices,
and emails you when something matches your plans. This plugin lets you manage
those watches by talking to Claude:

- **Restaurants:** find a restaurant and create an alert for your party size,
  dates and dinner window.
- **Flights:** watch fares on an airport route or a specific flight for up to
  10 departure dates, with a cabin and a price cap.
- **Hotels:** watch a named hotel or a whole city or area, for fixed dates or a
  flexible stay window, with a nightly price cap and optional star or rating
  filters.

You can also check your saved alerts and watches, change them, or pause them.

**Seatchirp sends alerts. It does not book tables, flights or hotels, hold
reservations, buy tickets, or take payments.** When something matches, you get
an email and book it yourself.

## What you need

- A Seatchirp account at [seatchirp.com](https://seatchirp.com).
- An active Seatchirp subscription to create or resume alerts and watches.
  Any account can connect, view and pause them.
- Flight and hotel watches appear once travel watches are enabled for your
  Seatchirp account. If you connected before that, reconnect Seatchirp and
  approve the travel permissions.

## Getting started

1. Install the Seatchirp plugin in Claude. In claude.ai or the Claude desktop
   app, go to **Customize → Plugins**. In Claude Code, run:

   ```
   /plugin install seatchirp --marketplace seatchirp/claude-plugin
   ```
2. Ask Claude something like the examples below. The first time, Claude asks you
   to sign in to Seatchirp and approve the connection.
3. Review the permissions on Seatchirp's consent page and choose
   **Allow connection**.

Try:

- "Create a Seatchirp alert for tomorrow, two people at Carbone Dallas, between
  6 and 8pm."
- "Show my active Seatchirp alerts."
- "Change my Carbone Dallas alert to four people, 7 to 9pm."
- "Stop my Carbone Dallas alert."
- "Watch nonstop economy flights from JFK to LAX on January 12 for one adult,
  up to $300."
- "Show my active flight watches."
- "Watch hotels in Chicago for any 2 nights between March 6 and March 15, two
  adults, under $250 a night."

Dates like "tomorrow" and dinner times use the restaurant's local timezone.
Flight and hotel dates are local travel dates. "Stop" pauses an alert or watch
and keeps its settings, so you can resume it later. Nothing can be deleted
through Claude.

## What the plugin contains

The plugin has no code that runs on your computer. It contains:

- **A connection to Seatchirp's MCP server** at `https://api.seatchirp.com/mcp`,
  which Seatchirp operates. Sign-in uses OAuth. Claude registers itself with
  Seatchirp and you approve access on Seatchirp's own sign-in page. The plugin
  contains no passwords, API keys or tokens.
- **Two skills** that tell Claude how to use the Seatchirp tools:
  - `skills/restaurant-alerts/SKILL.md` covers `get_account`,
    `find_restaurants`, `list_searches`, `get_search`, `create_search`,
    `update_search` and `pause_search`.
  - `skills/travel-watches/SKILL.md` covers `find_hotels` and the list, get,
    create, update and pause tools for flight watches and hotel watches.

## Data and privacy

Claude sends Seatchirp only what each request needs: the restaurant or hotel
you asked about and your alert or watch details (for restaurants: party size,
dates, dinner times and seating preference; for flights: airports, flight
number, dates, cabin, travelers, nonstop preference and price cap; for hotels:
the property or area, stay dates, guests, price cap and star or rating filters;
plus a label and active or paused status). Seatchirp returns your account name
and ID, timezone, subscription eligibility, and your saved alerts and watches,
which can include the email address alerts are sent to.
Seatchirp does not receive the rest of your Claude conversation, and Claude
never receives your Seatchirp password, Google sign-in, payment details or
reservation-site logins.

The connection lasts up to 30 days and you can revoke it at any time under
**Account → Connected apps** on seatchirp.com. Revoking access keeps your alerts and watches.
Pause them first if you also want monitoring to stop. See the
[Seatchirp Privacy Policy](https://seatchirp.com/privacy) (section 12 covers
connected assistants) and the [Terms of Service](https://seatchirp.com/terms).

## Support

Questions or problems: [hello@seatchirp.com](mailto:hello@seatchirp.com) or the
[Seatchirp FAQ](https://seatchirp.com/faq).

## License

The plugin files are released under the [MIT License](LICENSE). The Seatchirp
service is covered by its own Terms of Service.
