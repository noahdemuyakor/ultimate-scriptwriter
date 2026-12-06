# Ultimate Scriptwriter (Claude skill)

A Claude skill that writes complete, production-ready video scripts for any format: reels, TikToks, Shorts, YouTube long-form, ads and UGC, explainers, animations, tutorials, documentaries, dramas, micro-dramas, short films, brand and NGO films.

Every script follows one spine:

**Hook 🟥 → Lock-in 🟨 → Body 1 🟪 → Rehook 1 🟥 → Body 2 🟪 → Rehook 2 🟥 → (Body 3 🟦) → (Closing ⬜) → CTA + lead magnet 🟩**

## What it does
- **Brief**: infers platform, length, audience, goal, core promise, main loop, tone and production mode; asks at most one question.
- **Story check**: essence, why this story, ending first, who wants what, stakes, the opposite (built on Pixar's storytelling rules).
- **Hook bank**: 10 hooks across six styles (contrast, shock number, mistake, secret, promise, open loop), top 3 ranked with reasons.
- **Script**: timecoded blocks with four lanes (VO, on-screen text, visuals, sound), or a compact 3-column edit table.
- **Retention**: an interrupt every 5-8 s in short-form (~30 s in long-form) and a "bored viewer" pass.
- **3-pass fact check**: extract claims, verify with sources, skeptic pass, with safer wording for risky claims.
- **Test & track**: what each metric means, a learning loop and a hook swipe file.
- Teleprompter read, production notes, lead-magnet outline and alternatives.

## Install
Copy this folder into your Claude skills directory:

```
~/.claude/skills/ultimate-scriptwriter/
```

Then ask Claude for any script ("write me a 60s reel about...", "make a script like this video").

## Files
| Path | Contents |
|---|---|
| `SKILL.md` | The workflow (7 steps) |
| `references/hooks.md` | Triple hook, 20 formulas, six styles, hook bank method |
| `references/lockin-rehooks.md` | Lock-in checklist, open loops, rehook types, retention spacing, bored-viewer pass |
| `references/storytelling-principles.md` | Story check and story craft |
| `references/story-frameworks.md` | Story Spine, Story Circle, Save the Cat, PAS, AIDA and more, mapped to the blocks |
| `references/formats.md` | Playbooks per format |
| `references/fact-check.md` | 3-pass fact check |
| `references/test-and-track.md` | Metrics, learning loop, swipe file |
| `references/cta-lead-magnets.md`, `craft.md`, `fields.md`, `sample-video-analysis.md` | CTAs, writing craft, field angle banks, reverse-engineering a reference video |
| `templates/script-template.md` | Output layout |
| `examples/example-ngo-reel.md` | A finished worked example |

## Credits
Storytelling principles adapted from the "22 rules of storytelling" shared by Pixar story artist Emma Coats (2011). Hook styles, retention and fact-check passes informed by FXJ Studio's SCRIPT method.
