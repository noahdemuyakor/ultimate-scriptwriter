---
name: ultimate-scriptwriter
description: Writes complete, production-ready video scripts in the "Ultimate Scriptwriting Format" (Hook → Lock-in zone → Body block 1 → Rehook 1 → Body block 2 → Rehook 2 → optional Body block 3 → optional Closing → CTA with an aligned lead magnet) for ANY visual content in any field - reels, TikToks, YouTube Shorts and long-form, talking heads, faceless videos, ads and UGC, explainers, animations, tutorials, documentaries, dramas, micro-dramas, short films, brand/NGO films, launches, testimonials, podcast clips. Takes a topic, idea, brief, product, draft or reference video and returns the full script with timecodes, VO/dialogue, on-screen text, visuals, sound, a ranked hook bank, a story check, a retention pass, a 3-pass fact check and a teleprompter version. Use whenever the user asks for a script, storyline, story, scriptwriting, voiceover, hook, "write me a reel/ad/video about...", "make a script like this video", or wants a video idea turned into words, even if they never say "format" or name this skill.
---

# Ultimate Scriptwriter

Turn any topic, idea or sample video into a complete script built on one spine:

| # | Block | Colour | Job (one sentence) |
|---|-------|--------|--------------------|
| 1 | **Hook** | 🟥 red | Stop the scroll / earn the first 1-3 seconds with ONE sharp promise, tension or image. |
| 2 | **Lock-in zone** | 🟨 yellow | Earn the stay: why this matters, to whom, what they'll get, why trust you - and open the main loop. The biggest setup block. |
| 3 | **Body block 1** | 🟪 purple | Deliver the first real value / story movement. Pay something off. |
| 4 | **Rehook 1** | 🟥 red | Re-grab attention before the drop-off point: new loop, twist, escalation or tease of what's next. |
| 5 | **Body block 2** | 🟪 purple | Deeper value / complication. Bigger than block 1. |
| 6 | **Rehook 2** | 🟥 red | Second re-grab: raise stakes, reveal, "the part most people miss". |
| 7 | **(Optional) Body block 3** | 🟦 cyan | The payoff / climax / best tip / proof. Use when duration and material allow. |
| 8 | **(Optional) Closing** | ⬜ white | Land it: resolve the main loop, emotional or practical takeaway, callback to the hook. |
| 9 | **CTA with an aligned lead magnet** | 🟩 green | One action that is the natural "next step" of THIS video, ideally offering a free resource that continues it. |

Rhythm of the format: **red → yellow → purple → red → purple → red → (cyan) → (white) → green**. The reds are short and sharp; the yellow is the longest setup; purples carry the substance. Never let the viewer go more than one body block without a fresh reason to stay.

## Inputs this skill accepts

1. **Topic** ("why Ghanaian students struggle with maths") → choose angle, format and story yourself.
2. **Idea / brief / product** ("30s ad for our solar lamp, target rural parents") → honour every constraint given.
3. **Rough draft or existing script** → restructure into the format, keep the user's voice and facts.
4. **Sample / reference video** (file path, URL or description) → reverse-engineer it, then write a NEW script on the user's topic that copies the *structure, pacing and devices*, never the words. See `references/sample-video-analysis.md`. Use the `watch-video` skill (or `youtube-transcriber` for YouTube) to get frames + transcript when a file/URL is given.

## Workflow

### Step 1 - Brief yourself (silently, then show the summary)
Extract or infer these fields. Do NOT interrogate the user; ask at most ONE question, and only if the content type or goal is truly unknowable. Otherwise infer, state assumptions in the header, and offer to adjust.

- **Content type** (reel, ad, explainer, drama, tutorial... see `references/formats.md`)
- **Platform & aspect ratio** (IG Reels/TikTok/Shorts 9:16, YouTube 16:9, LinkedIn 1:1/4:5, TV, cinema)
- **Duration** (default: reels/TikTok 45-60s, ads 30s, explainer 90s, tutorial 3-5 min, short film 5-8 min, YouTube long-form 8-12 min)
- **Audience** (who, what they already believe, what they fear/want)
- **Goal** (views/awareness, followers, leads, sales, donations, sign-ups, education, emotion)
- **Core promise** - the ONE thing the viewer gets. Write it in ≤12 words. If you cannot, the idea is not focused yet - narrow it.
- **Main loop** - the central question the viewer stays to have answered.
- **Story engine** - the framework that drives it (see `references/story-frameworks.md`).
- **Voice & tone** (brand/creator persona, language, Pidgin/local flavour, humour level, formality)
- **Production mode** (talking head, faceless VO + B-roll, animation, live-action drama, UGC, screen recording, AI-generated video) - this decides how visual directions are written.
- **Must include** - facts, product names, offers, phrases, people or shots the user requires; honour every one.
- **Lessons from past videos** - if the user shares stats or past rules (or a `scripts/hook-swipe-file.md` exists), apply them; see `references/test-and-track.md`.

