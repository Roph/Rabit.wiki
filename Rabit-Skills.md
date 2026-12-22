# Rabit Skills System Guide

Rabit's **Skills** system (**Edit → Skills...**) lets you run reusable, undoable, JSON-defined musical transformations across a selection, an entire track, or all tracks in a song.

Rabit ships with 15 built-in skills covering range compression, scale snapping, chord/polyphony shaping, track re-stringing, articulation cleanup, and drum/pitch remapping. Because every skill uses the same open JSON schema (`version: 1`), you can export any built-in skill to see how it is built, tweak it, or drop your own `.json` skill pipelines into Rabit's user skills folder—without recompiling Rabit.

---

## Quick Start: Creating & Testing Your Own Skill

1. Open **Edit → Skills...** inside Rabit.
2. Select any built-in skill that is close to what you want and click **Export JSON**. Rabit writes a formatted `.json` file (`<id>.json`, or `<id>_custom.json` if that filename already exists) into your user skills folder.
3. Click **Open Skills Folder** to open that directory in your file manager:
   * **Windows:** `%APPDATA%\rabit\skills\`
   * **macOS:** `~/Library/Application Support/rabit/skills/`
   * **Linux:** `$XDG_CONFIG_HOME/rabit/skills/` (or `~/.config/rabit/skills/`)
4. Open the `.json` file in any text editor, give it a new `"id"` and `"name"`, and adjust its `"params"` or `"steps"`.
5. Back in the **Skills** window, click **Refresh** to reload all `*.json` files in your skills folder. (If a file has a syntax or schema typo, Rabit skips that file and displays a warning banner instead of crashing.)
6. Pick your **Scope** (`Selection`, `Active Track`, or `All Tracks`), adjust any parameters, and click **Preview** to dry-run the skill and inspect its summary stats (`notes_in → notes_out`, folded, snapped, added, deduped, dropped, etc.).
7. Click **Run Skill** when ready. Everything a skill changes is recorded as a single **Undo** step (`Ctrl+Z` / **Edit → Undo**).

---

## How the Skills Engine Executes a Skill

Understanding the pipeline helps explain why steps combine so cleanly and why order matters:

```text
  [Target Track(s) / Selection]
               │
               ▼
  1. Lift to Sounding Pitches ──► Converts played frets (+ open pitch + tuning + transpose)
               │                  into MIDI pitches (0–127) with string effects attached.
               │                  Sets aside muted hits (x), stops (*), text lines, & ATRs.
               ▼
  2. Run `steps` in Order     ──► Each step transforms the pitch columns, track tuning,
               │                  or markers in sequence.
               ▼
  3. Re-map to Playable Frets ──► If any step altered pitches/tuning (or output_mode is
               │                  "new_track"), Rabit's fretboard solver places pitches back
               │                  onto strings/frets, reattaches string FX, & restores x / *.
               ▼
  4. Write Result + Push Undo ──► Updates target track(s) in place or appends new track(s).
