# What is a Panel?

## The simple idea

A **panel** is one of the labelled sub-images inside a scientific figure.

When a paper says *"Figure 2A shows..."*, it is referring to **panel A of figure 2** — one specific sub-image inside that figure.

```text
Figure 2
┌──────────────────────────────────────┐
│                                      │
│   ┌──────┐  ┌──────┐  ┌──────┐       │
│   │  A   │  │  B   │  │  C   │       │
│   └──────┘  └──────┘  └──────┘       │
│                                      │
│   ┌──────┐  ┌──────┐                 │
│   │  D   │  │  E   │                 │
│   └──────┘  └──────┘                 │
│                                      │
└──────────────────────────────────────┘

Figure = the whole composition
Panels = A, B, C, D, E (the labelled sub-images)
```

Each panel is normally one self-contained piece of evidence — one microscopy image, one Western blot, one chart, one diagram.

---

## Why panels are labelled

Panels are labelled with letters (A, B, C, ...) so the paper can refer to them precisely.

```text
"As shown in Figure 2A, untreated cells appear normal,
 while Figure 2C shows damage after 48 hours of treatment."
```

Without the labels, the paper would have to describe the position of each sub-image in the figure, which is awkward and error-prone.

In some papers, panels are labelled with both letters and a short text label, for example *"A — Control"* and *"B — Treated"*. The combination tells the reader both the panel identity and what it represents.

---

## Panel size and shape

Panels can vary in size and aspect ratio within the same figure. A figure might combine:

```text
- a wide microscopy image (panel A)
- a tall Western blot (panel B)
- a small graph (panel C)
- a square histology image (panel D)
```

This matters for forgery detection. A detector cannot assume all panels are the same size or shape. It needs to handle the variety.

---

## What's inside a panel?

The content of a panel depends on the kind of evidence it shows. Common kinds in biomedical papers:

```text
- Microscopy images   (cells, tissues, structures)
- Western blots       (protein bands)
- Gels                (DNA fragments separated by size)
- Histology images    (stained tissue sections)
- Charts and graphs   (numerical results)
- Schematic diagrams  (illustrations of a model or workflow)
```

The next page covers each of these in more detail, with notes on what they look like.

---

## Why panels are the unit of forgery detection

When forgery happens, it usually happens at the panel level:

```text
- one panel is reused in another panel
- a region inside one panel is duplicated
- a panel is cropped from another panel
- a panel is rotated or contrast-adjusted from another
```

So when these notes talk about *inter-panel reuse* or *intra-panel copy-move*, the unit of analysis is the panel — not the whole figure, not the individual pixel.

A detection tool typically works in this order:

```text
1. Take a paper's figures
2. Split each figure into its panels
3. Compare panels against each other (and against panels in other papers)
4. Flag any pair that looks suspicious
```

The first two steps are sometimes automated using **panel detection** — software that finds panel boundaries inside a figure. But for these notes, you can assume panels have already been extracted, and we are working with them directly.

---

## Common confusions

A few clarifications worth noting:

**Panel ≠ figure.** A panel is a sub-image inside a figure. A paper has many figures, and each figure usually has multiple panels.

**Panel ≠ a single cell or band.** A panel is the labelled sub-image. The cells, bands, or other features inside the panel are not panels themselves — they are the *content* of a panel.

**Panel labels can be inconsistent.** Different papers and journals use slightly different conventions: some use *Panel A*, others use *(A)*, others use no parentheses. They all mean the same thing.

---

## What to remember

```text
- A panel is one labelled sub-image inside a figure
- Panels are labelled A, B, C, ... for precise reference
- A figure usually has 2–10 panels, sometimes more
- Each panel is one self-contained piece of evidence
- Most image forgery happens at the panel level
- Panels are the unit of analysis for detection tools
```

The next page covers the **types of scientific images** that appear inside panels — microscopy, Western blots, gels, and the rest.
