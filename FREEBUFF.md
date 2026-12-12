# FREEBUFF: a free, ad-funded, open-source coding agent (Freebuff, the new name of Codebuff)

Keyword: **FREEBUFF**

> Resource for the video about Freebuff, the free coding agent you pay for with ads instead of a subscription. Jonathan / Ai.SystemsByJon, 12 Dec 2026.

**Freebuff** is a coding agent, like Claude Code: you describe what you want, and it reads your project, edits the files, runs commands and checks its own work. It works in your terminal, in a desktop app, in the browser and on your phone. Instead of a subscription it shows ads: a small banner marked "Ad" above the box where you type. It's made by the team behind Codebuff (codebuff.com now redirects to freebuff.com). Below is what it really offers today and how to set it up. Two corrections first: **GLM 5.3 is no longer one of Freebuff's models, and GPT-6 Luna now needs a paid plan for new accounts.** The free model you get every day is **DeepSeek V4.1 Flash** (see "Honest limits").

**The sources (checked 12 Dec 2026, 10:19 to 10:45 AM; rechecked 12 Dec 2026, 1:10 PM, America/Chicago):**

- Freebuff: [freebuff.com](https://freebuff.com/) · [plans and hours per model](https://freebuff.com/plans) · [how it's free](https://freebuff.com/docs/free) · [terminal docs](https://freebuff.com/docs/cli)
- Source code: [GitHub repo CodebuffAI/freebuff](https://github.com/CodebuffAI/freebuff) (14.7k stars, Apache-2.0 license)
- The models: [DeepSeek V4.1 Flash](https://api-docs.deepseek.com/news/news260910) · [GPT-6 Sol and Luna (OpenAI)](https://openai.com/index/introducing-gpt-6-sol-and-luna/) · [GLM-5.3 (Z.ai)](https://z.ai/blog/glm-5.3)
- The paid plans it compares against: [Claude pricing](https://claude.com/pricing) · [ChatGPT pricing](https://chatgpt.com/pricing)
- This isn't my product, and I'm not affiliated with it. Free AI offers change fast. If the official pages say something different from this guide, the official pages win.

## What it does (and what it doesn't)

- **It's a full coding agent.** Freebuff splits each task across specialized helper agents (its README counts 9): some find the right files, some make the changes and run commands, and some review the result before handing it back. It has per-turn undo.
- **It runs where you work.** Terminal (CLI), desktop app for macOS, Windows and Linux, a browser workspace, and iPhone and Android apps. It also has a website builder and a chat mode.
- **It's paid for by ads.** You see "a banner above the composer, marked Ad, and the odd sponsored card". In the terminal it's a short sponsored line or box. You don't have to watch anything: it's a text ad, not a video.
- **Free plan today:** a pool of **30 hours a day**, refilled at midnight in your timezone. Spent on one model, that's about **15 hours of DeepSeek V4.1 Flash**, **10 hours of DeepSeek V4.1 Flash Fast** or **30 hours of DeepSeek V4.1 Flash Efficient**. Six smaller models are listed as **unlimited**: Solar Pro 4, Solar Mini 4.5, Muse Ember 1.1, Beam 1.0, Nemotron 3.5 Lightning and Glyph Cluster. That's 9 models on the free plan.
- **Paid plans are optional:** Starter $8, Plus $25 and Pro $60 a month give you more hours and unlock GPT-6 Luna, GPT-6.1 Terra, Muse Spark 1.3, Muse Ember and Claude Haiku 5.5. With a plan, GPT-6 Luna gets about 12 hours a day on Starter, 20 on Plus and 33 on Pro.
- **Bring your own:** if you already pay for Claude or ChatGPT, the desktop app can run Claude Code or Codex in tabs with your own account. That doesn't use your free hours.
- **It isn't Claude.** The free models are DeepSeek and smaller models, not Anthropic's or OpenAI's top models.

## Requirements

- A Freebuff account (free, no card). You sign in with `freebuff login`.
- For the terminal version: Node.js and npm.
- For the desktop app: macOS 13 or later, Windows or Linux.
- Full access depends on your country. Other countries and VPN connections still work, but in a "limited" mode with smaller allowances.

## How to use it (step by step)

### Option A: in your terminal (CLI)

1. Install it:
   ```sh
   npm install -g freebuff
   ```
2. Go to your project folder and start it:
   ```sh
   cd ~/my-project
   freebuff
   ```
3. Sign in when it asks (or run `freebuff login` first).
4. Describe what you want, in plain words. For example: "rename every `userId` field to `accountId` and update the tests".
5. Useful commands inside it: `/review` (review the changes), `/new` (new chat), `/history` (open an earlier chat). `freebuff --continue` picks up your last chat.

### Option B: desktop or browser

1. Go to [freebuff.com](https://freebuff.com/) and pick "Open in browser", or download the desktop app.
2. Open or connect your project, then type your task in the box at the bottom.

### Pick the right model for the job

- Long, repetitive tasks (renaming, cleaning up files, writing tests, docs): use **DeepSeek V4.1 Flash Efficient**. It stretches your 30 hours the furthest.
- Harder changes: use **DeepSeek V4.1 Flash** or **Flash Fast**. They use your hours faster.
- Check the model picker before you start: it shows the current list and any data-use notice for each model.

## Honest limits

- **GLM 5.3 isn't offered.** The video says you get "up to 20 hours of GLM 5.3". On 12 Dec 2026 GLM doesn't appear anywhere on Freebuff's site or in its model list. The free model with the most hours is DeepSeek V4.1 Flash Efficient: **30 hours a day**.
- **GPT-6 Luna isn't free for new accounts.** The video says "around 5 hours of GPT-6 Luna" a day. On the free plan it now says "Paid plan". Accounts created before November 3 keep it for now. A plan from $8 a month gives about 12 hours a day.
- **The free DeepSeek model is "V4.1 Flash".** DeepSeek hasn't released a bigger "V4.1 Pro" yet.
- **"Unlimited" has limits.** Freebuff calls itself unlimited, but you get a daily pool of hours, each session lasts an hour, and "fair-use limits apply. A session may pause or stop even with allowance remaining." Hours don't roll over to the next day.
- **The ads use your data.** The README says Freebuff may use your messages and how you use the app "to personalize ads and train ad models", and that "some models and features collect limited data for advertising, AI training, and sharing or selling with third parties." It says it doesn't give your project files to advertisers. Don't use it on client code or anything private without reading the [Privacy Policy](https://freebuff.com/privacy-policy).
- **"Open source" means the app and agents.** The code is on GitHub under Apache-2.0. The free models run on Freebuff's servers and are paid for by the ads, so you can't run the free service yourself.
- **Allowances change often.** The plans page says "Model costs and usage allowances may change" during beta. Check [freebuff.com/plans](https://freebuff.com/plans) before you rely on a number.
- **Comparison prices in the video are right.** Claude Pro is $20 a month ($17 a month if paid yearly) and Max is $100. ChatGPT Plus is $20 a month and Pro starts at $100. Claude Code is included from Pro up.

## Cost

- Freebuff: **$0** on the free plan, no card needed. Optional plans: Starter $8, Plus $25, Pro $60 a month (or $75, $235, $560 a year).
- The code is free and open source (Apache-2.0).
- If you connect your own Claude, ChatGPT or API key, that provider bills you as usual.

## Credits

- Freebuff by the Codebuff team (CodebuffAI, backed by Y Combinator). DeepSeek V4.1 Flash by DeepSeek. GPT-6 Luna by OpenAI. GLM-5.3 by Z.ai. Links are at the top.

---
Keyword: **FREEBUFF** · Jonathan / Ai.SystemsByJon

Want help setting this up for your business? DM **@ai.systemsbyjon**.
