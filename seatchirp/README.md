# Seatchirp for Claude

Seatchirp watches supported restaurants and emails you when a table that matches
your plans opens up. This plugin lets you manage those alerts by talking to
Claude: find a restaurant, create an alert for your party size, dates and dinner
window, check your saved alerts, change them, or pause them.

**Seatchirp sends alerts. It does not book tables, hold reservations, or take
payments.** When a table opens, you get an email and book it yourself.

## What you need

- A Seatchirp account at [seatchirp.com](https://seatchirp.com).
- An active Seatchirp subscription to create or resume alerts. Any account can
  connect, view and pause its alerts.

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

Dates like "tomorrow" and dinner times use the restaurant's local timezone.
"Stop" pauses an alert and keeps its settings, so you can resume it later.
Alerts can't be deleted through Claude.

## What the plugin contains

The plugin has no code that runs on your computer. It contains:

- **A connection to Seatchirp's MCP server** at `https://api.seatchirp.com/mcp`,
  which Seatchirp operates. Sign-in uses OAuth. Claude registers itself with
  Seatchirp and you approve access on Seatchirp's own sign-in page. The plugin
  contains no passwords, API keys or tokens.
- **A skill** (`skills/restaurant-alerts/SKILL.md`) that tells Claude how to use
  the seven Seatchirp tools: `get_account`, `find_restaurants`,
  `list_searches`, `get_search`, `create_search`, `update_search` and
  `pause_search`.

## Data and privacy

Claude sends Seatchirp only what each request needs: the restaurant you asked
about and your alert details (restaurants, party size, dates, dinner times,
seating preference, label, and active or paused status). Seatchirp returns your
account name and ID, timezone, subscription eligibility, and your saved alerts,
which can include the email address alerts are sent to.
Seatchirp does not receive the rest of your Claude conversation, and Claude
never receives your Seatchirp password, Google sign-in, payment details or
reservation-site logins.

The connection lasts up to 30 days and you can revoke it at any time under
**Account → Connected apps** on seatchirp.com. Revoking access keeps your alerts.
Pause them first if you also want monitoring to stop. See the
[Seatchirp Privacy Policy](https://seatchirp.com/privacy) (section 12 covers
connected assistants) and the [Terms of Service](https://seatchirp.com/terms).

## Support

Questions or problems: [hello@seatchirp.com](mailto:hello@seatchirp.com) or the
[Seatchirp FAQ](https://seatchirp.com/faq).

## License

The plugin files are released under the [MIT License](LICENSE). The Seatchirp
service is covered by its own Terms of Service.
