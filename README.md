# DMAIC Project Workbook

One improvement project carried from charter to closure on a single dataset, where **every stage computes from the stage before it**.

A library of calculators teaches each tool on its own. That is not how a project works. A real project is a chain: the gauge study decides whether the baseline can be trusted, the baseline points at what to investigate, the regression picks the factors for the experiment, and the fitted model predicts a result the pilot then either confirms or does not. This workbook makes that chain structural rather than narrative — no stage can use a number the stage before it did not hand over.

**[Open the workbook](https://nayak-pratap.github.io/DMAIC_Project_Workbook/)**

## The eight stages

| # | Stage | Produces | Which later stage consumes it |
|---|---|---|---|
| 1 | Charter and business case | Spec limit, baseline rate, savings promised | Every stage that judges a reading; closure |
| 2 | Validate the measurement system | Gauge σ, pass or fail | Stage 3 subtracts it; a fail invalidates everything after |
| 3 | Baseline capability | σ within, σ between, baseline scrap | Stage 4 investigates the drift; stage 6 reuses σ within |
| 4 | Find what drives the drift | The vital few | Become the factors in stage 5 and the control plan rows |
| 5 | Experiment on the vital few | Fitted model, interaction | Stage 6 predicts from it |
| 6 | Predict, then confirm with a pilot | Predicted and confirmed performance | Stage 7 sets limits; stage 8 claims the benefit |
| 7 | Hold the gain | Control limits, control plan | Handover |
| 8 | Closure and honest accounting | Benefit delivered, what is still wrong | The next project |

## What makes it worth reading

**The prediction is the test.** Stage 6 predicts a mean of 117.50 from the experiment, the baseline spread and the proposed control limits — before a single pilot part is made. The pilot delivers 117.55. Nothing was tuned to make those agree. A gauge that was not capable, a regression that found the wrong variables, or an experiment read wrongly would all have surfaced here as a prediction that missed.

**The gates bite.** Push the gauge error up in the what-if panel and the measurement study fails, the later stages are flagged as resting on evidence that failed its own check, and the apparent savings *rise* — because measurement noise widens the spread and makes the process look worse than it is. A project built on a bad gauge can book a benefit that was never there. That trap is only visible when the stages are connected.

**It admits what it did not fix.** The project meets its target and still closes at Ppk 0.97, short of the usual 1.33 minimum, with most of the remaining variation inside lots where this project never worked. The page says so.

## Interactive

Nine sliders: gauge repeatability, spec limit, the setpoint and spread held for each of the two key factors after improvement, and the charter target, annual volume and cost per scrapped part. Change any one and every stage after it recomputes — capability, regression, the DOE prediction, the control limits and the money.

## Using it elsewhere

`index.html` is one self-contained file. No build step, no server, no framework. The only external request is to Google Fonts; everything else — the statistics, the charts, the data — is inline. Drop it into any site, or open it from disk.

The "run this stage on your own numbers" links point at the [Six Sigma Black Belt Toolkit](https://nayak-pratap.github.io/SixSigma_BlackBelt_Tools/) as absolute URLs, so they keep working from wherever the file is hosted. They are additive: the workbook is complete without them.

## Method notes

- The data are **invented**, generated from a fixed cause-and-effect model of a carbide insert sintering process. Seeds are fixed, so the same inputs always give the same numbers. No real plant data are used.
- The statistics are real: normal, t, F and chi-square distributions, least squares and logistic regression, crossed Gage R&R by ANOVA, capability indices and control chart constants, all implemented inline and checked against published values.
- The model contains a genuine interaction — at higher sintering temperature the process is markedly less sensitive to powder moisture. The regression on observational data structurally cannot see it; only the designed experiment can. That is the point of stage 5.

Not affiliated with or endorsed by ASQ, IASSC or any certifying body.
