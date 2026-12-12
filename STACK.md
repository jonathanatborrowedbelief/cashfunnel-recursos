# STACK: 5 tools to add to Claude Code (Claude Code Setup, OmniRoute, Find Skills, Strix, Agent Reach)

Keyword: **STACK**

> Resource for the video about five plugins and skills for Claude Code. Jonathan / Ai.SystemsByJon, 10 Dec 2026.

**Claude Code** is Anthropic's AI coding agent. These five add-ons give it new abilities: **Claude Code Setup** (recommends the right setup for your project), **OmniRoute** (connects it to many AI providers), **Find Skills** (finds and installs new skills), **Strix** (tests your app like a hacker would) and **Agent Reach** (lets it read sites like Reddit, X, LinkedIn and Instagram). Below is what each one really does and how to install it. One correction first: **OmniRoute does not connect to 300 free providers. When the video was made it listed 423 providers in total, 66 of them with free access; today it lists 477, 75 of them with free access** (see "Honest limits").

**The sources (first checked 10 Dec 2026; rechecked 12 Dec 2026, 10:15 AM, America/Chicago):**

- Claude Code Setup: [Claude marketplace page](https://claude.com/marketplace/plugins/claude-code-setup) (195,067 installs) · [source on GitHub](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/claude-code-setup), in Anthropic's official plugin repo (49.7k stars)
- OmniRoute: [GitHub repo cheaper-inference/OmniRoute](https://github.com/cheaper-inference/OmniRoute) (93.7k stars, MIT license) · [omniroute.online](https://www.omniroute.online/) · [how they count free tiers](https://github.com/cheaper-inference/OmniRoute/blob/HEAD/docs/reference/FREE_TIERS.md)
- Find Skills: [skills.sh page](https://www.skills.sh/vercel-labs/skills/find-skills) (4.8M installs) · [source on GitHub](https://github.com/vercel-labs/skills/blob/main/skills/find-skills/SKILL.md), by Vercel Labs (43.3k stars, MIT license)
- Strix: [GitHub repo usestrix/strix](https://github.com/usestrix/strix) (80.1k stars, Apache-2.0 license) · [strix.ai](https://www.strix.ai/)
- Agent Reach: [GitHub repo Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach) (119.8k stars, MIT license) · [English README](https://github.com/Panniantong/Agent-Reach/blob/main/docs/README_en.md) · [install guide](https://github.com/Panniantong/Agent-Reach/blob/main/docs/install.md)
- These aren't my products, and I'm not affiliated with any of them. If the official pages say something different from this guide, the official pages win.

## What it does (and what it doesn't)

- **Claude Code Setup:** Anthropic's own plugin. It scans your project and recommends the top 1 or 2 options in each category: MCP servers (connections to outside tools), skills, hooks (automatic actions), subagents and slash commands. It's read-only: it recommends, and you decide what to install.
- **OmniRoute:** a free, open-source gateway that runs on your computer. Claude Code talks to one local address, and OmniRoute sends each request to one of the AI providers you connected. When one hits its limit, it moves to the next. It doesn't give you free tokens itself: you bring your own accounts.
- **Find Skills:** a skill that helps your agent find other skills. Ask "find a skill for X" and it checks the [skills.sh](https://www.skills.sh/) directory, shows you options with their install counts, and can install the one you pick.
- **Strix:** an open-source security testing tool. Its AI agents "act just like real hackers": they run your app, look for vulnerabilities and prove them with a working example. It can also suggest fixes.
- **Agent Reach:** a tool that lets your agent search and read 14 sources, including Reddit, X, LinkedIn, Instagram, YouTube and GitHub. It only reads: it never posts, comments or sends messages.

## Requirements

- [Claude Code](https://code.claude.com/docs/en/overview) installed and working.
- **OmniRoute:** Node.js 22.22.2 or later in the 22.x line, or 24 to 26, plus an account with each provider you want to use.
- **Find Skills:** Node.js 22.20 or later.
- **Strix:** Docker (running), plus an API key from an AI provider. A ChatGPT Plus/Pro subscription also works.
- **Agent Reach:** permission for your agent to run terminal commands. It installs a small helper called `uv` if you don't have it.

## How to use it (step by step)

### 1. Claude Code Setup

1. In Claude Code, type:
   ```
   /plugin install claude-code-setup@claude-plugins-official
   ```
2. Open your project and ask: "recommend automations for this project".
3. Install only the recommendations that fit what you're building.

### 2. OmniRoute

1. In a terminal, install it and start it:
   ```sh
   npm install -g --ignore-scripts --include=optional omniroute
   omniroute
   ```
2. Open the dashboard at `http://localhost:20128`, connect at least one provider and create an OmniRoute key under API Keys.
3. Point Claude Code at it. This opens a picker for the provider and model, then writes Claude Code's settings file (`~/.claude/settings.json`), so make a copy of that file first:
   ```sh
   omniroute configure claude
   ```
   To try it without changing any settings, use `omniroute run claude --model <provider/model>` instead.

### 3. Find Skills

1. In a terminal, from your project folder:
   ```sh
   npx skills add https://github.com/vercel-labs/skills --skill find-skills
   ```
   Add `-g` to make it available in all your projects.
2. In Claude Code, ask: "find a skill for testing my React app" (or whatever you need).
3. Check who made a skill and how many installs it has before you say yes.

### 4. Strix

1. Start Docker, then install Strix:
   ```sh
   curl -sSL https://strix.ai/install | bash
   ```
2. Set your model and key (this example uses OpenRouter):
   ```sh
   export STRIX_LLM="openrouter/z-ai/glm-5.3"
   export LLM_API_KEY="your-api-key"
   ```
3. Scan your own app's folder, then open the results:
   ```sh
   strix --target ./app-directory
   strix view
   ```
4. Optional: let Claude Code run it for you with `npx skills add usestrix/strix`.

### 5. Agent Reach

1. Paste this into Claude Code:
   ```
   Install Agent Reach: https://raw.githubusercontent.com/Panniantong/Agent-Reach/main/docs/install.md
   ```
2. Web, YouTube and GitHub work right after install. For the others, ask: "add Reddit", "add LinkedIn", "add Twitter" or "add Instagram".
3. Tell it to use a secondary account for the sites that need a login.
4. Ask in plain words, for example: "search Reddit for complaints about invoicing apps".

Don't install the `agent-reach` package from PyPI. The project says that package isn't theirs.

## Honest limits

- **OmniRoute: "over 300 free AI providers" is wrong.** The video says it. On 10 Dec 2026 the README said **"423 providers, 66 with free access"** (the line shown in the video). On 12 Dec 2026 it says **"477 providers, 75 with free access."** The list grows often, so check the README for today's number. A looser count on the same page, "140+ with a free offer", includes trials and signup credits. The only free count above 300 is 341 "catalog rows with free access", and that counts provider and model combinations, not providers.
- **OmniRoute: "almost unlimited usage" is too strong.** Its docs put the real total at about **135 million free tokens a month**, and only if you open an account with every provider that publishes a quota. The "11.8B" on its page adds up every catalog row, and its docs say 94.3% of that comes from offers that no longer exist. Each provider sets its own limits and terms, and some don't allow use through a gateway.
- **OmniRoute: free usage isn't extra Claude usage.** When you're on a free provider, Claude Code is running on another company's model, so quality varies. Your code and prompts also go to that provider, so don't send private work without checking its privacy terms.
- **Agent Reach: not "anything off the internet".** It covers a fixed list of 14 channels, one of which is general web pages. On LinkedIn it searches and reads **job posts**, not people's profiles.
- **Agent Reach: no paid API key, but you do need logins.** Reddit, X and Instagram need your own account, and so does searching inside LinkedIn. It copies that site's login from your Chrome. The project warns that platforms may restrict accounts used for automation, so use a secondary account and check each site's rules.
- **Agent Reach: X and Instagram are "experimental".** The README says they can "break at any time".
- **Strix: only test apps you own** or have written permission to test. Unauthorized testing is illegal in most places.
- **Strix won't find every problem.** A clean report doesn't prove your app is safe. If you handle payments or personal data, have a person review it too.
- **Strix with Claude models:** the README says Claude Opus 5.5 needs approval through Anthropic's Cyber Verification Program. Its recommended model is GLM-5.3.
- **Not all five are "plugins or skills" in the strict sense.** Claude Code Setup is a plugin and Find Skills is a skill. OmniRoute is a local gateway. Strix and Agent Reach are command-line tools that also add skills to your agent.
- **Skills and plugins can run commands on your computer.** Install only from sources you trust.

## Cost

- Claude Code Setup: free plugin. It uses your normal Claude Code usage.
- OmniRoute: free and open source (MIT). Free providers cost $0 within their limits, and paid providers charge you directly.
- Find Skills: free and open source.
- Strix: the tool is free and open source (Apache 2.0). You pay your AI provider for each scan. Strix Cloud is a separate hosted service.
- Agent Reach: free and open source (MIT), with "zero API fees". Turning speech into text needs a Groq or OpenAI key.

## Credits

- Claude Code Setup by Isabella He at Anthropic. OmniRoute by Diego Souza and contributors (Cheaper Inference). Find Skills by Vercel Labs. Strix by the Strix team. Agent Reach by Panniantong and contributors. Links to each are at the top.

---
Keyword: **STACK** · Jonathan / Ai.SystemsByJon

Want help setting this up for your business? DM **@ai.systemsbyjon**.
