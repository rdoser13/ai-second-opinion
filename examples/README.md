# Real runs

Both runs are from December 30, 2026, on the plans I pay for. AI answers change from run to run, so yours won't match word for word.

## 1. An email with four planted problems

[sample-email.md](sample-email.md) is a made-up launch email for a made-up app. I planted four things that don't add up.

| Planted problem | Codex | Gemini | Claude |
|---|---|---|---|
| Sale "ends tonight" in the subject, "by Friday" in the email | Flagged | Flagged | Flagged |
| "More than 400 cafes", then "250 happy cafes" | Flagged | Flagged | Flagged |
| "Setup takes 10 minutes", then "book a 45-minute call" | Flagged | Flagged | Flagged |
| "No credit card needed. Enter your card at checkout" | Flagged | Flagged | Flagged |

All three also flagged the "In today's fast-paced world" opener and the "Learn more" link. Codex and Gemini ran together in about 12 seconds. Claude ran on its own with the `page` check, so its brief was slightly different.

## 2. Four facts, checked on the web

[sample-facts.md](sample-facts.md) has four statements. I planted two mistakes and turned out to have made a third.

| Statement | Codex | Gemini |
|---|---|---|
| Google bought YouTube for $2.65 billion (it was $1.65 billion) | Caught | Caught |
| Yandex helped create Schema.org (it joined months later) | Caught | Caught |
| Search Console "launched under the name Google Webmaster Tools" (it started as [Google Sitemaps](https://developers.google.com/search/blog/2006/08/new-name-better-reflects-our)) | Caught | Missed |
| Gmail launched in 2004 with 1 GB of storage (true) | Supported | Supported |

I wrote that Search Console line believing it was right. One AI let it through and the other caught it, which is why the skill tells your AI to keep disagreements and open the source.
