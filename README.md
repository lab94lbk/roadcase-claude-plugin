# RoadCase for Claude

RoadCase is tour management for artists, tour managers and crews. This plugin connects Claude to your RoadCase account so you can ask about your tour calendar, a show's schedule, venue, hotel and setlist, and your to-dos. Claude can add or complete to-dos, save a venue's advance packet to a show, and read or change anything else your RoadCase role allows.

## What's in the plugin

- **RoadCase connector**: RoadCase's remote server. Nothing runs on your computer.
- **show-day-sheet** skill: builds a phone-friendly day sheet for one show.
- **week-ahead** skill: a day-by-day briefing of the next seven days, with to-dos due and overdue.

## Requirements

You need a RoadCase account with at least one artist. Touring is free at [roadcase.app](https://roadcase.app).

The first time Claude uses RoadCase, it opens a RoadCase sign-in window. Sign in with your RoadCase email, check that you'll be returned to Claude, and select **Authorize**.

## Example prompts

- "What shows do we have in the next two weeks?"
- "Make a day sheet for Saturday's show."
- "What's still open before Friday?"
- "Add a to-do to send the stage plot to the Austin venue by Wednesday."
- "Here's the advance packet from the Mohawk. Add it to Saturday's show."

## What the plugin sends and stores

The plugin stores nothing itself. Claude talks only to RoadCase, over an encrypted connection, using access RoadCase grants when you authorize. Claude sends RoadCase the requests it makes for you, such as "list events from December 1 to December 31", and RoadCase returns data your account can already see. RoadCase does not receive your conversation. The connector acts as you, with exactly the access your role has in the RoadCase app, and nothing more. Its named tools read your artists, calendar, show details, setlists and to-dos, create and complete to-dos, and save a venue's advance packet to a show: the day's schedule, load-in, parking, hospitality, green room and Wi-Fi notes, venue contacts and the packet itself. Saving an advance only adds to the show and never replaces what is there.

Its general RoadCase tools reach everything else you can reach in the app. If your role allows, Claude can read deals, settlements and expenses, change or delete records, upload files and send email from RoadCase. Claude asks you before each change, so read every request before you approve it, especially after Claude has read email or other content from people outside your team.

Full details: [roadcase.app/connect-ai](https://roadcase.app/connect-ai).

## Privacy Policy

RoadCase's privacy policy is at [roadcase.app/privacy-policy](https://roadcase.app/privacy-policy). It covers what RoadCase collects, how it is used and stored, third-party sharing, retention and how to contact us. Anthropic's handling of your conversations is covered by Anthropic's own privacy policy.

## Support

Email [thomas@roadcase.app](mailto:thomas@roadcase.app).

## License

MIT. See [LICENSE](LICENSE).
