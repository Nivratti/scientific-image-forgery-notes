# Case Studies

This page covers real examples of scientific image forgery. All cases here are publicly documented through retractions, journal investigations, news coverage, or both. They give a sense of what forgery actually looks like in practice and how it gets caught.

These cases are educational, not gossip. The point is to understand patterns, not to single out individuals.

---

## Hwang Woo-suk and the cloned stem cells (2004–2006)

One of the most famous cases of scientific fraud. Hwang Woo-suk, a South Korean researcher, claimed in 2004 and 2005 to have created human embryonic stem cell lines from cloned embryos. The papers were published in *Science*, one of the most prestigious journals in the world.

What was wrong:

```text
- The stem cell lines did not exist as claimed
- Many of the images in the papers were fabricated or duplicated
- The same images were reused to represent different cell lines
- An anonymous tip and follow-up investigation exposed the fraud
```

Both *Science* papers were retracted in 2006. Hwang was dismissed from his university position and faced criminal charges in South Korea.

The case was a turning point. It made the scientific community take image-level fraud seriously and motivated the development of better detection methods.

---

## Anil Potti and the cancer treatment predictions (2006–2015)

Anil Potti was a researcher at Duke University who claimed to have developed a method for predicting which cancer treatments would work best for which patients. The work was used to enrol patients in clinical trials.

What went wrong:

```text
- A statistician at another institution noticed errors in the data
- Investigation found data manipulation across multiple papers
- Patients had been enrolled in trials based on unreliable predictions
- Some of those patients received treatments that may have harmed them
```

Several papers were retracted. The clinical trials were halted. Lawsuits followed. This case is a stark reminder that research fraud has real consequences for real people, not just for the scientific record.

---

## Paolo Macchiarini and the synthetic trachea (2008–2016)

Paolo Macchiarini was a surgeon at the Karolinska Institute in Sweden who claimed to have successfully transplanted synthetic windpipes coated with patients' own stem cells.

What went wrong:

```text
- The procedures were not as successful as the papers claimed
- Several patients died
- Image and data manipulation in the supporting research was uncovered
- Multiple papers were retracted
- The Karolinska Institute went through a major scandal
```

The fallout reshaped how the institute handled research integrity, and the case became a widely-cited example of how fraud and patient harm can intersect.

---

## Image sleuthing and the rise of public detection

Beyond named scandals, there is a quieter ongoing pattern: skilled people examining published images and finding manipulation.

**Elisabeth Bik** is the best-known of these. A trained microbiologist, she has personally examined tens of thousands of biomedical papers, identifying duplicated and manipulated images in many of them. Her work has led to hundreds of retractions and corrections. She publishes findings on her blog and on PubPeer, and is one of the most-cited contributors to research integrity work today.

Bik's approach:

```text
- careful manual inspection of published figures
- looking for duplicated regions, suspicious smoothness, unusual patterns
- annotating findings clearly and posting them publicly
- letting the journal and institution take action from there
```

Other independent investigators (sometimes anonymous, posting under pseudonyms like "Smut Clyde" and "Cheshire") do similar work. Together they have driven a significant share of the research-integrity action of the past decade.

The work is mostly unpaid, often unwelcome, and has occasionally led to legal threats from accused researchers. It is also slowly being supplemented by automated tools — which is what these notes are about.

---

## The paper mill problem

In contrast to individual cases of fraud, the **paper mill** problem is industrial-scale.

Investigations starting around 2020 began identifying clusters of papers that all came from paper mills. The pattern:

```text
- thousands of papers across many journals
- reused images appearing across unrelated papers
- similar templates and structure
- different "author" lists, often from the same regions
```

One investigation, dubbed the **"Tadpole Paper Mill"** (named after a distinctive shape that recurred in their fake Western blot images), identified hundreds of suspicious papers from a single source.

Paper mills are arguably the largest current driver of image forgery in biomedical publishing. Detection at this scale is impossible without automated tools — there is simply too much published material for humans to inspect manually.

---

## Patterns across cases

Looking across all these cases, some patterns emerge:

```text
- Forgery is usually found long after publication
- Manual inspection by skilled humans drives most discoveries today
- Image reuse across papers is a strong signal of paper mill activity
- The same kinds of manipulation recur — duplications, splices, fabricated bands
- Real consequences for patients sometimes follow
```

The patterns are also why automated detection is becoming necessary. Manual detection is too slow and depends on too few people. The volume of published material keeps growing, and the methods used by paper mills are getting more sophisticated.

The goal of detection tools is not to replace human judgement but to **scale up the surfacing of suspicious cases** so that the humans doing investigation can focus their time well.

---

## What's next

That ends the human-and-systems side of the background. The next pages switch to the technical side: **what scientific images actually are**, starting with figures and panels.
