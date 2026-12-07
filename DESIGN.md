# Design System: IUI.Creative — Neuro-Interactive Design Platform

> **Source of Truth:** Extracted from live `https://iui-creative.com/` (`style.css` + `n1-panel.css`) and locked across Figma `IUI / 01 Primitives`, `IUI / 02 Semantic`, and `IUI / 03 Spacing & Geometry` (`fileKey: lRfQZHm8igZxli2aVYy5h4`).

---

## 1. Visual Theme & Atmosphere

A surgical, monochrome dark-room creative instrument that merges **MIT Media Lab editorial monograph restraint** with **oscilloscope-grade signal telemetry**. The workspace feels like a calibrated hardware studio—never a flashy consumer AI app.

- **Density:** Balanced editorial prose (`5 / 10`) on `Explore`, transitioning smoothly to precision instrument cockpit (`7 / 10`) inside `Studio` (`Controls ↔ Graph`).
- **Variance:** Asymmetric editorial structure (`6 / 10`) on `Explore` and `Present`; deterministic grid-aligned node telemetry inside `Studio` and `Review`.
- **Motion:** Crisp & architectural (`5 / 10`) — swift cubic-bezier settling, real-time 60 fps canvas waveform/geometry response, zero decorative bounce.
- **Brand Continuity Override:** Live `iui-creative.com` intentionally uses pure pitch-black (`#000000`) and obsidian (`#080808`) stage polarity as its signature visual identity; the enhanced platform preserves `#050506` / `#080808` primary stage depth and `#111111` / `#1B1B1B` tonal layering verbatim so marketing, proposal, and Studio share one seamless surface language.

---

## 2. Color Palette & Semantic Roles

Single primary signal accent (**Acid Signal Yellow `#E4F52F`**), capped strictly at **≤ 5% screen area** to protect dark-room legibility and prevent projector glare, paired with **Warm Telemetry Amber (`#F0CE84`)** strictly for degraded EEG contact / Quality Gate warnings.

- **Obsidian Stage (`#050506` / `#080808` · `--bg`):** Primary viewport backdrop and 3D canvas stage (~70% screen coverage).
- **Carbon Surface (`#111111` · `--surface`):** Process sections, Studio rails, node bodies, hardware dialog sheet (~16% coverage).
- **Machined Raised (`#1B1B1B` · `--raised`):** Inset KPI tiles, secondary controls, hover elevation `#262626` (~7% coverage).
- **Hairline Subtle (`#292929` · `--line-subtle`):** Internal row dividers, subtle table rules, orthographic coordinate ticks.
- **Hairline Default (`#333333` · `--line`):** Canonical 1px card, node, and panel boundaries.
- **Projector Border (`#666666` · `--line-strong`):** Interactive outline borders passing WCAG `≥ 3.7:1` against dark surfaces.
- **Primary Ink (`#F1F1F1` · `--text`):** Headlines, active parameter values, hardware-sheet primary actions (`18.6:1 AAA`).
- **Secondary Ink (`#AAAAAA` · `--muted`):** Body copy, descriptions (`9.0:1 AAA`).
- **Metadata Ink (`#888888` · `--text-muted`):** Axis captions, timestamps, source footers (`5.9:1 AA+`).
- **Acid Signal Yellow (`#E4F52F` · `--accent`):** Active calibrated `0–1` Signal Wires, live N1 badges, primary Studio CTA (`17.4:1 AAA` on dark; paired with `#080808` ink `16.6:1 AAA`).
- **Acid Subtle Fill (`#1C1F04` · `--accent-subtle`):** Subtle tonal wash for active Source Nodes and featured Pro tier container.
- **Telemetry Amber (`#F0CE84` · `--warn`):** Dashed Quality Gate wires, electrode contact loss, and `CACHED` fallback badges (`12.5:1 AAA` on `#111111`; paired with `#3D2E0E` subtle wash).

---

## 3. Typography Rules

- **Display & Headings:** `Archivo` (`Bold 700` / `SemiBold 600`, tracking `-0.04em` to `-0.055em`, line-height `1.06`) — mirroring live `iui-creative.com`'s `Archivo Expanded` editorial voice without sacrificing legibility. Scale via `clamp()`.
- **Body & UI:** `Archivo` (`Regular 400` / `Medium 500`, line-height `1.6`, max measure `65ch`, minimum `14px` readable floor).
- **Telemetry, Wire Values & Badges:** `IBM Plex Mono` / `ui-monospace` (`Regular 400` / `SemiBold 600`, `font-variant-numeric: tabular-nums`, uppercase tracking `0.08em` for micro eyebrows, minimum `12px` in interactive UI).
- **Strict Bans:** Never use `Inter`, generic serifs (`Times New Roman`, `Georgia`, `Garamond`), or mixed display sans families. All numeric readouts in `Studio` and `Review` MUST use monospace `tabular-nums` so live 60 fps updates never jitter horizontally.

