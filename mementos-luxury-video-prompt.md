# Mementos Studio — Luxury Brand Video Master Prompt

> A reusable, production-grade prompt for generating a luxury promotional / brand
> film for **Mementos Studio**, the premium photo-album design house. Every creative
> decision below is grounded in the brand's real template library
> (`mementos-templates-editable.json`): **120 editable photo-album templates** across
> **7 categories**, rendered at **300 DPI** for print, with a disciplined typographic
> and color system.
>
> Use this document as the single source of truth when driving any text-to-video or
> image-to-video pipeline (e.g. Higgsfield `generate_video`, Adobe Firefly, Runway,
> Veo, Kling). Copy the **Master Prompt Block** into the model, then layer in the
> **Scene Shotlist** and **Model Parameters** as your tool requires.

---

## 1. Brand Bible (the non-negotiables)

| Attribute | Value |
|---|---|
| Brand | **Mementos Studio** |
| Tagline voice | "Your memories, beautifully bound." |
| Product | Premium, editable photo-album / photobook templates (120 designs) |
| Assets origin | `https://assets.mementos-studio.com` · CDN `https://ik.imagekit.io/mementos` |
| Print spec | 300 DPI, hi-res spreads (e.g. 3508×2480), 7–21 spreads per album |
| Primary typeface | **Jost** (geometric sans — weights 300 / 400 / 600) |
| Accent typeface | **Great Vibes** (calligraphic script — used sparingly for cover flourish) |
| Layout vocabulary | `featured` · `half` · `thirds` · `quad` · `full` · `top-bot` · `strip` · `panorama` |
| Mood | Quiet luxury · editorial · timeless · warm · tactile · unhurried |
| Never | Flashy stock-music energy, cheap glossy 3D, neon, jump-cut chaos, busy on-screen text |

**Design philosophy to convey on screen:** Mementos turns a phone-camera roll into a
heirloom-grade printed book. The film should feel like leafing through a beautifully
bound album in golden window light — not like a software demo.

---

## 2. Color & Copy System (per category)

These are the **actual** accent/background pairings and cover lines used across the
library. Grade the film and any on-screen typography to match whichever category the
edit features. The full set spans **8 accent tones** and **7 background creams/whites**.

| Category | Count | Accent | Background | Cover line | Subtitle |
|---|---|---|---|---|---|
| 💍 Wedding | 15 | `#C9A96E` (champagne gold) | `#FBF8F2` | *Our Wedding* | *Forever & Always* |
| 👶 Baby | 8 | `#7DA9D4` / `#BFA06A` | `#EEF6FB` | *Hello Little One* | *Welcome to the World* |
| 🏡 Family | 35 | `#A8623D` (terracotta) | `#FFF4E8` | *Our Family* | *Our Story Together* |
| 🎂 Birthday | 1 | `#D44A8A` (rose) | `#FEF5FA` | *Happy Birthday* | *A Celebration* |
| 🎓 Graduation | 3 | `#1F3A5C` (navy) | `#FAF7F0` | *Class of 2025* | *A Milestone Achieved* |
| ✈️ Travel | 9 | `#5A7D6E` (sage) | `#F2EDE0` | *Adventures* | *A Journey to Remember* |
| ◻️ Minimal | 49 | `#1A1410` (near-black) | `#FFFFFF` | *Moments* | *2025* |

**Hero palette for the master film** (when no single category is featured): champagne
gold `#C9A96E` on warm cream `#FBF8F2`, with terracotta `#A8623D` as the secondary warm
note. This reads as the most "luxury heirloom" of the available tones.

---

## 3. Master Prompt Block

> Paste this verbatim as the primary generation prompt. It is written to be
> model-agnostic; trim to your model's token budget if needed (the **bold** clauses
> are load-bearing).

```
A cinematic luxury brand film for "Mementos Studio," a premium photo-album atelier.
Quiet-luxury editorial mood: an unhurried, tactile celebration of printed memories.

Setting: a sunlit minimalist studio with warm cream and champagne-gold tones, soft
golden-hour window light raking across a wooden table, fine linen, dried florals, and
a beautifully bound hardcover photo album resting on the surface. Shallow depth of
field, macro-leaning lensing, gentle dust motes in the light beam.

Action: elegant human hands slowly open and turn the thick matte pages of the album,
revealing full-bleed photographs and tasteful multi-photo spreads. The camera drifts
in slow, deliberate moves — push-ins, top-down glides, and soft rack-focus — never
cutting fast. Pages have a satisfying physical weight; light catches the foil-stamped
cover lettering.

Look: warm cinematic color grade, champagne gold (#C9A96E) and terracotta (#A8623D)
accents on warm cream (#FBF8F2), creamy highlights, gentle film grain, soft contrast,
natural skin tones, timeless and editorial. Premium print-magazine aesthetic.

Camera & lens: full-frame cinema look, 35–85mm, T1.8 shallow DOF, smooth gimbal and
slider motion, subtle parallax, 24fps cinematic motion blur.

Mood words: heirloom, timeless, warm, tactile, serene, refined, intimate, bespoke.
```

**Negative / avoid prompt:**

