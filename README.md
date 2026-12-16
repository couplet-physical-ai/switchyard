# Switchyard

**Every commit, pipeline, PR, deploy and app in one living schematic.**

Switchyard is a live control room for a whole CI/CD fleet: commits travel the wires as packets
from push through the Roadrunner and GitHub Actions lanes, gates and deploys to the apps they
land on, with every repo's main line, every open PR and every app's health beside it. A native
macOS app and a web app, fed by one Rust server that keeps the fleet in memory and streams deltas.

[![Latest release](https://img.shields.io/github/v/release/couplet-physical-ai/switchyard?label=macOS&sort=semver)](https://github.com/couplet-physical-ai/switchyard/releases/latest)
[![License: Apache-2.0](https://img.shields.io/badge/license-Apache--2.0-lightgrey)](LICENSE)

```sh
brew tap couplet-physical-ai/tap && brew trust couplet-physical-ai/tap && brew install --cask switchyard && open -a Switchyard
```

<p align="center">
  <img src="packaging/screenshots/factory-macos.png" alt="The Factory on macOS, live: team lanes from sources through the PR yard, merge gate and main lines to the consumption engine, tests, deploys and the app city; each stage's last 24 h on the back wall, failure heaps by signature, the repo that broke main called out" width="100%">
</p>

| A commit's journey (click anything on the floor) | Yard |
|---|---|
| <img src="packaging/screenshots/factory-journey.png" alt="The Factory with one pipeline lensed: its path from push through merge, intake and the engine bay, with its timeline and steps in the drawer" width="420"> | <img src="packaging/screenshots/yard-macos.png" alt="The Yard: commits as packets travelling from sources through intake, engines and gates to main lines, deploys and app health" width="420"> |
| **Main lines** | **PRs** |
| <img src="packaging/screenshots/mainlines.png" alt="Every repo's main branch as a line of commit dots, red first, culprits labelled" width="420"> | <img src="packaging/screenshots/prs.png" alt="Every open PR and the step it is waiting on" width="420"> |

<sub>The macOS app (0.1.2): the hero on the live fleet, the rest on the built-in demo fleet. Screenshots: <code>packaging/screenshots/</code>.</sub>

## What's here

- `app/` — the client, built on [Exact](https://github.com/expo/exact) (web + macOS).
- `server/` — `switchyard-server`, a Rust service that ingests the CI/CD upstreams, keeps the
  fleet's live state in memory and streams deltas to every client.
- `contract/` — the wire contract between the two, with fixtures.

## Install

- **macOS** (Apple Silicon, macOS 14+): the one-liner above. It updates itself: **Update** in the
  app (or `brew upgrade --cask --greedy switchyard`).
- **Web**: served by your team's Switchyard server at `/` (single sign-on).

Details, the dmg route and troubleshooting: [packaging/INSTALL.md](packaging/INSTALL.md).
Releasing: [packaging/RELEASING.md](packaging/RELEASING.md)
(`scripts/release.sh <version>`).

Status: under construction.

License: Apache-2.0.
