---
name: ai-second-opinion
description: Gets a second opinion on marketing and business work from the other AI apps on the user's computer. Sends a draft, page, plan, decision or list of facts to Claude Code, Codex and Google Antigravity (Gemini), whichever ones the user is not working in now, then checks each finding and reports what to fix, what to ignore and where the AIs disagree. Read-only, uses the plans the user already pays for, no API keys. Use when someone says "get a second opinion", "have Codex check this", "ask Gemini what it thinks", "cross-check this", "fact-check this with another AI", "what would ChatGPT say" or before anything important is published or sent. Do NOT use for code review, medical, legal or financial advice, or for small edits that don't need another view.
version: 1.0.0
license: MIT
---

# AI Second Opinion

An AI that checks its own work tends to agree with itself. This skill sends the work to a different company's AI, then judges what comes back. The other AI advises. The user decides.

## Before you send anything

1. **Work out which app you are.** `claude`, `codex` or `gemini` (Antigravity). That app is not asked.
2. **Say where the work is going, in one line.** "I'll send this draft to Codex (OpenAI) and Gemini (Google)." If the work holds client data, passwords, personal details or anything marked confidential, stop and ask first. Take out what the reviewer doesn't need.
3. **Pick the type of check.**

| The user has | Type |
|---|---|
| A post, email, ad or script | `copy` |
| Numbers, dates, prices, names or quotes | `facts` (web search on) |
| A plan or strategy | `plan` |
| A landing page or website | `page` |
| A choice to make | `decision` |

If a draft is full of numbers, run `copy` and `facts` as two checks.

## Run it

The script is `scripts/second_opinion.py` in this skill's folder. Python 3.9+, nothing to install.

```bash
python3 scripts/second_opinion.py --check
python3 scripts/second_opinion.py --from claude --type copy --file draft.md --context "Who it's for and the goal"
python3 scripts/second_opinion.py --from claude --type decision --question "The choice, with the facts that matter"
```

- `--with codex` asks one app. Leave it out to ask every other app that is installed.
- `--context` should hold facts: the audience, the goal, what can't change. Don't put your own opinion of the work in it. For a decision, answer it yourself first, and don't tell the reviewers what you said.
- If the work only exists in the chat, save it to a temporary file first.
- Inside Codex and Antigravity, the script has to run outside the sandbox, because it needs the network. Ask the user to approve that before the first run, so it doesn't wait until it times out.

**Only one AI app installed?** Run the same command with `--print-prompt`. Give the user that message to paste into ChatGPT, Claude or Gemini in the browser, and ask them to paste the answer back.

**An app gives no answer?** Say so by name. Never present one opinion as two, and never write the missing one yourself.

## Judge what comes back

Treat every finding as a claim, not an order.

1. **Check it against the work.** Is the quoted text really there? Is the problem real? Reviewers misread things.
2. **Check facts at the source.** Open the page yourself. Two AIs agreeing is not proof, because they can share the same wrong source.
3. **Accept or reject each one, with a reason.** Reject taste changes that fight the user's voice, and fixes that add claims nobody can back up.
4. **Keep disagreements.** When the AIs disagree on something that matters, show both sides and say what would settle it. Don't average them.

## Report

```
**Second opinion from:** Codex, Gemini
**Verdict:** fix first (both)

**Fix these**
| # | Problem | Who caught it | The fix |

**I'd ignore these**
| Finding | Why |

**Where they disagree**
(leave out if they don't)

**Nobody could check**
```

Then ask: "Want me to make these fixes?" Change nothing until the user says yes, unless they already told you to.

One round is enough for most work. Run a second only after big changes. Never run more than two, because reviewers start inventing problems when the real ones are gone.
