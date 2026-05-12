# What is a Panel?

## The simple idea

A **panel** is one labelled sub-image inside a scientific figure.

When a paper says “Figure 2A shows...”, it is referring to **panel A of Figure 2** — one specific sub-image inside the larger figure.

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
Panels = A, B, C, D, E
```

Each panel is normally one self-contained piece of evidence — one microscopy image, one Western blot, one chart, one diagram, or one visual result.

## Why panels are labelled

Panels are labelled with letters such as A, B, C, and D so the paper can refer to them precisely.

Example:

```text
As shown in Figure 2A, untreated cells appear normal,
while Figure 2C shows damage after 48 hours of treatment.
```

Without panel labels, the paper would have to describe each sub-image by position, which would be confusing.

## Panel size and shape

Panels can vary in size and shape within the same figure.

A figure might combine:

- a wide microscopy image
- a tall Western blot
- a small graph
- a square histology image
- a schematic diagram

This matters for detection. A detector cannot assume that all panels have the same size, shape, or visual style.

## What can be inside a panel?

Common panel contents include:

- microscopy images
- Western blots
- gel images
- histology images
- medical images
- charts and graphs
- schematic diagrams
- prediction masks or AI outputs

The next page explains these image types in more detail.

## Why panels are important for forgery detection

Many image problems happen at the panel level.

Examples:

- one panel is reused as another panel
- one panel is cropped from another panel
- one panel is rotated or contrast-adjusted from another
- a region inside a panel is copied and pasted elsewhere
- a panel is assembled from parts of different images

A detection tool often works in this order:

```text
1. Take figures from a paper.
2. Split each figure into panels.
3. Compare panels against each other.
4. Compare panels against panels from other papers.
5. Flag suspicious matches for review.
```

The first two steps are sometimes done by **panel detection** software, which finds panel boundaries inside a figure.

## Inter-panel reuse vs intra-panel copy-move

Two important terms will appear later in these notes.

**Inter-panel reuse** means one panel is reused in another panel.

```text
Panel A  ───── reused or transformed ─────>  Panel D
```

**Intra-panel copy-move** means a region is copied and pasted inside the same panel.

```text
One region inside Panel A  ───── copied ─────> another region inside Panel A
```

Both are important, but they are detected in different ways.

## Common confusions

**Panel is not the same as figure.** A figure is the whole composition. A panel is one labelled part inside it.

**Panel is not a single cell or band.** The cells, bands, or features inside a panel are the content of the panel.

**Panel labels vary.** Some papers use “A”, some use “(A)”, and some use a letter plus text like “A — Control”.

## What to remember

- A panel is one labelled sub-image inside a figure.
- Figures usually contain multiple panels.
- Each panel is usually one piece of scientific evidence.
- Many image problems happen at the panel level.
- Inter-panel reuse compares different panels.
- Intra-panel copy-move checks copied regions inside one panel.

The next page covers the **types of scientific images** that appear inside panels.
