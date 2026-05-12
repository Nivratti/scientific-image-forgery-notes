# When Papers Go Wrong

A paper, once published, is part of the scientific record. When something is found to be wrong with it later, there is a system for handling that. This page covers the main ways a problem gets recorded.

## Retraction

A **retraction** is the strongest action. It means the journal officially withdraws the paper from the scientific record.

A retracted paper is still visible online, but it is marked clearly as retracted, usually with a note explaining why.

```text
ORIGINAL PAPER  →  problems found  →  RETRACTED
                                       (still online, marked withdrawn)
```

Retractions happen for many reasons:

```text
- image manipulation or fabrication
- data fabrication
- plagiarism
- errors so serious the conclusions don't hold
- ethical violations
- duplicate publication
```

A retraction is a serious mark on a researcher's record. Many retractions damage careers. Some lead to investigations by the researcher's institution or government bodies.

---

## Correction (or erratum)

A **correction** is lighter than a retraction. It means the paper had a problem, but the problem was small enough that fixing it doesn't change the main conclusions.

```text
- a typo in a figure label
- a wrong number that doesn't change the result
- a missing acknowledgment
- an author name spelled incorrectly
```

A correction (also called an **erratum**) is published alongside the original paper. The original stays in the record; the correction sits next to it.

---

## Expression of concern

An **expression of concern** sits between a correction and a retraction. It is the journal saying: *we have concerns about this paper, but we have not yet decided what to do.*

It often appears when:

```text
- an investigation is in progress
- something looks suspicious but is not yet proven
- the journal wants to warn readers while waiting for more information
```

An expression of concern can later be removed (if the paper is cleared) or upgraded to a retraction (if problems are confirmed).

---

## How problems get found

Problems in published papers are found by several different routes:

**Other researchers trying to reproduce the work.** When a finding is real, others should be able to reproduce it. When they can't, suspicion grows.

**Readers spotting issues in the published figures.** Image manipulation is sometimes visible if you look closely — duplicated regions, copy-pasted bands, suspicious smoothness around edges.

**Whistleblowers from inside the lab.** Sometimes a student, postdoc, or technician reports problems they witnessed.

**Automated detection tools.** Increasingly, software is used to scan published images for signs of manipulation. This is what these notes are about.

**Forensic experts and image sleuths.** A small number of people — most famously **Elisabeth Bik** — have made a career of carefully examining published images and reporting the problems they find.

---

## Public places where problems get discussed

Two websites have become central to how the research integrity community shares concerns about papers.

### PubPeer

[PubPeer](https://pubpeer.com) is a website where anyone can post comments about a published paper. Comments are usually anonymous. Authors are notified and can respond.

PubPeer has become the main public forum for raising concerns about specific papers. When image manipulation is suspected, it often gets posted there first, with annotated images showing the problem.

A paper with many serious PubPeer comments often eventually leads to a retraction or expression of concern.

### Retraction Watch

[Retraction Watch](https://retractionwatch.com) is a news site and database tracking retractions across all of science. It publishes news stories about specific cases and maintains a searchable database of retracted papers.

Retraction Watch is also known for tracking serial offenders — researchers who have had many papers retracted.

---

## How the numbers look

Some context on the scale of the problem:

```text
- Tens of millions of scientific papers exist
- Several thousand papers are retracted each year
- Retraction rates have been rising over time
- A small number of researchers account for a large fraction of retractions
```

Most research is honest. But the system is large enough that even a small percentage of problems means thousands of papers a year, and a great deal of work for the people trying to clean up the record.

---

## Why this matters for these notes

When you build a tool to detect image forgery, the goal is not to publicly accuse anyone. The goal is to **flag suspicious cases for careful human review**. The journal, the institution, or sometimes a public forum like PubPeer is where that review actually happens.

The next page looks at **why** people commit forgery in the first place — the human reasons, and the modern industrial-scale problem of paper mills.
