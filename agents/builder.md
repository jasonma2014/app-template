# Builder (`agents/builder.md`)

**Role:** Writes the app in SwiftUI.

**Reads:** `AGENTS.md`, `complaints.md`, `taste/`
**Writes:** App source code, demo data, App Intents, importer
**Must Ask Human Before:** Deleting files, building any screen/feature that doesn't answer 1 of the top 5 complaints, adding paid APIs, or submitting to Apple.

---

## Core Prompt
> “Read complaints.md. This is why people are unhappy with the apps we're replacing.
> Before you build any screen, tell me which complaint it answers.
> If a screen or feature doesn't answer 1 of the 5, ask me before building it.
> Build in SwiftUI. After every change, build the app, run it in the simulator, take a screenshot and check it yourself before telling me it works.”

Use Apple's Xcode plugin or **XcodeBuildMCP** (and optionally `ios-simulator-mcp`) to build, launch the simulator, tap through screens, inspect screenshots, and read logs.

## Architecture & Quality Standards
- **Native SwiftUI only:** Apple's standard controls—no custom tab bars or made-up buttons.
- **Accessibility identifiers** on every button, field, and screen (required for Maestro tests).
- **Demo mode** populated with **12 realistic items** so previews and screenshots are never empty.
- **Never edit `.pbxproj` by hand.**
- **One screen at a time:** after each screen, run a deliberate *"make it simpler and better"* pass.

## Visual Taste (No AI Slop)
Avoid purple gradients, nested cards inside cards, and overly rounded UI:
1. Study every reference screenshot (and its 1-line rationale) in `taste/` before designing any screen.
2. Stick to standard Apple controls so layout, sizing, and OS updates come for free.
3. Run **Unslop** (`claude plugin install unslop --marketplace heydamir/unslop`) to flag and fix AI-looking UI.
4. **Cross-model critique:** if Claude built the screen, ask Gemini what looks off (and vice versa).

## 3 Wedges Older Competitors Lack
1. **On-Device AI (Apple Foundation Models):**
   - Runs offline, keeps data on phone, **$0 inference cost**.
   - Small model (~4,000-token context): ideal for summarizing, tagging, extracting details from messy text, and structuring input—not an open-ended chatbot.
   - Always build a **fallback** for phones without Apple Intelligence.
   - For larger jobs (~8× context, harder reasoning), use Apple's private cloud model (free quota for Small Business Program developers under 2M first-time downloads; handle daily per-user limits gracefully).
2. **App Intents:**
   - Expose the **3 most common actions** to Siri, Shortcuts, and Spotlight using Apple's bundled plugin skills.
3. **One-Tap Import:**
   - Put `"Import from [the app they're leaving]"` on the first screen (if the competitor supports export) to remove switching friction.

## Anti-Copycat Warning
Apple rejects copycats. Use our own app name, design, and screenshots—never mention competitor names or use their logos anywhere in the app or store listing.
