# PY4E caption configuration update — 2026-12-27

Baseline: csev/py4e-media commit fbf16f0 (Full ollama run), matching the supplied terminal log.

Install by extracting this ZIP at the root of py4e-media. It replaces only the two files under whisper/. The cleanup prompt, media.yaml, all caption sources, and published captions are unchanged.

## Changes

- Vocabulary: 432 → 453 distinct entries, preserving the previous vocabulary and adding 21 terms. Reprioritized the first 31 entries because the supplied log reports that only 31 terms were admitted to the Whisper prompt. The exact cutoff depends on the actual prompt budget.
- Replacements: 79 → 145 rules (66 new). All 79 existing mappings are retained; rules remain literal, case-sensitive, whole-word matches, ordered longest first.
- Examples: try and accept → try and except; Thani → Thonny; urllopen → urlopen; urlib → urllib; trackdv → trackdb; geolode → geoload; stirmaketrans → str.maketrans.
- Kept legitimate natural-language uses of accept, Adam, LF and LS intact by avoiding blanket replacements for those words.

## Retrospective check

Compared all 89 raw Whisper SRTs, 84 Ollama SRTs, and 89 published SRTs. In a local simulation using case-sensitive whole-word matching with whitespace normalized inside each subtitle cue, old rules changed 61 of 15,943 raw cues; new rules changed 153. Old and new rule sets produced different text in 93 raw cues across 27 videos. Applying the new rules to the 15,850 already-published cues would change 7 cues across 5 videos. These are match counts, not an audio-verified accuracy score. The simulation did not reimplement Tsugi Media's cross-cue replacement behavior, and did not run Whisper.

## Ollama caveats

The log reports 84 completed Ollama passes, five rejected, 239 changed cues, and 37 additional adoption-stage patches. One Regex lecture accounted for 102 changes, mostly punctuation. Some accepted output appears to change explicitly imperfect commands or misidentify filenames: in the installation demo, Python main.oops became Python main.py; in the Gmane lecture, python gword.js became python gword.py; in the urllib walkthrough, urll words became urllinks.py, but the corresponding PY4E example is urlwords.py. The Gmane source uses str.maketrans, not str.translate alone for the spoken identifier. These are not safe to repair with broad reverse replacement rules. Compare the sources and audio for those particular cases. The urll words raw-text rule intentionally restores only the identifier urlwords rather than adding an unspoken extension.

Use the new replacement file to re-adopt already-generated sources when desired; a new Whisper run is needed to evaluate the reprioritized vocabulary. There is no reason to immediately repeat the full Ollama run just to evaluate a replacement-only update.
