# Changelog

All notable changes to `vtt_srt` are documented in this file.

## [0.1.0] - 2026-12-30

### Added
- **Exact Integer-Millisecond Timestamps & Unified Model (`timestamp.blood`, `model.blood`, `error.blood`):**
  - `Timestamp { ms: u64 }` (`@derive(Copy, Eq, Ord, Hash, Show)`) with zero floating-point drift across WebVTT (`HH+:MM:SS.mmm` and short `MM:SS.mmm`, including hours `>= 100`), SubRip (`HH+:MM:SS,mmm` strict and `.`/1..3 fractional digits lenient), and ASS/SSA (`H+:MM:SS.cc` exact `× 10 ms` centiseconds).
  - Zero-allocation parsers and validators (`parse_vtt_timestamp`, `parse_srt_timestamp`, `parse_srt_timestamp_lenient`, `parse_ass_timestamp`, `is_valid_*_timestamp`, `is_valid_timestamp`) verified under `@budget(max_heap_allocs: 0)`.
  - Unified `SubtitleTrack`, `Cue`, `CueSettings`, `SrtCoords`, `TextSpan` (recursive rich spans + `plain_text()`), `StyleBlock` (WebVTT CSS & ASS v4+ `AssStyle`/`AssColor`), `RegionBlock`, `NoteBlock`, and `TrackMetadata`.
- **W3C WebVTT Parser & Writer (`vtt.blood`):**
  - Full `WEBVTT` header validation (optional UTF-8 BOM, title, header metadata lines), `REGION` blocks (all 6 settings), `STYLE` CSS blocks, single- and multi-line `NOTE` comments, optional cue IDs, all 6 W3C cue settings (`vertical`, `line`, `position`, `size`, `align`, `region`), iterative bounded-depth cue markup parser (`<b>`, `<i>`, `<u>`, `<s>`, `<c.cls>`, `<v Speaker>`, `<lang>`, `<ruby>`, `<rt>`, inline karaoke timestamps `<HH:MM:SS.mmm>`), HTML/VTT entities (`&amp;`, `&lt;`, `&gt;`, `&nbsp;`, `&lrm;`, `&rlm;`, numeric refs), strict/lenient modes, and canonical writer `format_vtt`.
- **SubRip `.srt` Parser & Writer (`srt.blood`):**
  - Strict and lenient parsing with UTF-8 BOM, CRLF/CR/LF handling, optional `X1:.. X2:.. Y1:.. Y2:..` coordinates, HTML (`<b>`, `<i>`, `<u>`, `<s>`, `<font color="...">`), legacy `{b}`/`{i}`/`{u}`/`{s}`, and embedded `{\an...}` overrides.
  - Canonical writers `format_srt`, `format_srt_with`, and `format_srt_plain`.
- **ASS / SSA v4+ Parser & Writer (`ass.blood`):**
  - `[Script Info]`, `[V4+ Styles]` / `[V4 Styles]` (`Format:` dynamic columns, `&HAABBGGRR` colors), `[Events]` (`Format:` dynamic column ordering, `Dialogue:` and `Comment:`, verbatim comma preservation in final `Text` column), `\N`/`\n`/`\h` decoding, inline override handling (`{\b1}`, `{\i1}`, `{\u1}`, `{\s1}`, `{\an1..9}`, `{\pos(x,y)}`, `{\r}`), and canonical writer `format_ass` compatible with MPV/FFmpeg/libass.
- **Auto-Detect, Cross-Converter, Validator, Timeline Ops & JSON Export (`ops.blood`):**
  - Zero-allocation `detect_format` / `detect_format_bytes` and `parse_auto`.
  - Direct cross-converters `srt_to_vtt`, `vtt_to_srt`, `ass_to_vtt`, `ass_to_srt`, `vtt_to_ass`, `srt_to_ass`, and `convert`.
  - Production timeline ops: `shift_times`, `shift_times_checked`, `scale_framerate`, stable `sort_cues`, `O(n log n + k)` `find_overlaps`, `fix_overlaps`, `merge_tracks`, `split_by_time`, `slice_range`, `slice_range_rebased`, and `cue_at`.
  - Broadcast QA `validate_track` (invalid timing, empty text, min/max duration, Unicode-aware CPS > 20, line length > 42, lines > 2, overlaps, unknown WebVTT regions).
  - RFC 8259 JSON export `to_json` via `std.json.Writer`.
- **Verification Suite:** 26 Blood test suites including `@budget(max_heap_allocs: 0)` proofs, real-world W3C WebVTT / SubRip / ASS v4+ fixtures, cross-conversion & timeline tests, `std.json.decode` validation, and 5 `std.Tape` property/fuzz test suites.