```
no text artifacts, no garbled letters, no warped hands or extra fingers, no neon,
no harsh flash, no fast cuts, no glossy plastic 3D, no stock-corporate vibe, no
oversaturation, no logos other than Mementos, no watermark, no lens flare overload,
no jitter, no low-resolution mush, no uncanny faces.
```

---

## 4. Scene Shotlist (≈30s master cut, 6 beats)

Each beat is a self-contained clip you can generate independently and assemble in edit.
Durations assume a 30-second hero cut; scale proportionally for 15s / 60s variants.

| # | Beat | Duration | Shot direction | On-screen text (Jost) |
|---|---|---|---|---|
| 1 | **The light** | 0–4s | Slow push-in on a closed, foil-stamped album in golden window light. Dust motes drift. | — (let the image breathe) |
| 2 | **The opening** | 4–9s | Hands lift the cover; the spine creaks open to the first full-bleed photo spread. | *Every memory deserves to be held.* |
| 3 | **The turn** | 9–15s | Top-down macro glide as a `featured` + `quad` spread turns; pages have weight. | — |
| 4 | **The range** | 15–22s | Montage micro-cuts (held, not frantic) of category covers: Wedding gold, Family terracotta, Travel sage, Baby blue. | *120 designs. Seven stories.* |
| 5 | **The craft** | 22–27s | Extreme macro: foil lettering, matte page texture, stitched binding, 300 DPI sharpness. | *Bound at 300 DPI. Made to last.* |
| 6 | **The mark** | 27–30s | Album closes gently; pull-back to reveal full composition; logo resolves. | **MEMENTOS STUDIO** · *Your memories, beautifully bound.* |

**Typography rules for on-screen text:** Jost, weight 300–400, generous letter-spacing
(tracking +40–80), lower-thirds or centered, never more than one line on screen at a
time, accent color drawn from the featured category. Reserve **Great Vibes** for a
single optional flourish on the final logo lockup only.

---

## 5. Audio & Music Direction

- **Music:** solo piano or felt-piano with light strings; tempo 60–75 BPM; warm,
  nostalgic, major-key with a tender resolve. No drops, no four-on-the-floor.
- **SFX (subtle, mixed low):** the soft *thunk* of the cover opening, the dry whisper
  of a turning page, faint room tone. These tactile sounds are the brand's signature —
  they sell "physical, printed, real."
- **VO (optional):** warm, intimate, unhurried. Single line per beat, matching the
  on-screen text. Leave long pauses; let silence and light do the work.

---

## 6. Aspect-Ratio & Delivery Variants

Generate the hero cut, then reframe per channel. The album's own spreads run ~1.41:1
landscape, so horizontal framing is native; protect the album within a center-safe area
when going vertical.

| Variant | Ratio | Use | Note |
|---|---|---|---|
| Hero / web | 16:9 | Site header, YouTube | Native album landscape — primary master |
| Social feed | 1:1 | Instagram / Facebook feed | Crop to the turning-page macro |
| Stories / Reels | 9:16 | IG / TikTok / Shorts | Vertical push-ins on the cover & foil detail |
| Cinematic | 2.39:1 | Premium hero / showreel | Letterbox the "The light" and "The mark" beats |

---

## 7. How to drive a generation tool with this

1. **Pick the featured category** (or the hero champagne-gold palette for a brand-wide film).
2. **Copy the Master Prompt Block** (§3) into your model's prompt field; paste the
   **negative prompt** where supported.
3. **Generate beat-by-beat** from the Shotlist (§4) — one clip per beat gives the most
   control and the cleanest hands/page motion. Use image-to-video seeded from a still of
   a real Mementos spread when the tool supports it, for brand-accurate page content.
4. **Apply Model Parameters** below; keep seeds noted so you can regenerate a single beat
   without redoing the whole cut.
5. **Assemble** in edit per the durations in §4, lay in audio per §5, then **reframe** per §6.

### Suggested model parameters (adjust to your tool)

| Parameter | Value |
|---|---|
| Resolution | ≥ 1080p (4K for the macro craft beats) |
| Frame rate | 24 fps (cinematic) |
| Duration / clip | 4–6 s per beat |
| Motion | Low–medium (slow, deliberate camera) |
| Guidance / adherence | Medium-high (hold the luxury grade) |
| Seed | Fix & record per beat for reproducibility |
| Style | Cinematic / photographic (never illustrated or 3D-render) |

---

## 8. Brand fidelity checklist (review before delivery)

- [ ] Warm cream/champagne grade — no cool or oversaturated tones.
- [ ] Hands and pages are clean (no warped fingers, no garbled text on pages).
- [ ] On-screen type is **Jost**, one line at a time, correct accent color.
- [ ] Page-turn and cover SFX present and audible.
- [ ] Pace is unhurried — every move reads as deliberate, never frantic.
- [ ] Final lockup reads **MEMENTOS STUDIO** + tagline, legible for ≥ 2s.
- [ ] Tactile / heirloom feeling preserved end to end.

---

*Grounded in `mementos-templates-editable.json` (v1.0, 120 templates, generated
2026-06-08). Update this prompt whenever the template library's palette, typography, or
category set changes.*
