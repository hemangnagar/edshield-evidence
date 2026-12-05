# Paper plan: where name redactors fail on tutoring dialogue, and a first estimator

Status: working note, 2026-12-05. Companion to `docs/estimator-framing.md`.

## Route

Current plan: a regular submission to the Journal of Educational Data Mining (JEDM), with an
arXiv preprint as soon as the draft is solid.

- A regular journal submission is not tied to a conference presentation. Confirm on the journal's
  site before submitting. The separate "JEDM journal track" is tied to the EDM conference and its
  papers are presented there; that is not the route meant here.
- The preprint gives a citable reference early; the journal paper follows on the journal's
  review schedule. No fixed deadline.
- The closest prior work (Ji et al., 2025, on de-identifying educational text with a fine-tuned
  GPT-4o-mini) appeared in JEDM.

Alternative kept open: EDM 2027 (Adelaide, 18-23 July 2027), if a co-author can present. A
third-party listing gives 8 February 2027 for abstracts and 15 February for papers; the official
call has not been checked. The 2025 call allowed 10 pages for a full paper and 6 for a short one.

## Shape of the paper

One paper in two halves.

1. **The problem**, from `experiments/genre_shift/findings_v2.md`: five detectors miss names in
   ways tied to surface form, each in different forms, and recall on a benchmark does not predict
   recall on tutoring dialogue, nor even the ranking of detectors.
2. **A first method**, from the three experiments in `docs/estimator-framing.md`: recovering the
   hidden misses from what was caught, counting what several detectors all miss, and checking
   that planted names are missed at the same rate as real ones.

If the experiments succeed it is a problem-and-method paper. If they fail it is an empirical
paper with a negative result about the method.

## What the paper needs beyond v2

- **Real names, not only planted ones.** The PIILO comparison (experiment 3) is the answer to
  the objection that planted names are not real ones.
- **A third corpus if access arrives.** StudyChat and MathEd-PII are both gated; access to be
  requested. The paper can go without them.
- **Careful claims about novelty.** Planting or substituting names to measure a detector is not
  new. What is new here: recall broken down by surface form across five detectors on tutoring
  dialogue, the cross-corpus prediction test, and the measured bias from seeing only what was
  caught.
- **Repository hygiene before the paper cites it.** Review the dialogue excerpts in the
  `misses.csv` files against each dataset's licence, CoMTA's in particular.

## Prior work to read in full before citing

From a first literature pass; several were read only as abstracts.

| Work | Why it matters |
|---|---|
| Ji, Shen, Koedinger, Lin (JEDM 2025), arXiv 2501.09765 | Synthetic names placed in pre-redacted slots; essay-to-chat recall drop repaired with 10 labelled transcripts |
| Zhou et al., MathEd-PII, arXiv 2602.16571 | Tutoring benchmark with real spans; audit found PII missed upstream; case-sensitivity examples without rates |
| Zhang et al., Redact or Keep, arXiv 2606.18372 | Local cascade for tutoring dialogue; names versus word-problem characters |
| Zent, Smith, Woodhead, PIIvot (EMNLP 2025), arXiv 2505.16931 | Recall-first anonymisation of tutoring dialogue |
| Holmes, Crossley, Sikka, Morris, PIILO (2023) | The corpus the edshield model is trained on |
| Mansfield, Paullada, Howell, Behind the Mask, arXiv 2205.04505 | Templates plus names to measure false negatives by group |
| Bao et al., arXiv 2608.03172 | Whether detectors find surrogate identifiers as well as originals; bears on planted versus real |
| Pham et al., arXiv 2505.14549 | Recall drop on ambiguous names |
| Singer, Sengupta, Pazdernik (AISTATS 2026), arXiv 2601.16999 | Conformal coverage for NER; needs labelled exchangeable calibration data |
| Tibshirani, Barber, Candes, Ramdas (2019), arXiv 1904.06019 | Conformal prediction under covariate shift; needs the target's inputs to be observable |

## Order of work

1. The three experiments.
2. Request access to StudyChat and MathEd-PII.
3. Full draft; outside comment from a statistician.
4. Preprint, then journal submission.

## Open decisions

- Whether to invite a statistician as co-author once the experiments give them something to
  react to.
- Whether the paper waits for a third corpus.
