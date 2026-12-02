# RoadCase for Claude

RoadCase is tour management for artists, tour managers and crews. This plugin connects Claude to your RoadCase account so you can ask about your tour calendar, a show's schedule, venue, hotel and setlist, and your to-dos, and have Claude add or complete to-dos for you.

## What's in the plugin

- **RoadCase connector** (`.mcp.json`): the remote MCP server at `https://roadcase.app/mcp/connector`. Nothing runs on your computer.
- **show-day-sheet** skill: builds a phone-friendly day sheet for one show.
- **week-ahead** skill: a day-by-day briefing of the next seven days, with to-dos due and overdue.

## Requirements

- A RoadCase account with at least one artist. Touring is free at [roadcase.app](https://roadcase.app).
- Claude with connectors or plugins enabled (claude.ai, Claude Desktop, Cowork or Claude Code).

## Setup

1. Install the plugin from Anthropic's directory.
2. When Claude first uses RoadCase, it opens a RoadCase sign-in window. Sign in with your email (RoadCase sends a link and a code), check that you'll be returned to claude.ai, and select **Authorize**.

In Claude Code you can also add just the connector: `claude mcp add --transport http roadcase https://roadcase.app/mcp/connector`.

## Example prompts

- "What shows do we have in the next two weeks?"
- "Make a day sheet for Saturday's show."
- "What's still open before Friday?"
- "Add a to-do to send the stage plot to the Austin venue by Wednesday."

## What the plugin sends and stores

The plugin has no scripts, hooks or local servers. Claude talks only to `https://roadcase.app`, over HTTPS, using an OAuth token RoadCase issues when you authorize. Claude sends RoadCase the tool requests it makes for you, such as "list events from December 1 to December 31", and RoadCase returns data your account can already see. RoadCase does not receive your conversation. The connector can read your artists, calendar, show details, setlists and to-dos, and can create or complete to-dos. It cannot delete anything or see money such as deals, settlements or expenses.

Full details: [roadcase.app/connect-ai](https://roadcase.app/connect-ai).

## Privacy Policy

RoadCase's privacy policy is at [roadcase.app/privacy-policy](https://roadcase.app/privacy-policy). It covers what RoadCase collects, how it is used and stored, third-party sharing, retention and how to contact us. Anthropic's handling of your conversations is covered by Anthropic's own privacy policy.

## Support

Email [thomas@roadcase.app](mailto:thomas@roadcase.app).

## License

MIT. See [LICENSE](LICENSE).