```

Key engine behaviors to keep in mind:

* **Pitch-first design:** Steps do not have to worry about which physical string a note sat on. Operations like `fold_range`, `snap_scale`, `transpose`, `keep_voices`, and `octave_double` all operate on **sounding MIDI pitches** (`C4 = 60`, `C3 = 48`, `C6 = 84`), and Rabit automatically re-solves fret numbers afterward.
* **Drum tracks:** When `skip_drums` is `true` (the default), drum tracks (`is_drum`) are skipped cleanly. When `skip_drums` is `false` (for example in `pitch_remapper`), drum notes use their raw MIDI drum key directly (`fret = note - 0x80`).
* **Preserved elements:** Top/bottom text lines, Alternate Time Regions (`atr`), and bar lines stay intact. Muted hits (`x`) and stop markers (`*`) are preserved and placed onto remaining free strings after note remapping.
* **Note on `new_track` output mode:** When `output_mode` is `"new_track"`, Rabit clones the track structure into `<Original Track> (<Skill Name>)` with only the transformed range populated, clearing copied Track Effects (`track_effects`) and extended CC/title/color curves (`ext_cc7`, `ext_cc11`, etc.). Creating new tracks respects Rabit's 16-track `.tbt` limit.

---

## Walkthrough of Built-In Skills

### Example 1: Compress to Pitch Range (`compress_pitch_range`)

Suppose you are arranging a multi-octave guitar or piano track for an in-game music instrument (such as a video game harp, lute, or chiptune synth) whose notes only exist from **C3 (MIDI 48)** to **C6 (MIDI 84)**, and you want out-of-range notes wrapped into that window with any doubled pitches discarded.

Here is the exact JSON definition of `compress_pitch_range`:

```json
{
  "version": 1,
  "id": "compress_pitch_range",
  "name": "Compress to Pitch Range",
  "category": "Game & Range",
  "description": "Fold, clamp, or drop notes outside a minimum and maximum pitch (e.g. C3–C6 for in-game instruments).",
  "default_scope": "track",
  "skip_drums": true,
  "output_mode": "in_place",
  "params": [
    {
      "key": "min_note",
      "label": "Minimum note",
      "type": "note",
      "default": "C3"
    },
    {
      "key": "max_note",
      "label": "Maximum note",
      "type": "note",
      "default": "C6"
    },
    {
      "key": "mode",
      "label": "Out-of-range handling",
      "type": "choice",
      "options": ["octave_fold", "clamp", "drop"],
      "default": "octave_fold"
    },
    {
      "key": "collision",
      "label": "Doubled pitch collisions",
      "type": "choice",
      "options": ["drop_dupes", "keep"],
      "default": "drop_dupes"
    }
  ],
  "steps": [
    {
      "op": "fold_range",
      "min": "$min_note",
      "max": "$max_note",
      "mode": "$mode",
      "collision": "$collision"
    },
    {
      "op": "remap_to_track",
      "prefer_low_frets": true,
      "allow_overflow": true
    }
  ]
}
```

#### Step-by-Step Trace

Suppose a bar on a standard 6-string guitar has a chord containing **E2 (40), B2 (47), E3 (52), G#4 (68), and E6 (88)**, with default settings (`min_note = "C3"` / MIDI `48`, `max_note = "C6"` / MIDI `84`, `mode = "octave_fold"`, `collision = "drop_dupes"`):

1. **Variable substitution:** Before running `fold_range`, Rabit replaces `"$min_note"`, `"$max_note"`, `"$mode"`, and `"$collision"` with the values chosen in the Parameters grid.
2. **Octave folding (`fold_range`):**
   * `E2 (40)` is below `48` → adds `+12` → **E3 (52)**.
   * `B2 (47)` is below `48` → adds `+12` → **B3 (59)**.
   * `E3 (52)` is already in `48..=84` → stays **E3 (52)** — which now **collides** with the folded `E2`! Because `collision` is `"drop_dupes"`, the duplicate `E3` is discarded (`notes_deduped += 1`).
   * `G#4 (68)` is in range → stays **G#4 (68)**.
   * `E6 (88)` is above `84` → subtracts `-12` → **E5 (76)**.
3. **Fretboard remapping (`remap_to_track`):**
   * The surviving pitches `[E3 (52), B3 (59), G#4 (68), E5 (76)]` are passed to Rabit's solver with `prefer_low_frets: true` (targeting fret `0` / open positions) and `allow_overflow: true` (never silently dropping a high note above `track.highest_note`—instead placing it and counting `notes_oob` in the report if it goes past the track's fret limit).

---

### Example 2: Re-string / Re-tune Track (`restring_track`)

When you want to move a 6-string guitar part onto a 4-string bass, a Drop D guitar, or an 8-string Free-Form track without losing sounding pitches:

```json
{
  "version": 1,
  "id": "restring_track",
  "name": "Re-string / Re-tune Track",
  "category": "Guitar & Fretted",
  "description": "Rewrites the track onto a different string count, tuning, or auto free-form range using Rabit's solver.",
  "default_scope": "track",
  "skip_drums": true,
  "output_mode": "in_place",
  "params": [
    {
      "key": "target",
      "label": "Target tuning",
      "type": "choice",
      "options": [
        "Guitar 6 Standard",
        "Guitar 6 Drop D",
        "Guitar 7 Standard",
        "Guitar 8 Standard",
        "Bass 4 Standard",
        "Bass 5 Standard",
        "Banjo 5 Open G",
        "Auto Free-Form (7 str)",
        "Auto Free-Form (8 str)"
      ],
      "default": "Guitar 6 Standard"
    }
  ],
  "steps": [
    {
      "op": "set_tuning",
      "target": "$target"
    },
    {
      "op": "remap_to_track",
      "prefer_low_frets": true,
      "allow_overflow": true
    }
  ]
}
```

#### How It Works

