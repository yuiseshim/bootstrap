# Purpose and principles

Transcribe the score image or PDF, including handwritten scores, in this order: **source score -> MusicXML -> LilyPond**.

- Prioritize fidelity to the source and recognition accuracy. Do not fill gaps or alter the music based on musical guesswork. As an exception, add measure numbers at the beginning of each system for reference.
- Treat MusicXML as the authoritative score data. Do not add, remove, or change notes or symbols when converting to LilyPond. Apply corrections to MusicXML and keep both formats synchronized.
- Divide extensive work into pages, systems, or a few measures at a time, and identify unprocessed ranges. If anything remains uncertain, label the output as provisional rather than a complete transcription.

# 1. Reading the score

First identify the title, composer, instrument, parts/staves/voices, clefs, key and time signatures, tempo, repeats, and divisi. Distinguish page numbers, measure numbers, and rehearsal marks.

Read each measure from left to right and record the following using the corresponding MusicXML elements. A separate recognition table is not required.

- Notes, rests, and chords: pitch name, octave, accidentals, duration, dots and double dots, ornaments and tuplets, and assigned voice and staff.
- Notation: beams, ties and slurs, articulations, fermatas, tremolos, dynamics and hairpins, tempo and technique instructions, rehearsal marks, repeats and endings, full-measure/multiple-measure rests, and measure-repeat signs.

## Pitch, ledger lines, and accidentals

1. Check **the clef in effect at each notehead** and determine its pitch name and octave from its line or space on the staff. Do not overlook clef changes within or between staves.
2. **For notes outside the staff, count the actual ledger lines one by one**, rather than relying on apparent height or pixel distance. Count from the top or bottom staff line and identify whether the notehead is on a line or in a space, such as "on the second ledger line above" or "between the first and second ledger lines below." Check each chord notehead, ornament, and tuplet note individually.
3. Magnify and inspect both ledger lines crossing the notehead and those between it and the staff. Do not count beams, tremolo strokes, accidentals, or lines belonging to neighboring notes. If overlapping marks make the ledger lines indeterminate, mark the passage as requiring review rather than guessing from height, neighboring notes, harmony, or instrument range.
4. Magnify accidentals and distinguish especially naturals from sharps, and double sharps from double flats, by the number and shape of their strokes. Record separately the symbol visible in the source, key signature, accidentals in effect within the measure, and resulting pitch. Check resets at barlines and applicability to other octaves, and preserve the display of explicitly written accidentals.
5. Middle C is C4; the middle line of the alto clef staff is C4. In LilyPond, `c'` = C4 and `c` = C3. Check both pitch name and octave.

Use German note names in explanations and LilyPond (B = B-flat, H = B-natural), but standard A–G for MusicXML `pitch/step`. If solfège is needed, use fixed-do and distinguish it from pitch names. Preserve written pitches in transposing scores, distinguish them from sounding pitches, and record transposition information.

## Symbol attachment and uncertainty

- Check the start and end events of ties, slurs, and hairpins, including those crossing barlines or system breaks.
- Identify the note or rest targeted by `arco`, `pizz.`, and similar instructions from their horizontal/vertical position, voice, and relation to barlines. Do not assign them merely to a nearby event or use LilyPond `^` / `_` to shift the target time.
- For uncertain pitches, symbols, or target positions, record the source location, evidence-based candidates, and reason for uncertainty in XML comments and the validation report. Add `% REVIEW_REQUIRED` to the corresponding location in the LilyPond source and a visible `REVIEW_REQUIRED` annotation at the corresponding location in the PDF; a LilyPond comment alone does not appear in the PDF. Keep both markers until the location has been verified against the source and its uncertainty resolved.
- Do not encode uncertain candidates as confirmed pitches or substitute other symbols or rests to make the measure duration fit. Withhold the affected measure if necessary. Likewise, report information that cannot be represented in MusicXML.

# 2. MusicXML

- Create self-contained `score-partwise` XML with an XML declaration and MusicXML version, without references to external DTDs or entities.
- Maintain the correspondence between `part-list` / `part` / `measure` and parts, staves, and voices. Record divisions, key, time, staves, clefs, and changes to them in `attributes`.
- Represent notes with `pitch` (step, alter, octave) and actual rests with `rest`, specifying duration, voice, and staff. For multiple voices, keep the time positions of `voice`, `staff`, `backup`, and `forward` consistent.
- Represent confirmed notes and symbols with corresponding XML elements; do not use comments as a substitute for data.

