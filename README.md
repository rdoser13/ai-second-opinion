# AI Second Opinion: Make Claude Code, Codex and Gemini Check Each Other's Work

[![Agent Skills](https://img.shields.io/badge/format-SKILL.md%20(Agent%20Skills)-2563eb)](https://agentskills.io) [![Claude Code plugin](https://img.shields.io/badge/Claude%20Code-plugin-d97757)](#install) [![License: MIT](https://img.shields.io/badge/license-MIT-16a34a)](LICENSE)

**AI Second Opinion is a free skill that gets another AI to check your marketing before you publish it.** Ask Claude Code for a second opinion and it sends your draft to Codex (OpenAI) and Google Antigravity (Gemini), checks what they say, and gives you one short list: what to fix, what to ignore and where the AIs disagree. It works from any of the three apps.

It's made for marketers and business owners, so it checks emails, posts, web pages, facts, plans and decisions. It uses the AI plans you already pay for. There are no API keys to set up.

**[Install the free skill](#install)** · [What it checks](#what-it-can-check) · [Real results](#real-results) · [Privacy](#what-the-other-ai-can-and-cant-do) · [Use it in a browser chat](browser-prompts.md) · [FAQ](#faq)

![How AI Second Opinion works: your draft goes to Claude Code, Codex and Gemini, and you get one list of what to fix, what to ignore and what to decide](assets/ai-second-opinion.png)

## At a glance

| Question | Answer |
|---|---|
| What does it cost? | The skill is free (MIT). Each check counts toward the usage limits on your AI plans |
| What do I need? | Two of these apps on your computer: [Claude Code](https://claude.com/product/claude-code), [Codex](https://openai.com/codex/) or [Google Antigravity](https://antigravity.google/), plus Python 3.9 or newer (your AI app can install it for you) |
| Which computers? | Tested on a Mac. Not tested on Windows or Linux yet |
| What if I only use a chat website? | Copy a [ready-made prompt](browser-prompts.md) into ChatGPT, Claude or Gemini |
| Do I need to code? | No. You ask in plain English |
| Do I need API keys? | No |
| Can the other AI change my files? | No. It gets the text and sends back an opinion |
| How long does it take? | About 12 seconds for two AIs to check a short email in my test |

## Install

**The easy way.** Paste this into Claude Code, Codex or Antigravity:

```
Install the skill from https://github.com/rdoser13/ai-second-opinion for me. Then check which of my AI apps it can use.
```

Then try it on something small:

> Get a second opinion on this email before I send it: [paste your email]

<details>
<summary><b>Other ways to install</b> (plugins, npx, by hand)</summary>

**Claude Code plugin** (inside a Claude Code session):

```
/plugin marketplace add rdoser13/ai-second-opinion
/plugin install ai-second-opinion@ai-second-opinion
```

**Codex plugin:**

```bash
codex plugin marketplace add rdoser13/ai-second-opinion
codex plugin add ai-second-opinion@ai-second-opinion
```

**Any app that reads skills,** with the open-source [`skills` CLI](https://github.com/vercel-labs/skills):

```bash
npx skills add rdoser13/ai-second-opinion
```

**By hand:** copy the `skills/ai-second-opinion` folder into `~/.claude/skills/` for Claude Code, or `~/.agents/skills/` for Codex and Antigravity.

</details>

## What it can check

| Say this | What the other AIs look for |
|---|---|
| "Get a second opinion on this email" | Claims that contradict each other, confusing parts, weak next steps, lines that sound like AI |
| "Fact-check this post with Codex and Gemini" | Sources for the numbers, dates, prices, names and quotes, with links to what they found |
| "What's wrong with this plan?" | The weakest assumption, missing steps, a cheap test to run first |
| "Would a stranger understand this landing page?" | An unclear first screen, unanswered questions, claims with no proof |
| "Newsletter or podcast? Ask the others too" | Their own answer, the best case against it and what would change their mind |

## Real results

I wrote a fake launch email and planted four things that don't add up. Then I asked all three AIs to review it.

| Planted problem | Codex | Gemini | Claude |
|---|---|---|---|
| Sale "ends tonight" in the subject, "by Friday" in the email | Flagged | Flagged | Flagged |
| "More than 400 cafes", then "250 happy cafes" | Flagged | Flagged | Flagged |
| "Setup takes 10 minutes", then "book a 45-minute call" | Flagged | Flagged | Flagged |
| "No credit card needed. Enter your card at checkout" | Flagged | Flagged | Flagged |

Facts were harder. I gave Codex and Gemini four statements with two planted mistakes. Both caught both. Codex also caught a third mistake that I didn't know I'd made: Google Search Console started out as "Google Sitemaps". Gemini let that one through.

So one extra opinion helps, and two can still disagree. That's why the skill shows you disagreements and tells your AI to open the source before it changes a fact. [See the test files and full results](examples/).

*Two small tests, run December 30, 2026. AI answers change from run to run.*

## Why not ask the same AI to check itself?

You can, and it catches some things. But the AI that wrote a draft has already decided it was good. A model from a different company was trained differently, so it can notice different problems.

It isn't proof, though. Two AIs can repeat the same wrong fact. Use this to find problems faster, then make the call yourself.

## What the other AI can and can't do

Each reviewer runs in an empty temporary folder with these limits set by its own app, not by asking nicely:

| | Claude Code | Codex | Antigravity (Gemini) |
|---|---|---|---|
| Read your files | No | No | No |
| Change your files | No | No | No |
| Run commands | No | No | No |
| Use your connected apps (Gmail, Canva and so on) | No | No | No |
| Search the web | Only for fact checks | Only for fact checks | It can still search |

The text you ask about does go to the other company (Anthropic, OpenAI or Google) under your own account with them. The skill tells you where it's going and asks first if the work looks private. Leave out client secrets, passwords and personal details.

## FAQ

### How do I get Codex to review Claude's work?

Install this skill in Claude Code, sign in to Codex on the same computer, then say "have Codex check this". Claude sends the work to Codex, reads the answer and tells you which points are worth fixing.

### Can Claude Code and Gemini work together?

Yes. Google's Antigravity app includes a command line version of Gemini that Claude Code can call. This skill does that for you with Gemini's file, command and app access switched off. It can still search the web.

### Does this work in the regular ChatGPT or Claude chat?

The automatic version doesn't, because it needs apps that run on your computer. You can still do it by hand: copy one of the [browser prompts](browser-prompts.md), paste it into a different AI from the one that wrote your draft, and add your work.

### Does it use up my Claude, ChatGPT or Google plan?

Yes, a little. Each check is one message to each AI you ask. Say "only ask Codex" to use less.

### Is this for code reviews?

No. For code, use [Council](https://github.com/chaseai-yt/council) or [Trail of Bits' second-opinion plugin](https://github.com/trailofbits/skills). This one is for writing, facts, pages, plans and decisions.

### Can I use it for medical, legal or financial advice?

No. It checks marketing and business work. Ask a professional for those.

### Which models does it use?

Whatever each app uses by default, so it doesn't go stale when a new model comes out. To choose one, add `--model codex=NAME`.

## If something doesn't work

| You see | Do this |
|---|---|
| "Not installed on this computer" | Install the app, open it once and sign in |
| "No usable answer" | Update the app and sign in again. Older versions may not have the safety settings this skill needs, and it won't run without them |
| It waits a long time inside Codex or Antigravity | These apps block the internet by default, and the skill needs it to reach the other AI. Approve that one script when the app asks. The limits on the reviewers stay the same, because each reviewer's own app sets them |
| "No answer after 300 seconds" | Try again, or send a shorter piece |

What I've tested: macOS, with Claude Code, Codex and Antigravity each asking and each answering. I haven't tested Windows or Linux. If something breaks, [open an issue](https://github.com/rdoser13/ai-second-opinion/issues).

## More free skills and guides

- [Free AI Marketing Guide](https://guide.ryandoser.com/?utm_source=github-ai-second-opinion): my free skills, tools and templates in one place
- [AI SEO Skills](https://github.com/rdoser13/ai-seo-skills): 12 free skills for Google and AI search
- [Free Claude Skills](https://github.com/rdoser13/free-claude-skills): 16 free marketing skills
- [How I use Claude Code and Codex together](https://ryandoser.com/claude-code-and-codex-together/)
- [Antigravity vs Claude Code](https://ryandoser.com/antigravity-vs-claude-code/)

Want help setting this up? I answer questions on weekly live calls in [AI Marketing Insiders VIP](https://community.ryandoser.com/?utm_source=github&utm_medium=referral&utm_campaign=ai-second-opinion).

## About the author

[Ryan Doser](https://ryandoser.com) is an AI-first marketer who uses Claude Code, Codex and Antigravity to run his business. He makes AI marketing tutorials for 42K+ subscribers on [YouTube](https://www.youtube.com/@RyanDoserAI).

## License

[MIT](LICENSE). Use it, change it and share it, including for client work.
