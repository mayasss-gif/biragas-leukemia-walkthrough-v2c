# BiRAGAS Leukemia Walkthrough, v2C

The corrected walkthrough of the AML FLT3 inhibitor escalation series, rebuilt on
11 December 2026 after the team review of the first release.

**Live page:** https://mayasss-gif.github.io/biragas-leukemia-walkthrough-v2c/

## What changed from the first release

Every item below was raised by a reviewer on 11 December and is corrected here.

- **The convergence claim no longer carries an expectation under independence or any fold
  figure.** The three arms share a comparison arm, a blocking structure, a detection floor
  and a drug class, so they are not independent draws. The page reports the count, the
  design, and that no drug specific divergence is detectable at that step.
- **The killing curve was rebuilt.** A single slider treated tolerance and resistance as two
  ends of one axis when they are independent parameters, which made one of the four possible
  outcomes unreachable. There are now two independent controls and a button for each outcome.
  Slope is reported. The concentration range and the Hill slope were changed so the curve
  actually flattens at the right edge.
- **Stage 4 of the roadmap is shown as blocked by an engine defect rather than by evidence.**
  The only verdict carrying a direct causal licence cannot be returned by any caller today,
  because the estimand flag is never passed to the gate.
- **The candidate list carries its caveats:** the exposure panel belongs before the ranking
  rather than after it, and the maintenance column reads not measured for 18 of the 19.
- **Counts name the delivery they came from.** Matrices delivered since carry more libraries,
  so a figure recomputed on a later matrix will differ.

## Scope

Laboratory cell line work. Parts describe proposed experimental designs that have not been
run, and the page labels them as such. Not clinical guidance.

Ayass Bioscience LLC.
