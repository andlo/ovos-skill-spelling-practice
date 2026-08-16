# Spelling Practice — a design document, not a working skill yet

**Status: idea and architecture stage.** Part of the `*-practice`
family. Originally drafted with its own bundled recitation logic, then
split out to depend on a separate base skill for consistency with the
rest of the family - and while doing that split, found something
worth correcting for: **[`ovos-skill-spelling`](https://github.com/andlo/ovos-skill-spelling)
already exists** on this account. It's real, published (PyPI, currently
v0.2.6), Mycroft-AI-heritage (2018, Apache 2.0), and already supports
nine languages including Danish. This is exactly the kind of duplicate
this project has consistently checked for before building (speedtest,
calculator, etc) - caught here mid-design rather than after building a
redundant skill from scratch.

## The idea

- **Recitation is NOT this skill's job** - `ovos-skill-spelling`
  already does "how do you spell kartoffel" / "hvordan staver man
  kartoffel", in nine languages, today.
- **Quiz** - the skill says a word, the user spells it back
  letter-by-letter, gets scored - same `get_response()`-based loop as
  `ovos-skill-math-practice`.

## The dependency architecture - and an honest nuance the rest of the family doesn't have

```python
# requirements.txt
ovos-skill-spelling>=0.2.6
```

Unlike `ovos-skill-morse-code`, `ovos-skill-nato-alphabet`,
`ovos-skill-tuning-fork`, or `ovos-skill-convert` - all of which have
real algorithmic complexity genuinely worth not duplicating (tone
generation, timing math, a false-friend-audited alias table) -
`ovos-skill-spelling`'s actual core logic is a single line
(`'; '.join(word).upper()`), embedded directly inside its intent
handler rather than exposed as a standalone importable function. That
changes the calculus a bit:

- Listing it as a dependency is still worth doing for documentation/
  consistency purposes and to avoid maintaining two separate word-
  splitting implementations that could drift.
- But there's honestly very little duplication COST if this skill
  just reimplements that one line itself instead of importing
  `ovos-skill-spelling` as a hard dependency - unlike, say, avoiding
  reimplementing `ovos-skill-convert`'s pint-based conversion math,
  which would be real, meaningful duplication.
- Worth a quick look at whether `ovos-skill-spelling`'s maintainers
  (upstream, not just this fork) would take a small PR extracting that
  line into a public function, if this skill does end up depending on
  it formally - not blocking, just worth doing properly rather than
  importing a private implementation detail from inside someone else's
  intent handler.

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
"quiz me on spelling"
"quiz mig i stavning"
```

## A realistic v1 scope

1. `ovos-skill-spelling` (the recitation half) ships first - it's the
   fully-solved part of this idea, zero open technical risk, and this
   skill depends on it once it exists.
2. A small, hand-picked word list (not the full 160k-word dictionary)
   to prove the quiz format before investing in frequency-based
   filtering of the full dataset.
3. Quiz mode itself deferred until the STT-letter-reliability question
   above has been tested on real hardware - same discipline already
   applied to `ovos-skill-language-practice`'s listening question
   rather than shipping a grading feature on an unverified assumption.

## Category
**Education**

## Tags
#spelling #education #quiz #idea #design-doc

## Shared pattern: teach-then-practice

Once proven, this skill should adopt the "teach, then quiz on what was
taught" pattern being designed on `ovos-skill-math-practice`
(see [issue #1](https://github.com/andlo/ovos-skill-math-practice/issues/1))
rather than only quizzing on arbitrary generated facts the user was
never actually taught. Not re-designed here to avoid the same
architecture being derived slightly differently in every `*-practice`
README - the shared design lives in one place and every sibling skill
points back to it.
