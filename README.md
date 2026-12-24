<p align="center">
  <img src="native/Sky/Assets.xcassets/cloud-hero.imageset/cloud-hero.png" width="128" alt="Sky's cloud character">
</p>

<h1 align="center">Sky</h1>

<p align="center">
  One calm dashboard for the day, instead of six apps every morning. Native on macOS and iOS.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Swift_6-F05138?style=for-the-badge&logo=swift&logoColor=white" alt="Swift 6">
  <img src="https://img.shields.io/badge/SwiftUI-0A84FF?style=for-the-badge&logo=swift&logoColor=white" alt="SwiftUI">
  <img src="https://img.shields.io/badge/Next.js_16-000000?style=for-the-badge&logo=nextdotjs&logoColor=white" alt="Next.js 16">
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/github/license/Hezi777/Sky?style=for-the-badge" alt="MIT license">
</p>

<p align="center">
  <a href="#getting-started">Getting started</a> ·
  <a href="docs/ARCHITECTURE.md">Architecture</a> ·
  <a href="backend/docs/integrations.md">Connecting services</a> ·
  <a href="docs/DESIGN.md">Design</a>
</p>

![The Sky dashboard in the morning, with calendar, portfolio, GitHub and music widgets under a cloudy sky](docs/screenshots/dashboard-morning.png)

Sky shows your calendar, tasks, portfolio, code activity and music in one place, with a cloud that greets you and a palette that shifts through the day.

It is made for one person. There are no accounts, and you connect only the services you use.

## Widgets

| Area | Services |
|---|---|
| Day | Google Calendar, TickTick, weather, daily quote |
| Work | GitHub activity, Notion projects, quick-add links to Notion |
| Money | Interactive Brokers portfolio, stock prices, Israeli mutual funds (TASE) |
| Life | Spotify, Strava |
| Greeting | A one-line summary of the day, written by a Groq model |

Each widget loads on its own, so one missing connection never breaks the rest.

| Afternoon | Evening |
|---|---|
| ![The dashboard in the afternoon](docs/screenshots/dashboard-afternoon.png) | ![The dashboard in the evening](docs/screenshots/dashboard-evening.png) |

## Getting started

You need Node.js 20 or later, macOS 26, Xcode 26 and [XcodeGen](https://github.com/yonaskolb/XcodeGen).

**1. Start the backend**

```bash
git clone https://github.com/Hezi777/Sky.git
cd Sky/backend
npm install
cp .env.local.example .env.local   # add keys for the services you want
npm run dev                        # http://localhost:3000
```

**2. Build the Mac app**

```bash
cd ../native
./build-mac.sh
open .build/Build/Products/Debug/Sky.app
```

GitHub, Notion and Groq need only a key. Google Calendar and Spotify need a one-time sign-in script. [Connecting services](backend/docs/integrations.md) covers each one.

## How it works

```
native/ (SwiftUI)  →  backend/ (Next.js API)  →  GitHub, Notion, Spotify, IBKR, Groq, ...
```

- **One place for secrets.** Only the backend holds credentials and talks to private services. The app calls two public APIs directly, for weather and the daily quote.
- **One contract.** [`backend/lib/types.ts`](backend/lib/types.ts) defines every response, and the Swift models mirror it.
- **A headless backend.** Next.js is used purely as an API layer, with no web pages.

## Tech stack

| Layer | Technology |
|---|---|
| App | Swift 6, SwiftUI, Swift Charts, XcodeGen |
| Backend | Next.js 16 as a headless API, TypeScript |
| AI | Groq |
| Brokerage data | IBKR Flex Web Service, or a local gateway |
| Storage | None. Everything is fetched live |

## Project structure

```
backend/   API routes, integration clients, sign-in scripts
native/    SwiftUI app, build scripts, XcodeGen project
docs/      architecture, design, screenshots
```

## License

[MIT](LICENSE)
