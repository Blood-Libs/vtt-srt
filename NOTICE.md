# Third-Party Notices and Specification References

`vtt_srt` (`github:Blood-Libs/vtt-srt`) is an independent, clean-room implementation written in pure Blood `v0.0.26` (`caps: []`, zero `unsafe`, zero `extern service`, zero I/O, zero external dependencies, compatible with native LLVM targets, the Blood BIR VM, and freestanding `wasm32-unknown-unknown`).

## Open Specifications Implemented

### 1. W3C WebVTT: The Web Video Text Tracks Format
- **Reference:** W3C Timed Text Working Group, *WebVTT: The Web Video Text Tracks Format*, W3C Candidate Recommendation (<https://www.w3.org/TR/webvtt1/>)
- **Scope:** UTF-8 BOM handling, `WEBVTT` signature with optional header title and header metadata lines, `REGION` blocks (`id`, `width`, `lines`, `regionanchor`, `viewportanchor`, `scroll`), `STYLE` CSS blocks, single- and multi-line `NOTE` comments, optional cue identifiers, long (`HH:MM:SS.mmm` with 2+ hour digits) and short (`MM:SS.mmm`) timestamps, all six W3C cue settings (`vertical`, `line`, `position`, `size`, `align`, `region`), cue text markup (`<b>`, `<i>`, `<u>`, `<c.cls>`, `<v Speaker>`, `<lang>`, `<ruby>`, `<rt>`, inline karaoke timestamps `<HH:MM:SS.mmm>`), and HTML/WebVTT character entities (`&amp;`, `&lt;`, `&gt;`, `&nbsp;`, `&lrm;`, `&rlm;`, numeric character references).

### 2. SubRip Text Subtitle Format (`.srt`)
- **Reference:** Open community specification for SubRip `.srt` text subtitles (originally introduced by Zuggy's SubRip, widely standardized across FFmpeg, Matroska, VLC, and broadcast workflows)
- **Scope:** Strict and lenient parsing, UTF-8 BOM and CRLF/CR/LF handling, sequential numeric indices, `HH:MM:SS,mmm --> HH:MM:SS,mmm` timings (with `.` and 1–3 fractional digits accepted in lenient mode), optional display coordinate boxes (`X1:.. X2:.. Y1:.. Y2:..`), HTML formatting tags (`<b>`, `<i>`, `<u>`, `<s>`, `<font color="...">`), legacy `{b}`/`{i}`/`{u}` and embedded ASS alignment overrides, and canonical writer with optional tag stripping.

### 3. SubStation Alpha / Advanced SubStation Alpha (`.ass` / `.ssa` v4+)
- **Reference:** *ASS File Format Specification (v4.00+)* (Kotori / Gabest / libass / FFmpeg / Matroska `S_TEXT/ASS` documentation)
- **Scope:** `[Script Info]` metadata (`Title`, `ScriptType`, `PlayResX`, `PlayResY`, `WrapStyle`, `ScaledBorderAndShadow`, custom fields), `[V4+ Styles]` / `[V4 Styles]` with dynamic `Format:` column mapping and `&HAABBGGRR` colors, `[Events]` with dynamic `Format:` column order, `Dialogue:` and `Comment:` events, comma preservation in the final `Text` field, `H:MM:SS.cc` exact centisecond timestamps (`× 10 ms`), `\N`/`\n`/`\h` line and non-breaking space escapes, and inline override tags (`{\b1}`, `{\i1}`, `{\u1}`, `{\s1}`, `{\an1..9}`, `{\pos(x,y)}`, `{\r}`, and custom override blocks).

## Trademarks

W3C and WebVTT are trademarks of the World Wide Web Consortium. All other format and software names belong to their respective owners. This project is not affiliated with or endorsed by any of those organizations.