If the user works in a Claude Project or has a saved brief, reuse it instead of re-deriving the fields.

### Step 2 - Story check, angle and engine
- **Story check** first (`references/storytelling-principles.md`): essence in one sentence, why this story, the ending, who we follow and what they want, the stakes, the opposite to throw at them. Decide the ending before the middle.
- List the obvious angles quickly, discard them, then generate 3 candidate angles that go past them (e.g. contrarian, story-led, result-first). Pick the strongest for the audience; mention the other two in one line at the end as alternatives.
- Choose the story engine and map it onto the 9 blocks using the mapping tables in `references/story-frameworks.md`. Every format - even a tutorial or an ad - gets a story shape (a change from state A to state B).

### Step 3 - Budget the time
Use the timing table below. Convert to words at **~150 wpm for energetic short-form, ~130 wpm for explainers/ads/narration, ~110 wpm for emotional/cinematic VO**; drama is timed by action + dialogue (≈1 page of screenplay ≈ 1 minute). Count only spoken words.

Word-count cheat sheet (normal talking pace, ~2.3-2.5 words per second; go ~15% lower for explainers and ~25% lower for emotional VO):

| 15s | 30s | 60s | 90s | 3 min | 5 min | 10 min |
|-----|-----|-----|-----|-------|-------|--------|
| 35-40 | 70-75 | 135-150 | 200-220 | 420-450 | 700-750 | 1,400-1,500 |

Sanity check on proportions for short-form: setup (Hook + Lock-in) ≤ ~20% · tension and value (Body 1, rehooks, Body 2) ~45-50% · payoff (Body 3 + Closing) ~25% · CTA the last 3-5 s. Every body block pays something off, so value delivery should fill 70%+ of the runtime. If setup runs past a fifth, cut it.

| Total | Hook | Lock-in | Body 1 | Rehook 1 | Body 2 | Rehook 2 | Body 3 | Closing | CTA |
|-------|------|---------|--------|----------|--------|----------|--------|---------|-----|
| 15s | 0-2s | 2-5s | 5-9s | - (fold into a 1-line pivot) | 9-12s | - | - | - | 12-15s |
| 30s | 0-3 | 3-8 | 8-14 | 14-16 | 16-22 | 22-24 | - | 24-27 | 27-30 |
| 60s | 0-3 | 3-12 | 12-24 | 24-27 | 27-39 | 39-42 | 42-51 | 51-56 | 56-60 |
| 90s | 0-3 | 3-15 | 15-33 | 33-37 | 37-55 | 55-59 | 59-75 | 75-84 | 84-90 |
| 3 min | 0-5 | 5-25 | 25-65 | 65-72 | 72-112 | 112-120 | 120-155 | 155-170 | 170-180 |
| 8-12 min | 0-10 | 10-60 | ~25% | 10-15s | ~25% | 10-15s | ~20% | ~8% | 20-40s |
| Short film 5-15 min | cold open | act 1 setup | rising action | midpoint turn | complications | all-is-lost / reveal | climax | resolution / final image | end card |

Long-form (>3 min): add a small retention interrupt about every 30 s and a one-line mini-rehook every 45-90 s inside long body blocks, open with the payoff shown or teased, put a light mid CTA around the middle, and you may repeat the Body→Rehook pair; keep the colour labels (Body block 3, Rehook 3...).