1. **`set_tuning`** switches the working track's `instrument_kind`, `string_count`, `tuning` offsets, `highest_note` (`24`), and clears `is_drum`. If you pick `"Auto Free-Form (7 str)"` or `"Auto Free-Form (8 str)"`, Rabit scans all sounding pitches in the columns first (`[min, max]`) and configures a custom 7- or 8-string open-pitch layout covering that full range.
2. **`remap_to_track`** runs Rabit's Dynamic Programming fretboard solver against the **newly updated** tuning so every pitch finds an idiomatic string/fret combination (or best-fit pitch lane on free-form tracks).

> **Tip:** You can insert pitch-transform steps **between** `set_tuning` and `remap_to_track`—for example, `transpose: -12` before `set_tuning: "Bass 4 Standard"` if you want to drop a guitar riff an octave onto bass in one click!

---

## Top-Level Skill JSON Reference

| Field | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- |
| `version` | integer | No | `1` | Schema version (must be `1` for current skills). |
| `id` | string | **Yes** | — | Unique identifier; also used as the default filename when exporting JSON. |
| `name` | string | **Yes** | — | Display title shown in the Skills list and detail header. |
| `category` | string | No | `""` | Group heading in the Skills list. If omitted/blank, custom skills appear under **User** (built-ins under **General**). |
| `description` | string | No | `""` | Explanation displayed in the skill detail pane. |
| `default_scope` | string | No | `"track"` | Initial scope when selecting the skill: `"selection"`, `"track"`, or `"song"`. Falls back to `"track"` if `"selection"` is set with no active canvas selection. |
| `skip_drums` | boolean | No | `true` | If `true`, drum tracks are ignored. Set `false` for drum-compatible skills (such as `pitch_remapper`). |
| `output_mode` | string | No | `"in_place"` | `"in_place"` modifies targeted track(s) directly; `"new_track"` appends `<Track> (<Skill Name>)` without altering source tracks. |
| `params` | array | No | `[]` | Parameter definitions rendered as interactive UI controls (referenced via `"$key"`). |
| `steps` | array | **Yes** | `[]` | Ordered list of operations executed per track. Cannot be empty when running a skill. |

---

## Parameters (`params`) & Variable Substitution (`$key`)

Each entry in `"params"` defines a user-configurable input:

```json
{
  "key": "my_param",
  "label": "Label shown in UI",
  "type": "...",
  ...type-specific fields...
}
```

### Supported Parameter Types

| `type` | Required Fields | UI Control & Accepted Values |
| :--- | :--- | :--- |
| `"note"` | `"default": "C3"` | Text box with live MIDI preview. Accepts standard note names (`C3`, `F#4`, `Bb2`, `C-1`, where `C4 = 60`, `C3 = 48`, `C6 = 84`) or raw MIDI numbers (`"0"`–`"127"`). |
| `"int"` | `"default": 4`, `"min": 1`, `"max": 32` | Number box clamped to `min..=max`. |
| `"bool"` | `"default": false` | Checkbox. When resolved from strings, `"true"`, `"1"`, `"yes"` evaluate to `true` (case-insensitive); `"false"`, `"0"`, `"no"` evaluate to `false`. |
| `"choice"` | `"options": [...]`, `"default": "..."` | Dropdown menu. Underscores in option strings are displayed as spaces in the UI while the raw option string is passed to steps. |

### Using `$key` in Steps

Any string value in a step starting with `$` (for example `"$min_note"`, `"$semitones"`, or `"$include_octave"`) is resolved against the parameter with that `key` at runtime. You can freely mix literal JSON values (numbers, booleans, strings) and `"$key"` references in the same skill.

---

## Complete Operations (`steps`) Reference

Every step object uses `"op"` as its tag field. Below is the complete list of supported operations, their fields, defaults, and exact behavior.

### Pitch & Range Operations

#### 1. `fold_range`
Forces every sounding pitch into `[min, max]` and optionally removes pitch collisions inside each space.

| Field | Type | Default | Values / Notes |
| :--- | :--- | :--- | :--- |
| `min` | note / `$param` | *(required)* | Lower pitch bound (note name like `"C3"` or MIDI `"48"`). Error if `min > max`. |
| `max` | note / `$param` | *(required)* | Upper pitch bound (note name like `"C6"` or MIDI `"84"`). |
| `mode` | string / `$param` | `"octave_fold"` | `"octave_fold"` shifts by `±12` semitones until inside `[min, max]` (clamping if range `< 12` semitones); `"clamp"` clamps to `min` or `max`; `"drop"` removes out-of-range notes. |
| `collision` | string / `$param` | `"drop_dupes"` | `"drop_dupes"` discards duplicate pitches created in the same space; `"keep"` retains duplicates. |

