# natural-voice: test results

3 realistic prompts, each run **with** and **without** the skill. Full outputs are in `iteration-1/` and `iteration-2/`.

## Test 1: UK TikTok ad, kickboxing gym, ElevenLabs v3

| | Without skill | With skill (after fixes) |
|---|---|---|
| Sounds human? | Yes. A first-person "I'm not a gym person" story. | Yes. A coach talking to camera: "Everyone's a bit rubbish on their first go. That's kind of the point." |
| UK feel | mate, knackered, buzzing | rubbish, knackered, buzzing, "Right.", "Go on" |
| ElevenLabs formatting | Tags OK. It warned that `[Gym Name]` clashes with v3 tags. | Tags OK, with `{Gym Name}` placeholders so nothing clashes |
| Honesty / ad rules | Presents an AI voice as a real customer, which **breaches the UK CAP Code unless disclosed** | Coach voice. Flags the CAP Code and TikTok's AI-voice label. |

**Verdict:** the skill wins, mainly on ad-rule safety. The baseline's customer-story angle is slightly more charming, but it's risky to run as an ad.

## Test 2: Gen Z chat, "explain compound interest, I'm lowkey cooked with money"

| | Without skill | With skill |
|---|---|---|
| Voice | Casual, but with bold headers and numbered lists, like a blog post in lowercase | Reads like a text from a friend: "22 is not cooked. you're early" |
| Slang | Light | 2–3 terms (what's good, ngl, literally), mirroring the user |
| Accuracy | Correct (40-year example) | Correct (43-year example, numbers checked) |
| Handled "cooked" seriously | Yes | Yes |

**Verdict:** the skill wins on voice. Both were accurate. Both ran a bit long for a chat, so I added length guidance to the skill.

## Test 3: US millennial voiceover, meal prep, 20 seconds

| | Without skill | Skill v1 | Skill v2 (after fixes) |
|---|---|---|---|
| Key line | "Fresh, chef-made meals just show up at my door." | "this meal prep service delivers fresh, chef-prepared meals to your door" (**brochure wording copied in**) | "Fresh meals, made by actual chefs, just show up at my door every week." |
| Slang | "real talk", "game changer" | "Low key the easiest part of adulting" (**forced**) | "terrible at the whole adulting thing" (fits) |
| Facts kept | All | All | All |
| Flags testimonial risk | No | n/a (brand voice) | Yes |

**Verdict:** skill v1 **lost** this one. It read "keep the facts" as "keep the wording". v2 fixed it.

## What I changed after round 1
1. "Keep the facts, not the wording": rewrite brochure lines into speech.
2. "Slang has to earn its place": cut lines that only exist to carry slang.
3. Placeholders in voice scripts use `{curly braces}`, because square brackets are read as ElevenLabs tags.
4. Chat replies: text-message style, no headers, length matched to the question.

## Not tested yet
- Actually generating audio. I haven't heard any of these through ElevenLabs. The real test is you listening to a take.
- UK Gen Z / London slang at level 3.
- Multi-speaker dialogue scripts.
