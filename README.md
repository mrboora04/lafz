# Lafz

Enjoy poetry and song videos without stopping to interrogate a hard word.

Every language has its own name for this art and its own audience — shayari, ghazal, nazm, and a hundred others. Lafz breaks that boundary: one side panel, any language, the hard word explained while you enjoy.

## The problem

Shayari is good until the main word is unknown — khaak, dard, tanhaai. One word blocks the whole line, and searching for it kills the moment.

## The idea

Like Prime Video X-Ray, but for words:

- The video plays normally.
- The transcript appears line by line, synced to the recitation.
- The hard word in the line is highlighted.
- On the side: `khaak = dust / ruined`, plus the closest image.
- No tapping needed. Tap only if you want more.

You enjoy. You do not interrogate.

## Where it belongs

Wherever a video contains a poem. That place is not decided yet.

Trust matters: a free cool feature from a random developer means your watch data goes to that developer. Wherever Lafz lives, it should not create a new leak.

## How it works

1. **Transcript in.** The only required input from the reel. On-screen text helps correct it. Caption/description is a bonus (poet, hashtag, context) and is usually empty, so nothing depends on it.
2. **Align lines.** A pause in recitation is a line break. Repetition confirms the same line, then it is deduped. Clean lines, clean order, a timestamp per line.
3. **Find the hard word.** Test the last word of each line first — the ghazal rhyme/refrain (radif) sits there.
4. **Look up the meaning.** Wiktionary first (free, API), then Rekhta Urdu dictionary (better shayari sense), then context meaning from the full line only if both fail.
5. **Closest image.** A small CLIP/SigLIP embedding model runs user-side. Word meaning becomes a vector, image library vectors are pre-made, cosine nearest wins. Matching, not generation.

## Existing wheels

- **Rekhta** — click a word in a ghazal, get its meaning in Hindi. Reading, not reels.
- **Language Reactor** — dual subtitles and hover meanings on Netflix/YouTube.
- **Mizune** — subtitles beside the video, click a word, save it with a picture. Japanese only.

Nobody found doing poetry video + Urdu shayari + automatic side meaning. That gap is the project.

## Working discussion

What I am thinking, as it changes:

- The idea is simple. It needs great minds who can think beyond the current design, because this needs to stay.
- I want it where I already watch, in a regular place, where I know where the data goes — not to any random dude who wants to give a free cool feature.
- There are great thinkers who can challenge it. I will love to see that.
- Shayari is only the start. Many languages have this art, named differently, with great audiences throughout the world. One beautiful name, breaking the boundaries of the art.
- Transcript is the only important thing needed from the video itself. Description may explain something about a word, when it exists.
- Align properly using pause and repetition, so lines are in proper syntax.
- First test: last word of each line, find its meaning. Wiki first — is it the best source? Probably not for poetry.
- Closest image: a small model, user-side request, finds the nearest image to the word.

## Challenges to beat

Great thinkers should challenge this design. These are the hard parts:

1. **Wrong transcript, wrong meaning.** One misheard word and trust is dead.
2. **Hard for whom?** A hard word for one listener is daily language for another. The level must be personal.
3. **Phone space.** A side panel shrinks the reel. Where does the meaning live without stealing the art?
4. **Metaphor.** A poet's meaning is not a dictionary meaning. Lookup alone will miss it.

Solve these and the design stays.

## V1 scope

- Chrome extension, side panel.
- Transcript -> aligned lines -> last-word lookup -> side meaning + closest image.
- Image library: 500-2,000 free, tagged images (dust, rain, loneliness, eyes, heart, night). Library quality first.
- Success: watch a full video, understand the main word, never pause to search.

## Later

- All hard words, not only the last word.
- Roman Urdu / Hindi script toggle.
- Remember learned words and stop showing them.
- Identify poet and ghazal from a line search.
- More languages, same panel.

## Open questions

- Transcript source that is legal and reliable for random reels?
- Meaning language: simple Hindi/Haryanvi, or English?
- Image library source and licence?

See [PLAN.md](PLAN.md) for the working plan.
