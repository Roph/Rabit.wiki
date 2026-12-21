# How Rabit's MIDI Importer Works

Rabit translates standard MIDI files (`.mid`)—which store raw timestamps, pitches, durations, and controller messages—into structured TabIt-compatible tablature (`.tbt`), assigning every note to a quantized rhythmic grid slot, a physical string (up to 8 strings/drum rows), and a fret number.

Because musicians import MIDI for two very different reasons, Rabit splits its brain automatically:
1. **Guitar & Plucked Mode:** When importing guitar, bass, or banjo tracks onto guitar-like tunings, Rabit acts like a real guitarist—optimizing hand positions, avoiding chord stretches you cannot physically play, keeping ringing strings from choking each other, and translating MIDI nuances into `h`, `p`, `/`, `\`, `b`, `~`, `D`, and `U` tab notation.
2. **General / Free-Form Mode:** When importing piano, synth, brass, strings, choir, or multi-track orchestral arrangements, Rabit deliberately **disables** human-hand guitar ergonomics and behaves like a precision pitch-lane transcriber—maximizing note retention, avoiding dropped voices, and fitting wide pitch ranges cleanly onto 7- or 8-string `.tbt` tracks.

Each section below opens with a **plain-English summary**, followed by the **technical details** for anyone curious about the math, thresholds, and algorithms inside `src/midi2tab.rs`.

---

## Pipeline Overview

```text
  [.mid File]
       │
       ▼
  1. Track & Channel Discovery  ──► Inherit missing ProgramChanges, combine sparse Ch 10 drums,
       │                            merge >16 tracks if needed
       ▼
  2. Note & Pedal Extraction    ──► Pair NoteOn/NoteOff, extend via CC 64 Sustain, cluster
       │                            micro-timed strums, detect muted/soft notes & non-ringing tracks
       ▼
  3. Tuning & Range Setup       ──► Standard vs. Saved Custom Tunings vs. Auto Octave Shift
       │                            vs. 7/8-string Free-Form (+ low-register polyphony guard)
       ▼
  4. Rhythm & ATR Quantizer     ──► Global pickup-phase alignment + Bar-level Dynamic Programming
       │                            (16ths, triplets, quintuplets, sextuplets, 32nds, 64ths, 6/8 feel)
       ▼
  5. Fretboard / Voice-Lane DP  ──► Shortest-path Viterbi/DP solver across chord shapes
       │                            (Guitar Ergonomic mode vs. Non-Guitar Voice-Lane mode)
       ▼
  6. Collision Rescue & Spill   ──► Alternate string/next-space rescue + secondary "(Voices 2)"
       │                            overflow tracks for >7/8-voice polyphony
       ▼
  7. Articulations, Stops & FX  ──► Infer b / ~ / h / p / / / \, duration stops (*), Tempo,
       │                            Program Change, CC 7/10/1/91/93, and Pitch Bend events
       ▼
  [Rabit Song / .tbt]