---

## 4. Component Stylings & Signal Grammar

- **Buttons:** Sharp `4px` corner radius (`--radius`), `1px` solid borders, tactile `translateY(1px)` active push, zero outer neon glow. Three variants: `AcidPrimary` (`#E4F52F` fill / `#080808` ink), `MonoHardware` (`#F1F1F1` fill / `#080808` ink, matching `n1-panel.css`), and `Outline` (transparent / `#666666` border). Minimum `44px` tap target.
- **Node Cards (4 Roles):** `Source` (`#1C1F04` wash + `1.5px #E4F52F` border), `Condition` (`#111111` + `1px #333333`), `Degraded / Quality Gate` (`#3D2E0E` wash + `1.5px #F0CE84`), `Output Sink` (`#1B1B1B` + `1px #666666`).
- **Typed Wire Grammar:**
  - *Continuous Signal (Live):* `1.5–2px` solid `#E4F52F` spline carrying `{ value, valid, quality, stale, sourceMode }`.
  - *Degraded / Contact Drop:* `1.5–2px` dashed `#F0CE84` line signaling Quality Gate fallback (`Hold Last → Fade Neutral`).
  - *Discrete Trigger:* `1.5px` crisp stepped `#F1F1F1` pulse line (HID button, double-blink, threshold-with-dwell).
  - *Media / Depth Wire:* Double-stroke `#888888` conduit passing live 3D frame/depth buffers into Generative AI sinks.
- **Icons:** Strictly `24×24px` stroke-only (`1.5px`, `stroke-linejoin="bevel"`, `stroke-linecap="butt"`), monochrome `currentColor` inheritance, zero emojis anywhere.
- **Honest Mode Provenance Badges:** Every Studio viewport, Present screen, and Review card displays one unmistakable status pill: `LIVE N1`, `REPLAY / DEMO`, `MANUAL BASELINE`, or `CACHED FALLBACK`.

---

## 5. Layout Principles & Responsive Rules

- **Hybrid Web Architecture:** `1440px` max-width centered container with `64px` desktop horizontal gutters (`12-col` CSS Grid), embedding `16:9` interactive architecture and Studio plates.
- **Asymmetric Composition:** Split-screen asymmetric Hero (never centered), 2-column Zig-Zag technical deep dives (never generic 3-equal-feature-card grids), hairline open ledgers for high-density specs (`WS-A`–`WS-F`, attribution diff tables).
- **Dockable `Studio` Split:** Persistent compact signal & scrubbable Replay strip above a `560px / 1fr` split (Live 60 fps 3D + AI Preview left · `Controls ↔ Graph Canvas` toggle right).
- **Mobile Collapse (`< 768px`):** Strict single-column collapse, horizontally scrollable tab bar, `min-h-[100dvh]` (never `h-screen`), zero horizontal scroll overflow.

---

## 6. Motion & Interaction Philosophy

- **Timing Tokens:** `160ms` micro feedback, `280ms` panel/tab transitions, `420ms` choreography reveals (`cubic-bezier(0.22, 1, 0.36, 1)` — swift departure, crisp architectural settle, zero overshoot bounce).
- **Perpetual Live Signal Motion:** Continuous `requestAnimationFrame` 60 fps canvas loop driving FP1/FP2 EEG waveforms, 3D parametric cylinder radius/twist, and wire signal pulses—immediately pausable via **`Hold [Spacebar]`** or **`prefers-reduced-motion: reduce`**.
- **GPU-Only Transitions:** Animate strictly `transform` and `opacity` (never layout properties `width`, `height`, `top`, `left`).

---

## 7. Anti-Patterns (Strictly Banned)

- **No emojis** anywhere in UI, copy, badges, or logs.
- **No `Inter`** or generic serif fonts.
- **No cyberpunk neon brains**, purple/cyan AI gradients, glassmorphic outer glows, or custom mouse cursors.
- **No fabricated performance/business statistics** (zero invented `"99.98% uptime"` or `"18.5k deploy cycles"` filler — cite only real verified N1 hardware specs and target engineering budgets from Docs `00`–`04`).
- **No `"mind-reading"` claims** or silent mock/cached substitution disguised as live EEG or live AI.
- **No AI-fabricated photos** of the real Nuromova N1 headset — use crisp orthographic technical vectors and honest reserved slots for owned Nuromova photography.
- **No filler UI chrome** (`"Scroll to explore"`, bouncing down arrows, `LABEL // 2026` formatting, or AI buzzwords like *"Elevate"*, *"Seamless"*, *"Unleash"*, *"Next-Gen"*).
