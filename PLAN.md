# Lafz — Plan

## One job
Enjoy poetry and song reels without stopping to interrogate a hard word. Meaning appears on the side, automatically, like Prime Video X-Ray.

## Problem
Shayari is good until the main word is unknown. Example: khaak, dard, tanhaai. One word blocks the whole line.

## Core idea
- Reel plays normally.
- Transcript appears line by line, synced.
- Hard word in the line is highlighted.
- Side panel: word = simple meaning, one line, plus closest image.
- No tapping needed. Tap only if user wants more.

## What we need from the reel
- Transcript — main thing, only required input.
- On-screen text — helps correct transcript.
- Caption/description — bonus only (poet, hashtag, context). Usually empty. Never depend on it.
- Instagram Graph API: professional accounts only, will not give random reel transcript. Test as Chrome extension / share-link tool, not inside Instagram.

## Alignment (clean syntax)
- Pause in recitation = line break.
- Repetition = same line said again; use it to confirm, then dedupe.
- Result: proper lines, proper order, timestamps per line.

## Hard-word finding, v1
1. Test last word of each line first. Ghazal rhyme/refrain (radif) sits there.
2. Look up meaning, source order:
   - Wiktionary (good first source, free, API)
   - Rekhta Urdu dictionary (better shayari sense)
   - Context meaning from full line (last, only if above fail)
3. Show only hard words. Common words stay silent.

## Closest image
- Small model: CLIP / SigLIP embeddings, runs user-side in browser.
- Word meaning text -> vector.
- Image library vectors pre-made (500-2,000 free images: dust, rain, loneliness, eyes, heart, night).
- Cosine nearest = closest image. Matching, not generation.
- Bad library = bad match. Library quality first.

## V1 test
- Chrome extension, side panel.
- Input: reel link shared/pasted, or reel open in tab.
- Steps: get transcript -> align lines by pause/repetition -> last-word lookup -> side meaning + image.
- Success: user watches full reel, understands main word, never pauses to search.

## Later upgrades
- All hard words, not only last word.
- Roman Urdu / Hindi script toggle.
- Save words user learned; stop showing known words.
- Poet and ghazal identification from line search.

## Open questions
- Transcript source that is legal and reliable for random reels?
- Meaning language: simple Hindi/Haryanvi, or English?
- Image library source and licence?
