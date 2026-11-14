# SocialMe

**Write sharp, on-brand comments, message replies and LinkedIn connection notes in your own voice.**

![SocialMe demo](https://github.com/shahzadafridi/socialme/raw/main/docs/demo.gif)

Free and open source. Bring your own API key. No account, no telemetry, no server.

## What it does

- A **✦ button** in every comment box, reply box and DM composer.
- A **panel** (`⌘⇧A`) with eight angles, tone, length and a quality score.
- **Eight built-in voices**, with `My voice` as the default and your edits preserved.
- **LinkedIn connection notes**: the 300-character invite note, written from the person's headline.
- **Account safety**: hourly/daily caps, human typing, and a pause when the platform warns.

## Start here

- [Voices](Voices) — how the eight voices work, and how upgrades preserve your own
- [Voice examples](Voice-examples) — ready-to-paste prompts for every voice, plus a blank template
- [Scope](Scope) — what SocialMe does, and what it deliberately does not do
- [Architecture](Architecture) — layers, adapters, prompt pipeline, data model
- [Testing](Testing) — logic, extension e2e, live fixtures
- [Publishing](Publishing) — Chrome Web Store setup and the automated release
- [Contributing](Contributing) — adding a platform, provider or voice
- [Privacy policy](https://github.com/shahzadafridi/socialme/blob/main/PRIVACY.md)

## Install

1. Download the latest `socialme-<version>-chrome.zip` from
   [Releases](https://github.com/shahzadafridi/socialme/releases) and unzip it somewhere permanent.
2. Open `chrome://extensions` → enable **Developer mode** → **Load unpacked** → select that folder.
3. Open the extension → **Settings** → paste an API key (DeepSeek is the cheapest).
4. Fill **Brand** and pick a voice.
5. Reload any LinkedIn / X / Facebook tab.

## Use it

- **Comment** on a post → **✦** → pick a tone → edit → press Comment.
- **Reply to a comment** → **✦** in that reply box → answers the commenter, not the post.
- **DM** → **✦** in the composer → answers their last message.
- **LinkedIn invite** → Connect → Add a note → **✦**.
- **Panel** → `⌘⇧A` for angles, tone, length and the quality score.

## Development

```bash
npm install
npm run build      # -> dist/chrome-mv3
npm run test:all   # logic + extension e2e + live flow
```

MIT licensed. Not affiliated with LinkedIn, X, Meta or any AI provider.