#### 2. `transpose`
Shifts every sounding pitch in the target range by a signed number of semitones, clamped to `0..=127`.

| Field | Type | Default | Values / Notes |
| :--- | :--- | :--- | :--- |
| `semitones` | int / `$param` | *(required)* | Positive or negative integer (e.g., `12`, `-2`, `"$shift"`). |

#### 3. `snap_scale`
Quantizes out-of-key notes to the nearest pitch inside the chosen root and scale (preserving pitch uniqueness per space—colliding snapped pitches are deduplicated). Ties prefer the downward neighbor first (`pitch - d` checked before `pitch + d`).

| Field | Type | Default | Values / Notes |
| :--- | :--- | :--- | :--- |
| `root` | string / `$param` | *(required)* | Note letter with optional `#`/`b` (e.g., `"C"`, `"F#"`, `"Bb"`) or pitch class integer (`"0"`–`"11"`). |
| `scale` | string / `$param` | *(required)* | See supported scale names below. |

**Supported `scale` values (and accepted aliases):**
* `"major"` (alias: `"ionian"`) — intervals `[0, 2, 4, 5, 7, 9, 11]`
* `"minor"` (aliases: `"natural_minor"`, `"aeolian"`) — `[0, 2, 3, 5, 7, 8, 10]`
* `"harmonic_minor"` — `[0, 2, 3, 5, 7, 8, 11]`
* `"melodic_minor"` — `[0, 2, 3, 5, 7, 9, 11]`
* `"pentatonic_major"` (alias: `"major_pentatonic"`) — `[0, 2, 4, 7, 9]`
* `"pentatonic_minor"` (alias: `"minor_pentatonic"`) — `[0, 3, 5, 7, 10]`
* `"blues"` — `[0, 3, 5, 6, 7, 10]`
* `"dorian"` — `[0, 2, 3, 5, 7, 9, 10]`
* `"phrygian"` — `[0, 1, 3, 5, 7, 8, 10]`
* `"lydian"` — `[0, 2, 4, 6, 7, 9, 11]`
* `"mixolydian"` — `[0, 2, 4, 5, 7, 9, 10]`
* `"chromatic"` — `[0..11]`

#### 4. `pitch_map`
Remaps specific MIDI pitches (or General MIDI drum keys) to different pitches using a lookup table and/or single parameter pair.

| Field | Type | Default | Values / Notes |
| :--- | :--- | :--- | :--- |
| `map` | object (`string -> int`) | `{}` | Lookup table mapping MIDI numbers as JSON string keys to target MIDI numbers `0..=127`, e.g. `{"38": 40, "42": 44}`. |
| `from_note` | note / `$param` (optional) | `null` | Optional source pitch (`"38"`, `"C3"`, or `"$from_note"`). Merged into `map` if both `from_note` and `to_note` are set. |
| `to_note` | note / `$param` (optional) | `null` | Optional destination pitch (`"40"`, `"D3"`, or `"$to_note"`). Overrides any matching key in `map`. |
| `drop_unmapped` | bool / `$param` | `false` | If `true`, any pitch not found in the effective map is dropped; if `false`, unmapped pitches pass through unchanged. |

---

### Harmony, Polyphony & Chord Shaping Operations

#### 5. `keep_voices`
Caps simultaneous notes per space to at most `max_voices`.

| Field | Type | Default | Values / Notes |
| :--- | :--- | :--- | :--- |
| `max_voices` | int / `$param` | *(required)* | Clamped to `>= 1`. Spaces with `<= max_voices` notes are left untouched. |
| `strategy` | string / `$param` | `"outer"` | `"outer"` keeps the lowest bass note plus the top `max_voices - 1` melody notes (when `max_voices == 1`, keeps the highest note); `"highest"` keeps the top `k` pitches; `"lowest"` keeps the bottom `k` pitches; `"inner"` trims evenly from top and bottom. |

