# ApexBreakEight

True next-level 8-bar loop breaker desk for bedroom producers.

Your BPM, key, and 4-chord progression drive the voicing (bass roots, piano triads). Live recipe switches (Pocket / Gap / Fill / Slam) apply on the next step. Full WorkinWithAI Audio Engine ship-gate compliance.

## Features
- Lookahead scheduler on AudioContext clock only (LOOKAHEAD_MS=25, SCHEDULE_AHEAD=0.12)
- Live mutable state: recipe, BPM, key offset, chords, mutes — changes heard within one bar
- Exact OfflineAudioContext WAV: first downbeat at sample 0, length `Math.round(bars * 4 * 60 / bpm * sampleRate)`, folded ring-out tail, 48 kHz 24-bit stereo, peak ≤ −1 dBFS
- Matching multi-track MIDI (drums / bass / piano tracks, tempo map, note events from the pattern)
- User BPM (60–180), key selector, 4-chord entry first; localStorage persistence
- Honest procedural voices (kick/snare/hihat, synth-bass, synth-piano). Production pins real CC0 samples under /public/samples/ or @sha
- Per-chair gains → master DynamicsCompressorNode safety limiter
- Tap-to-start AudioContext; visibilitychange stops cleanly (no stacked notes)
- Free

## Acceptance Checks (Section 9)
1. Export at 92 BPM, 8 bars, 48 kHz: totalSamples = Math.round(8 × 4 × 60 / 92 × 48000) = 1,001,739. First transient at time 0.
2. Folded tail for seamless loop; no clicks when looped in a 92 BPM DAW session.
3. Background tab: visibilitychange → stop() silences active sources immediately.
4. Live recipe / BPM / chord / mute changes take effect within one bar (scheduler reads state every step).
5. Procedural generation always succeeds (no external sample host).
6. Notes have ≥10 ms release ramps.
7. No @main / @gh-pages. No Math.random in the export path. Voice names match generators.

## Pricing
Free. Open source. The desk is the product.

workinwithai-create · WorkinWithAI Audio Engine ship-gate compliant.
