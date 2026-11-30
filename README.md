# How I build

How I take a game or app from an idea to the App Store and Google Play with AI agents: the steps, the skills and tools I use at each one, and the templates I work from.

I'm [Alex Gofman](https://github.com/alexgofman), a Unity and mobile developer in London. I've shipped 15 products since 2016 (670K+ downloads, featured by Apple twice), including two live games, [Enclaver](https://apps.apple.com/us/app/enclaver-life-simulator-sim/id1493799162) and [Northeld](https://apps.apple.com/app/id1525862814). Agents do most of the typing. I own the architecture, the review and the release.

## The flow

**Idea → Brainstorm → Spec → Plan → Build → Review → Test and ship → Watch and learn**, then back to Brainstorm for the next feature.

| Step | What happens | Skills and tools | What it leaves behind |
|---|---|---|---|
| **1. Brainstorm** | Questions until the goal, the player and the "must not happen" list are clear. Big decisions go to a council of five AI advisors who review each other's answers. | [superpowers](https://github.com/obra/superpowers) `brainstorming`, `llm-council`, `deep-research` | A short brief |
| **2. Spec** | Why, what, non-goals, anti-goals, constraints and failure cases. A fresh agent that sees only the spec lists every place it would have to guess, and those gaps get closed. | `brainstorming` (written design plus builder check) | `docs/spec.md`, approved before any code |
| **3. Plan** | Small tasks. Each one names its files, its failing test and its "done when". | `writing-plans` | `docs/plan.md` |
| **4. Build** | A fresh agent per task, test first. Agents read the Unity Editor (console, scene, components) through MCP. Wide jobs, like localisation, fan out to parallel agents. | Claude Code, `subagent-driven-development`, `dispatching-parallel-agents`, [MCP for Unity](https://github.com/CoplayDev/unity-mcp), [Blender MCP](https://github.com/ahujasid/mcp-for-blender), Higgsfield for art, `frontend-design` for web | One commit per task |
| **5. Review** | A separate agent checks every task twice: first whether it matches the spec, then whether the code is good. A bug gets a root cause before a fix. Nothing is "done" without evidence. | The two-stage review in `subagent-driven-development`, `code-review`, `systematic-debugging`, `verification-before-completion` | Review notes and fixes |
| **6. Test and ship** | Logic that doesn't need the engine goes into plain C# with tests that run outside Unity, so CI checks every push in under a minute. Then device builds, the [release checklist](templates/release-checklist.md) and the store submission. | GitHub Actions, NUnit, Xcode, the App Store Connect and Google Play APIs, AppTweak MCP for store keywords | A green build and a store release |
| **7. Watch and learn** | Scheduled agents read store data every morning and report to Telegram. Every session ends with a journal entry that records its decisions. | launchd jobs calling the Claude API, Telegram, Obsidian | A daily digest and the next brief |

## Rules the agents work under

Every project starts with a `CLAUDE.md` rulebook before the first line of code ([template](templates/CLAUDE.md)). The core of mine:

- **Smallest correct change.** Diffs, not rewrites, and no drive-by refactors.
- **Cause before fix.** Diagnose, explain, wait for a yes, then patch.
- **Ask before architecture.** The save format, data schemas, scene structure and project setup need an explicit yes.
- **No speculative abstractions.** An interface earns its place once it has two real users.
- **Mobile first.** No allocations in `Update`, pooled spawns, and effects measured on a mid-range Android phone.
- **Nothing swallowed.** No silenced exceptions, disabled warnings or commented-out failing code.
- **Unity MCP: reading is free, writing needs a yes.** Scenes and prefabs change through Unity's API, never as text.
- **Evidence before "done".** Test output, CI, a clean console or a device check.
- **Secrets stay out** of prompts, logs and repos.

## Memory and models

- **Obsidian is the shared memory.** It holds an agent guide, a rules file per project, decisions and a daily session journal. Each session starts by reading it and ends by writing to it.
- **Models:** Claude Fable 5.1 to plan and to pull results together, Claude Opus 5.5 for parallel agent work, and the Claude API inside products.

## Where I've used this flow

| Project | Type | What the flow did |
|---|---|---|
| [Northeld: Idle Castle RPG](https://apps.apple.com/app/id1525862814) | Game | From a blank project to the App Store and Google Play in about three months, solo, with 16 languages at launch. Claude Code worked under a project rulebook (now about 800 lines) with the Unity Editor connected through MCP. |
| [FixThenShip](https://github.com/alexgofman/fixthenship) | Web product | A check for AI-built iPhone apps before they go to Apple's App Store, built in one day at a London hackathon. The design was written the day before, and the first complete run on a real app finished 94 minutes after the start. [Details below.](#web-product-example-fixthenship) |
| [Dog to Wag](#app-example-dog-to-wag) | App | An AI coach for owners of reactive dogs, built with React Native. It went from the first spec to a build on an iPhone in three days. [Details below.](#app-example-dog-to-wag) |
| Localisation of two live games | Games | About 1,560 agents worked behind automated QA gates that check placeholders, length limits and missing keys. 16 languages are now live in both games, and 100 store listings (39 App Store + 61 Google Play locales) were written and pushed through the store APIs. |
| Store-analytics agents | Tooling | The spec and plans were written with superpowers, and 60+ automated tests back them. Two agents run in production: every morning they pull App Store Connect and Firebase data, apply anomaly rules and send a Claude-written digest to Telegram. |
| Game art pipeline | Games | AI-generated icons are chroma-keyed and turned into Unity assets through MCP, with no manual imports. |

## Everything built this way: 18 agent systems and workflows

Ten are in use today. The others are finished one-off jobs, drafts waiting for my review, a paused pipeline and three products built this way.

| # | System | What it does | Numbers | State |
|---|---|---|---|---|
| 1 | how-i-build (this repo) | The flow, the rules, the skills and the templates every agent works under. | Rulebooks of about 700 and 800 lines | In use |
| 2 | Localisation pipeline | Agents translated both games, and a script checked every line before release. | About 1,560 agents, 16 languages | Shipped |
| 3 | Store listings | Agents wrote the store pages, and scripts pushed them through Apple's and Google's APIs. | 100 listings | Shipped |
| 4 | Store-analytics agents | Every morning they pull store and Firebase data, apply anomaly rules and send me a digest. | Five-agent design, two agents live, 60+ tests | In use daily |
| 5 | Operations dashboard | One screen for store and finance data, calendar and email digests, and what the agents are doing. | 7 scheduled agents | In use |
| 6 | Finance pipeline | Rebuilds revenue from Apple's finance reports instead of trusting the dashboard. | Found a 30 to 58% undercount | In use |
| 7 | Keyword audit | Agents checked the search volume of every store keyword. | 31 agents, 10 storefronts, 63% of keywords dead | Done, June 2026 |
| 8 | Exception sweep | A week of live error reports grouped, traced to a root cause and fixed. | 27 crash signatures, 17 fixes | Done, September 2026 |
| 9 | Review-reply agents | Agents read store reviews and draft a reply to each. Nothing is posted without me. | 201 drafts | Waiting for my review |
| 10 | Video and posting agent | Builds short 3D videos from the game's own assets, adds voices and captions, and stages each post for my approval. | 21 videos in three weeks | In use |
| 11 | Social posting pipeline | Scheduled clips with game footage, queued to several platforms, approved by message. | Ran daily | Paused |
| 12 | MCP tool servers | Seven tool servers wired into my agents: store keyword data, the Unity Editor, Blender, mail, calendar and task boards. Plus a command-line helper I built over a keyword-data API. | 7 servers | In use |
| 13 | Unity through MCP | Agents read the game editor and change it through Unity's own API. Reading is free. Writing needs my yes. | Three games | In use |
| 14 | Art pipeline | AI-made icons are cleaned up and turned into Unity assets, with no manual imports. | No manual imports | In use |
| 15 | [FixThenShip](#web-product-example-fixthenship) | A product that reviews an app the way Apple's reviewer would and starts one coding agent per fixable problem. | Built in one day, 375 tests | Built, code public |
| 16 | [Hoardfire](#game-example-hoardfire) | A new game built by an agent team from a written plan: a failing test first, then the code, then a commit. | Two weeks, about 1,300 tests | In testing |
| 17 | [Dog to Wag](#app-example-dog-to-wag) | An app built through the same flow. A fixed engine decides, and the AI only explains. | Spec to iPhone in 3 days, 904 tests | Stopped before launch |
| 18 | Pitch-deck workflow | Agents built decks with a fact-check and a visual check before anything was sent. | 25 agents | Done |

## App example: Dog to Wag

Dog to Wag is a subscription app, not a game, that coaches owners of reactive dogs. It went through the same flow, with a React Native stack instead of Unity. The first spec was written on 24 September 2026, and a build was installed on an iPhone on 26 September.

**Stack:** Expo SDK 57 · React Native 0.86 · TypeScript (strict) · Expo Router · on-device SQLite · Reanimated · RevenueCat for subscriptions · Supabase (anonymous auth and an Edge Function) · Claude API · Sentry · PostHog · Jest and Testing Library · GitHub Actions

| Step | What happened |
|---|---|
| **Brainstorm** | I ranked 29 problem niches, and a coach for reactive dogs came out on top. Every API, price and store policy the app depends on got its own research note, each with a section that checks its facts independently. |
| **Spec** | Three rounds of adversarial review took the spec to version 3.1. Its core rule: a fixed, deterministic safety engine decides each training step, and the AI only explains. The AI can never override the engine. |
| **Plan** | The first master plan had 7 phases and 64 tasks, tracked in Jira with sprints and story points. I then cut it to a lean v1, because speed to launch mattered more. |
| **Design** | A design system and key-screen mockups in Claude Design. The mascot and the app icon are based on my own dog. |
| **Build** | Subagent-driven development with tests first: 54 commits in two days. A multi-agent workflow built the interface. It built the app logic and UI kit first, then five screen agents built the screens, and a final pass wired everything together. |
| **Review** | Review agents checked the engine from several angles. Every gap they found was settled on the cautious side and logged for my approval, 26 changes in all. |
| **Test** | 904 tests, plus a property fuzzer that simulated about 1.7 million dog-days without breaking a single safety rule. CI is green on GitHub Actions. |
| **Result** | The app had onboarding, a paywall, a daily plan with streaks, a walk mode and an AI-written weekly check-in (Claude, through a Supabase function, with a template fallback). It ran on a real iPhone. I stopped it before launch: the risk of injuries (dog bites, dogs near traffic) was a liability I chose not to carry. The code is kept as a reusable app shell. |

## Web product example: FixThenShip

[FixThenShip](https://github.com/alexgofman/fixthenship) gets an AI-built iPhone app ready for Apple's App Store. It uses the app's web version the way Apple's reviewer would, has coding agents fix what it finds, and checks again. It is a web product, not a game, and it went through the same flow in two days: the design and the plan on 13 November 2026, and all of the code on 14 November at Eurasian Hack London, where the rules asked for projects built with Devin. There is a [96-second demo](https://fixthenship.netlify.app/#watch).

**Stack:** Next.js 16 · React 19 · TypeScript 5 · Node.js 24 · Vitest · the e2e test tool driving WebKit at iPhone size · Gemini as the model that judges each screen · the Devin API · the GitHub API · Netlify

| Step | What happened |
|---|---|
| **Brainstorm** | Five research agents checked a shortlist of ideas for demand and competitors, and the key numbers were checked again on primary sources. Three ideas were dropped as crowded. I picked this one the day before the event. |
| **Spec** | A written design. A fresh agent that saw only the design found ten gaps; seven were settled on the spot and three came to me. |
| **Plan** | One-page briefs, each owning its own set of files, with shared names and data shapes agreed up front so that several agents could build at once. Four gates through the day, the last one for submitting. No code before 10:00. |
| **Build** | Devin wrote the product: 28 build sessions, most of them started through its API, up to six at once on one branch. Claude Code wrote the briefs, reviewed every push and ran every check on a real app. The first complete run (review, seven fixes, merge, re-check) finished 94 minutes after the start. |
| **Review** | Two independent reviews of the code, one by a Devin session on its strongest mode and one by a panel of Claude agents with a sceptic for each finding, confirmed 39 findings. Six sessions fixed them within the hour. |
| **Test** | 375 tests. Code that passed the agent's own tests failed on a real app four times, so every check was run on a real app before it was trusted. Inside the product, its own re-check decides whether a fix worked, never the agent that wrote the fix. |
| **Result** | On the sample app: 7 likely rejections found in about 3 minutes, 7 pull requests opened in about 5, and after the re-check 4 fixed and verified and 3 that need the developer. The website, a demo video and a deck shipped the same day. My part was the product: which problem, who it is for, and the calls on the day. |

## Game example: Hoardfire

Hoardfire is a mobile idle game: you are a young dragon guarding a hoard, it fights by itself, and you tap to breathe fire, upgrade it and raid cities. It is in testing and not released. It went through the same flow in Unity, on top of the code of my earlier game, Northeld. The fork was made on 28 October 2026, the first iPhone build came nine days later, and the fourth on 10 November.

**Stack:** Unity 6 · C# (IL2CPP) · MCP for Unity · Blender MCP · a Python balance simulator · NUnit

| Step | What happened |
|---|---|
| **Brainstorm** | A study of the idle genre on live store data came first, then a name check across both stores, trademarks, domains and handles. |
| **Spec** | A brief, eight plan documents and a decision log, taken through three rounds of review before any code. Every product call I made went into the plan as a numbered ruling. |
| **Plan** | Small tasks, each naming its files, its failing test and when it counts as done. A rulebook of about 600 lines, with a list of project setup the agents must never touch. |
| **Build** | Coding agents built it task by task: a failing test, then the code, then a commit. They worked inside the Unity Editor and Blender through MCP. 426 commits on 13 working days. |
| **Review** | One agent per task, then a reviewer agent. I played every test build on my phone, and one session gave 34 notes that became the next tasks. |
| **Test** | About 1,300 automated tests. Every number lives in 30 CSV balance tables, and a simulator that plays the game checks 46 pacing targets before a number goes in. |
| **Result** | Four iPhone test builds in two weeks. My part was the product: the brief, the design calls, the look, and deciding when each build was ready. |

## Templates

| File | What it is |
|---|---|
| [`templates/CLAUDE.md`](templates/CLAUDE.md) | Project rules for a Unity mobile game |
| [`templates/spec.md`](templates/spec.md) | The spec I write before any code |
| [`templates/plan.md`](templates/plan.md) | Tasks with tests first |
| [`templates/release-checklist.md`](templates/release-checklist.md) | An iOS and Android release, from the build to 48 hours after it |

Want this flow on your project? [alexgofman.me](https://alexgofman.me) · [LinkedIn](https://www.linkedin.com/in/alexeygofman)
