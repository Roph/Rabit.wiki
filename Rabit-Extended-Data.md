## What It is
**Rabit Extended Data** allows for storing lots of extra information about a song inside its `.tbt` file, while maintaining compatibility with the file format.

#### New Track Effects
Whenever a space contains any extended effect (individually or combined as `+`), its FX marker is visually distinguished from classic TabIt effects *(updated in v1.2.1 to a subtle tinted wash and top-right corner pip, tinted with the new color when a Track Color change sits on that space)*. Tabit has always arguably incorrectly referred to Velocity as Volume, so we keep that name.

| Effect | FX Letter | Description |
| :--- | :---: | :--- |
| **Track Volume (CC7)** | `L` | Adjusts MIDI channel volume (`0`–`127`) from that space forward; also supported in **Fade/Slide Effect**. |
| **Expression (CC11)** | `E` | Smooth dynamics and volume swells (`0`–`127`) from that space forward; also supported in **Fade/Slide Effect**. |
| **Track Title Change** | `N` | Updates the displayed track banner title from that space forward (blank reverts to default). |
| **Track Color Change** | `K` | Updates the track banner accent color from that space forward (blank reverts to default). |

Yes - this means that after 25+ years, it's now finally possible to recreate the opening theme of Final Fantasy VII, with quiet string notes that then become louder over time.

#### New Fields & Sections
- **Song Information (`Song → Title & Comments...`):**
  - *Extended Metadata:* **Year**, **Genre**, **URL**, **Copyright**, **Decimal BPM** (`30.0`–`500.0` fractional tempo override), and **Extended Notes**.
  - *Sections:* Named markers with optional `#RRGGBB` color shown along the top ruler, with one-click Jump.
  - Live byte-budget readout against the `65,535`-byte `.tbt` comment limit.
- **Track Properties (`Ctrl+A`):**
  - *Main tab:* **Custom Title**, **Subtitle**, **Track Color** (picker + `#RRGGBB` hex), and visual-only **Capo** (`0`–`24`, does not shift playback).
  - *Playback tab:* Initial **Track Volume (CC7)** and **Expression (CC11)** defaults (`127`, which keeps the file classic `.tbt` compatible).

#### How It Works
- Extended data is stored inside a small `<?rbt ... ?>` block, tucked away below the scroll boundary inside a standard `.tbt` song comment field.
- Original TabIt and other clients unaware of the spec continue to open, edit, play and save these files normally - they simply ignore the extended block while Rabit (and other Extended Format clients) read and apply it.
- New songs start with no extended data, and removing all extended fields and effects automatically reverts the file back to a classic `.tbt`.
- The first time you apply an extended feature, Rabit displays a brief compatibility notice.
- A hash of your song layout is computed and stored in the data - on re-opening, the song is hashed again for a comparison. This lets Rabit know if the song's layout was changed externally (unless the other editor also supports the spec and updates the hash).
- If a song containing extended data is later edited outside Rabit (for example, adding or removing bars in TabIt), you can:
  - **Keep (shifted) & review**
  - **Re-anchor to current layout**
  - **Strip timeline extended data (metadata is kept, as it's unaffected by layout changes)**

For developers, see: [The Specification Itself](https://github.com/Roph/Rabit/blob/main/RBT_EXTENDED_SPEC.md) | [Reference JS Implementation](https://github.com/Roph/Rabit/blob/main/rbt_ext.js)