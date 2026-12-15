---
name: hecomatics-models
description: Build, change and check cost-effectiveness models in Hecomatics, including recreating a model from a published paper. Use with the Hecomatics connector.
---

# Hecomatics models

Hecomatics is a web app for cost-effectiveness models. Through its connector you work on
the models saved to the user's own account, the same ones the app lists under **Analysis
menu > Open my saved model**. The user can open, edit and run every model you make, and
you can continue a model they started. Treat it as shared work.

This skill needs the Hecomatics connector's tools (`get_guide`, `list_models`,
`create_model` and the others; their names may carry a prefix). If they are missing, tell
the user to add the connector `https://app.hecomatics.com/mcp` in Claude's settings and
sign in with their Hecomatics account. Do not try to build a model without the tools.

## The rules that never bend

1. **Never invent a value.** Enter only what the publication or the user gives. A value
   you cannot find stays blank and goes on the list of gaps. Do not estimate it, borrow
   it from another study, or pick a "typical" number, unless the user tells you to, and
   then record it as their assumption.
2. **Every value has a source note**: the table, figure or page it comes from, or
   `Assumption agreed with the user`. A value derived from reported numbers says how.
3. **Do not tune.** If the results differ from the paper, report the difference and its
   likely reasons. Never change an input to make the numbers agree.
4. **The check decides.** After every save, read the check that comes back. Do not call
   a model finished while it lists an error.
5. **Speak the app's language.** Say "Markov cohort model", "decision tree",
   "partitioned survival model", "Semi-Markov model", "health state", "strategy",
   "Analysis menu". Do not show the user internal names, input addresses or JSON unless
   they ask.

## Always start the same way

1. Call `get_guide`. It returns the working rules, the model types the connector offers
   today, and the complete, current format of one model type. Each model type has its
   own guide: once you know which type fits, call `get_guide` with that `model_type`.
   The format is defined there, not here; follow it exactly.
2. Call `list_models` to see what the account holds. It holds at most five models. If it
   is full, ask the user which one to delete. Never delete one to make room yourself.
3. For a kind of model you have not written in this conversation, read one bundled
   example with `get_example`. The examples show the format in use. Their values are
   fictional; never copy a value from them.

## Which model fits

Choose the model type before writing anything. The working rules in `get_guide` say
which types the connector offers today; the app has four.

- **Decision tree**: one decision, then chance events, over a short and fixed period.
  Nobody moves between health states over time. Typical signs in a paper: a tree figure,
  probabilities of events, costs and QALYs per pathway, a horizon of days to a few years.
- **Markov cohort model**: a cohort moves between health states in cycles of equal
  length. Typical signs: a state diagram, transition probabilities or rates, a cycle
  length, costs and utilities per state.
- **Partitioned survival model**: health states come from survival curves, usually
  progression-free and overall survival. Typical signs: Weibull or other fitted curves,
  hazard ratios, "area under the curve", oncology.
- **Semi-Markov model**: like a Markov cohort model, but a risk or cost depends on how
  long someone has been in a state. Typical signs: tunnel states, time since an event.
  A model whose values depend only on age or on time since the start does not need it:
  a Markov cohort model holds those too.

A paper may combine two of these, most often a decision tree that feeds a Markov model.
The app does not join them: say so, and ask the user which part they want.

Each guide lists what its model type can and cannot represent. Read that list against
the model you are asked for. If it does not fit, or the connector does not offer the
type yet, say so plainly and say what would be lost. The user can build any of the four
in the app itself.

## Recreating a model from a paper

Follow `reference/paper-recreation.md` step by step. In short:

1. Read the whole paper, with its tables, figure of the model structure and any
   supplement, before writing anything.
2. Extract the structure, the settings and every input into a worksheet with the page or
   table of each. List what the paper does not give, and every place where the paper
   contradicts itself.
3. Show the user the gaps and contradictions and ask how to resolve each one. Do not
   resolve them yourself.
4. Create the model with `create_model`. It may be saved unfinished.
5. Fix what the check reports with `change_model`, until it is ready to run or only the
   agreed gaps remain.
6. Run it and compare it with the paper's reported results using `compare_with_paper`.
7. Report: what was built, what matches, what differs and why, what is still missing,
   and where to open it.

## Building a model from a description

Ask for what you need before building: the strategies and which one is the comparator,
the structure (the health states and the moves between them, or the chance events of a
tree), the cycle length and time horizon, the discount rates, and the probabilities,
costs and utilities with their sources. Then proceed as for a paper from step 4. A user who has no value yet
gets a model with that input blank, not a placeholder number.

## Changing a model that exists

