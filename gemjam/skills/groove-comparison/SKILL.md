---
name: groove-comparison
description: Build a phase-aligned A/B listening experiment for bass and drums, swing or microtiming. Use when a musician wants to hear why a beat feels rushed, stiff, laid back or syncopated, or compare two pockets without changing the arrangement.
---

# Groove comparison

Start by identifying the smallest audible question. For example, what happens when the bass anticipates a kick by 9 ms? State the reference beat, instrument and unit. Preserve a supplied performance as the baseline when available.

## Build the pair

1. Make one event list in beats with stable IDs, pitches, velocities, durations and instrument assignments. Keep rests and pickups. Use the same samples or seeded synthesis for both renders.
2. Copy the list and change onset times only. Convert beat positions to seconds with the tempo map before applying millisecond offsets. At constant tempo, seconds = beats × 60 / BPM.
3. Separate grid movement from player movement. For a swung sixteenth pair at 96 BPM the pair lasts 312.5 ms. Moving its midpoint from 156.25 to 174.25 ms gives a 55.76% swing ratio. Moving a bass attack 9 ms ahead of that midpoint still puts it 9 ms behind the straight grid.
4. For a causal comparison change one parameter at a time. For a whole-band comparison list all offsets and offer stem mutes. Keep the same master gain. Check both versions for clipping.
5. Schedule both takes from one audio clock. Switch with a short gain ramp at the same transport position. Wrap early pickups and release tails modulo the full loop length. For one-shot playback add pre-roll instead.
6. Give the listener a short cue, then provide a playable pair and an offset summary. Describe audible tradeoffs and let the musician choose.

## Worked example

Open [After Forty-Two](resources/after-forty-two.html) locally in a modern browser. It is a self-contained original study with a Portuguese interface. No packages, keys or network calls are required.

Mute Teclas and Solo. Switch A and B while listening to the kick and bass, then isolate the snare and hats. The eight bars repeat every 20 seconds. In B, alternate sixteenths move +18 ms. Relative to that grid the main snare moves +17 ms, ghost snare +12 ms, hats after each downbeat −4 ms, bass after each downbeat −9 ms, keys +12 ms and lead +9 ms. The kick follows the grid.

## Verify

- Compare event counts and all fields except onset. Check the first and last events for boundary errors.
- At 44.1 kHz the example must have 882000 frames per stem. Verify finite samples and a nonzero peak for every stem.
- Switch takes during playback, mute a part, pause, resume and cross a loop boundary. The mute state and transport position must survive switching.
