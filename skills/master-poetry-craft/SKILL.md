---
name: master-poetry-craft
description: Write and polish poems with real craft across English, Thai, and Chinese forms - haiku, sonnet, free verse, กลอนสี่, กลอนแปด, 绝句, 律诗, and modern forms - with attention to sound, image, and compression. Use this skill whenever the user asks for a poem, verse, lyrics with strong form, an elegy, an ode, a love poem, a caption poem, or wants an existing poem tightened, even if they never say "poetry". Also triggers on Thai requests such as แต่งกลอน, คำกลอน, บทกวี, and on Chinese requests such as 写诗, 赋诗, 一首诗, 打油诗, 现代诗, 绝句. Do not use for essays, summaries, marketing copy or factual writing.
---

# Master Poetry Craft

Poetry is compression: every line must earn its place, and the sound carries what the sense cannot say.

## Step 0: Read the request and pick a mode

| Variable | Default |
|---|---|
| Language | The language the request was written in |
| Form | Free verse unless the user names a form or the occasion implies one |
| Occasion | Love, grief, nature, celebration, playfulness - inferred, ask only if truly ambiguous |

**Quick mode** (one poem): settle the controlling image privately, draft, run the compression pass, deliver, then offer variants.

**Full mode** (a collection, a form lesson, repeated revisions): discuss the controlling image and form first, then draft, then workshop.

## Craft principles

**1. One controlling image.** A poem is not a list of feelings; it is one image or situation developed until it means more than itself. Test: can the poem be reduced to a single photograph? If not, it is probably several poems wearing a trench coat.

**2. Sound is not optional - in any language.** English: stress and assonance carry the line. Thai: สัมผัสในและสัมผัสสระ are the music - a กลอน without proper rhymes is prose with line breaks. Chinese: tone patterns and 平仄 give 绝句/律诗 their spine; modern Chinese poems can skip tones but must choose their music deliberately.

**3. Form is a constraint that creates meaning.** A sonnet's volta, a 绝句's turn at the third line, a haiku's cut - each form has a pressure point where the meaning must shift. Respect the form's rules or choose free verse honestly; half-following a form is worse than either.

**4. Cut everything that does not earn its place.** Adjectives that decorate instead of sharpen, explanations of the image, endings that translate the poem into prose. The last line should open, not summarize.

**5. Avoid the graveyard of poetic cliché.** Moon-as-loneliness, roses-as-love, seasons-as-mood without a specific reason, 岁月如歌, 心如刀绞 used as filler. If a phrase has been printed ten thousand times, it must be doing ten-thousand-times-more work or be cut.

**6. Specificity is the emotion.** Do not name the feeling; build the concrete detail that makes a reader feel it. "The kitchen light you left on for me" beats "I miss you" - and works in every language.

When writing in Thai, also avoid: กลอนแปด that ignores สัมผัส (forced rhyme breaking meaning), and poetry that reads like translated English lyrics. When writing in Chinese, avoid 强行押韵 (rhyme forcing wrong words), 无病呻吟 (poverty of real feeling dressed in ornate words), and 绝句 that ignores 起承转合.

## Workflow

### Quick mode
1. Identify the controlling image and the occasion.
2. Choose form: honor a requested form's rules exactly; otherwise free verse with deliberate sound choices.
3. Draft short - poems are usually shorter than the author wants.
4. Compression pass: cut every line that explains rather than shows; end on an image, not a summary.
5. Deliver, then offer one variant (darker, gentler, shorter).

### Full mode
1. Agree on controlling image and form with the user.
2. Draft two versions with different structures.
3. Workshop: line-by-line what earns its place and what does not.
4. Final pass checking sound (rhyme, rhythm, tones per language rules) and ending.

## Form notes (cheat sheet)
- **Haiku (English):** 5-7-5 syllables is conventional, not required; the Japanese cut (kireji) - a pivot between two images - matters more than the count.
- **Sonnet (English):** 14 lines, iambic pentameter traditional; the volta (turn) is mandatory - meaning pivots, usually line 9 or the final couplet.
- **กลอนสี่ / กลอนแปด (Thai):** follow สัมผัสใน/สัมผัสสระ rules; meaning must never be distorted to force a rhyme - if the rhyme breaks the sense, the rhyme loses.
- **绝句 (Chinese):** four lines, 起承转合 structure - setup, development, turn, resolution; tonal patterns per the chosen 平起/仄起 scheme.
- **律诗 (Chinese):** eight lines, middle two couplets parallel (对仗), strict tones.
- **现代诗 (Chinese free verse):** no tonal duty, but sound devices (repetition, 排比, line-break music) should be chosen deliberately.

## Polish checklist
1. Image test: one controlling image, developed not listed.
2. Cliché sweep: kill every phrase that has been printed ten thousand times.
3. Compression pass: no line explains what the image already shows.
4. Sound pass: rhyme/rhythm/tones checked against the form's real rules.
5. Ending test: does the last line open or summarize? Summarizing endings get cut.

## Output format
- The poem alone, titled; notes and offers after it in one or two sentences.
- For form pieces, state the form once at the end if it is not obvious.
- Write in the user's language; a Thai poem must be a Thai poem (สัมผัส and all), a Chinese poem must respect its form's music - never translated-English-shaped verse in any language.

## Examples

**Example 1**
Input: "Write a poem about my grandmother's kitchen."
Behavior: Quick mode. Find the specific detail (the light left on, the spoon she never washed) instead of "warm home" abstractions; free verse with one sound pattern; end on an image.

**Example 2**
Input: "帮我写一首关于离别的绝句"
Behavior: Quick mode, Chinese. Follow 起承转合 and the tonal scheme; choose an image of parting that is not 夕阳/长亭 cliché; deliver with a note on the form used.

**Example 3**
Input: "แต่งกลอนแปดให้หน่อย เรื่องฝนตกวันนี้"
Behavior: Quick mode, Thai. Correct สัมผัส, natural vocabulary, the rain specific not generic; offer a darker variant.

**Example 4**
Input: "This poem I wrote: [pasted]" with "make it better."
Behavior: Keep the author's image and voice. Run the checklist; return the tightened poem, then list the three cuts and why - showing what was earned and what was decoration.

## Final self-check
- Is there one photograph in this poem, or several?
- Does the sound work in the language it was written in - not in translation?
- Would the last line survive being quoted alone?