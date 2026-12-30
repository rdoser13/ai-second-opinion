# AI Second Opinion Skill

One free skill that has Claude Code, Codex and Gemini check each other's marketing work. By [Ryan Doser](https://ryandoser.com/), MIT licensed. Install steps, real examples and the FAQ are in the [main README](https://github.com/rdoser13/ai-second-opinion).

## Example prompts

> Get a second opinion on this email before I send it.

> Have Codex and Gemini fact-check this blog post.

> I'm choosing between a newsletter and a podcast. Decide for yourself first, then ask the other two.

## Script options

| Option | What it does |
|---|---|
| `--check` | Shows which AI apps are installed |
| `--from claude` | The app you're working in, so it isn't asked |
| `--with codex,gemini` | Who to ask. Leave it out to ask every other installed app |
| `--type` | `copy`, `facts`, `plan`, `page` or `decision` |
| `--file`, `--question`, `--context` | The work, the question, the background |
| `--web` | Lets reviewers search the web. Always on for `facts` |
| `--model codex=NAME` | Uses a specific model instead of the app's default |
| `--print-prompt` | Prints a message to paste into any AI chat. Sends nothing |
| `--timeout 300` | Seconds to wait for each app |
