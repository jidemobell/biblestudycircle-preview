# StudyCircle

> **Honest struggles. Genuine grace.**

**Status:** Early build — concept, architecture and build milestones in place

## What it is

A Flutter mobile app for Christians to find local Bible study groups and share personal struggles anonymously with genuine community support.

## The problem

Christians face two connected problems:

1. **Isolation** — it is hard to find active, non-denominational Bible study groups in your town. Existing tools are either too generic (Meetup), siloed to one church, or not location-first.
2. **Shame** — people often cannot share real struggles — addiction, sin, failure — in community because of fear of judgment. People suffer alone while genuine help is nearby.

StudyCircle is built around solving both.

## Two pillars

### 1. Local Bible study discovery

- Find or create a Bible study group in your town (physical, online or hybrid)
- One **home group** per person — intentional membership, not passive following
- **Guest attendance** for those commuting, relocating or exploring
- Join requests approved by the host; leave one group before joining another as a home member

### 2. Anonymous community accountability

- A country-wide prayer and accountability wall — **no location data, ever**
- Post anonymously: a struggle, a prayer request, a burden
- The community responds with encouragement, prayer and a commitment to pray
- **Milestone celebrations** — optionally share progress (days free, years clean), still anonymously
- **Optional unveiling** — when ready, a person can choose to reveal themselves and claim their story
- A prayer or request stays open until its owner closes it

> The key insight: most accountability apps require a *known* partner. StudyCircle offers community-level anonymous accountability — held by many, known to none.

## What the app does not do

- No social feed or timelines
- No DMs or in-app chat — people coordinate via WhatsApp, Signal or email
- No profiles visible to strangers
- No likes, followers or social graph
- No church management features
- No paywalls or subscriptions — **free forever**

## User flows

**Joining a Bible study group**

```
Open app → See groups near my town → View group details → Request to join
→ Host approves → Confirmed member
```

**Posting to the prayer wall**

```
Tap "Share anonymously" → Write a request or struggle → Choose a category (optional)
→ Post → Others tap "I'm praying for this" or write encouragement
→ Optionally post a milestone update ("90 days free") — still anonymous
→ Optionally unveil and claim the story publicly
```

## Tech and privacy

- **Mobile:** Flutter / Dart — one codebase for iOS and Android
- **Backend:** Supabase — PostgreSQL, Auth, Realtime and Storage
- **Anonymity enforced at the database layer:** Row Level Security keeps prayer post authors unexposed; only the poster's own session can edit or delete their post
- No dedicated server needed; Supabase handles auth, database, realtime updates and storage

## Roadmap

The build milestones cover: foundation and auth → group discovery → membership and host approvals → anonymous prayer wall → milestone celebrations → notifications → private beta (TestFlight and Play Store internal testing).

## Source code

The source code for StudyCircle is **private**. This repository is a public preview containing documentation only.

For a walkthrough or to join the beta, open an issue here or reach [@jidemobell on GitHub](https://github.com/jidemobell).

---

© 2026 Olajide Olaniyan (Atensai). All rights reserved. See [LICENSE](LICENSE).
