# A label-free recall estimator: framing for the next funding submission

Status: working note, 2026-12-05. Nothing here is a result unless it cites
`experiments/genre_shift/findings_v2.md`. The three experiments below have not been run.

## Why the framing changes

The earlier submission described a study: hypotheses about how name redactors fail, and tests
of those hypotheses. A funder of technology development needs something different.

| What a reviewer has to be able to see | What the next submission must contain |
|---|---|
| A specific new technical approach | One named method at the centre, described step by step |
| How the work will be done, not only what needs doing | For each step: the technique, the data, the test and the fallback |
| Research and development, not routine engineering | No test sets, scoring code or release criteria presented as the innovation |
| A technology that is built, not an evaluation of existing products | The estimator below is the thing built; measuring detectors is how it is validated |
| A team able to do the research | A statistician as named co-investigator or advisor |

## The innovation

An estimator: software that takes a deployed name redactor and a body of unlabelled student
text, and returns a lower bound on the share of names the redactor catches, with a stated
confidence. It runs where the text is; no student text leaves the institution.

It has three parts. Each has an open technical problem.

1. **Recover the hidden misses from what was caught.** A redactor shows only the names it
   caught. If names of one surface form are caught 75% of the time and 300 were caught, about
   400 existed. Catch rates per form come from names planted into the same text.
   *Open problem:* forms that are almost never caught. The division is unstable there, and a
   form that is never caught leaves no trace at all.
2. **Use detectors with different blind spots to count what one alone cannot see.** The overlap
   between two detectors' catches carries information about names both missed, as overlap
   between two counts does in population surveys.
   *Open problem:* detectors share some blind spots, which breaks the independence the simple
   estimate needs.
3. **Correct with a small audit done on site.** Staff label a few hundred dialogues where the
   text lives; only counts per form come out. The audit checks that planted names are missed at
   the same rate as real ones and supplies the true mix of forms.
   *Open problem:* how small the audit can be before the bound stops being useful, and how to
   carry the uncertainty from probes and audit into one bound.

## What is already known (findings_v2.md)

- Five detectors, 12,046 names planted in 787 tutoring dialogues, five seeds. Every detector
  misses names in ways tied to surface form, each in different forms.
- Reweighting per-form catch rates from one corpus to another's form mix was off by 4.0 points
  on average: 1.9 when every form in the target had been probed, up to 12.3 when one had not.
- Taking the form mix from caught names alone biased the estimate upward in all 10 cases, by up
  to 4.0 points. Part 1 above is meant to remove that bias.
- 268 of 12,046 names were missed by all five detectors. Part 2 starts from that overlap.

## Experiments to run before any pitch is drafted

All three use data already in hand.

1. **Part 1 on the v2 data.** Divide caught counts per form by the probe catch rate and compare
   the recovered form mix with the true one.
2. **Part 2 on the v2 data.** Estimate the number of names missed by every detector from the
   overlap of the five, and compare with the true count.
3. **Planted against real names.** The PIILO essays carry labelled names. Plant probes in the
   same essays and compare catch rates, per form, for planted and labelled names. Detectors
   trained on PIILO are excluded from this comparison. This is the assumption the estimator
   rests on, and it has not been tested.

A failure in any of these is a result to have before pitching, not after.

## Related methods to position against

- Conformal prediction under covariate shift (Tibshirani, Barber, Candes, Ramdas, 2019): corrects
  for a change in inputs when the target's inputs are observable. Here a name's form is seen
  only if the name was caught.
- Capture-recapture estimation of an unseen population, for part 2.
- Small labelled sample correcting a large cheap estimate (prediction-powered inference), for
  part 3. To be checked against this setting.

## Open questions

- The individual techniques are established statistics. The claim to novelty is their
  combination for this problem; that needs a statistician's view before it is asserted.
- Whether a bound tight enough to be useful is achievable at all with audits of a few hundred
  dialogues.
- Whether the estimator, and not the detector, is what a customer pays for.
