# LOOP 07 — FLUID CINEMA

**Branch:** `main`  
**Canonical Hero:** `assets/hero-fluid.gif` (preserving `assets/hero-cinematic.gif` from Loop 06 as rollback reference)  
**Specs:** `800 × 350` · `160 frames` · `8.00s` · `20.0 fps` uniform (`50 ms / 5 cs` per frame, `disposal = 1`) · `4,701.1 KB` (`4,813,962 bytes`)

---

## 1. Root-Cause Diagnosis of Loop 06 Glitchiness

Auditing `assets/hero-cinematic.gif` (`1,776.6 KB`) with Pillow/FFmpeg revealed four mechanical causes of visible stutter, tearing, and banding:

1. **Stepped Low Frame Rate & Nonuniform Timing:** Only `64 frames` spread over `15,640 ms` (~`4.09 fps` average) with variable durations `[180, 200, 220, 240, 300, 350, 1900]` ms—yielding visible 4–5 fps stepping on wave curves and orbits.
2. **GIF Disposal & Transparency Artifacts:** `disposal_method = 0` without explicit frame-diff disposal across moving HUD slices.
3. **Single-Pass Pillow `MEDIANCUT` Quantization:** Per-frame quantization shifted adjacent dark navy/black pixels frame-to-frame ("crawling" dither noise) and introduced contour banding around glow gradients.
4. **Discontinuous Narrative Transitions:** Piecewise `if/elif` cuts and a hard rectangular clip around title reveal broke continuous camera flow.

### Loop 07 Engineering Fix
- **Exact Integer-Centisecond Uniform Pacing:** Rendered continuous HTML5 Canvas geometry parameterized by periodic normalized phase `u ∈ [0, 1)` where wave spatial-temporal harmonics (`2τ` and `3τ`) and foreground mote orbits (`1τ`) complete exact integer cycles at `u = 1` for a mathematically continuous loop seam.
- **50 ms Exact GIF Delay Grid:** GIF frame timing stores integer multiples of `10 ms` (`1 cs`). Choosing **20.0 fps** (`50 ms` = `5 cs` exact per frame across all `160` frames, `disposal = 1`) completely eliminates rounding jitter while quadrupling temporal smoothness over Loop 06.
- **2-Pass FFmpeg Palette + Compression Architecture:** Static midnight atmospheric sky + ambient stardust live on a cached background buffer while animated caustic waves, warm dusk orb, and typography render cleanly over it. Encoded with `ffmpeg` 2-pass `palettegen=max_colors=96:stats_mode=diff` + `paletteuse=dither=bayer:bayer_scale=3:diff_mode=rectangle`, preserving smooth orb gradients without pixel-crawl noise while staying at **`4,701.1 KB`** (safely under GitHub Camo's ~5 MB cap). *(An animated WebP benchmark at the same cadence measured ~`2.97 MB`, establishing GIF as our deliberate GitHub README compatibility choice.)*

---

## 2. Three Explored Visual Directions (Stills Rendered Before Selecting)

1. **Concept 1 — "Solar Monolith" (`loop07-concept1-monolith.png`):** Warm obsidian slabs pierced by volumetric champagne-amber light shafts. Strong architectural atmosphere, though planar slabs felt slightly rigid rather than fluid.
2. **Concept 2 — "Liquid Horizon" (`loop07-concept2-horizon.png`):** Deep midnight navy horizon (`#060B12 → #122238`) with continuous undulating caustic wave ribbons, coral-amber (`#E8846B`) and champagne (`#E5C384`) filaments, and a glowing horizon mist orb. Highest fluidity and organic camera sensation; early test had minor overlap near left title space.
3. **Concept 3 — "Kinetic Atrium" (`loop07-concept3-atrium.png`):** Nested indigo-charcoal spatial frames. Discarded because concentric rectangular boxes felt derivative of terminal UI motifs.

### Selected Direction: Fluid Horizon Synthesis
Synthesized **Concept 2's fluid caustic ocean waves** with **Concept 1's warm champagne-amber & ivory luminescence**, adding dynamic wave parting (`partLeft`) on the left half during the identity reveal so `SMARAK PADHI` rests in an unobstructed deep-navy sanctuary framed by hairline rules.

---

## 3. Storyboard (`0.00s → 8.00s`, 160 Frames @ 20 fps)

- **Act I · Dusk Horizon (`0.00s – 1.20s`):** Warm coral-champagne orb hovers at horizon center (`x = 400`) above harmonic silver, champagne, and coral caustic waves—never starting on a blank black screen.
- **Act II · Camera Glide (`1.20s – 2.40s`):** Orb glides smoothly right (`x = 400 → 626`, `y = 176 → 146`) as the left horizon ribbons compress gently downward.
- **Act III · Editorial Sanctuary (`2.40s – 3.50s`):** Champagne framing hairlines draw open (`x = 46 → 418`) while `SMARAK PADHI`, `B.TECH CSE · DATA SCIENCE`, and `SOFTWARE · DATA · INTELLIGENT SYSTEMS` settle upward via smoothstep easing.
- **Act IV · Full Composition Hold (`3.50s – 6.40s`):** Crisp high-contrast hold while wave harmonics and drifting motes remain alive underneath.
- **Act V · Graceful Dissolve & Seamless Return (`6.40s – 8.00s`):** Typography fades softly as waves re-expand and the orb glides smoothly back toward origin to meet `u = 0`.

---

## 4. Cohesive Color System Across Profile Chapters

Rather than forcing every card into monochromatic green-on-black, Loop 07 establishes a shared **Midnight Navy / Warm Ivory** ground (`#070B12` → `#0E1522`, ivory `#F7F2E8`, cool slate `#9AA8BC`) with domain-authentic chapter accents:
- **Hero, Signal Strip & Colophon:** Midnight Navy `#060B12` · Ivory `#F7F2E8` · Champagne `#E5C384` · Coral-Amber `#E89B74`
- **I. PORTOLAN:** Cartographic Champagne `#E5C384` & Horizon Slate-Blue `#7CA8D6`
- **II. DocuReady:** Civic Audit Mint `#4ADE9A` & Champagne `#E5C384`
- **III. ArqOn:** Industrial Copper `#E89B74` & Brushed Steel `#9AA8BC`
- **IV. O-Travelz:** Odisha Saffron `#F2B866` & Terracotta `#E8846B`
- **V. Ember & Root:** Living Ember `#F07D5A` / `#FFD59E` & Sage Root `#6FB894`
- **VI. Algoryxz Studio:** Studio Ivory `#F7F2E8`, Champagne `#E5C384` & Coral `#E89B74`
