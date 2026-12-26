# 432 converter

Live: https://vibe36912.github.io/432-converter/

Retunes audio or video to Verdi A = 432 Hz by true varispeed and exports a WebM or MP4 video under a target size. Runs locally in the browser (no uploads).

## Inputs
- Video or audio file (drop or pick)
- Optional image: still video for audio files, or replaces video picture (removable)
- Audio decoded at 48 kHz; downmixed to stereo if >2 channels
- Auto-detects still-picture videos

## Analysis & Graph
- Detects tuning, confidence, and drift (8 s segments; auto-follows if spread > 15 cents)
- Readout: % on Verdi lines, % on ISO lines, top 4 notes
- Graph: grey = before, tangerine = after, green = 432, blue dashed = 440
- Border: green = aligned & confident, orange = shaky detection
- Hover: Hz, note, cents from Verdi
- Graph controls: drag to retune, scroll to zoom, drag note strip / `Shift`+drag / `Shift`+scroll to pan, `←`/`→` nudge or hop green lines, `+`/`-` zoom

## Tuning & Playback
- Play / Pause (true varispeed preview)
- Auto align, `440 → 432`, No retune
- `◀ Green` / `Green ▶`, Snap to green
- Shift (cents, ±4800), Source A (Hz)
- Zoom − / Zoom + / Reset view
- Follow shifting tuning (drift toggle)

## Output Settings
- Priority (moving video): Favor sound / Balanced / Favor picture
- Trim: start / end seconds
- Max file size (MB; default 6, min 0.5)
- Remove audio
- Live plan readout (resolution, fps, bitrates, duration)

## Export
- **WebM** (VP9 + Opus) via WebCodecs + `webm-muxer`
- **MP4** (H.264 + AAC) via FFmpeg WASM (`@ffmpeg/core`, ~31 MB download on convert); 2-pass for video, stillimage CRF for pictures
- True varispeed via windowed-sinc resampling
- Retries up to 6 attempts to fit max size (retries higher once on WebM video if <90% of limit)
- **Copy ffmpeg command**: bash/zsh WebM (VP9 + Opus), strips metadata/chapters, single average shift (no drift tracking)
- Result preview, Save button, progress/ETA, attempt log

## Notes / Limits
- Outputs WebM or MP4 video only (audio inputs become still-picture videos)
- Browser conversion limit: 90 min output duration
- WebM and moving-video MP4 require WebCodecs (recent desktop Chrome/Firefox); still-picture MP4 needs only FFmpeg WASM
- Needs internet for jsDelivr CDN (`webm-muxer`, `@ffmpeg/core`)
