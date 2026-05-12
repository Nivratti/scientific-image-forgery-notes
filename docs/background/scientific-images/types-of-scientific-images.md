# Types of Scientific Images

A panel can contain many different kinds of image. This page covers common image types in biomedical and scientific papers.

You do not need a biology background to follow this page. The goal is to recognise each image type and understand why detection tools must handle them differently.

## Microscopy images

A **microscopy image** is a photograph taken through a microscope. It shows tiny biological structures such as cells, tissues, or parts of cells.

Typical look:

- usually rectangular
- often grayscale, but can also be colour
- shows cells, tissue, or sub-cellular structures
- often has a scale bar in one corner
- may contain arrows or labels

Common sub-types:

**Brightfield microscopy** — looks like a normal photograph through a microscope.

**Fluorescence microscopy** — dark background with bright coloured signals showing labelled molecules.

**Electron microscopy** — grayscale, very high magnification, and fine detail.

Detection challenge:

Microscopy images have natural repeating patterns. Cells can look similar even when they are not copied. A detector must distinguish natural similarity from real reuse or copy-move.

## Fluorescence images

Fluorescence images are common enough to highlight separately.

Typical look:

- black or dark background
- bright coloured signals such as green, red, and blue
- multiple colour channels may be combined
- specific molecules are tagged with glowing labels

Common concerns:

- contrast adjusted too strongly
- channels combined dishonestly
- background cleaned to make signal look stronger
- one channel reused or relabelled as another

Detection tools must handle dark backgrounds, bright sparse signals, and colour-channel information.

## Western blots

A **Western blot** is an image showing the detection of specific proteins in a sample. It usually looks like horizontal dark bands on a lighter background.

```text
Lane 1   Lane 2   Lane 3   Lane 4
──────   ──────   ──────   ──────
████                      
         ░░░░
█████    ████    ███     ████
```

Each vertical column is a **lane**. Each horizontal band shows that a specific protein was detected.

Common manipulations:

- splicing bands from one blot into another
- duplicating a clear band
- removing unwanted bands
- reusing the same blot for different experiments
- changing contrast to hide weak or extra bands

Detection challenge:

Western blots are often low-texture images. There may be little detail except bands and background, which makes matching difficult.

## Gels

A **gel** image shows the result of separating molecules, often DNA or RNA fragments, by size.

Gels look visually similar to Western blots because both show bands in lanes.

Common concerns:

- reused lanes
- duplicated bands
- spliced gel regions
- contrast manipulation
- relabelled images

Many detection ideas used for Western blots are also useful for gels.

## Histology images

A **histology image** is a photograph of a thin slice of tissue, usually stained with dyes.

Typical look:

- tissue patterns rather than individual isolated cells
- often pink and purple in H&E staining
- can show organs, tumours, glands, blood vessels, or tissue structure
- original images can be very large

Detection challenge:

Histology images are rich in texture, but tissue patterns can repeat naturally. Two unrelated tissue regions can look similar, so detectors must be careful.

## Medical images

Medical images include:

- X-rays
- CT scans
- MRI scans
- ultrasound images
- pathology slides
- endoscopy images

These images are common in clinical research papers.

Forgery or misuse can be serious because medical images may support claims about diagnosis, treatment, or patient outcome.

Detection challenge:

Medical images often have standard views and repeated anatomy. Similarity does not always mean copying. Context matters.

## Charts, graphs, and plots

Not all panels are photographs. Some panels show numerical results.

Common chart types:

- bar charts
- line graphs
- scatter plots
- heat maps
- box plots
- survival curves

Charts can be misleading in different ways:

- changing axis scale
- hiding error bars
- selectively excluding data points
- duplicating values
- using misleading labels

Most of these notes focus on photographic and image-like panels, but chart integrity is also important.

## Schematic diagrams

Schematics are illustrations of ideas, workflows, or mechanisms.

Typical look:

- arrows
- boxes
- simplified shapes
- labelled pathways
- colourful diagrams

Schematics are usually not the main focus of scientific image forgery detection because they are illustrations, not direct experimental image evidence.

## Quick reference

| Type | What it shows | Detection focus |
|---|---|---|
| Microscopy | Cells and tiny structures | Reuse, copy-move, natural similarity |
| Fluorescence | Tagged molecules in cells | Reuse, copy-move, channel manipulation |
| Western blot | Protein bands | Reuse, splicing, band fabrication |
| Gel | DNA/RNA/protein bands | Reuse, splicing, band duplication |
| Histology | Tissue sections | Reuse, copy-move, repeated texture |
| Medical image | Anatomy or clinical scans | Reuse, relabelling, patient/context mismatch |
| Chart | Numerical result | Scale, labels, values, error bars |
| Schematic | Conceptual diagram | Usually less central for forgery detection |

## Why this variety matters

A method that works well on one type of image may fail on another.

```text
Microscopy and histology → high texture, rich features
Western blots and gels   → low texture, sparse features
Fluorescence             → dark background, bright signal
Medical images           → repeated anatomy and standard views
Charts                   → different problem from photographic manipulation
```

When reading about detection methods, always ask:

```text
Which image type was this method designed for?
```

The next page is a short **visual reference** summarising what each kind looks like.
