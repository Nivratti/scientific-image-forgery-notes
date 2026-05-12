# Visual Reference

This page is a quick visual summary of the previous pages — figures, panels, and the main image types — meant for fast reference.

It uses ASCII sketches as placeholders. Real example images can be added later from open-licensed sources (Wikimedia Commons, open-access journals).

---

## Figure → Panels

A figure is the whole composition. Panels are the labelled sub-images inside it.

```text
┌──────── Figure 1 ─────────────────────┐
│                                       │
│  ┌─────┐  ┌─────┐  ┌─────┐            │
│  │  A  │  │  B  │  │  C  │            │
│  └─────┘  └─────┘  └─────┘            │
│                                       │
│  ┌─────┐  ┌─────┐                     │
│  │  D  │  │  E  │                     │
│  └─────┘  └─────┘                     │
│                                       │
│  Figure 1. Caption explains panels.   │
└───────────────────────────────────────┘

  Whole box        = the figure
  Labelled boxes   = panels
  Letters A–E      = panel labels
  Bottom text      = the caption
```

---

## Microscopy image (brightfield)

Cells against a light background.

```text
┌──────────────────────────┐
│  ⬭   ⬭⬭         ⬭        │
│       ⬭     ⬭⬭⬭         │
│  ⬭⬭         ⬭     ⬭     │
│      ⬭⬭⬭                │
│  ⬭         ⬭⬭⬭   ⬭      │
│                  ─── 50μm│
└──────────────────────────┘
              ↑
        scale bar
```

Cells appear as outlined shapes. The scale bar in the corner indicates real-world size. Often grayscale.

---

## Microscopy image (fluorescence)

Bright signals on a dark background.

```text
┌──────────────────────────┐
│ ▓                        │
│      ▓▓                  │
│           ▓              │
│   ▓                ▓     │
│             ▓            │
│  ▓                       │
└──────────────────────────┘
```

Background is black. Coloured spots show where specific molecules are tagged with glowing labels.

---

## Western blot

Horizontal bands across vertical lanes.

```text
       Lane 1   Lane 2   Lane 3   Lane 4
        ─────    ─────    ─────    ─────
   ───  ▓▓▓▓▓                              ← protein A
        
   ───           ▒▒▒▒▒    ▓▓▓▓▓            ← protein B (faint to strong)
        
   ───  ▓▓▓▓     ▓▓▓▓▓    ▓▓▓      ▓▓▓▓    ← loading control
        ─────    ─────    ─────    ─────
```

Each lane is one sample. Each row of bands shows a specific protein. Loading control at the bottom should look similar across lanes — when it doesn't, that's a hint of manipulation.

---

## Gel

Looks similar to a Western blot, but shows separated DNA fragments.

```text
       Lane 1   Lane 2   Lane 3
        ─────    ─────    ─────
        ▓▓▓▓                       ← largest fragment
                 ▓▓▓▓
        ▓▓▓               ▓▓▓
                 ▓▓▓
        ▓                 ▓        ← smallest fragment
        ─────    ─────    ─────
```

Bands closer to the top are larger fragments; closer to the bottom, smaller.

---

## Histology

Tissue section, often stained pink and purple.

```text
┌──────────────────────────┐
│ ◌◌◌◌◌◌◌◌◌◌◌◌◌◌◌◌◌◌      │
│ ◌  ⬬⬬⬬⬬   ⬬⬬⬬   ◌      │   ← gland-like structures
│ ◌  ⬬   ⬬   ⬬⬬⬬⬬   ◌    │
│ ◌  ⬬⬬⬬⬬   ⬬⬬⬬⬬⬬   ◌    │
│ ◌  ⬬⬬⬬⬬⬬   ⬬⬬⬬   ◌     │
│ ◌◌◌◌◌◌◌◌◌◌◌◌◌◌◌◌◌◌      │
└──────────────────────────┘
```

Lower magnification than cell-level microscopy. Shows tissue structure — organs, blood vessels, glands.

---

## Chart

Numerical results, not photographic.

```text
   Cell count
   ▲
   │   ▓▓▓
20 │   ▓▓▓
   │   ▓▓▓        ▓▓▓
10 │   ▓▓▓  ▓▓▓   ▓▓▓
   │   ▓▓▓  ▓▓▓   ▓▓▓
 0 ┼───────────────────▶
       Ctrl  Tx-A  Tx-B
```

Bars, points, or lines on a white background. Manipulation looks different from image manipulation — usually about scales, omitted data, or misleading axis choices.

---

## Schematic

A drawn illustration of an idea or workflow.

```text
   ┌────────┐      ┌────────┐      ┌────────┐
   │ Sample │ ───▶ │Process │ ───▶ │ Result │
   └────────┘      └────────┘      └────────┘
```

Used to communicate models, mechanisms, or experimental flow. Rarely a forgery target.

---

## Summary table

| Type | Look | Texture |
|---|---|---|
| Brightfield microscopy | Cells on light background | High |
| Fluorescence microscopy | Bright signals on dark background | Medium-low |
| Western blot | Bands in vertical lanes | Low |
| Gel | Bands in vertical lanes | Low |
| Histology | Tissue section, often pink/purple | High |
| Chart | Bars/lines/points on white | N/A |
| Schematic | Drawn illustration | N/A |

---

## What's next

That ends the Background section. We now have enough vocabulary and context to talk about forgery itself.

The main content begins at **[What is Scientific Image Forgery?](../../what-is-forgery.md)**.
