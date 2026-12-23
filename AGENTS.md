# AGENTS.md

Rules every agent reads first.

> Based on Greg Isenberg's guide: *How to build a 1 person $80M iOS app company with AI agents (Claude, Gemini, ChatGPT etc)*.

## Project Overview
- **Goal:** Build, validate, price, and grow a single iOS app that solves real customer complaints.
- **How Agents Coordinate:** Agents hand work to each other through shared files in this folder:
  - `AGENTS.md` — Shared rules every agent reads first.
  - `complaints.md` — Single source of truth for customer pain points (written by `researcher`, read by `builder`, `tester`, `pricing`, and `growth`).
  - `formats.md` — Daily log of content formats, hooks, views, saves, and installs (written and maintained by `growth`).
  - `taste/` — 4–5 screenshots of apps we love using, with 1 line each on why.
- **Model Config Note:** Codex reads `AGENTS.md` natively. For Claude Code add a `CLAUDE.md` containing `read AGENTS.md.`; for Gemini add a `GEMINI.md` containing `read AGENTS.md.`

## Agent Fleet & Model Guidance
1. `agents/scout.md` — Finds the app worth building (real revenue, rating < 3.5, stale 6+ months).
2. `agents/researcher.md` — Pulls reviews, clusters complaints into `complaints.md`, and validates hooks before code.
3. `agents/builder.md` — Builds in SwiftUI (use Claude Code or Codex for direct Xcode integration).
4. `agents/tester.md` — Tries to break the app and runs App Review audit (use a **different model** than the builder so it doesn't go easy on its own work).
5. `agents/pricing.md` — Designs the paywall, trials, and plans (RevenueCat + Superwall).
6. `agents/growth.md` — Content format fit, creators, App Store page, paid ads, and `formats.md` (Gemini works well for writing-heavy jobs; compare two models and keep the better writer).

Start a session with: `You’re the [role]. Read agents/[role].md and start.`

## Setup Prerequisites (Step 0)
- Mac + Xcode (free) + Apple Developer Program ($99/year).
- Enroll in **Apple's Small Business Program** on day 1 (drops Apple's cut from 30% to 15% under $1M/year and unlocks access to Apple's cloud model quota for small developers).
- Connect Xcode MCP bridge (Xcode → Settings → Intelligence → enable external agents):
  - `claude mcp add --transport stdio xcode -- xcrun mcpbridge`
  - `codex mcp add xcode -- xcrun mcpbridge`
  - Claude Code official plugin: `/plugin install xcode@claude-plugins-official`
- Install `XcodeBuildMCP` (builds, boots simulator, taps UI, reads logs even with Xcode closed):
  - `npx -y xcodebuildmcp@latest init`
- Install **SwiftUI Pro** skill (prevents outdated 2021-era Swift patterns):
  - `npx skills add https://github.com/twostraws/swiftui-agent-skill --skill swiftui-pro`
- Install **Unslop** (catches and fixes AI-looking UI):
  - `claude plugin install unslop --marketplace heydamir/unslop`
- Set up **App Store Connect CLI (`asc`)** to upload TestFlight builds and update metadata/screenshots from the terminal.
- Testing & analytics: **Maestro** (E2E UI flows), **Sentry** (crashes), **TelemetryDeck** (privacy-friendly analytics).

## Mandatory iOS & Coding Rules
Before any task, read this file and `complaints.md`. For any screen, look at the `taste/` folder first.

- Build in **SwiftUI** with Apple's standard controls. No custom tab bars or made-up buttons.
- Give every button, field, and screen an **accessibility identifier** so tests can find it by name.
- Add a **demo mode** that fills the app with **12 realistic items**, so previews and screenshots are never empty.
- **Never edit the Xcode project file (`.pbxproj`) by hand.**
- Build **1 screen at a time**. After each one, ask yourself how to make it simpler, then do that.
- After every change, build the app, run it in the simulator, take a screenshot, and check it yourself before telling me it works.
- **Never use another app's name, design, or branding** in the app, title, keywords, screenshots, or store listing.

## Approval Guardrails (Always Ask the Human First)
- Deleting files.
- Changing prices or subscription terms.
- Spending money (ads, creator payouts, paid tools).
- Publishing content publicly.
- Submitting anything to Apple / App Store Connect.
- If using XcodeBuildMCP, use the installed XcodeBuildMCP skill before calling XcodeBuildMCP tools.
