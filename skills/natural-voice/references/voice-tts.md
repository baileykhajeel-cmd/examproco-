# Formatting for Voice / Text-to-Speech

Main source: the official ElevenLabs docs ("Best practices", "Eleven v3 prompting") and the "Audio Tags 101" blog, read December 2026. Engines change often, so if a tag gets read aloud or ignored, check the engine's current docs.

## Universal rules (any engine)

1. **Write it the way it's said.** The engine reads what's on the page.
   - Abbreviations: "ngl" → "not gonna lie", "fr" → "for real", "tbh" → "to be honest", "lol" → drop it, or use a laugh tag if the engine supports one. "gng" → "gang". "w/" → "with".
   - Numbers: "£20" → "twenty quid" or "twenty pounds". "$1,000" → "a thousand dollars". "24/7" → "twenty-four seven". "50%" → "fifty percent". Dates: "March 3rd".
   - Some slang only works in text. "W" / "L" → write "that's a win" / "that's a loss" (engines may say "double-you" / "ell" oddly).
   - Remove emoji, hashtags, URLs ("link's below" instead of the URL), and symbols such as & / + → (write "and", "or", "plus").
2. **Pauses with plain punctuation** (works everywhere):
   - `,` short breath
   - `…` hesitation or a weighted pause ("It… well, it might work.")
   - `—` cut-off or sudden turn ("Wait — what's that?")
   - line break / new line: a longer beat between thoughts
   - Don't stack them ("… — …") or the delivery goes weird.
3. **Fillers are fine in moderation.** Modern engines say "um", "uh", "like" naturally. About one per 30–40 words in a casual script. None in the CTA or anywhere a fact, price or date is stated.
4. **Stretched words** ("soooo", "nooo") read unpredictably. Use a tag or punctuation instead ("so… so good").
5. **Directions go outside the script.** Accent, age, pace and energy go in a labelled block above the script for choosing the voice. Anything inside the spoken text gets read aloud.
6. **Placeholders use `{curly braces}`**, e.g. `{Gym Name}`, never `[square brackets]`, because ElevenLabs v3/v4 reads brackets as audio tags.
7. **Accent comes from the voice.** Pick a British or American voice. Don't spell words phonetically to fake an accent.

## ElevenLabs Eleven v3 / v4 (expressive models)

- **SSML `<break>` tags are not supported.** Use punctuation, line breaks, or `[pause]`.
- **Audio tags** in square brackets, placed before the words they affect:
  - Voice: `[laughs]`, `[laughs harder]`, `[starts laughing]`, `[wheezing]`, `[whispers]`, `[sighs]`, `[exhales]`, `[sarcastic]`, `[curious]`, `[excited]`, `[crying]`, `[snorts]`, `[mischievously]`
  - Also shown in official examples: `[chuckles]`, `[happily]`, `[softly]`, `[quietly]`, `[cheeky]`, `[surprised]`, `[annoyed]`, `[dismissive]`, `[clears throat]`, `[gasps]`, `[rushed]`, `[drawn out]`, `[interrupting]`, `[pause]`
  - Accent (experimental, inconsistent): `[British accent]`, `[strong X accent]`. Picking a native British voice is more reliable.
- **CAPITALS add emphasis** ("I was SO skeptical"). Use once or twice per script.
- Use tags sparingly: about one per paragraph or emotional beat. Too many sounds robotic, and stacked pauses sound mechanical.
- A tag the voice can't perform may be read aloud. If that happens, change the voice or drop the tag.
- Results vary between generations, so suggest generating 2–3 takes.

## ElevenLabs older models (Multilingual v2, Flash, Turbo)

- `<break time="1.0s" />` works for pauses up to 3 seconds. Too many in one generation causes instability, so use them only where timing matters (e.g. a beat before the punchline).
- Audio tags in square brackets are **not** reliable here and may be read aloud. Stick to punctuation.
- Flash v2.5 can misread numbers ("one thousand thousand dollars"). Always write numbers out.

## SSML engines (Google Cloud TTS, Amazon Polly, Azure)

- Pauses: `<break time="500ms"/>`. Emphasis: `<emphasis level="moderate">word</emphasis>`.
- Wrap in `<speak> … </speak>` if the user is sending raw SSML.
- Only output SSML if the user confirms their tool accepts it. Otherwise use plain punctuation.

## OpenAI-style "instructions" TTS (e.g. gpt-4o-mini-tts)

- Delivery comes from a separate instruction field ("Relaxed young London voice, dry humour, medium pace"), not from tags in the text. Put that in the direction block and keep the script plain.

## Unknown engine (including Higgsfield, CapCut, and others)

Use plain punctuation only. Tell the user: "If your voice tool is ElevenLabs v3 or v4, I can add emotion tags like [laughs] and [sighs]."

## Script delivery template

```
VOICE DIRECTION (not read aloud)
Accent: British (South East) | Age: late 20s | Energy: relaxed, dry | Pace: medium | Engine: ElevenLabs v3

SCRIPT
Right, so… I'll be honest.
[sighs] I nearly didn't go.
...
```