# 3. LilyPond and measure numbers

- Convert only from MusicXML, using `\language "deutsch"` and absolute pitch notation. Specify pitch octaves explicitly and preserve clefs, key and time signatures, voices, and symbols. Use `\mark` for rehearsal marks.
- Put measure numbers in comments and **at the beginning of every system, including the first**. Respect source numbering; if absent, count separately for each piece. Distinguish a pickup from a complete measure and count notated measures without unfolding repeats.
- Identify inferred numbers as such in XML comments, LilyPond comments, and the validation report.
- Put system-start numbering in shared Score settings and apply it to both the complete and standalone editions. Do not use `\omit BarNumber`.

```lilypond
\layout {
  \context {
    \Score
    barNumberVisibility = #all-bar-numbers-visible
    \override BarNumber.break-visibility = #begin-of-line-visible
  }
}
```

# 4. Validation

After creating MusicXML and after converting to LilyPond, compare the source, MusicXML, and LilyPond measure by measure.

- **Pitch:** clef, line/space and ledger-line count for each notehead, octave, accidental shape and scope, and pitch at both ends of each tie.
- **Timing:** durations, dots, tuplets, rests, time-signature changes, total duration per voice in each measure, and relative time positions of voices.
- **Structure and notation:** barlines, numbering, repeats and divisi, beams, endpoints of ties/slurs/hairpins, and positions of dynamics, technique and tempo instructions, and rehearsal marks.
- **Output:** XML well-formedness and element/attribute validity, LilyPond syntax and compilation, and display of system-start numbers, symbols, and unresolved review annotations in the PDF or other output. Check both complete and standalone editions if created.

**Correct measure durations, matching patterns, instrument range, and successful compilation do not guarantee that pitches or symbols match the source.** Check against the image independently, especially by returning to the source and recounting ledger lines for notes outside the staff. Do not claim that an unperformed check was completed.

# 5. Deliverables and layout

Follow existing naming, hierarchy, and include conventions where present, and produce the following in order:

1. **MusicXML:** `<piece-name>/<piece-name>.musicxml`.
2. **LilyPond:** As a rule, use the hierarchy below and separate score data from engraving files even for a single piece.
3. **Validation report:** Pages/measure ranges covered, measure count, note and rest counts (recognized/confirmed/requiring review/unreadable), results of the checks above, and unresolved/unprocessed ranges. Include checks of accidentals, ledger lines/octaves, and technique placement; mark unperformed checks as "not performed."

As a rule, use the following hierarchy. `<section-id>` identifies a piece or movement. Respect an existing project's structure, and create the complete edition when combining multiple pieces or movements.

```text
<project-root>/
`-- lilypond/
    |-- common.ily
    |-- <section-id>/
    |   |-- <section-id>.musicxml
    |   |-- <section-id>-score.ly
    |   `-- <section-id>.ly
    |-- <section-id-2>/                 (for multiple pieces or movements)
    |   |-- <section-id-2>.musicxml
    |   |-- <section-id-2>-score.ly
    |   `-- <section-id-2>.ly
    `-- <work-title>_<instrument>.ly    (complete edition)
```

File roles:

- `<section-id>/<section-id>.musicxml`: conversion source for the piece or movement.
- `<section-id>/<section-id>-score.ly`: reusable score data only; no `\score` or shared settings.
- `<section-id>/<section-id>.ly`: standalone edition; include shared settings and score data, and define the header and `\score`.
- `<work-title>_<instrument>.ly`: complete edition; include each `*-score.ly`, not the standalone editions, without duplicating note sequences.
- `common.ily`: shared settings independent of individual pieces only. Use relative include paths appropriate to the actual hierarchy and avoid duplicate includes.

Reflect piece and movement names in filenames and report replacements of invalid characters. Do not move, rename, or overwrite source images or PDFs. Inspect existing output and update only what is needed; if it cannot safely be replaced, save under a different name.

When presenting code in the response, show its destination in the heading and use separate code blocks for XML and LilyPond. If files cannot be saved, present the code without claiming they were saved.
