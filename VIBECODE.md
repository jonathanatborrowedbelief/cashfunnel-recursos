# VIBECODE: 4 plugins to install before you vibe code with Claude Code (Ponytail, OmniRoute, Graphify, Agent Skills)

Keyword: **VIBECODE**

> Resource for the video about four plugins to install before you vibe code with Claude Code. Jonathan / Ai.SystemsByJon, 12 Dec 2026.

**Claude Code** is Anthropic's AI coding agent. These four add-ons make it work better: **Ponytail** (makes it write less code and use fewer tokens), **OmniRoute** (connects it to many AI providers and switches when one hits a limit), **Graphify** (turns your project into a map it can search) and **Agent Skills** (a pack of step-by-step workflows that senior engineers follow). Below is what each one really does and how to install it. Three corrections first: **Ponytail cuts output tokens by 45%, not "over 50%"** (code is cut by 53%). **OmniRoute does not connect to 300 free providers: it lists 477 providers, 75 of them with free access.** **Agent Skills has 26 skills, not 24.** Details in "Honest limits".

**The sources (checked 12 Dec 2026, 10:20 to 10:40 AM; rechecked 12 Dec 2026, 1:10 PM, America/Chicago):**

- Ponytail: [GitHub repo DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) (210k stars, MIT license) · [ponytail.dev](https://ponytail.dev) · [benchmark details](https://github.com/DietrichGebert/ponytail/blob/main/benchmarks/results/2026-10-07-agentic.md)
- OmniRoute: [GitHub repo cheaper-inference/OmniRoute](https://github.com/cheaper-inference/OmniRoute) (93.7k stars, MIT license) · [omniroute.online](https://omniroute.online)
- Graphify: [GitHub repo Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) (160k stars, Apache-2.0 license; it moved from safishamsi/graphify) · [graphify.com](https://graphify.com) · [docs](https://docs.graphify.com)
- Agent Skills: [GitHub repo addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) (124k stars, MIT license) · [skills.addy.ie](https://skills.addy.ie) · author: [addyosmani.com](https://addyosmani.com/)
- These aren't my products, and I'm not affiliated with any of them. If the official pages say something different from this guide, the official pages win.

## What it does (and what it doesn't)

- **Ponytail:** a plugin (and skill) that makes your agent "think like the laziest senior dev in the room": before writing code it checks whether the code is needed at all, whether the project or the platform already has it, and only then writes the minimum. Its own benchmark in Claude Code (39 tasks, Opus 5.5, 5 runs each) reports **−53% code, −41% time, −26% cost and −45% output tokens**, with hidden correctness and safety checks at **96% without it and 97% with it**. In Claude Code it also adds a small band above the prompt with the task's cost, tokens and test status.
- **OmniRoute:** a free, open-source gateway that runs on your computer. Claude Code talks to one local address, and OmniRoute sends each request to one of the AI providers you connected. When one hits its limit, it moves to the next. It doesn't give you free tokens itself: you bring your own accounts.
- **Graphify:** type `/graphify` in Claude Code and it maps your project (code, docs, PDFs, images) into a **knowledge graph**. Your agent can then **query the graph instead of grepping through files**, so it doesn't keep re-reading the same files to find how things connect. Code is parsed on your machine; docs and images go to your assistant's model.
- **Agent Skills:** Addy Osmani's pack of **26 skills** (25 lifecycle skills plus one that picks the right skill) and 10 slash commands (`/spec`, `/plan`, `/build`, `/test`, `/review`, `/ship` and more). Each skill is a step-by-step workflow with checks, written the way senior engineers work: spec before code, small steps, tests, review before you ship.

## Requirements

- [Claude Code](https://code.claude.com/docs/en/overview) installed and working.
- **Ponytail:** nothing else. The band above the prompt needs Claude Code 2.1.290 or later, in the terminal or the desktop app.
- **OmniRoute:** Node.js (see the README for supported versions), plus an account with each provider you want to use.
- **Graphify:** Python 3.11.5 to 3.14 and `uv` (or `pipx`).
- **Agent Skills:** nothing else. If the marketplace step fails with an SSH error, use the HTTPS form shown below.

## How to use it (step by step)

### 1. Ponytail

1. In Claude Code, type these as two separate prompts:
   ```
   /plugin marketplace add DietrichGebert/ponytail
   ```
   ```
   /plugin install ponytail@ponytail
   ```
2. Start a new session and work as usual. `/ponytail-review` reviews your changes; `/ponytail band` hides or shows the band.
3. Only install it from `DietrichGebert/ponytail` on GitHub or `@dietrichgebert/ponytail` on npm. The author says it never ships `.exe` or `.dll` files.

### 2. OmniRoute

1. In a terminal, install it and start it:
   ```sh
   npm install -g omniroute
   omniroute
   ```
2. Open the dashboard at `http://localhost:20128`, connect at least one provider and create an OmniRoute key under API Keys.
3. Point Claude Code at it. This lets you pick the provider and model, then writes Claude Code's settings file (`~/.claude/settings.json`), so make a copy of that file first:
   ```sh
   omniroute configure claude
   ```

### 3. Graphify

1. In a terminal:
   ```sh
   uv tool install graphifyy      # note the double y; or: pipx install graphifyy
   graphify install               # sets it up for Claude Code
   ```
2. In Claude Code, inside your project, type:
   ```
   /graphify .
   ```
3. Ask questions about your code as usual; Claude Code now checks the graph first.

### 4. Agent Skills

1. In Claude Code:
   ```
   /plugin marketplace add addyosmani/agent-skills
   /plugin install agent-skills@addy-agent-skills
   ```
   If you get an SSH error, use `/plugin marketplace add https://github.com/addyosmani/agent-skills.git` for the first line.
2. Other agents (Cursor, Codex and more): `npx skills add addyosmani/agent-skills` installs all 26 skills.
3. Start with `/spec` for a new feature, then `/plan`, `/build`, `/test`, `/review`, `/ship`.

## Honest limits

- **Ponytail: "cuts your token usage by over 50%" is too strong.** Its README says **−45% output tokens** (−53% lines of code, −26% cost). These are the author's own benchmark numbers on 39 tasks, not a guarantee for your project.
- **Ponytail: "without losing you any accuracy at all"** matches its own tests (correctness and safety checks 96% → 97%; all 30 security runs passed), but that's one benchmark. Keep your own tests.
- **OmniRoute: "over 300 other free AI providers" is wrong.** The video says it. On 12 Dec 2026 the README says **"477 providers, 75 with free access."** (Its GitHub description still shows an older count: 423 and 66.) A looser count, "with a free offer" (the page shows both 140+ and 170+), includes trials and signup credits.
- **OmniRoute: "almost unlimited usage" is too strong.** The README's "~11.8B free tokens a month" adds up every catalog row, including offers that have ended. Counting each shared quota once, it says **about 135 million a month**. Each provider sets its own limits and terms, and some don't allow use through a gateway.
- **OmniRoute: free usage isn't extra Claude usage.** On a free provider, Claude Code runs on another company's model, so quality varies. Your code and prompts also go to that provider, so check its privacy terms before sending private work.
- **Graphify: the README doesn't give a token-savings number.** It says your agent can query the graph instead of grepping files. How much it saves depends on your project.
- **Graphify: not everything stays local.** Code is parsed on your machine, but docs, PDFs and images are sent to your assistant's model (or a Gemini key in headless mode).
- **Agent Skills: it's 26 skills, not 24.** The README says "The pack includes 26 skills total".
- **Agent Skills' author:** Addy Osmani spent over 14 years at Google, "most recently as a Director at Google Cloud AI", running Cloud AI Developer Experience and Technical Evangelism. Today he is a Member of Technical Staff at Anthropic and works on Claude Code (his site, 12 Dec 2026).
- **Plugins and skills can run commands on your computer.** Install only from the official repos linked above.

## Cost

- Ponytail: free and open source (MIT). It uses your normal Claude Code usage.
- OmniRoute: free and open source (MIT). Free providers cost $0 within their limits; paid providers charge you directly.
- Graphify: the open-source tool is free (Apache 2.0) and building the graph from code uses no AI credits. Graphify (app.graphify.com) is a separate hosted service with a free start.
- Agent Skills: free and open source (MIT).

## Credits

- Ponytail by Dietrich Gebert. OmniRoute by Diego Souza and contributors (Cheaper Inference). Graphify by Graphify Labs. Agent Skills by Addy Osmani. Links to each are at the top.

---
Keyword: **VIBECODE** · Jonathan / Ai.SystemsByJon

Want help setting this up for your business? DM **@ai.systemsbyjon**.
