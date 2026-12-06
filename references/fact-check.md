# Fact check - the 3-pass method

One wrong number in the hook can sink a whole video: the comments fill with corrections and the trust is gone. Run this on every script that states facts (numbers, dates, names, "first", "biggest", quotes, history, health, money, science). Skip it only for pure fiction and for scripts with no factual claims; say "No factual claims, fact check skipped" in that case.

Use web search (WebSearch, or the web-fetch agent for specific pages) when it's available. If it isn't, do Pass 1 and Pass 3, mark every claim `CAN'T VERIFY`, and tell the user which claims to check before publishing.

---

## Pass 1 - Extract every claim

Go line by line through the VO, the on-screen text, the hook bank and the caption. On-screen text and hooks are where most errors hide. Pull out anything that could be true or false.

| # | Claim (exact wording) | Where | Type | How sure (high / medium / low) | Could it change over time? |
|---|---|---|---|---|---|
| 1 | "first company to hit $5 trillion" | Hook, text | record / number | medium | yes (market value moves daily) |

Types: number/stat, date, record ("first", "only", "biggest"), quote, person/role ("CEO of"), cause-effect claim, health/medical, legal/financial, history, product claim.

## Pass 2 - Verify each claim

For each claim:
1. Find the **best source**: the original first (company filing, official statistic, peer-reviewed study, the person's own words, government data), then high-quality reporting. Avoid content farms, AI summaries and quote sites.
2. Note the **source date**. Present-tense claims ("is the richest", "runs the company") must be true *today*.
3. Give a **verdict** and a **safer rewrite** where needed.

| # | Verdict | Source (title, publisher, date, link) | Safer wording |
|---|---|---|---|
| 1 | NEEDS REWORDING | ... | "became the first company to hit $5 trillion, in [month year]" |

Verdicts:
- **CONFIRMED**: matches a reliable source as written.
- **NEEDS REWORDING**: true in spirit, but too strong, out of date or missing context.
- **WRONG**: the source says otherwise. Fix it or cut it.
- **CONFIRMED (first-hand)**: matches the creator's own records.
- **CAN'T VERIFY**: no reliable source found. Cut it, soften it, or flag it to the user. Never ship it in the hook.

**First-hand claims** (the creator's own story, results or process: "I made this in PixVerse", "my first try was 8 clips", "we reached 2,000 donors"): verify against the creator's own records, not the web. Use the session's files, edit logs, dashboards or screenshots, or ask the user once. Source = "first-hand: [which record]". If no record exists, mark it `CREATOR TO CONFIRM` and list it for the user before publishing. Results and numbers in first-hand claims still need proof the creator can show if challenged.

Source rules:
- Anything in the **hook or on-screen text needs two independent sources**.
- Prefer original sources over reporting about them.
- Check the date of every source; numbers age fast.
- Keep the source list in the delivery (Production notes → Sources) so the creator can answer comments.

## Pass 3 - Skeptic pass

Re-read the script as the most annoying, best-informed commenter on the platform. For each line ask: "What would they 'well, actually' here?" Then make every line defensible: tighten the wording, add the year, name the source on screen, or cut it.

---

## Red flags and safer versions

| Risky wording | Why it gets attacked | Safer version |
|---|---|---|
| "biggest / most valuable / richest" | Rankings change daily and depend on the measure. | "first to...", "one of the biggest", "hit $X in [year]" |
| "worth $X" | Valuations move. | "hit $X in [month year]", "was valued at $X in [year]" |
| "runs / CEO of / owns" | Roles change. | Check today's role, or say "co-founded", "led" |
| Famous quotes | Many are misattributed. | Name the original source (book, speech, interview + year), or say "is often quoted as saying" |
| "first ever / only / never before" | Someone always finds an earlier one. | Source it, or "one of the first" |
| Round stats ("90%", "half of all") | Often invented or rounded from something else. | The real number with source and year: "87% (Afrobarometer, 2024)" |
| "Studies show..." | Which study? | Name the study or the body: "a 2023 WHO report found..." |
| Mottos, legends, origin stories | Company lore isn't fact. | "says it was", "the company's motto is", "according to [founder]" |
| Health / money / legal advice | Can cause harm; platform rules. | Add "talk to a doctor/advisor", mark `[EXPERT REVIEW]`, never promise results |
| "Always / never / everyone" | One counter-example breaks it. | "often", "most", "many" |

Example: "Nvidia was 30 days from going out of business" is a motto Jensen Huang has repeated about the company's mindset, not a dated fact. Safer: "Jensen Huang likes to say Nvidia is always '30 days from going out of business.'"

## Rules that never bend
- Never invent statistics, quotes, testimonials, studies or case results, and never present placeholders as real. Mark them `[PLACEHOLDER - replace with real quote]`.
- If a fix weakens the hook, write a new hook that is both true and strong. Don't keep a false hook because it performs.
- In the delivered script, put the claims table (Pass 1 + Pass 2 combined) under **🔎 Fact check** in the template.
