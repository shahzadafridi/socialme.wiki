# Voices

> Ready-to-paste versions of every voice, plus a blank template, are on [Voice examples](Voice-examples).

SocialMe ships eight built-in voices. They are **different ways of expressing one professional
identity**, not different people: every voice still has to sound like you, and natural human writing
beats polished marketing language.

`My voice` stays the default and is never rewritten by an upgrade. The rest are starting points you
can edit, duplicate or delete.

| Voice | Purpose | Tone | Preferred length | Character limit |
|---|---|---|---|---|
| 🙂 My voice | Default, natural comments | Direct and practical | Medium | 500 |
| 🎯 Thought leader | Architecture, strategy, leadership | Analytical and precise | Medium | 500 |
| ⚡ Casual peer | Developer conversations, informal threads | Warm and conversational | Short | 350 |
| 🏗️ Principal Architect | System design, scalability, trade-offs | Analytical and precise | Medium | 600 |
| 🤖 AI Builder | Agents, MCP, integrations, automation | Direct and practical | Medium | 500 |
| 🚀 Product Engineer | Product thinking, startups, business impact | Confident and bold | Medium | 450 |
| 🔐 Security & Fintech | Payments, crypto, security, reliability | No-nonsense technical | Medium | 600 |
| 👥 Engineering Mentor | Career growth, mentoring, engineering culture | Humble and curious | Medium | 450 |

## How a voice is used

The background builds two separate layers:

- **Brand** — who you are building, what you are known for, proof, forbidden claims.
- **Voice** — this persona: role, knowledge, audience, tone, how you write, what you never do, banned
  words, writing samples, emoji/hashtag rules, optional CTA and sign-off, preferred length and hard
  character limit.

The brand layer is shared by every voice. The voice layer never overrides facts, and the hard rules
still apply: no invented statistics, clients or first-person experiences, no cliché openers, no AI
tells.

Selection is manual: pick the voice in the panel, in the inline ✦ menu, or set a per-platform
default under **Settings → Defaults → Voice and tone per platform**. The same page sets a default
tone per platform, and the inline menu lets you override both voice and tone for a single reply.
There is no automatic routing by topic; a wrong automatic choice is worse than one click.

## Global banned phrases

These are rejected in every draft unless a persona explicitly overrides them: *game changer,
groundbreaking, revolutionary, absolutely agree, couldn't agree more, great insights, great post,
spot on, nailed it, well said, this is gold, 100% agree, super excited, thrilled, synergy, paradigm
shift, thought leader, in today's fast-paced world, the future is here, let that sink in, hot take.*

The same list drives the quality score in the panel, so a draft that uses them is flagged before you
insert it. Legitimate technical vocabulary is not banned.

## Upgrades and your data

Persona seeding is versioned (`Settings.personaSeedVersion`) and runs once per generation:

1. A voice is matched by stable id first (`p_expert`, `p_architect`, …), then by normalised name, so
   an existing voice is updated instead of duplicated.
2. **`My voice` (`p_default`) is never modified** — including its fields, limits and selection.
3. A built-in voice is updated **field by field**. A field is replaced only when it is empty or still
   exactly the value shipped in the old seed. If you edited it, your value stays.
4. User-created voices are left alone. Deleted built-in voices are not re-added after the seed
   version is stored.
5. The active voice and per-platform overrides are preserved.
6. Seeding is idempotent; running it again produces the same list.

To add another built-in voice: add it to `STARTER_PERSONAS` with a stable id, then bump
`PERSONA_SEED_VERSION` so existing installs receive it once. Custom voices belong in the UI, not in
the seed list.