### Step 4 - Write every block
Read the relevant references before writing (they are short and specific):
- `references/hooks.md` - hook formulas, the triple hook (visual + text + spoken), hook quality test.
- `references/lockin-rehooks.md` - lock-in checklist, open loops, rehook types, pattern interrupts.
- `references/formats.md` - per-format playbooks (reels, ads/UGC, explainer, animation, tutorial, documentary, drama, micro-drama, cinematic short, brand/NGO film, testimonial, product launch, podcast clip, music/poetry...).
- `references/story-frameworks.md` - Story Spine, Story Circle, compressed Save the Cat, Hero's Journey, PAS, AIDA, BAB, 4Ps, ABT, myth-buster, listicle, case study - each mapped to the 9 blocks.
- `references/cta-lead-magnets.md` - CTA types and the lead-magnet alignment matrix per field/goal.
- `references/craft.md` - writing for the ear, dialogue, show-don't-tell, specificity, emotion, visual-direction vocabulary (shots, moves, transitions, SFX), on-screen text rules.
- `references/fields.md` - angle banks and proof types for education, NGO/impact, health, finance, tech/SaaS, beauty/fashion, food, real estate, faith, agriculture, government/public info, entertainment, personal brand, e-commerce.
- `references/storytelling-principles.md` - the Story Check, character craft (opinions, stakes, the coincidence rule), how story principles land on each block.
- `references/fact-check.md` - the 3-pass fact check, red-flag wording and safer versions.
- `references/test-and-track.md` - metrics → fixes, the learning loop, the hook swipe file.

Block-writing rules (non-negotiable):
1. **Hook** delivers the promise or tension in the first sentence (≤12 words, ideally ≤10) AND has a matching visual hook and on-screen text hook. Build it from a bank of 10 across the six styles, ranked (see `references/hooks.md`). No greetings, no "Hey guys", no logo intro, no context first.
2. **Lock-in zone** must contain: (a) why it matters / stakes, (b) who it's for, (c) what they'll get (the roadmap or the question), (d) a credibility or empathy signal, (e) the main open loop. It is the longest setup block, but every line still moves.
3. **Each body block** = one idea, one beat, one visible payoff, and harder/bigger than the one before. Specific > general (names, numbers, places, sensory detail). End each body block on momentum, not a full stop. Place a retention interrupt every 5-8 s in short-form (~30 s in long-form) and mark it `⚡` (see `references/lockin-rehooks.md`).
4. **Rehooks** are 1-2 lines. Use a different rehook type each time (see `references/lockin-rehooks.md`). Pair with a visual pattern interrupt (cut, angle change, zoom, graphic, SFX, location change).
5. **Body block 3** (if used) is the best material - the strongest tip, the climax, the proof, the twist. Save the best for here, not block 1. In stories, the way out comes from the character's choice or the idea working, never from luck.
6. **Closing** closes the main loop and calls back to the hook (same image, phrase or question, now answered/transformed).
7. **CTA**: exactly ONE primary action, phrased as the next step of this video, with a lead magnet that continues the value (comment-keyword DM, free guide, template, checklist, part 2, waitlist, donation impact card...). Make it feel like a gift, not a toll. For pure storytelling (film/drama) the CTA becomes an end card, "follow for part 2", or a cause/brand action - see `references/cta-lead-magnets.md`.

### Step 5 - Quality pass (run before showing the script)
Run three passes, in this order:

**5a. Bored Viewer pass** - read it as a distracted viewer, mark every ⛔ spot where you'd scroll, and fix each one (cut, move the payoff earlier, add an interrupt, make it specific). Keep a short log of each ⛔ and its fix for the delivery. See `references/lockin-rehooks.md`.

**5b. Fact check** - the 3-pass method in `references/fact-check.md` (extract every claim, verify with sources and web search, then the skeptic pass). Check the creator's own claims about their work against their records, not the web. Anything in the hook or on-screen text needs two sources. Deliver the claims table.

