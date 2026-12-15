# Recreating a published model

Work through these steps in order. Do not start building before step 3 is done.

## 1. Read everything first

Read the full paper, every table, the diagram of the model, the footnotes and any
supplement the user gave you. If the paper points to a supplement, a life table or a
code repository that you do not have, ask the user for it instead of guessing.

## 2. Fill the worksheet

Write this down for yourself, with the page, table or figure beside every item.

**Model type**

- Which of the app's model types the paper's model is (see "Which model fits" in the
  skill), and whether the connector offers it. Then read that type's guide.

**Structure**

For a model with health states:

- The health states, and which one is death. More than one death state does not fit;
  ask the user whether to combine them.
- Every allowed move between states, from the diagram and the text. A move that is not
  shown does not exist.
- The starting distribution of the cohort over the states, and the starting age.

For a decision tree:

- Every chance event in order, from the tree figure, and the branches under each. Each
  strategy has its own copy of the tree, even when the shapes are the same.
- Every end point of the tree. Each one needs a cost and an outcome, even if zero.
- For each branch, its probability, and which branch of each event is "the rest".
- Where each cost falls (at an event, or only on one branch) and when.
- Whether outcomes are given as QALYs per pathway, or as a utility held for a period.

For a partitioned survival model:

- The overall survival and progression-free survival curve of each strategy: the
  family, the form of its parameters, every parameter, and the time unit they are in
  (years, months, weeks, days or the model's cycle). A paper often leaves the time unit
  out; that is a gap to ask about, because it changes every result.
- Which curves are reported directly and which are derived from another arm by a
  hazard ratio, and which arm is the numerator of that ratio.
- How long the trial followed patients (the evidence behind each curve), and how far
  the model extrapolates.
- If the paper gives only Kaplan-Meier figures and no parameters or table, the curves
  cannot be entered from it. Say so; the user can fit curves in the app.
- For each cost, whether it is paid per cycle while progression-free, per cycle while
  progressed, for a fixed number of cycles, until a maximum duration, or once (adverse
  events, end of life). Papers are often unclear here; ask.

For a Semi-Markov model, everything listed for a Markov cohort model, and:

- Which values depend on time in a state, and in which state. Tunnel states in the
  paper are the sign; so is "time since progression" or "years since the event".
- How the paper counts that time: from 0 or from 1, in cycles or in years, and whether
  it starts again when the state is entered a second time. The app always starts again.
- The values by time in state: a table per year in the state, or a formula such as a
  Weibull hazard with its parameters. For a hazard function, note how the paper turns
  it into a probability per cycle.
- Which values depend on age or on time since the start instead, and the life table or
  other source behind them. A life table in a supplement is entered as a table variable.
- Whether a one-time cost or utility decrement belongs to one particular move. The app
  attaches it to entering the state; if the state can be entered in another way, that
  is a difference to report.

For every model:

- The strategies compared and which one is the reference.

**Settings**

- Cycle length and its unit. Time horizon, as a number of cycles or a lifetime.
- Discount rates for costs and for outcomes.
- Whether a half-cycle or other within-cycle correction was used. The app offers a
  half-cycle correction or counting at the end of each cycle, nothing else.
- Perspective, currency and price year, willingness-to-pay threshold.

**Inputs, per strategy and state**

- Transition probabilities. Note for each whether the paper gives a probability, a rate,
  a hazard ratio or a relative risk, and for what length of time.
- Whether a probability is "conditional on surviving the cycle". Then the move is the
  chance of surviving times the conditional probability: write it as a formula.
- Costs per state and per strategy. Note the time unit (per year, per month, per event)
  and what a treatment cost is added to.
- One-time costs: on starting a strategy, or on entering a state.
- Utilities per state, and any change a treatment makes to them.
- How a treatment effect is applied: to which move, as a hazard ratio or relative risk,
  and for how long.

**Reported results**

- Cost, QALYs and life years per strategy, incremental figures and ICERs, and which
  pairs of strategies each ICER compares. Note whether they are totals per person over
  the horizon or something else, such as per year.

## 3. Gaps and contradictions

Make two lists and show both to the user before building.

- **Gaps**: every item the paper does not give. Common ones are the within-cycle
  correction, the starting distribution, how several cost items combine into the cost of
  a state, whether a treatment cost continues in later states, the time unit of survival
  curve parameters, and whether adverse event costs are counted once or every cycle.
  Parameters printed with one or two digits (a Weibull scale of 0.01) may be too rounded
  to reproduce the results; say so before building.
- **Contradictions**: the text and a table give different numbers, a row of
  probabilities does not add up, a figure and the text disagree. Say which source you
  would follow and why, and let the user decide.
  - Recommend a reading only when the paper itself settles it, for example when a
    distribution's mean confirms one of two printed values. Do not recommend on a
    guess.
  - A printed example, such as one matrix or one worked row, is weaker evidence than
    the parameter table and the reported results. Do not let it overrule them alone.
  - When the contradiction changes how values are used (rates or probabilities, a time
    unit, which arm a hazard ratio belongs to) and the paper reports results, offer to
    run both readings and say which one reproduces the reported results. That is a
    test of the two readings the paper itself gives, not tuning: enter each exactly as
    printed, change nothing else, and report both outcomes.
- **Settings the paper leaves out**, such as a discount rate over a short horizon, are
  gaps like any other. Ask; do not enter 0 or a usual value on your own, even when it
  cannot change the result.

For each one, the user chooses: give a value, agree an assumption, or leave it blank.
Record their choice in the source note of the input it touches.

## 4. Build

- Give each strategy and state a short id in lower case, such as `standard` or `sick`.
  Ids are fixed once chosen; names can be changed later.
- Put reported rates, hazard ratios and shared numbers in named variables, each with its
  source. Write the inputs as formulas over those names.
- Create the model with `create_model`, even if inputs are still blank. Name it after
  the condition and the paper, for example `Heart failure, Liu 2023`.

## 5. Check and correct

Read every message of the check. Each one names where the problem is, what is allowed
there and how to fix it. Correct them with `change_model` in one call where you can.
An input that is blank because the paper does not give it stays blank: report it.

## 6. Run and compare

Run the base case. Then call `compare_with_paper` with the paper's own figures. For an
ICER between two strategies that are not the model's reference pair, name both
strategies in the comparison.

- **Matches** (within 1%) and **close** (within 5%) need no action beyond reporting.
  A small, steady difference usually comes from the within-cycle correction or rounding
  of the published inputs.
- **Differs**: look for the reason, in this order. A time unit (a yearly value entered
  per month, or the reverse). A rate entered as a probability. A treatment effect or
  cost applied to the wrong states. The horizon or the discount rate. Results reported
  in another form than totals per person. Check your worksheet against the paper again
  for each.
- If a contradiction in the paper was settled by a choice, and the other reading was
  not run, say that this choice is the first suspect and offer to run the other reading.
- If you find a mistake of your own, correct it and say so. If you find no mistake, stop.
  Report the difference and the possible reasons. Do not change inputs to close the gap,
  and do not rescale the paper's results to make them fit.

Some papers cannot be reproduced from what they report. Saying so, with the evidence, is
a correct result.

## 7. Report

Use the report format in the skill's main page. Include the worksheet's gaps and
contradictions in full, with how each was settled.