#### 6. `convert_power_chord`
Replaces each non-empty space with a power chord built from its lowest note (preserving the root's string effect).

| Field | Type | Default | Values / Notes |
| :--- | :--- | :--- | :--- |
| `include_octave` | bool / `$param` | `false` | Builds `[root, root + 7]` (if `<= 127`), and adds `root + 12` (if `<= 127`) when `true`. |

#### 7. `simplify_triad`
*(No parameters)* Reduces chords with more than 3 notes down to at most 3 notes: the lowest note (root) plus the first two distinct upper intervals matching a 3rd, tritone/diminished 5th, perfect 5th, or augmented 5th (`interval % 12` in `{3, 4, 6, 7, 8}`).

#### 8. `octave_double`
Adds an octave-shifted duplicate of every note in each space (if within `0..=127` and not already sounding in that space), copying each source note's string effect.

| Field | Type | Default | Values / Notes |
| :--- | :--- | :--- | :--- |
| `shift` | int / `$param` | *(required)* | Semitone offset (typically `12`, `-12`, `24`, or `-24`). |

#### 9. `dedupe_pitches`
*(No parameters)* Removes duplicate identical MIDI pitches within the same space, keeping the first occurrence.

---

### Articulation, Rhythm & Cleanup Operations

#### 10. `strip_fx`
Clears selected articulations, special markers, or Track Effects within the target range.

| Field | Type | Default | Values / Notes |
| :--- | :--- | :--- | :--- |
| `string_fx` | bool / `$param` | `true` | Clears per-note string effects (bends, slides, hammer-ons, pull-offs, vibrato, soft `(`, etc.). |
| `muted` | bool / `$param` | `true` | Removes muted hits (`x`). |
| `stops` | bool / `$param` | `false` | Removes stop markers (`*`). |
| `track_fx` | bool / `$param` | `false` | Removes Track Effect events (`track_effects`, e.g., Tempo, Volume, Program, Pan) whose space lies inside the active range. |

#### 11. `cleanup_stops`
*(No parameters)* Removes redundant stop markers (`*`) from any space that already contains pitched notes, and collapses multiple `*` markers on an otherwise empty space down to a single `*`.

#### 12. `accent_pattern`
Applies or clears Rabit's **Soft `(`** (`0x28`, 85% velocity) articulation on a repeating rhythmic grid without overwriting other articulations (bends, slides, etc.).

| Field | Type | Default | Values / Notes |
| :--- | :--- | :--- | :--- |
| `every` | int / `$param` | `1` | Beat period in plain spaces (clamped `>= 1`). A space is considered "strong" when `(plain_space + offset) % every == 0`. |
| `offset` | int / `$param` | `0` | Phase shift in plain spaces (clamped `>= 0`). |
| `strong_soft` | bool / `$param` | `false` | Whether strong spaces receive Soft `(` (if `false`, clears existing Soft `(` on strong spaces). |
| `weak_soft` | bool / `$param` | `true` | Whether off-beat/weak spaces receive Soft `(` (if `false`, clears existing Soft `(` on weak spaces). |

---

### Tuning & Fretboard Solver Operations

#### 13. `set_tuning`
Reconfigures the working track's instrument kind, string count, and open tuning before remapping notes onto frets.

| Field | Type | Default | Values / Notes |
| :--- | :--- | :--- | :--- |
| `target` | string / `$param` | *(required)* | Must match one of the exact preset names below. |

**Exact supported `target` values:**
* `"Guitar 6 Standard"`
* `"Guitar 6 Drop D"`
* `"Guitar 7 Standard"`
* `"Guitar 8 Standard"`
* `"Bass 4 Standard"`
* `"Bass 5 Standard"`
* `"Banjo 5 Open G"`
* `"Auto Free-Form (7 str)"` — inspects `[min, max]` of the current pitch columns and lays out 7 strings spanning them (defaults to MIDI `40..76` if empty)
* `"Auto Free-Form (8 str)"` — same as above across 8 strings

#### 14. `remap_to_track`
Configures the final fretboard solver pass (and guarantees remapping runs even if no earlier step modified pitches).

| Field | Type | Default | Values / Notes |
| :--- | :--- | :--- | :--- |
| `prefer_low_frets` | bool / `$param` | `true` | `true` biases fret choices toward open strings / fret `0`; `false` biases toward mid-neck (`target_fret = 5`). |
| `allow_overflow` | bool / `$param` | `true` | `true` allows frets up to `99` when pitches exceed `track.highest_note` (reported as `notes_oob`); `false` drops pitches that cannot fit within `0..=track.highest_note`. |

---

## Custom Multi-Step Skill Recipe

You can chain as many steps as you want in a single `.json` file. For example, saving the snippet below as `chiptune_3voice.json` in your skills folder creates a one-click **"Prepare 3-Voice Chiptune Track"** skill that leaves your original track intact, strips guitar articulations, folds notes into `C3–C6`, caps chords to 3 voices (`outer`), and lays the result cleanly onto an 8-string free-form track:

```json
{
  "version": 1,
  "id": "chiptune_3voice",
  "name": "Prepare 3-Voice Chiptune Track",
  "category": "Game & Range",
  "description": "Copies the track to a new clean 3-voice C3–C6 arrangement with no guitar FX.",
  "default_scope": "track",
  "skip_drums": true,
  "output_mode": "new_track",
  "params": [
    {
      "key": "min_note",
      "label": "Minimum note",
      "type": "note",
      "default": "C3"
    },
    {
      "key": "max_note",
      "label": "Maximum note",
      "type": "note",
      "default": "C6"
    }
  ],
  "steps": [
    {
      "op": "strip_fx",
      "string_fx": true,
      "muted": true,
      "stops": true,
      "track_fx": false
    },
    {
      "op": "fold_range",
      "min": "$min_note",
      "max": "$max_note",
      "mode": "octave_fold",
      "collision": "drop_dupes"
    },
    {
      "op": "keep_voices",
      "max_voices": 3,
      "strategy": "outer"
    },
    {
      "op": "set_tuning",
      "target": "Auto Free-Form (8 str)"
    },
    {
      "op": "remap_to_track",
      "prefer_low_frets": true,
      "allow_overflow": true
    }
  ]
}
```

---

## Built-In Skills Quick Catalog

| ID | Name | Category | Default Scope | Steps Used |
| :--- | :--- | :--- | :--- | :--- |
| `compress_pitch_range` | Compress to Pitch Range | Game & Range | `track` | `fold_range`, `remap_to_track` |
| `snap_to_scale` | Snap to Scale / Key | Game & Range | `track` | `snap_scale`, `remap_to_track` |
| `limit_polyphony` | Limit Chord Polyphony | Game & Range | `track` | `keep_voices` |
| `pitch_remapper` | Drum / Pitch Remapper | Game & Range | `track` | `pitch_map` (`skip_drums: false`) |
| `monophonic_lead` | Monophonic Lead (Highest Note) | Arrangement | `track` | `keep_voices` (`max_voices: 1, "highest"`) |
| `extract_melody` | Extract Melody (New Track) | Arrangement | `track` | `keep_voices` (`output_mode: "new_track"`) |
| `extract_bassline` | Extract Bassline (New Track) | Arrangement | `track` | `keep_voices` (`max_voices: 1, "lowest"`, `new_track`) |
| `octave_doubler` | Octave Doubler | Arrangement | `selection` | `octave_double` |
| `convert_power_chords` | Convert to Power Chords | Guitar & Fretted | `selection` | `convert_power_chord` |
| `simplify_triads` | Simplify Chords to Triads | Guitar & Fretted | `selection` | `simplify_triad` |
| `restring_track` | Re-string / Re-tune Track | Guitar & Fretted | `track` | `set_tuning`, `remap_to_track` |
| `prefer_open_frets` | Prefer Lower / Open Frets | Guitar & Fretted | `track` | `remap_to_track` (`allow_overflow: false`) |
| `strip_articulations` | Strip Articulations & FX | Cleanup | `track` | `strip_fx` |
| `accent_pattern` | Dynamic Beat Accent Pattern | Cleanup | `track` | `accent_pattern` |
| `cleanup_dupes_stops` | Clean Up Duplicates & Stops | Cleanup | `track` | `dedupe_pitches`, `cleanup_stops` |

---

## Tips & Gotchas

* **There are 15 built-in skills total:** Make sure custom files use a distinct `"id"` (for instance `"my_c3_c6_compress"`), otherwise having two identical IDs can make Refresh focus whichever comes first.
* **JSON `map` keys in `pitch_map` must be quoted strings:** Standard JSON requires object keys to be strings (`{"36": 38}`), even though the values are MIDI integers (`0..=127`).
* **Put `remap_to_track` at the end:** If you want `prefer_low_frets: false` or `allow_overflow: false` to govern the final fret placement after earlier steps, place `remap_to_track` after all pitch/tuning steps.
* **Scope + `Selection`:** When `Selection` spans multiple tracks (**Select All Tracks**), the skill translates the selection's plain-space bounds across every eligible track automatically.