```

---

## 1. Reading the MIDI & Cleaning Up Tracks

### Plain-English Summary
MIDI files come in two structural styles: **Type 0** (all instruments crammed into one track, separated only by MIDI channels 1–16) and **Type 1** (separate tracks, sometimes with multiple tracks sharing the same MIDI channel). Rabit scans the entire file, separates every active instrument stream, fixes tracks that forgot to declare what instrument they play, and—because the `.tbt` format has a hard cap of **16 tracks**—intelligently combines redundant drum tracks or pairs of compatible parts so nothing gets cut off unless absolutely necessary.

### Technical Details
* **Stream Inspection (`inspect_smf_tracks`):** Rabit extracts one `SmfTrackInfo` entry per active `(smf_track_idx, midi_channel)` pair that contains at least one `NoteOn` with velocity `> 0`. Multi-channel tracks are automatically split by channel and labeled `"TrackName (Ch N)"`.
* **Cross-Track GM Program Inheritance:** A first pass populates `global_chan_prog: [Option<u8>; 16]` across the entire SMF. When a Type-1 companion `MTrk` shares a channel with an earlier track and omits its own `ProgramChange` event, it inherits `global_chan_prog[ch]` instead of defaulting to GM `24` (Acoustic Guitar).
* **Auto Instrument Classification (`suggested_kind`):**
  * Channel `9` (0-indexed = MIDI Channel 10) → `Drums6` (expanded to 7 or 8 drum rows during build).
  * GM programs `32..=39` (Bass) or low pitch range (`max_note <= 58 && min_note < 40`) → `Bass5` if `min_note < 28`, else `Bass4`.
  * GM `105` → `Banjo5`.
  * Otherwise → `Guitar8` (`min < 34 && max > 58`), `Guitar7` (`min < 40 && max > 58`), or `Guitar6`.
* **Channel 10 Drum Consolidation (`convert_smf_to_song`):** When *Combine Ch 10 drums, split >7/8-voice chords & merge >16 tracks* is enabled and `>= 2` drum streams exist, Rabit checks the peak simultaneous unique drum keys per tick across all Ch 10 streams. If `max_sim_drum <= max_drum_poly` (`7` or `8`), all Ch 10 streams merge into a single Drum Kit track (`Drums (<name>) (+N)`), freeing track slots before the 16-track check even runs.
* **`>16` Track Merging (`consolidate_streams_to_limit`):** If more than 16 active tracks still remain, pairs of tracks with matching `is_drum` flags are iteratively merged by lowest cost:
  * Exact same GM program: bonus `0`
  * Same GM instrument family (`program / 8`): penalty `1,000,000`
  * Different family: penalty `4,000,000`
  * Tie-breaker: combined `note_count` (clamped at `500,000`).

---

## 2. Note Spans, Sustain Pedal & Micro-Timing Clustering

### Plain-English Summary
To write accurate rests, stops (`*`), muted hits (`X`), ghost notes (`(`), and strums, Rabit needs to know **when each note starts, how long it rings, and how hard it was hit**. It reads `NoteOn` and `NoteOff` pairs, optionally holds notes open while the **Sustain Pedal (CC 64)** is pressed down, spots whether an entire track cuts itself off cleanly (disabling *Let Notes Ring*), and groups slightly staggered chord/strum hits together—without accidentally gluing fast 32nd-note runs into fake chords.

### Technical Details
* **FIFO Span Extraction (`extract_streams_note_spans_ex`):** Matches `NoteOn(vel > 0)` per pitch (`[Vec<(u32, u8)>; 128]`) against `NoteOff` or `NoteOn(vel == 0)`. Notes with a matching release get `closed = true`; unclosed notes (`closed = false`) remain valid attacks but will not trigger duration stops or overlap choking.
* **Sustain Pedal (`CC 64`):** When `sustain_pedal` is enabled and `CC 64 >= 64`, incoming `NoteOff` events move pitches into a `pedaled[k]` queue instead of ending the `NoteSpan`. Queued notes close when the pedal lifts (`CC 64 < 64`) or when the same key is re-struck.
* **Velocity Reference (`normal_vel`):** Calculated as the **75th percentile** velocity of closed notes longer than `ppq / 6` (falling back to all notes if none qualify).
  * **Soft notes (`(` / effect `0x28`):** Triggered when `soft_velocity` is enabled, the note isn't muted/drum, `vel <= 0.72 * normal_vel`, and `vel <= 78`.
  * **Muted string detection (`X` / `MUTED_STRING`):** Active in guitar context when `detect_muted_strings` is enabled on a closed note whose duration is `<= ppq / 8` (at or shorter than a 32nd note), or `<= ppq / 5` with `vel < normal_vel && vel <= 0.70 * normal_vel`.
* **Non-Ringing Track Detection (`detect_non_ringing_track`):** Requires `>= 4` closed notes (covering `>= 50%` of spans). Measures consecutive onset transitions with grace window `ppq / 12`. If `transitions >= 3` and `overlaps <= 10%` of transitions (`running_max_end > cur_tick + grace`), Rabit clears *Let Notes Ring* (`dont_let_ring = true`).
* **Micro-Timing & Strum Clustering (`build_rich_groups_from_spans`):** Events occurring within `cluster_tol` ticks of a group anchor are combined into one rhythmic column:
  * **Drums / clustering disabled:** `cluster_tol = 0` ticks.
  * **Guitar context:** `cluster_tol = (ppq / 14).max(1)` (~34 ticks at 480 PPQ), wide enough to absorb rolled guitar strums.
  * **Non-guitar tracks:** `cluster_tol = (ppq / 24).max(1)` (20 ticks at 480 PPQ), tight enough to absorb humanization while keeping crisp **32nd-note pickups** (`ppq / 8` = 60 ticks) as separate sequential notes.
  * **Same-pitch guard:** Two hits of the exact same pitch are **never** merged across distinct timestamps, preserving rapid 32nd-note tremolo picking or snare/cymbal rolls.
* **Strum Stroke Inference (`infer_strums`):** In guitar context, when a clustered group has `>= 3` notes with staggered onset ticks (`max_onset > min_onset`), comparing the timestamps of the lowest and highest pitches emits `STROKE_DOWN` (`D`) if low sounded first, or `STROKE_UP` (`U`) if high sounded first.

---

## 3. Tuning Selection, Saved Custom Tunings & 8-String Free-Form

### Plain-English Summary
Once Rabit knows the note range of a track, it decides what strings and tuning to give it.
* In **Smart** mode, guitars and basses stay in standard tuning (shifting up or down an octave if that makes the part fit cleanly), unless the notes go beyond a standard fretboard.
* Non-guitar instruments (Piano, Brass, Strings, Synths) and wide-range parts automatically switch to **Free-Form**, spreading 7 or 8 strings monotonically across the exact pitch span and unlocking frets up to `99` so virtually nothing goes out of range.
* If you have built your own **Saved Custom Tunings** in Rabit, you can tell the importer to prefer them whenever Free-Form would otherwise kick in (as long as they drop zero notes), or force it to always pick your best-fitting saved tuning.

### Technical Details
* **Auto Octave Shift (`suggest_octave_shift_for_fretted`):** Evaluates candidate shifts `[-12, +12, -24, +24]` on plucked GM programs (`24..=39 | 105`). A shift is accepted only if it strictly reduces out-of-bounds notes (`oob < oob_0`) and cuts total out-of-bounds count by at least two-thirds (`oob * 3 <= oob_0`).
* **Saved Custom Tunings Trial (`try_best_user_tuning_for_track`):**
  * Triggered by `MidiImportUserTuningMode::PreferZeroDrop` (runs when a track would otherwise go Free-Form; accepts only if `total_drops == 0`) or `RequireBestFit` (also runs on out-of-range plucked tracks and allows drops if no tuning covers every pitch).
  * Each non-drum `UserTuningPreset` is actually simulated through `convert_smf_track_into_spaces` and scored lexicographically by:
    1. `total_drops` (`discarded_count + overflow_groups_item_count`)
    2. `out_of_bounds_count`
    3. `instrument_kind != suggested_kind`
    4. `max_fret` across the converted track
    5. `sum_fret` (prefers lowest average position)
    6. `!preset.is_default`
    7. Preset name (deterministic tie-break)
* **Free-Form Track Setup (`configure_free_form_track`):**
  * Selects `InstrumentKind::Guitar8` (`string_count = 8`) when `freeform_8strings` is enabled, or `Guitar7` (`7`) otherwise. Confirmed 100% compatible with original TabIt `.tbt` open/edit/playback/save.
  * **Guitar-range plucked parts** (`is_plucked && span <= 58` on 8-str or `<= 53` on 7-str): uses `highest_note = 24` and regular fourth/third intervals `[0, 5, 10, 15, 20, 24, 29, 34]` anchored around `min_note`.
  * **Wide / Non-Guitar parts:** sets `highest_note = 99` (encoded safely up to `127` in `.tbt`) and spaces open strings from `low_open = min_note.clamp(0, 108)` to `high_open = (max_n - 18).max(low_open + (spread - 1) * 4)`.
  * **Low-Register Polyphony Guard (`spans_have_low_polyphony`):** Before building a wide Free-Form tuning, Rabit checks if two distinct pitches ever sound simultaneously below String 1's normal open note (`s1_open`). If so, both String `0` and String `1` are anchored to `low_open`, preventing two-note bass/cello/brass intervals from bottling up on String 0 alone.

---

## 4. Rhythm Quantization, Phase Alignment & Alternate Time Regions (ATRs)

### Plain-English Summary
TabIt stores music on a grid of **4 spaces per quarter-note beat** (16th-note resolution). Real MIDI files, however, are full of triplets, sextuplets, quintuplets, 32nd notes, 6/8 grooves, or even slight human timing offsets ("pickup/lead-in skew"). Rabit uses two smart passes to capture complex rhythms cleanly:
1. It checks whether the whole MIDI file sits slightly early or late relative to the grid and realigns it.
2. For every single bar, it solves a puzzle to decide which beats belong in standard 16ths and which beats should be wrapped inside an **Alternate Time Region (ATR)** (`4:3`, `4:6`, `2:3`, `1:2`, `6:4`, etc.).

### Technical Details
* **Timeline Mapping:** Internal `.tbt` space resolution is `TBT_TICKS_PER_BEAT = 192.0` and `TBT_TICKS_PER_SPACE = 48.0` (4 plain spaces per quarter note). MIDI `TimeSignature` meta events drive `build_bar_lines_from_smf`, creating bars of `round(numerator * 16 / denominator)` plain spaces (clamped `1..=64`).
* **Global Pickup-Phase Alignment (`estimate_global_phase_spaces`):** Samples up to the first 256 events' fractional offsets `res = p - p.round()` from the plain grid and finds the median `med`. If `0.04 <= |med| <= 0.25` plain spaces, **and** subtracting `med` reduces the mean absolute error by `>= 35%` (`mean_after <= mean_before * 0.65`) down to `< 0.06` spaces, all timestamps are shifted by `-med` prior to bar quantization.
* **Bar-Level Dynamic Programming Quantizer (`detect_spaces_with_atrs_ex`):** When `smart_rhythm_dp` is enabled (bars `<= 64` plain spaces), Rabit runs shortest-path DP across every plain offset `0..=bar_len`, testing candidate rhythmic subdivisions at valid metric boundaries:
  * **1 space (`pos` any):** Normal `1:1`, plus sub-space splits `1:2` (32nd notes) and—if collision rescue is on—`1:3` (16th-note triplets on half-beat) and `1:4` (64th notes).
  * **Half-beat (`pos % 2 == 0`, 2 spaces):** `2:3` (16th-note triplets).
  * **Quarter-note beat (`pos % 4 == 0`, 4 spaces):** `4:3` (8th triplets), `4:6` (16th sextuplets), `4:5` (quintuplets), `4:7` (septuplets).
  * **Compound dotted-quarter (`bar_len % 6 == 0 && pos % 6 == 0`, 6 spaces, e.g. 6/8, 9/8, 12/8):** `6:4` (duplets) and `6:8` (quadruplets).
* **Window Cost Function (`eval_grid_cost`):** A candidate subdivision is valid only if every note in `[w_start, w_end]` lands within its `max_err` tolerance (e.g., `0.18` spaces for normal, `0.12` for `4:3`, `0.09` for `4:6`, `0.08` for `4:5`, `0.07` for `4:7`) and—for ATRs—at least one note genuinely sits off the plain grid or avoids a grid collision. Each accepted window is scored:
  $$\text{cost} = \sum (\text{err}^2) + (\text{collisions} \times 5.0) + \text{atr\_bias}$$
  where `atr_bias` is `0.0` (normal), `0.04` (triplets/32nds), `0.06` (sextuplets), or `0.09` (exotics/compound). Choosing the minimum-cost path across the entire bar avoids premature greedy splits and handles mixed rhythms seamlessly. (When `smart_rhythm_dp` is disabled, Rabit falls back to a greedy left-to-right `try_fit_atr_window` matcher.)

---

## 5. The Fretboard & Voice-Lane Solver (Sequence DP)

### Plain-English Summary
The same note (`E4`) can be played in up to six places on a guitar (`0` on high E, `5` on B, `9` on G, `14` on D, `19` on A, `24` on low E). Picking the right fret at each moment depends on what came *before* and what comes *next*—otherwise a solo jumps wildly up and down the neck, or a ringing chord note gets cut off by the next melody note on the same string.

Rabit builds a list of valid shapes for every moment in the song, then finds the globally smoothest path from start to finish. **Crucially**, it scores shapes completely differently depending on whether the track is a **fretted guitar/bass** or a **non-guitar MIDI track**.

### Technical Details
* **Context Switch (`guitar_context`):** Enabled if and only if:
  1. `!target_track.is_drum`, **and**
  2. `is_fretted_program(program)` (`GM 24..=39` or `105`), **and**
  3. `tuning_looks_fretted(&tuning, strict_max)` (`strict_max <= 30`, `>= 2` strings, adjacent open-string gaps `<= 9` semitones, no re-entrant drop `> 14` semitones).
  
  Anything else (Piano, Synth, Strings, Brass, Free-Form with `highest_note = 99`, wide custom tunings) automatically routes to **Voice-Lane Mode**.
* **Candidate Generation (`shape_candidates_rich`):**
  * If a group contains more distinct pitches than available strings, lowest pitches are trimmed first so lead/melody lines stay intact (with overflow splitting handled later in Stage 6).
  * Variables are ordered by **Minimum Remaining Values (MRV)** (notes with fewest valid string/fret choices placed first). Backtracking tracks used strings via a `u64` bitmask, collects up to `1200` raw shapes maximizing `assigned` note count, scores them, and keeps the top `MAX_SHAPE_CANDIDATES = 96`.
  * **Hard priority:** `missing * 1,000,000` (never drop a playable note), followed by soft excess above `strict_max` (`+20,000/note + 200/fret` in guitar mode; `+25,000/note + 250/fret` in voice-lane mode).
* **Scoring Mode A — Guitar Ergonomic (`guitar_ergonomic = true`):**
  * **Ergonomic Stretch (`ergonomic_stretch`):** Accounts for wider physical fret spacing near the nut via `pos_scale = 1.25 - (center.clamp(0.0, 15.0) / 25.0)`. Comfortable finger spans scale with lowest fretted fret (`4` frets at frets 1–4, `5` at 5–9, `6` at 10+), with excess penalized non-linearly by `(span - comfort_max)^1.6 * 45.0`.
  * **4-Finger & Barre Feasibility:** If `> 4` fretted notes appear in one chord, counts notes higher than the lowest fret (`lo`); assuming the index finger barres `lo`, any count `> 3` adds `+280.0` per impossible finger.
  * **Chord Voicing Order:** String-order pitch inversions add `+18.0`.
* **Scoring Mode B — Non-Guitar / Voice-Lane (`guitar_ergonomic = false`):**
  * **Monotonic Pitch Lanes:** Strongly encourages bass-on-low-strings / treble-on-high-strings ordering (`+120.0` per string pitch inversion).
  * **Clean Fret Numbers:** Gently favors lower, tidy fret numbers (`0.6 * fret` for `0..=24`; `200.0 + 12.0 * (fret - 24)` above 24).
* **Sequence Dynamic Programming (`arrange_sequence_v2`):** Runs a Viterbi-style forward pass across all note groups:
  * **Time-Weighted Hand Shifts (`time_weighted_shifts`):** Clamps inter-onset time to `delta_beats ∈ [0.125, 4.0]` and multiplies fret-center jump cost by $4.5 / \sqrt{\text{delta\_beats}}$—making fast 16th-note shifts ~`2.8×` more expensive than slow quarter-note shifts. Also tracks `eff_centers`, carrying forward the previous hand position across open strings (`fret == 0`) so an open string does not pull the virtual hand back to fret 0 mid-solo.
  * **Sustain-Aware String Choice (`sustain_aware_strings`):** Looks up closed notes from the previous group whose `end_tick > cur_tick + ppq/16`. Reusing a ringing string adds `+320.0` if playing a different pitch (preventing an unnatural choke) or `+40.0` if re-striking the exact same pitch.
  * **String-Skip Minimization (`minimize_string_skips`):** Between consecutive single-note steps, string index jumps `>= 2` incur `(ls_gap - 1) * 16.0`.
  * **Voice-Lane Continuity:** In non-guitar mode, rewards keeping repeating pitches on the exact same string (`-3.0`) with only a mild `0.8` weight on fret center drift.

---

## 6. Collision Rescue, Overflow Tracks, Articulations & Effects

### Plain-English Summary
Once the solver picks its string/fret positions, Rabit places everything onto the grid. If two rapid notes ever fight over the exact same grid slot, it tries moving one to an empty string or adjacent space; if a giant orchestral chord has more than 7 or 8 simultaneous notes, it cleanly spills the extra voices onto a spare `(Voices 2)` track. Finally, it translates MIDI pitch bends, legato overlaps, note releases, and mix controls into native tab effects.

### Technical Details
* **Collision Rescue & Polyphony Rescue (`convert_groups_into_spaces`):**
  * **Grid Slot Bump:** If a whole group lands on a non-empty `TrackSpace` and `sp + 1` is completely blank, the group bumps forward one space.
  * **Per-Note Rescue (`collision_fallback`):** If a target string `ls` at `sp` is occupied, Rabit looks for any other free string at `sp` that can play that exact MIDI pitch in `[0, 99]`, then falls back to `sp + 1` (same string first, then alternate string). Also rescues any note left unplaced by DP (e.g., chords wider than unique-fret backtracking limits) onto free strings at `sp`, preferring in-bounds lowest frets.
* **Polyphonic Overflow Spill (`build_overflow_track`):** When `split_and_consolidate` is enabled, any note that still cannot fit onto a track's strings is pushed to `OverflowNoteGroup`. After all primary tracks are built, while `tracks.len() < 16`, Rabit builds a dedicated Free-Form overflow track (`"<Name> (Voices 2)"`) with its own fitted tuning and timing.
* **Guitar Articulation Inference (`infer_guitar_articulations`):** Active only when `guitar_context` is true:
  * **PitchBend → Vibrato (`~`) & Bend (`b`):** Inspects `PitchBend` events inside `[att.start_tick, att.end_tick]` scaled to `±2400` cents. If `>= 3` samples oscillate symmetrically (`max >= +35 && min <= -35 && max < 180` cents), emits `0x7E` (`~` Vibrato); if `max >= 85` cents, emits `0x62` (`b` Bend). Matched ticks are added to `suppressed_pitch_bend_ticks` so raw MIDI `PITCH_BEND` FX aren't duplicated on the same beat.
  * **Same-String Legato → `h`, `p`, `/`, `\`:** Walks consecutive attacks on the same string within `2` beats (`dt <= ppq * 2`). When `prev.end_tick + ppq/12 >= cur.start_tick` and the fret delta `df != 0`:
    * `df >= +3` → `/` Slide Up (`0x2F`)
    * `df <= -3` → `\` Slide Down (`0x5C`)
    * `df ∈ {+1, +2}` → `h` Hammer On (`0x68`)
    * `df ∈ {-2, -1}` → `p` Pull Off (`0x70`)
* **Duration Stops (`*` / `STOPPED_STRING`):** When `place_stops` is enabled, closed notes map their `end_tick` to `sp_off >= start_sp + 1`. A `*` is suppressed if:
  * Another note hits on that string at or before `sp_off` (`sp_off >= next_sp`).
  * `target_track.dont_let_ring` is set and *any* string attacks at or before `sp_off`.
  * `skip_stop_within_spaces` is enabled (`1..=3` spaces) and the next attack arrives within `next_sp - sp_off <= gap`.
* **MIDI Effects Extraction (`extract_streams_fx`):** Imports Tempo (`track_fx::TEMPO`) onto Track 1 only (avoiding cross-track conflicts), mid-song `ProgramChange` (`INSTRUMENT`, preserving the `dont_let_ring` bit `0x80`), `CC 7` (`VOLUME`), `CC 10` (`PAN`), `CC 1` (`MODULATION`), `CC 91` (`REVERB`), `CC 93` (`CHORUS`), non-suppressed `PitchBend` (`PITCH_BEND`), and inferred `D`/`U` chord strokes.

---

## 7. Shared Engine: Cross-Track Paste & Re-Tuning

Rabit's fretboard solver isn't just for `.mid` files—it also powers two daily editing tools:
* **Cross-Track Paste Remapping (`retarget_clipboard_spaces`):** Copying notes from one track tuning/string-count and pasting onto another invokes `arrange_playable_sequence_flexible` across the copied columns. Sounding MIDI pitches, string effects, muted hits (`X`), stops (`*`), and top/bottom text lines are all preserved onto smooth shapes for the destination track.
* **Smart Tuning Change Rewrite:** Changing an existing track's tuning inside Track Properties lets you rewrite the frets through the exact same sequence DP solver so your notes still sound identical in the new tuning.

---

## 8. MIDI Import Settings Reference (`Options → MIDI Import`)

### General & Timing
| Setting | What it does |
|---|---|
| **Tuning Mode** (`Standard` / `Smart` / `Always Free-Form`) | Controls when tracks use standard guitar/bass tunings vs. pitch-fitted Free-Form tunings (`Smart` uses guitar for fretted GM sounds that fit, Free-Form for everything else). |
| **Saved custom tunings** (`Ignore` / `Prefer zero drops` / `Require best fit`) | Tests your saved custom tunings before falling back to Free-Form (`Prefer` requires zero dropped/overflowed notes; `Require` always picks your closest saved tuning). |
| **Use 8 strings for Free-Form & drums** | Uses 8-string `Guitar8` for Free-Form tracks and 8 rows for Drum tracks instead of 7 (fully `.tbt` compatible). |
| **Auto-shift octave (±12/±24)** | Shifts out-of-range guitar/bass MIDI tracks by whole octaves when that cuts out-of-bounds notes by ≥3×. |
| **Rescue colliding notes** | Allows alternate-string / next-space fallback and sub-space ATR collision splitting when two notes hit the same grid slot. |
| **Combine Ch 10 drums, split >7/8-voice chords & merge >16 tracks** | Merges sparse Channel 10 percussion tracks into 1 Drum Kit, spawns `(Voices 2)` overflow tracks for giant chords, and combines compatible streams if a MIDI has >16 tracks. |
| **Attempt to detect alternate time regions** | Enables ATR detection (`triplets`, `32nds`, etc.) instead of snapping strictly to 16th-note plain spaces. |
| **Bar-level DP quantizer** | Enables global pickup-phase alignment plus full bar-level DP over sextuplets, quintuplets, septuplets, 64ths, and compound 6/8 duplets/quadruplets. |
| **Cluster micro-timed notes & strum rolls** | Merges tiny onset jitter (`ppq/24` non-guitar, `ppq/14` guitar) into single chords while keeping 32nd notes and same-pitch tremolos separate. |
| **Extend held note durations with Sustain Pedal (CC 64)** | Holds note release ticks until the sustain pedal lifts (or the key is re-struck). |
| **Attempt to match MIDI note duration with stops (`*`)** | Places `*` stop markers at note release positions; optional *Skip stops if next note is within 1–3 spaces* suppresses cluttered stops before immediate re-attacks. |
| **Mark low-velocity ghost/quiet notes with Soft `(`** | Adds Soft effect `(` on non-drum notes well below the track's normal velocity (`<= 72%` and `vel <= 78`). |

### Guitar & Fingering *(Auto-Bypassed on Non-Guitar / Raw Free-Form Tracks)*
| Setting | What it does |
|---|---|
| **Sustain-aware string choice** | Strongly avoids reusing a string that is still actively ringing a previous note (`+320` choke penalty). |
| **Time-weighted hand shifts & open-string continuity** | Penalizes wide fret jumps proportionally to speed ($1 / \sqrt{\Delta \text{beats}}$) and remembers hand position across open strings. |
| **Ergonomic stretch limits, 4-finger chords & barre checks** | Accounts for wider low frets, penalizes impossible stretches, and checks index-barre feasibility on 5+ string chords. |
| **Minimize string skips in melodic runs** | Prefers adjacent strings in consecutive single-note passages. |
| **Detect non-ringing track** | Automatically turns off *Let Notes Ring* on tight monophonic/bass tracks where `<= 10%` of transitions overlap. |
| **Attempt to detect muted (`x`) strings** | Turns ultra-short / soft closed staccato hits into muted `X` strums (off by default to protect genuine staccato lines). |
| **Infer Down (`D`) / Up (`U`) strum strokes** | Emits Track Effect `D` or `U` from chord onset pitch order on 3+ note guitar strums. |
| **Infer PitchBend (`~` / `b`) & legato (`h`, `p`, `/`, `\`)** | Translates PitchBend curves into vibrato/bend markers (suppressing raw PitchBend FX on those notes) and overlapping same-string steps/jumps into hammer-ons, pull-offs, and slides. |
