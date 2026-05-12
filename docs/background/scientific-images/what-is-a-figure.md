# What is a Scientific Figure?

## The simple idea

A **scientific figure** is a visual element in a research paper — usually a labelled image or diagram that supports the paper's claims.

In a biomedical paper, figures are often the most important part of the Results section. They show what the researchers actually saw or measured.

```text
A paper's Results section
├── Figure 1
├── Figure 2
├── Figure 3
└── Figure 4
```

Each figure is referred to in the paper text by its number and a short description, like *"As shown in Figure 2, treated cells showed reduced growth..."*.

---

## What a figure usually contains

A figure is rarely just one image. It is typically a composition of several smaller images and graphs, arranged together with labels.

```text
Figure 2
┌────────────────────────────────────────────────┐
│  A                B                C           │
│  [microscopy]    [microscopy]    [microscopy]  │
│                                                │
│  D                E                            │
│  [bar graph]     [western blot]                │
│                                                │
│  Figure 2. Effect of drug X on cell growth.    │
│  (A) Untreated cells. (B) 24 hours. (C) 48     │
│  hours. (D) Quantification. (E) Protein levels │
└────────────────────────────────────────────────┘
```

The whole thing — all five sub-images plus the caption — is **one figure**. Each labelled sub-image (A, B, C, D, E) is called a **panel**, which the next page covers in detail.

---

## The caption

Below or beside the figure is a **caption** — a short paragraph that explains what each panel shows. The caption is part of the figure and tells the reader how to interpret it.

A typical caption format:

```text
Figure 2. Effect of drug X on cell growth.

(A) Untreated cells imaged at 0 hours.
(B) Cells treated with drug X for 24 hours.
(C) Cells treated with drug X for 48 hours.
(D) Quantification of cell number across conditions.
(E) Western blot of protein Y levels.

Scale bars: 50 μm. Error bars: standard deviation.
```

The caption tells the reader exactly what each panel is supposed to be showing. This is also where forgery becomes detectable: if Panel A and Panel B turn out to be the same image, but the caption claims they are different conditions, that mismatch is the forgery.

---

## How figures are made

Researchers assemble figures using software — often Adobe Illustrator, Photoshop, GIMP, or specialised scientific tools. They take individual images from experiments and combine them into a single labelled composition.

The assembly process is where many image problems begin. Some happen by accident:

```text
- the wrong file dragged in
- a placeholder left in by mistake
- crops applied inconsistently
```

Some happen on purpose:

```text
- contrast adjusted to make a result look stronger
- regions duplicated to fill space
- bands cut from one blot and pasted into another
```

The software does not enforce honesty. The figure is whatever the person assembling it chooses to put together.

---

## Why figures matter so much

In biomedical research, the figure is often the **central evidence** for the paper's claim. The text describes what was done. The figures show that it actually worked.

When you read a biomedical paper, you can often understand the main finding by looking at the figures alone — they are designed to communicate the result quickly. This makes figures the highest-stakes part of the paper. It is also why image forgery is such a serious problem: tampering with a figure tampers with the core evidence of the paper.

---

## What to remember

```text
- A figure is a labelled composition in a paper
- It usually contains several smaller sub-images called panels
- The caption describes what each panel shows
- Figures are often the central evidence for a paper's claims
- Figures are assembled in software, which is where manipulation happens
```

The next page goes one level deeper, into **panels** — the individual sub-images inside a figure.
