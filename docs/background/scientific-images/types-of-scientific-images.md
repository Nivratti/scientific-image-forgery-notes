# Types of Scientific Images

A panel can contain many different kinds of image. This page covers the most common ones in biomedical research papers — what they show, what they look like, and what makes each kind interesting from a forgery detection perspective.

You don't need a biology background to follow these. The point is to recognise each kind by sight and understand why a detection tool needs to handle them differently.

---

## Microscopy images

A **microscopy image** is a photograph taken through a microscope. It shows tiny biological structures — cells, parts of cells, tissues — that are too small to see with the naked eye.

```text
Typical look:
- usually rectangular
- often grayscale, but can be colour (especially fluorescence)
- shows cells, tissue, or sub-cellular structures
- often has a small "scale bar" in one corner
- can have arrows or letters annotating features
```

Sub-types worth knowing:

**Brightfield microscopy** — looks like a normal photograph, illuminated from below. Cells appear as outlined shapes against a light background.

**Fluorescence microscopy** — cells are tagged with glowing molecules. Images are usually black with bright coloured signals (green, red, blue) showing where specific molecules are.

**Electron microscopy** — much higher magnification, grayscale, very fine detail. Used to image structures inside cells.

For forgery detection, microscopy images have one important property: **biological textures repeat naturally**. Cells of the same type look similar to each other, even when they come from different experiments. A detector has to distinguish "these images are similar because cells look alike" from "these images are similar because one was copied from the other".

---

## Western blots

A **Western blot** is an image showing the detection of specific proteins in a sample. It looks like a series of horizontal dark bands on a lighter background.

```text
Typical look:

   Lane 1  Lane 2  Lane 3  Lane 4
   ─────   ─────   ─────   ─────
   ▓▓▓▓▓                           ← strong band
                   ▒▒▒▒▒           ← faint band  
   ▓▓▓▓    ▓▓▓▓▓   ▓▓▓     ▓▓▓▓    ← loading control
```

Each vertical column is a **lane**, representing one sample. Each horizontal band shows that a specific protein was detected. Stronger bands mean more protein.

Western blots are extremely common in biomedical papers — and unfortunately, they are also one of the most-manipulated kinds of image. Common manipulations include:

```text
- splicing bands from one blot into another
- duplicating a clear band to fill a faint spot
- removing unwanted bands by cloning the background
- reusing the same blot to represent different experiments
```

Western blots are a focus area for detection because they are simple-looking (often near-uniform grey background with a few darker bands), which makes manipulation harder to spot by eye but also creates challenges for automated tools — there is little texture for matching algorithms to work with.

---

## Gels

A **gel** image shows the result of separating molecules — usually DNA fragments — by size.

```text
Typical look:

   Lane 1   Lane 2   Lane 3
   ──────   ──────   ──────
   ▓▓▓▓                       ← largest
            ▓▓▓▓
   ▓▓▓               ▓▓▓
            ▓▓▓
   ▓                 ▓        ← smallest
```

Gels look similar to Western blots — bands in lanes — but they show different things. The bands represent fragments of DNA (or sometimes RNA), separated by size as they migrate through a gel under an electric current.

From a detection perspective, gels and Western blots are visually similar enough that the same kinds of manipulation apply, and similar techniques are used to detect problems in both.

---

## Histology images

A **histology image** is a photograph of a thin slice of tissue, usually stained with dyes to make different cell types visible.

```text
Typical look:
- looks like a microscopy image but at lower magnification
- shows tissue structure (whole organs or sections of organs)
- often pink and purple (the most common stain, called H&E)
- can be very large in original form
```

Histology is heavily used in cancer research, pathology, and many areas of medical research. The images often show recognisable tissue patterns — glands, blood vessels, layers of cells.

For forgery detection, histology shares the microscopy challenge: tissue patterns repeat naturally. Two unrelated histology images of the same organ can look broadly similar without being copies of each other.

---

## Fluorescence images

Already mentioned under microscopy, but worth highlighting separately because of how often they appear.

```text
Typical look:
- black or dark background
- bright coloured signals (often green, red, blue)
- multiple colours can be combined in one image
- specific molecules are tagged with glowing labels
```

Fluorescence images are common in cell biology. They are also a common target for manipulation because:

```text
- contrast can be heavily adjusted before publication
- different colour channels can be combined dishonestly
- background can be cleaned up to make signal look stronger
```

A modern detector has to handle fluorescence images well because they are everywhere in the literature.

---

## Charts, graphs, and plots

Not all panels contain photographic images. Many contain **charts** — bar charts, line graphs, scatter plots, heat maps. These show numerical results.

```text
Typical look:
- white background
- axes with labels
- bars, points, or lines
- legend explaining colours
```

Charts can also be manipulated, but the manipulation looks different from photographic image manipulation:

```text
- changing the y-axis scale to exaggerate small differences
- omitting error bars
- selectively excluding data points
- duplicating values across charts
```

Detection of chart manipulation is a different problem from detection of photographic manipulation, and uses different techniques. Most of these notes focus on photographic panels (microscopy, blots, gels, histology), where reuse and copy-move detection are the central problems.

---

## Schematic diagrams

Some panels contain **diagrams** — illustrations rather than experimental images. These show models, workflows, or proposed mechanisms.

```text
Typical look:
- drawn rather than photographed
- arrows, boxes, simplified shapes
- often colourful and labelled
```

Schematics are usually not the focus of forgery detection. They are illustrations of ideas, not evidence. Manipulation in schematics is rare and usually obvious.

---

## A quick reference

| Type | What it shows | Detection focus |
|---|---|---|
| Microscopy | Cells, sub-cellular structures | Reuse, copy-move (textured) |
| Fluorescence | Tagged molecules in cells | Reuse, copy-move, channel manipulation |
| Western blot | Protein detection bands | Reuse, splicing, band fabrication |
| Gel | DNA/RNA fragment separation | Same as Western blots |
| Histology | Tissue sections | Reuse, copy-move (textured) |
| Charts | Numerical results | Different problem (axis manipulation) |
| Schematics | Diagrams of ideas | Rarely a forgery target |

---

## Why this variety matters

A detection tool that works well on Western blots may work poorly on microscopy. A tool tuned for high-texture tissue images may fail on near-uniform blot backgrounds. The tools used in practice often have to handle several image types or be specialised for specific ones.

```text
- Microscopy and histology  → high texture, rich features
- Western blots and gels    → low texture, sparse features
- Fluorescence              → dark backgrounds, narrow signal
- Charts                    → entirely different problem
```

When reading about detection methods in the literature, it helps to ask which image type they were designed for.

The next page is a short **visual reference** summarising what each kind looks like, then we move into the main forgery content.
