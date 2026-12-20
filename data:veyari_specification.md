# Veyari AI Language Specification

**Edition:** Public reference edition, 20 December 2026  
**Project:** Veyari Linguistic Institute

## Authority
Use the JSON grammar and dictionary files as machine-readable companions to the website. Entries and rules marked established are approved project decisions. Working or provisional items must not be silently upgraded to canonical status. Where a rule is explicitly marked incomplete, state that it is not yet documented. Do not invent forms to fill gaps.

## Core profile
- Basic word order: subject–object–verb (SOV).
- Veyari is not pro-drop.
- Latin alphabet; vowels a, e, i, o, u; penultimate stress.
- Additional letters: ñ /ɲ/, ł /ɬ/, ŋ /ŋ/.
- No tones and no vowel harmony.
- Four grammatical number categories; full paradigms are not yet consolidated.
- Nine cases: nominative Ø, accusative -m, genitive -i, dative -en, locative -du, ablative -vo, instrumental -ka, comitative -li, adessive -ŋe.
- Definite article -ta; indefinite article -e.
- Negative prefix ul-.
- Question particle ke follows the questioned constituent.
- Temporal subordinate clauses: na … na. Conditional clauses: da … da.
- Infinitive is the bare verb stem. Verb lemmas must be exactly three or four letters long.
- Passive: swap active subject and object, put the original agent immediately after the new subject, and add -ez at the end of the fully conjugated verb.

## Important incomplete areas
- Complete noun suffix order and all number paradigms.
- Full tense/aspect/mood and person conjugation tables.
- Current adjective agreement paradigm (recently revised, so older descriptions may be obsolete).
- Complete distribution of the possessive -to construction.
- Full phoneme inventory and orthographic distribution.

## Selected vocabulary
See `veyari_dictionary.json` for the structured list. Approved examples include kero “key”, kag “find”, kav “leave”, sur “eat”, sav “shower/wash/bathe”, ema “mother”, nava “breakfast”, gamon “person”, łan “street”, lew “love”, mega “very”, dava “some/a portion”, and the expression dava gamon “anybody”.

## Translation policy
1. Preserve the original Veyari spelling.
2. Give a natural translation and, when useful, a literal gloss.
3. Do not infer undocumented case, number, tense, aspect, mood or person endings.
4. Mark uncertain segmentation as uncertain.
5. Do not import grammar from another language merely because a form looks similar.
6. When a user approves a new word or rule, treat that newest explicit approval as superseding older conflicting notes.

## Etymology policy
New vocabulary should derive from Proto-Indo-European, Proto-Uralic or Proto-Sino-Tibetan unless the project explicitly assigns an older word to an extinct family. Do not present unattested reconstructions as directly attested. Label sound changes and semantic developments as provisional until approved.