**5c. Checklist** - score each item; fix anything that fails:
- [ ] Hook passes the **mute test** (visual + text alone make sense) and the **"so what?" test**.
- [ ] Story check holds: someone wants something, stakes are concrete, the main character has an opinion and makes the key choice, no coincidence gets them out of trouble, and the ending connects to the opening.
- [ ] Core promise is paid off by the end. No clickbait without payoff.
- [ ] Main loop opens in Hook/Lock-in and closes in Closing (or Body 3).
- [ ] No body block lacks a concrete example, story moment or proof.
- [ ] Rehooks use different devices; none is filler ("but wait, there's more" is banned unless ironic).
- [ ] Every line can be read aloud in one breath; no sentence >20 words in VO.
- [ ] Word count within **±10%** of the time budget (state total words + estimated runtime).
- [ ] Longest gap without a retention interrupt fits the spacing rule.
- [ ] Visual direction exists for every beat and matches the production mode.
- [ ] One CTA only; lead magnet matches the topic and audience.
- [ ] Culturally right for the audience (names, places, currency, language, humour). Respectful, inclusive casting notes where people appear.
- [ ] Every number, date, name and quote is checked; present-tense claims are still true today; anything unverified is reworded, cut or flagged `[VERIFY]`. Never invent statistics, testimonials or quotes presented as real.
- [ ] CTA is one line. The hook is kept word for word through edits unless a stronger, still-true hook replaces it.

Count the spoken words for real (e.g. count the teleprompter section with a shell `wc -w`) rather than estimating. First drafts usually run 15-25% long, so trim before delivering.

### Step 6 - Deliver in the output template
Use `templates/script-template.md` exactly. A finished worked example is in `examples/example-ngo-reel.md`. Read it once to calibrate the level of detail. It contains:
1. **Script header** - title, type, platform/ratio, duration, word count, audience, goal, core promise, main loop, engine, tone, assumptions.
2. **Story check** (stories, ads, films) - six one-line answers (the seventh, discarding the obvious ideas, is done silently).
3. **Hook bank** - the chosen hook + 3 ranked alternates of different styles as full triple hooks, plus 6 more one-liners, and which to test first.
4. **The script** - each block with its colour tag, timecode, and four lanes: 🎙 VO/Dialogue, 📝 On-screen text, 🎬 Visual/Shot, 🔊 Sound/Music/SFX. For dramas/short films use screenplay style inside the blocks (see `references/formats.md`). If the user prefers it, or for a quick edit plan, use the compact 3-column table instead (Time | Voiceover | On-screen text & visuals); it doubles as the editor's cut list.
5. **Teleprompter / clean read** - spoken words only, block labels kept, for recording or TTS.
6. **🥱 Bored viewer log + 🔎 Fact check** - each scroll-away spot and its fix, first-draft vs final word count; then the claims table with verdicts, sources and any rewrites (or "No factual claims").
7. **Production notes** - B-roll list or shot list, props/locations, caption style, music mood, thumbnail/cover text, caption + hashtags (for social), the lead-magnet outline, and what this video tests.
8. **Alternatives** - the 2 other angles in one line each, and one line on what to change for a 15s cut or a longer version.

Save the script as a Markdown file too when the session has a project folder (`scripts/<slug>.md`), and mention the path. If the user asked for a doc, Word file or PDF, hand off to the matching skill after writing.

### Step 7 - Test & track (after publishing)
Tell the user, in one line, what this video tests and which metric to watch. When they share stats later, read them with `references/test-and-track.md`: 3-second views judge the hook, average watch time the middle, the drop-off point the boring moment, shares/saves the payoff, comments the CTA. Turn the stats into 3 specific rules for the next script and add hooks to the swipe file.

## Follow-ups to offer (one line after delivery)
Change the vibe (funnier, calmer, more dramatic) · 5 more open-loop hooks · turn it into long form (or a 15s cut) · make it a series · captions and hashtags per platform · turn the visuals lane into a numbered shot list or AI-video prompts.

## Handling series, batches and variations
- **Series / micro-drama episodes**: write an episode map first (logline per episode, each ending on a cliffhanger), then full scripts. Each episode's Hook recaps-by-action the last cliffhanger; its CTA is "Part X+1".
- **Batch of reels**: vary hook types and story engines across the batch; never reuse the same opening pattern twice in a row.
- **Ad variations**: keep body + CTA, write 3-5 different Hook + Lock-in combinations (different angles: pain, desire, social proof, curiosity, objection).
- **Multi-language**: write natively in the target language/dialect (e.g. Twi, Pidgin, French) rather than translating word-for-word; keep on-screen text short enough for captions.

## Hand-offs to other skills (offer, don't force)
After the script: offer to produce it with `avatar-reel-studio` (user's avatar presents), `flow-video-studio` (AI video end-to-end), `creavia-motion-studio` / `motion-graphics-studio` (motion graphics), `explainer-animation-production` (2D animation bible), or `ghana-wildlife-mockumentary` (that series only).