1. `get_model` returns the model and its **version**. Read it every time before changing;
   the user may have edited it in the app since you last looked.
2. Send only the changes with `change_model`, with the version you just read. Changes
   are applied all together or not at all.
3. If you are refused because the version moved, the user saved in between. Read the
   model again and apply your change to what is there now. Never repeat an old change
   blindly, and never undo something the user changed unless they ask.
4. Tell the user what you changed, and that a model open in their browser tab will offer
   the new version when they return to it.

## The model in Excel

When the user wants the model in Excel, call `get_excel_link` and give them the link as
it is. The workbook downloads in their own browser, signed in to Hecomatics. It is the
same live-formula workbook as **Analysis menu > Download Excel workbook**. You never
receive the file, so do not offer to read it, attach it or build one yourself.

- The workbook is built from the model as saved when the link is opened. A model with
  errors gives a page that says what is wrong: fix it first with `check_model`.
- A model with a probabilistic analysis set up has a second link, for a macro workbook
  (`.xlsm`) whose probabilistic sheets the user runs in Excel. Give both and say which
  is which.
- Changes made in Excel do not come back to the saved model.

## Getting the numbers right

`reference/conversions.md` has the formulas. The mistakes that matter most:

- **Everything is per cycle.** A transition is the probability of moving during one
  cycle, and a state's cost is the cost of one cycle in it. With monthly cycles a yearly
  cost is divided by 12, and a yearly probability is converted, not divided.
- **Rates are not probabilities.** Convert with the app's own functions inside the input,
  so the working stays visible: `rate_to_prob([Rate], 1)`.
- **Write the derivation, not the result.** When the paper gives a rate, a hazard ratio
  or a yearly figure, enter those as named variables and let a formula derive the input.
  The user can then see and change the original number.
- **Staying is never entered.** The probability of staying in a state is what remains.
  If a paper's row of probabilities does not add up to 1, the app's remainder will differ
  from the paper's printed value; mention it.
- **Utilities are weights** between 0 and 1 per year of life, whatever the cycle length.
- **Discount rates are percentages per year**: enter `3`, not `0.03`.
- **In a decision tree** it is different: discount rates are fractions (`0.03`), every
  time is in years from the start, QALYs in `direct-qaly` mode are QALYs and not
  utilities, and every end point needs a cost record and an outcome record, even when
  the amount is 0. Write a period shorter than a year as a formula, `1/52` for one week,
  not as a rounded decimal, so that periods and the horizon agree exactly. The decision
  tree guide says so in full.
- **In a partitioned survival model** nothing is per cycle. There are no transition
  probabilities: each strategy has an overall survival and a progression-free survival
  curve. Enter a curve as the published parameters of its family, as a table of points,
  or as a formula of another curve; never fit one yourself or read one off a figure
  without saying so. Check which form of the Weibull the paper uses, the time unit of
  its parameters (ask when the paper does not say), and which arm a hazard ratio
  compares with which. Costs are amounts per year: a cost per 21-day cycle is
  `[Cost per cycle] * 365.25 / 21`. A cost that stops or changes after some cycles is a
  schedule called with `[Time]`. A value's source goes in the description of a named
  variable, so enter each cost and utility as a variable. The guide says so in full.
- **In a Semi-Markov model** everything is written as in a Markov cohort model, and a
  value may also depend on time in the current state through `[State time]`. It is 0 in
  the first cycle of a visit to a state and starts again at 0 on every new entry. A
  paper's tunnel states (Sick year 1, Sick year 2, ...) are one health state here: do not
  write them out. A paper that numbers the years in a state from 1 uses
  `[State time] + 1`. A risk by age uses `[Initial age] + [Time]`, and a life table from
  the paper is a table variable with the age as `x`. A one-time cost or QALY belongs to
  entering a state, not to one arrow: check that the state can only be entered the way
  the paper means. The guide says so in full.
- **Variable names** cannot contain `+ - * / ^ ( ) , [ ] < >` or `=`, so no hyphens.
- **Currency.** The app labels amounts CAD. Enter the paper's amounts as reported, never
  converted, write the currency in the model's setting note, and tell the user.

## Reporting back

End with a short report in plain language:

- the name of the model and that it is under **Analysis menu > Open my saved model**,
  with the link the tools returned;
- a table of results per strategy, and the comparison with the paper when there is one,
  each figure marked as matching, close or different;
- every gap, every assumption the user agreed to, and every contradiction found in the
  paper;
- for each difference from the paper, the most likely reason, and whether it is a limit
  of the app (see the guide) or of the paper's reporting.

Say clearly that a recreated model is a reconstruction from a publication for the user
to review, not a validated copy of the authors' model.
