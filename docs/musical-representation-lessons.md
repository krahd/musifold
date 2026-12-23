# Musical representation beyond pitch geometry

Design and research notes, 23 December 2026. These are generalised lessons from musical-analysis practice, not a new feature specification or a change to Musifold's current scope.

## Representation is selective

A pitch grid is a useful representation of pitch relationships and physical fingering possibilities. It is not a complete representation of musical identity or experience. Two gestures can occupy the same pitch coordinates and have different rhythmic, timbral and expressive identities. Conversely, a gesture can remain recognisable through transposition or changes in its pitch material.

For example, a repeated articulated sound can retain its identity when moved to another pitch, while two performances of an identical pitch sequence may have very different rhythmic grouping and articulation.

The geometry should not silently equate pitch-set membership, ordered pitch contour, exact voicing, rhythm, articulation, tuning and perceived resemblance. These describe different relations. Preserve the useful simplicity of a pitch grid; introduce additional representations only where they answer a concrete musical question.

## Repetition, time and internal movement

Regularity and repetition can be constitutive of musical experience rather than shortcomings requiring correction. In music oriented towards immersion or trance, an invariant cycle can redirect attention towards changes in the material within that cycle. In other musical contexts, repetition has different functions.

Useful distinctions include:

- Pulse and subdivision, including different accent groupings within the same total duration.
- Cyclic rotation versus a genuinely different rhythmic pattern.
- Recurrence of an object, transformation of its properties and exposure of a previously masked layer.
- Internal sonic fluctuations, such as beating or modulation, which need not coincide with the metre or change the approximate pitch.

These are optional analytical lenses, not mandatory attributes of every phrase or pattern. A diagram should communicate which relationships it actually represents rather than imply that everything else is irrelevant.

## Tuning and timbre

The same nominal pitch can have different tuning, spectral structure, attack and resonance. Closely spaced frequencies can produce audible beating; pitch-class labels alone cannot represent that property.

Certain Balinese gamelan traditions provide an illustrative context for the importance of relationships between tuning and timbre, including beating between paired metallophones. Gamelan is diverse, and timbral resemblance does not establish instrument identity, tuning system, influence, genre or cultural function.

Musifold's present chromatic grids serve their intended instrument geometries. Non-equal-tempered pitches or paired tuning systems must not be presented as exactly represented by a twelve-tone equal-tempered grid when they are not. Any future representation of other tuning systems should explicitly define its coordinate system, mapping, limitations and relevant musical practice.

## Implications for future design

If a future use case warrants representing musical relationships beyond the current pitch geometry, consider an optional cyclic rhythm view, ordered events with duration and articulation, or explicitly defined tuning coordinates. Keep distinct forms of equivalence separate, and ensure a simple scale, chord or voicing exploration does not acquire unnecessary complexity.

Evaluate any such addition with a specific task and appropriate musical examples. Do not infer musical value from complexity, novelty, variation or conformity to a theory. No implementation or expansion of product scope is authorised by this note.

This note contains no private recordings, transcripts, source-specific measurements or personal corpus data.
