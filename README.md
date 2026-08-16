# Spelling Practice — a design document, not a working skill yet

**Status: idea and architecture stage.** Part of the `*-practice`
family, same shape as `ovos-skill-math-practice`: a recitation mode
plus an interactive quiz mode. This one has a genuinely harder,
central open question than the others - see below - worth surfacing
prominently rather than glossing over.

## The idea

- **Recitation** - "how do you spell kartoffel" -> "kartoffel is
  spelled k, a, r, t, o, f, f, e, l" - plain letter-by-letter
  spelling, no interaction. Straightforward: this is TTS speaking
  clearly-separated letters, the same solved territory as every other
  recitation mode in this project family.
- **Quiz** - the skill says a word, the user spells it back
  letter-by-letter, gets scored - same `get_response()`-based loop as
  `ovos-skill-math-practice`.

## The central open question: can STT reliably hear individual letters?

This is worth stating plainly rather than assuming it works, because
there's a real, well-known reason to doubt it: **the NATO phonetic
alphabet exists specifically because individual spoken letters are
notoriously easy to mishear** - B/D/E/G/P/T/V and M/N are classic
confusable sets over a voice channel, which is exactly the problem
`ovos-skill-nato-alphabet` and its sibling
`ovos-skill-nato-practice` sidestep by using whole distinctive words
("Bravo", "Delta") instead of bare letters. A quiz that asks the user
to speak "k, a, r, t, o, f, f, e, l" as bare letters and grades the
STT transcription against the expected sequence is asking STT to solve
the exact problem the phonetic alphabet was invented to avoid.

**This needs real-hardware testing before committing to a design**,
not an assumption either way. Concretely, this leaves a few real
options rather than one obvious answer:

1. **Accept the risk for recitation-adjacent short words**, grade with
   generous tolerance (e.g. count it correct if most letters match in
   order, not requiring every single letter perfectly transcribed) -
   simplest, but risks feeling unfair when the skill is "wrong" due to
   STT mishearing rather than the user actually misspelling something.
2. **Let the user choose to spell using the phonetic alphabet instead**
   ("Kilo, Alfa, Romeo..." for "kartoffel") - this is genuinely more
   STT-reliable (reuses `ovos-skill-nato-alphabet`'s solved
   disambiguation), but changes what's being practiced: phonetic-word
   spelling rather than bare-letter spelling. Could be offered as an
   explicit alternate mode rather than a silent substitution, so the
   user knows which skill they're actually practicing.
3. **Sidestep quiz grading of a full spelled sequence entirely**: ask
   yes/no or multiple-choice questions instead ("is kartoffel spelled
   k-a-r-t-o-f-f-e-l or k-a-r-t-o-f-e-l?") - avoids the hard STT
   problem completely, at the cost of a less open-ended exercise.

No option chosen here - this is exactly the kind of design question
this project consistently reviews before implementing, not guesses at.

## Where the word list comes from

**[Stavekontrolden's da_DK hunspell dictionary](https://github.com/elastic/hunspell/tree/master/dicts/da_DK)**
- 160,132 Danish words, GPL 2.0/LGPL 2.1/MPL 1.1 tri-licensed, based
  on data from Det Danske Sprog- og Litteraturselskab. A real,
  substantial, properly-sourced offline word list - not scraped or
  assumed.
- English has equivalent widely-available hunspell dictionaries
  (en_US/en_GB) under similarly permissive licenses.
- **Needs curation before use, same as every other bundled dataset in
  this project**: a raw dictionary includes obscure, technical, and
  compound-word entries unsuitable for a spelling-practice tool aimed
  at ordinary words (and, depending on who's using this, possibly
  aimed at kids) - filtering to a reasonable frequency/difficulty band
  is real work, not a detail to skip.

## Example exercises

```
"how do you spell kartoffel"
"quiz me on spelling"
"hvordan staver man kartoffel"
"quiz mig i stavning"
```

## A realistic v1 scope

1. Recitation mode only to start - it's the fully-solved half of this
   idea, ships real value with zero open technical risk.
2. A small, hand-picked word list (not the full 160k-word dictionary)
   to prove the format before investing in frequency-based filtering
   of the full dataset.
3. Quiz mode deferred until the STT-letter-reliability question above
   has been tested on real hardware - same discipline already applied
   to `ovos-skill-language-practice`'s listening question rather than
   shipping a grading feature on an unverified assumption.

## Category
**Education**

## Tags
#spelling #education #quiz #idea #design-doc
