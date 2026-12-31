# FrameCaption v0.1.0
Burn an explicitly supplied, plain UTF-8 SRT into a new lossless Matroska (FFV1 video) file. The tool verifies frame timing, decoded pixels inside/outside cue intervals and original decoded audio before offering output. It does not transcribe, translate, invent captions, or judge typography.

## Quick start
Requires Python 3.10+, Pillow 10+, fonttools 4+, and FFmpeg/ffprobe with FreeType drawtext and FFV1 (tested FFmpeg 7.1.6; requires `-fps_mode`). Supply your own authorized **existing local TTF/OTF font**; no font is bundled, downloaded or silently substituted. Example Linux (adjust to your installed font):
```sh
python -m pip install Pillow fonttools
python -m framecaption input.mkv captions.srt --font-file /usr/share/fonts/truetype/dejavu/DejaVuSans.ttf --font-size 28 --margin 24 --output captioned.mkv --report captioned.json --sample-frame 20 --sample-output sample.png
```
Windows commonly uses an installed font under `C:\Windows\Fonts\`, e.g. Arial if present and authorized. Use shell quotation for paths with spaces. Font presence, glyph coverage and approximate layout fit are checked. Glyph coverage does not guarantee correct complex-script shaping; visual review is essential. The font is copied into temporary staging, not distributed in the result. Only two-dimensional white text with black outline, centered at the bottom, is implemented. Use line breaks explicitly. Caption size and margin are pixels.

## Strict inputs and verification
- SRT numbering begins at 1 and is sequential; timestamp grammar HH:MM:SS,mmm, no overlap/reversed/empty cues, no positioned/styled markup, unsupported Unicode controls or format codepoints. End-exclusive intervals: a frame is captioned exactly when its presentation timestamp is in [IN,OUT). Every cue must contain a decoded frame; no duration past the final frame. SRT is relative to video PTS zero; source must begin at zero.
- Supported source: one fixed-size planar 8-bit YUV 420/422/444 video, no display rotation, no PQ/HLG HDR, zero or more audio streams. Other streams refused rather than silently dropped. Original audio codec is copied. Output is FFV1 lossless in MKV, **not a distribution-oriented compressed MP4**.
- Source/result exact rational decoded frame PTS and durations must match, as must dimensions, pixel format and reported color/aspect metadata. Matroska's timebase can quantize many source frame rates; such sources may be unsupported. No retiming to force a match.
- Each frame is decoded and SHA-256 hashed in the original pixel format. Frames outside cue intervals must be byte-identical in decoded pixels; every frame inside a cue must differ. This verifies interval membership, not glyph correctness, legibility, exact region of change or artistic quality.
- Audio codec/rate/channels/layout, decoded PTS and sample blocks, exact per-channel sample counts, and SHA-256 of decoded PCM f64le are compared. Strict timing/hash mismatch withholds the new movie. Audio is never replaced or mixed. Stream-copy container incompatibility, unsupported metadata/timing or decoder failure withholds delivery. Audio hash is decoded equality, not proof of encoded packet byte identity.
- Optional sample is a decoded PNG selected by **explicit zero-based frame index** from the verified output. Report includes exact source PTS and cue number. Choose a cue frame to inspect the lower caption. No automatic sample selection or aesthetic PASS.
- Video, captions, font and preexisting output paths are never altered. Source stat fingerprints check ordinary concurrent changes, not all possible adversarial modifications. All output paths must be new and their parents must exist. Temporary render is withheld until verification passes. Failed final copying may leave newly created partial files (no preexisting file is overwritten). Lossless media can consume substantial storage; output directory needs space for staging and final movie. Full source and output decoding/hash checks can take significant time.
- Exit 0 = completed technical checks; exit 2 = invalid inputs, unsupported timing/stream/format, verification failure or other operational error.

## Tests
```sh
python -m unittest discover -s tests -v
```
Includes SRT validation, explicit cue intervals, actual synthetic lossless FFV1 media with sine test-signal PCM, decoded hash comparison proving only cue-interval frames changed, exact video/audio verification, sample PNG visual signal, malformed refusal, source preservation and no overwrite. Linux/Windows CI config provided, hosted and device tests not claimed. No public distribution or licensing selection.
