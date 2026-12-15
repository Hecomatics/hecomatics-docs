# Partitioned survival model: format reference

_Generated from the model contracts. Do not edit by hand: run `uv run python scripts/build_model_reference.py`._

## 1. The document

A model is written as one JSON document: the saved analysis file of the app, with every
input address in a readable form. The server translates it to the saved file and back
without changing anything else. The document has an optional `name` (the title shown in
the app) and a `model` object; section 8 lists every field.

A partitioned survival model has three states: progression-free, progressed and dead. It
has no transition probabilities. Each strategy has an overall survival (OS) curve and a
progression-free survival (PFS) curve; the share of people progressed at any time is OS
minus PFS. Costs and utilities are attached to the time spent in each state.

### What this model type represents

- Two to twenty strategies, each with an OS and a PFS curve.
- A curve given as the published parameters of a known family, as a table of survival
  at time points, or as a formula of other curves (a hazard ratio applied to a curve).
- A fixed horizon or a lifetime horizon, calculated at steps of a fixed length.
- A cost per person-year and a utility in each living state, constant or changing with
  time since the start; one-time costs at the start, on progression and on death.
- An optional time-on-treatment curve for costs that stop before progression, a cap on
  survival by general-population mortality, care pathways inside a state, subgroups and
  extra outcomes in natural units.
- One discount rate for costs and one for outcomes.

### What it does not represent

Say so when a model needs one of these; do not force it into this format.

- More than three states, or states other than progression-free, progressed and dead.
  A model with its own states and transition probabilities is a Markov cohort model.
- Transition probabilities of any kind. If the publication reports only transition
  probabilities and no survival curves, it is not a partitioned survival model.
- Fitting a curve to Kaplan-Meier points or patient-level data. The app does that in
  its own screens. Through this interface a curve is entered as published parameters, a
  table of points or a formula. Say so when the publication gives only a figure.
- A curve family that is not in the table of section 4, unless it can be written as a
  formula.
- A currency other than the app's label. Amounts are shown as CAD whatever is entered.
  Enter a publication's amounts as reported, never converted, and say which currency
  they are in in `notes / setting_description`.

## 2. What is filled in for you

Only what carries no meaning is filled in, and each call lists what it filled:

- `format` (`cea-psm-analysis`), `file_version`, `model_id`, `method` and `psm_schema_version`.
- An empty `strategy_notes` entry for a strategy that has none. Its curve sources are
  then reported as missing.
- Two time rows when the document has no `row_ids`, for a model whose curves are not a
  table, and the value 1 of every curve at time zero.
- `0` for the one-time costs the document does not list (`baseline`, `pd.entry_cost`,
  `death.entry_cost`, `upfront`).
- The link from each `[Variable name]` in a formula to the input it names (`references`).

The app's own defaults apply to `accrual_method` (half-cycle), `fixed_grid_mode`
(time-step) and `fixed_step_months` (1) when the document leaves them out, and each call
says so. State the step the publication uses.

Nothing else is guessed. A curve, a recurring cost, a utility or a setting that is left
out stays blank and is reported as missing. Enter the value the publication reports, or
ask the user. Never estimate a value, and never read survival off a figure without
saying so.

## 3. Input addresses

An address is a group followed by ids, separated by ` / ` (space, slash, space). The ids
are the ids of the document's own strategies and time rows. The four settings keep their
dotted names. The table is the input catalog of the example in section 7:

| Address in the example | Name in the app | Unit | Enter it? | Allowed |
| --- | --- | --- | --- | --- |
| `settings.horizon` | Analysis time horizon | years | yes | A number of years, 0 or more. |
| `settings.cost_rate` | Cost discount rate | % per year | yes | A percentage per year, 0 or more: enter 1.5 for 1.5%. |
| `settings.outcome_rate` | Outcome discount rate | % per year | yes | A percentage per year, 0 or more: enter 1.5 for 1.5%. |
| `settings.wtp` | Willingness to pay | CAD/QALY | optional | A number of 0 or more, in currency per QALY. |
| `time / row-1` | Time — row 1 | years | only for a table of points | A number of years, 0 or more. |
| `support / standard / os` | Standard care → OS evidence supported through | years | yes | A number of years, 0 or more. |
| `support / standard / pfs` | Standard care → PFS evidence supported through | years | yes | A number of years, 0 or more. |
| `survival / standard / row-1 / os` | Standard care → OS → row 1 | probability | no, always 1 |  |
| `survival / standard / row-1 / pfs` | Standard care → PFS → row 1 | probability | no, always 1 |  |
| `survival / standard / row-2 / os` | Standard care → OS → row 2 | probability | only for a table of points | A share from 0 to 1, or a formula. |
| `survival / standard / row-2 / pfs` | Standard care → PFS → row 2 | probability | only for a table of points | A share from 0 to 1, or a formula. |
| `reward / standard / baseline` | Standard care → Progression-free one-time cost | CAD/person | optional, 0 when left out | A number in the model's currency, or a formula. A recurring cost is an amount per person-year. A negative cost also needs strategy_notes > rewards > <field> > negative_value_explanation. |
| `reward / standard / pf.utility` | Standard care → Progression-free utility | dimensionless | yes | A number of at most 1 (1 is full health, 0 is dead), or a formula. |
| `reward / standard / pd.utility` | Standard care → Progressed-disease utility | dimensionless | yes | A number of at most 1 (1 is full health, 0 is dead), or a formula. |
| `reward / standard / pf.cost` | Standard care → Progression-free cost | CAD/person-year | yes | A number in the model's currency, or a formula. A recurring cost is an amount per person-year. A negative cost also needs strategy_notes > rewards > <field> > negative_value_explanation. |
| `reward / standard / pd.cost` | Standard care → Progressed-disease cost | CAD/person-year | yes | A number in the model's currency, or a formula. A recurring cost is an amount per person-year. A negative cost also needs strategy_notes > rewards > <field> > negative_value_explanation. |
| `reward / standard / pd.entry_cost` | Standard care → Progressed-disease one-time cost | CAD/entry | optional, 0 when left out | A number in the model's currency, or a formula. A recurring cost is an amount per person-year. A negative cost also needs strategy_notes > rewards > <field> > negative_value_explanation. |
| `reward / standard / death.entry_cost` | Standard care → Dead one-time cost | CAD/death | optional, 0 when left out | A number in the model's currency, or a formula. A recurring cost is an amount per person-year. A negative cost also needs strategy_notes > rewards > <field> > negative_value_explanation. |
| `reward / standard / baseline_qaly` | Standard care → Progression-free one-time QALYs | QALY/person | optional | A number of QALYs, or a formula. |
| `reward / standard / pd.entry_qaly` | Standard care → Progressed-disease one-time QALYs | QALY/entry | optional | A number of QALYs, or a formula. |
| `reward / standard / death.entry_qaly` | Standard care → Dead one-time QALYs | QALY/death | optional | A number of QALYs, or a formula. |
| `reward / standard / upfront` | Standard care → Strategy upfront cost | CAD/person at time zero | optional, 0 when left out | A number in the model's currency, or a formula. A recurring cost is an amount per person-year. A negative cost also needs strategy_notes > rewards > <field> > negative_value_explanation. |

Recurring costs are amounts per person-year, whatever the step of the model: a cost of
1,000 per 21-day cycle is `1000 * 365.25 / 21` a year. Write it as that formula.

Further address forms, for models that use those parts:

| Address | Meaning |
| --- | --- |
| `survival / <strategy> / <row> / os` | Overall survival at a time row of a table; pfs for progression-free survival. |
| `time / <row>` | The time of a row of the table, in years. |
| `survival / <strategy> / <row> / tot` | Share still on treatment, when strategy_notes gives the strategy a tot entry. |
| `reward / <strategy> / pd.entry_qaly` | One-time QALYs on progression; also baseline_qaly and death.entry_qaly. |
| `reward / <strategy> / pf.natural_rate:<outcome id>` | Amount of a natural-unit outcome per year in a state. |
| `tree / <strategy> / <state> / <branch id> / tree_probability` | Probability of one branch of a care pathway inside a state (state_trees). |
| `<cost address> / (part) / <part id>` | One part of a cost that cost_allocations splits into parts. |

## 4. Survival curves

Each strategy needs an OS and a PFS curve. There are two ways to give one.

**As a function variable.** Add a `custom` variable with `mode` `function` to
`variables`, and a `curve_sources` entry with `mode` `formula` and the variable's id.
Set `fixed_grid_mode` to `time-step`. The variable's `data` says what kind it is:

- `function_method` `published`: the parameters a publication reports, in
  `data / published` with `family`, `form`, `time_unit` and `parameters`. The parameters
  stay in the publication's own time unit (years, months, weeks, days); the app converts. For a time unit
  the list does not have, such as a 21-day cycle, use a formula instead.
- `function_method` `manual`: a table of `points` (`x` in years, `y` the survival),
  starting with `x` 0 and `y` 1.
- `function_method` `formula`: a formula in the variable's `source`, in which `x` is the
  time in years. A hazard ratio applied to another curve is
  `[Standard care OS curve](x) ^ [Hazard ratio for OS]`. A curve reported per 21-day
  cycle is `exp(-[Lambda] * (x * 365.25 / 21) ^ [Gamma])`.

| family | form | Survival | Parameters |
| --- | --- | --- | --- |
| `exponential` | `flexsurv` | S(t) = exp(−rate × t) | `rate` |
| `weibull` | `flexsurv` | S(t) = exp(−(t / scale)^shape) | `shape`, `scale` |
| `weibull` | `ph` | S(t) = exp(−λ × t^γ) Proportional hazards form, as in Stata and NICE DSU TSD 14. | `lambda`, `gamma` |
| `gompertz` | `flexsurv` | S(t) = exp(−(rate / shape) × (exp(shape × t) − 1)) With shape = 0 this is the exponential, S(t) = exp(−rate × t). | `shape`, `rate` |
| `lognormal` | `flexsurv` | S(t) = 1 − Φ((ln t − mu) / sigma) Φ is the standard normal distribution function. | `mu`, `sigma` |
| `loglogistic` | `flexsurv` | S(t) = 1 / (1 + (t / scale)^shape) | `shape`, `scale` |
| `gamma` | `flexsurv` | S(t) = 1 − P(shape, t / scale) P(a, z) is the regularized lower incomplete gamma function. | `shape`, `scale` |
| `gengamma` | `flexsurv` | w = (ln t − mu) / sigma; S(t) = 1 − P(1/q², exp(q × w) / q²) if q > 0, P(1/q², exp(q × w) / q²) if q < 0, 1 − Φ(w) if q = 0 Prentice's form, as in flexsurv. P(a, z) is the regularized lower incomplete gamma function. Φ is the standard normal distribution function. | `mu`, `sigma`, `q` |

Check which way round a publication writes its parameters before entering them: the two
Weibull forms hold different numbers for the same curve. Check also which arm a hazard
ratio compares with which; `S(t) ^ HR` applies a hazard ratio of the new arm versus the
arm of the curve.

**As a table.** List the time rows in `row_ids`, give each row's time in years in
`time / <row>` (the first is 0), set `fixed_grid_mode` to `supplied`, and enter
`survival / <strategy> / <row> / os` and `... / pfs` for every row after the first. No
`curve_sources` entry is needed. The model then calculates at exactly those times.

For every curve, `support / <strategy> / <endpoint>` is the number of years the evidence
covers (the follow-up), and `strategy_notes` holds its `source`. When the horizon is
longer than the support, `projection_explanation` says why the curve may be used beyond
it. PFS may not exceed OS at any time.

## 5. Values, variables and formulas

- Every value in `raw` is text holding a plain number: `"0.75"`, `"2000"`. No thousands
  separators, units or percent signs. A JSON number is accepted and stored as the same
  text.
- Discount rates are percentages: `"1.5"` means 1.5% per year. The horizon is in years.
- A value belongs in `variables` as a `custom` variable with `mode` `literal`, the number
  in `source` and its source in `description`. Refer to it as `[Variable name]`.
- A formula may be written directly as an input's value, for example
  `"[Cost per cycle] * 365.25 / 21"`. It is stored as a `binding` in `variables` with the
  input's address as its `id`; a document read back shows it there.
- A value that changes over time is a function variable called with the built-in
  `[Time]` (years since the start): `"[Cost of new treatment]([Time])"`. A `manual`
  function with `interpolation` `step` and `hold_last` true is a schedule: each amount
  holds from its `x` until the next.
- Names are matched without regard to upper and lower case and must be unique.
- Care pathways inside a state, subgroups, cost categories and parts, a time-on-treatment
  curve and the sensitivity settings use the contracts in section 8. The bundled examples
  show each of them in use.

Formula functions:

| Function | Meaning | Example |
| --- | --- | --- |
| `exp(value)` | e raised to the power of the value. | `exp(1)` |
| `log(value)` | Natural logarithm (base e); the same as ln. | `log(2)` |
| `ln(value)` | Natural logarithm (base e). | `ln(2)` |
| `sqrt(value)` | Square root. | `sqrt(4)` |
| `sum(vector)` | Adds the values of a vector. | `sum([Vector])` |
| `mean(vector)` | The average of the values of a vector. | `mean([Vector])` |
| `at(vector, position)` | The value at a position in a vector, counting from 1. | `at([Vector], 1)` |
| `min(a, b, …) or min(vector)` | The smallest of two or more numbers, or of a vector’s values. | `min(3, 5)` |
| `max(a, b, …) or max(vector)` | The largest of two or more numbers, or of a vector’s values. | `max(3, 5)` |
| `abs(value)` | The value without its sign. | `abs(-2)` |
| `round(value) or round(value, digits)` | Rounds to whole numbers, or to the given decimal places (negative digits round to tens, hundreds, …); halves round away from zero, as in Excel. | `round(2.345, 2)` |
| `floor(value)` | Rounds down to the whole number at or below. | `floor(2.7)` |
| `ceiling(value)` | Rounds up to the whole number at or above. | `ceiling(2.1)` |
| `if(condition, value if true, value if false)` | Chooses between two values with one comparison: <, <=, >, >=, = (equal) or <> (not equal). Only the chosen value is calculated. | `if([Time] < 5, 100, 0)` |
| `rate_to_prob(rate, time)` | Probability of an event within the time, from a constant rate per the same time unit: 1 − exp(−rate × time). | `rate_to_prob(0.1, 1)` |
| `prob_to_rate(probability, time)` | Constant rate, per the time’s unit, from a probability over the time: −ln(1 − probability) ÷ time. | `prob_to_rate(0.2, 1)` |
| `rescale_prob(probability, from time, to time)` | Converts a probability over one time to another, at a constant rate: 1 − (1 − probability)^(to time ÷ from time). | `rescale_prob(0.2, 1, 0.5)` |
| `apply_hr(probability, hazard ratio)` | Applies a hazard ratio to a probability: 1 − (1 − probability)^hazard ratio. | `apply_hr(0.2, 0.5)` |
| `odds_to_prob(odds)` | Probability from odds: odds ÷ (1 + odds). | `odds_to_prob(1)` |
| `surv_exponential(time, rate)` | Exponential survival at the time: exp(−rate × time). | `surv_exponential([Time], 0.1)` |
| `surv_weibull(time, shape, scale)` | Weibull survival at the time: exp(−(time ÷ scale)^shape). | `surv_weibull([Time], 1.2, 8)` |
| `surv_gompertz(time, shape, rate)` | Gompertz survival at the time: exp(−(rate ÷ shape)(exp(shape × time) − 1)). | `surv_gompertz([Time], 0.05, 0.1)` |
| `surv_lognormal(time, mu, sigma)` | Log-normal survival at the time: 1 − Φ((ln time − mu) ÷ sigma). | `surv_lognormal([Time], 2, 0.8)` |
| `surv_loglogistic(time, shape, scale)` | Log-logistic survival at the time: 1 ÷ (1 + (time ÷ scale)^shape). | `surv_loglogistic([Time], 1.5, 6)` |
| `surv_gamma(time, shape, scale)` | Gamma survival at the time: the regularised upper incomplete gamma at time ÷ scale. | `surv_gamma([Time], 2, 3)` |
| `surv_gengamma(time, mu, sigma, q)` | Generalised gamma survival at the time (Prentice's parameterisation, as in flexsurv). | `surv_gengamma([Time], 2, 0.8, 0.5)` |

## 6. Source notes, messages and the comparison with a publication

Every value that is entered says where it comes from:

- for a curve, in `strategy_notes / <strategy> / os` or `pfs` / `source`;
- for any other value, in the `description` of a custom variable. This model type has
  no note on a typed number, so enter each cost and utility as a named variable and
  refer to it. A typed number other than 0 is reported as a warning
  (`source_note_missing`); it does not stop a run.

Each message has a `severity` (error, warning or info), a `code`, the `address` it is
about, the plain `message` the app shows, what is `allowed` there, and a `hint` on how to
fix it. A model runs when it has no errors. The warning `positive_survival_at_horizon`
only says that people are still alive at the horizon; it is expected when the publication
uses that horizon.

The comparison takes the totals a publication reports for each strategy (cost, QALYs, life
years) and for pairs of strategies (incremental cost, QALYs, life years and the ICER), and
returns the model's figure beside each one with the difference. A figure `matches` within
1 percent of the reported one, is `close` within 5 percent, and `differs`
otherwise. The comparison reports only; it changes nothing in the model.

## 7. A complete small document

Every value below is fictional.

```json
{
  "name": "Two curves example",
  "model": {
    "strategies": [
      {
        "id": "standard",
        "name": "Standard care"
      },
      {
        "id": "new",
        "name": "New treatment"
      }
    ],
    "comparator": {
      "strategy_id": "standard"
    },
    "input_origin": "illustrative",
    "notes": {
      "price_year": "2026",
      "target_population_description": "Fictional adults with advanced disease.",
      "setting_description": "Fictional example, not clinical evidence."
    },
    "strategy_notes": [
      {
        "strategy_id": "standard",
        "os": {
          "source": "Fictional. In a real model: the table and page that report the parameters.",
          "projection_explanation": "Fictional: the published curve is used beyond the two years of follow-up."
        },
        "pfs": {
          "source": "Fictional. In a real model: the table and page that report the parameters.",
          "projection_explanation": "Fictional: the published curve is used beyond the two years of follow-up."
        }
      },
      {
        "strategy_id": "new",
        "os": {
          "source": "Fictional. In a real model: the table and page that report the parameters.",
          "projection_explanation": "Fictional: the published curve is used beyond the two years of follow-up."
        },
        "pfs": {
          "source": "Fictional. In a real model: the table and page that report the parameters.",
          "projection_explanation": "Fictional: the published curve is used beyond the two years of follow-up."
        }
      }
    ],
    "curve_sources": [
      {
        "strategy_id": "standard",
        "endpoint": "os",
        "mode": "formula",
        "variable_id": "standard-os"
      },
      {
        "strategy_id": "standard",
        "endpoint": "pfs",
        "mode": "formula",
        "variable_id": "standard-pfs"
      },
      {
        "strategy_id": "new",
        "endpoint": "os",
        "mode": "formula",
        "variable_id": "new-os"
      },
      {
        "strategy_id": "new",
        "endpoint": "pfs",
        "mode": "formula",
        "variable_id": "new-pfs"
      }
    ],
    "variables": [
      {
        "kind": "custom",
        "id": "standard-os",
        "name": "Standard care OS curve",
        "mode": "function",
        "source": "",
        "unit": "probability",
        "description": "Fictional. In a real model: the table and page that report the parameters.",
        "data": {
          "function_method": "published",
          "published": {
            "family": "weibull",
            "form": "ph",
            "time_unit": "months",
            "parameters": {
              "lambda": "0.01",
              "gamma": "1.3"
            }
          }
        }
      },
      {
        "kind": "custom",
        "id": "standard-pfs",
        "name": "Standard care PFS curve",
        "mode": "function",
        "source": "",
        "unit": "probability",
        "description": "Fictional. In a real model: the table and page that report the parameters.",
        "data": {
          "function_method": "published",
          "published": {
            "family": "weibull",
            "form": "ph",
            "time_unit": "months",
            "parameters": {
              "lambda": "0.05",
              "gamma": "1.1"
            }
          }
        }
      },
      {
        "kind": "custom",
        "id": "hr-os",
        "name": "Hazard ratio for OS",
        "mode": "literal",
        "source": "0.75",
        "unit": "ratio",
        "description": "Fictional. In a real model: the table and page of the publication."
      },
      {
        "kind": "custom",
        "id": "hr-pfs",
        "name": "Hazard ratio for PFS",
        "mode": "literal",
        "source": "0.6",
        "unit": "ratio",
        "description": "Fictional. In a real model: the table and page of the publication."
      },
      {
        "kind": "custom",
        "id": "new-os",
        "name": "New treatment OS curve",
        "mode": "function",
        "source": "[Standard care OS curve](x) ^ [Hazard ratio for OS]",
        "unit": "probability",
        "description": "Proportional hazards: the standard care curve to the power of the hazard ratio.",
        "data": {
          "function_method": "formula"
        }
      },
      {
        "kind": "custom",
        "id": "new-pfs",
        "name": "New treatment PFS curve",
        "mode": "function",
        "source": "[Standard care PFS curve](x) ^ [Hazard ratio for PFS]",
        "unit": "probability",
        "description": "Proportional hazards: the standard care curve to the power of the hazard ratio.",
        "data": {
          "function_method": "formula"
        }
      },
      {
        "kind": "custom",
        "id": "utility-pf",
        "name": "Utility before progression",
        "mode": "literal",
        "source": "0.8",
        "unit": "dimensionless",
        "description": "Fictional. In a real model: the table and page of the publication."
      },
      {
        "kind": "custom",
        "id": "utility-pd",
        "name": "Utility after progression",
        "mode": "literal",
        "source": "0.6",
        "unit": "dimensionless",
        "description": "Fictional. In a real model: the table and page of the publication."
      },
      {
        "kind": "custom",
        "id": "cost-pd",
        "name": "Cost after progression",
        "mode": "literal",
        "source": "12000",
        "unit": "CAD/person-year",
        "description": "Fictional. In a real model: the table and page of the publication."
      },
      {
        "kind": "custom",
        "id": "cost-standard",
        "name": "Cost of standard care",
        "mode": "literal",
        "source": "6000",
        "unit": "CAD/person-year",
        "description": "Fictional. In a real model: the table and page of the publication."
      },
      {
        "kind": "custom",
        "id": "cost-new",
        "name": "Cost of new treatment",
        "mode": "function",
        "source": "",
        "unit": "CAD/person-year",
        "description": "Fictional: 60,000 a year for the first two years, then 6,000 a year.",
        "data": {
          "function_method": "manual",
          "interpolation": "step",
          "hold_last": true,
          "points": [
            {
              "x": "0",
              "y": "60000"
            },
            {
              "x": "2",
              "y": "6000"
            }
          ]
        }
      }
    ],
    "raw": {
      "settings.horizon": "10",
      "settings.cost_rate": "1.5",
      "settings.outcome_rate": "1.5",
      "settings.wtp": "50000",
      "support / standard / os": "2",
      "support / standard / pfs": "2",
      "support / new / os": "2",
      "support / new / pfs": "2",
      "reward / standard / pf.utility": "[Utility before progression]",
      "reward / standard / pd.utility": "[Utility after progression]",
      "reward / standard / pf.cost": "[Cost of standard care]",
      "reward / standard / pd.cost": "[Cost after progression]",
      "reward / new / pf.utility": "[Utility before progression]",
      "reward / new / pd.utility": "[Utility after progression]",
      "reward / new / pf.cost": "[Cost of new treatment]([Time])",
      "reward / new / pd.cost": "[Cost after progression]"
    }
  }
}
```

## 8. Fields

The model object is `PsmDraft`. A type that is a name refers to the contract of that
name below.

### PsmDraft

| Field | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `strategies` | list of Strategy | yes |  | At least 2 entries, at most 20 entries |
| `comparator` | Comparator | yes |  |  |
| `state_trees` | object: key to StateRewardTree |  |  |  |
| `tree_notes` | object: key to PsmTreeNotes |  |  |  |
| `fixed_grid_mode` | one of `supplied`, `time-step` |  |  | time-step: the model calculates at steps of fixed_step_months, for curves entered as functions. supplied: it calculates at the time rows of a table. |
| `fixed_step_months` | text |  |  | The step in months, as text. A 21-day cycle is 21 / 365.25 * 12 = 0.6899 months. (at most 100 characters) |
| `horizon_mode` | one of `fixed`, `lifetime` |  |  | fixed, or lifetime: run until lifetime_threshold_percent remain alive. |
| `lifetime_step_months` | text |  |  | At most 100 characters |
| `lifetime_threshold_percent` | text |  |  | At most 100 characters |
| `initial_age` | text |  |  | Initial cohort age in years; defaults to zero when omitted. (at most 100 characters) |
| `apply_mortality_cap` | true or false |  |  | true keeps survival at or below that of the general population of the same age. |
| `mortality_cap_sex` | one of `both`, `male`, `female` |  |  |  |
| `model_id` | always `partitioned-survival` | yes |  |  |
| `psm_schema_version` | PsmVersion | yes |  |  |
| `method` | PsmMethod | yes |  |  |
| `accrual_method` | PsmAccrualMethod |  |  | half-cycle-discounted-endpoints averages the start and end of each step (a half-cycle correction); end-of-interval counts at the end of each step; exact-integration integrates straight lines between the time points. |
| `row_ids` | list of text | yes |  | The ids of the time rows of a table of survival points; left out otherwise. (at least 2 entries, at most 1000 entries) |
| `strategy_notes` | list of PsmStrategyNotes | yes |  | One per strategy: where its OS and PFS curves come from. (at least 2 entries, at most 20 entries) |
| `raw` | object: key to text | yes |  | The entered values, by input address (section 3). |
| `variables` | list of VariableDefinition |  |  | At most 50000 entries |
| `notes` | PsmNotes |  |  |  |
| `input_origin` | one of `user`, `illustrative`, `mixed` |  | `"user"` |  |
| `review_ids` | list of text |  |  |  |
| `curve_sources` | list of PsmCurveSource |  |  | One per strategy and endpoint whose curve is a function variable. (at most 40 entries) |
| `sensitivity` | SensitivitySettings, or null |  |  |  |
| `additional_willingness_to_pay` | list of number |  |  | At most 8 entries |
| `natural_outcomes` | list of NaturalOutcomeDefinition |  |  | At most 4 entries |
| `subgroups` | list of Subgroup |  |  | At most 8 entries |
| `cost_categories` | list of CostCategory |  |  | At most 10 entries |
| `cost_allocations` | object: key to CostAllocation |  |  |  |
| `part_notes` | object: key to PsmRewardNotes |  |  |  |

### Strategy

| Field | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `id` | text | yes |  |  |
| `name` | text | yes |  |  |

### Comparator

| Field | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `strategy_id` | text | yes |  |  |

### PsmStrategyNotes

| Field | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `strategy_id` | text | yes |  |  |
| `os` | PsmProvenance |  |  |  |
| `pfs` | PsmProvenance |  |  |  |
| `tot` | PsmProvenance, or null |  |  |  |
| `rewards` | object: key to PsmRewardNotes |  |  |  |

### PsmProvenance

| Field | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `source` | text |  |  | Where the curve comes from: the table, figure or page. Required. |
| `projection_explanation` | text |  |  | Why the curve may be used beyond `support / <strategy> / <endpoint>` years. Required when the horizon is longer than that. |

### PsmCurveSource

| Field | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `strategy_id` | text | yes |  |  |
| `endpoint` | one of `os`, `pfs`, `tot` | yes |  |  |
| `mode` | one of `table`, `formula`, `fit` |  | `"table"` | formula, for a curve that is a function variable. fit belongs to the app. |
| `variable_id` | text, or null |  |  | The id of the function variable that is the curve. |
| `data` | list of SurvivalFitPoint |  |  | Used by the app's curve fitting; leave out. (at most 1000 entries) |
| `fits` | list of SurvivalFit |  |  | Used by the app's curve fitting; leave out. (at most 7 entries) |
| `selected_family` | DistributionFamily, or null |  |  |  |

### CustomVariable

| Field | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `kind` | always `custom` |  | `"custom"` |  |
| `id` | text | yes |  |  |
| `name` | text |  |  | At most 500 characters |
| `mode` | VariableMode |  | `"literal"` |  |
| `source` | text |  |  | At most 16384 characters |
| `unit` | text |  |  | At most 200 characters |
| `description` | text |  |  | At most 4000 characters |
| `references` | object: key to text |  |  |  |
| `lookup` | LookupTable, or null |  |  |  |
| `data` | VariableData, or null |  |  |  |
| `uncertainty` | VariableUncertainty, or null |  |  |  |
| `by_subgroup` | list of SubgroupVersion |  |  | At most 8 entries |

### VariableData

| Field | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `function_method` | one of `formula`, `import`, `manual`, `fit`, `patient_fit`, `published` |  | `"formula"` | published: parameters of a known family. manual: a table of points. formula: the formula in the variable's source, with x as the time in years. |
| `vector_method` | one of `manual`, `import` |  | `"manual"` |  |
| `values` | list of text |  |  | At most 10000 entries |
| `filename` | text |  |  | At most 500 characters |
| `points` | list of FunctionPoint |  |  | For manual: x in years and y, as text, in increasing x. (at most 10000 entries) |
| `interpolation` | one of `linear`, `step` |  | `"linear"` | linear between points, or step: each y holds until the next x. |
| `hold_last` | true or false |  |  | true keeps the last y after the last x. |
| `fitting_points` | list of SurvivalFitPoint |  |  | At most 1000 entries |
| `patient_points` | list of PatientFitPoint |  |  | At most 10000 entries |
| `selected_fit` | SurvivalFit, or null |  |  |  |
| `published` | PublishedSurvival, or null |  |  |  |
| `sample_parameters` | true or false |  |  |  |
| `function_source` | text |  |  | At most 16384 characters |
| `number_formula` | true or false |  | `false` |  |
| `number_source` | text |  |  | At most 16384 characters |

### PublishedSurvival

| Field | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `family` | DistributionFamily |  | `"weibull"` |  |
| `form` | ParameterForm |  | `"flexsurv"` |  |
| `time_unit` | SurvivalTimeUnit |  | `"years"` |  |
| `parameters` | object: key to text |  |  |  |
| `standard_errors` | object: key to text |  |  |  |
| `correlations` | object: key to text |  |  |  |

### FunctionPoint

| Field | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `x` | text |  |  | At most 200 characters |
| `y` | text |  |  | At most 200 characters |

### FormulaBinding

| Field | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `kind` | always `binding` |  | `"binding"` |  |
| `id` | text | yes |  |  |
| `source` | text | yes |  | At most 16384 characters |
| `references` | object: key to text |  |  |  |

### PsmNotes

| Field | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `currency` | text |  | `"CAD"` |  |
| `jurisdiction` | text |  | `"CA"` |  |
| `price_year` | text |  |  | A whole year such as 2022, and nothing else. Leave out when unknown. |
| `perspective` | text |  | `"publicly-funded-health-care-payer"` | The only value the app has. Describe another one in perspective_description. |
| `perspective_description` | text, or null |  |  |  |
| `target_population_description` | text, or null |  |  |  |
| `setting_description` | text, or null |  |  | The setting and the source of the model. Say here which currency the amounts are in. |

Further contracts, in alphabetical order.

### Correlation

| Field | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `first` | text |  |  | At most 200 characters |
| `second` | text |  |  | At most 200 characters |
| `value` | _Text |  |  |  |

### CostAllocation

| Field | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `category_id` | text, or null |  |  |  |
| `parts` | list of CostPart, or null |  |  |  |

### CostCategory

| Field | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `id` | text | yes |  |  |
| `name` | text | yes |  | At most 120 characters |

### CostPart

| Field | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `id` | text | yes |  |  |
| `name` | text | yes |  | At most 120 characters |
| `category_id` | text, or null |  |  |  |
| `applies` | always `treatment`, or null |  |  |  |

### DirichletGroup

| Field | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `id` | text | yes |  |  |
| `name` | _Text |  |  |  |
| `members` | list of DirichletMember |  |  | At most 50 entries |
| `total` | _Text |  |  |  |

### DirichletMember

| Field | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `variable_id` | _Text |  |  |  |
| `count` | _Text |  |  |  |

### DistributionFamily

One of `exponential`, `weibull`, `gompertz`, `lognormal`, `loglogistic`, `gamma`, `gengamma`.

### EvppiGroup

| Field | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `id` | text | yes |  |  |
| `name` | _Text |  |  |  |
| `members` | list of _Text |  |  | At most 50 entries |

### ExponentialSurvival

| Field | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `family` | always `exponential` |  | `"exponential"` |  |
| `rate` | number | yes |  | Above 0 |

### FittingMethod

One of `probability-least-squares-v1`, `patient-mle-v1`.

### GammaSurvival

| Field | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `family` | always `gamma` |  | `"gamma"` |  |
| `shape` | number | yes |  | Above 0 |
| `scale` | number | yes |  | Above 0 |

### GeneralizedGammaSurvival

| Field | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `family` | always `gengamma` |  | `"gengamma"` |  |
| `mu` | number | yes |  |  |
| `sigma` | number | yes |  | Above 0 |
| `q` | number | yes |  |  |

### GompertzSurvival

| Field | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `family` | always `gompertz` |  | `"gompertz"` |  |
| `shape` | number | yes |  |  |
| `rate` | number | yes |  | Above 0 |

### LoglogisticSurvival

| Field | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `family` | always `loglogistic` |  | `"loglogistic"` |  |
| `shape` | number | yes |  | Above 0 |
| `scale` | number | yes |  | Above 0 |

### LognormalSurvival

| Field | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `family` | always `lognormal` |  | `"lognormal"` |  |
| `mu` | number | yes |  |  |
| `sigma` | number | yes |  | Above 0 |

### LookupPoint

| Field | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `x` | number | yes |  |  |
| `y` | number | yes |  |  |

### LookupTable

| Field | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `points` | list of LookupPoint |  |  | At most 10000 entries |
| `interpolation` | one of `linear`, `step` |  | `"linear"` |  |
| `x_label` | text |  | `"x"` | At most 200 characters |
| `y_label` | text |  | `"value"` | At most 200 characters |
| `filename` | text |  |  | At most 500 characters |

### NaturalDirection

One of `fewer`, `more`.

### NaturalMeasure

One of `entered`, `entries`, `time`, `reached`.

### NaturalOutcomeDefinition

| Field | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `outcome_id` | text | yes |  |  |
| `label` | text | yes |  |  |
| `unit` | text |  | `"events"` |  |
| `direction` | NaturalDirection, or null |  |  |  |
| `measure` | NaturalMeasure |  | `"entered"` |  |
| `targets` | list of text |  |  | At most 500 entries |

### ParameterForm

One of `flexsurv`, `ph`.

### ParameterType

One of `probability`, `utility`, `cost`, `relative-effect`, `rate`, `other`.

### PatientFitPoint

| Field | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `time` | text |  |  | At most 200 characters |
| `event` | text |  |  | At most 200 characters |

### PsmAccrualMethod

One of `exact-integration`, `half-cycle-discounted-endpoints`, `end-of-interval`.

### PsmMethod

One of `linear-occupancy-linear-rewards-entry-costs-effective-annual-v1`, `linear-occupancy-effective-annual-v1`, `linear-occupancy-linear-rewards-effective-annual-v1`.

### PsmRewardNotes

| Field | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `negative_value_explanation` | text |  |  |  |
| `applicability_explanation` | text |  |  |  |

### PsmTreeNotes

| Field | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `description` | text |  |  |  |
| `negative_value_explanation` | text |  |  |  |

### PsmVersion

One of `1.0`, `1.1`, `1.2`, `1.3`, `1.4`, `1.5`, `1.6`, `1.7`, `1.8`, `1.9`, `2.0`, `2.1`, `2.2`, `2.3`, `2.4`, `2.5`, `2.6`, `2.7`, `2.8`, `2.9`.

### PublishedParameter

One of `rate`, `shape`, `scale`, `mu`, `sigma`, `q`, `lambda`, `gamma`.

### Scenario

| Field | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `id` | text | yes |  |  |
| `name` | _Text |  |  |  |
| `justification` | text |  |  | At most 4000 characters |
| `overrides` | list of ScenarioOverride |  |  | At most 50 entries |

### ScenarioOverride

| Field | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `kind` | one of `variable`, `setting` |  | `"variable"` |  |
| `target` | _Text |  |  |  |
| `value` | text |  |  | At most 16384 characters |
| `replacement` | _Text |  |  |  |

### SensitivitySettings

| Field | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `seed` | _Text |  |  |  |
| `replications` | _Text |  | `"5000"` |  |
| `wtp_from` | _Text |  | `"0"` |  |
| `wtp_to` | _Text |  | `"200000"` |  |
| `wtp_step` | _Text |  | `"1000"` |  |
| `groups` | list of DirichletGroup |  |  | At most 50 entries |
| `scenarios` | list of Scenario |  |  | At most 20 entries |
| `annual_population` | _Text |  |  |  |
| `decision_lifetime_years` | _Text |  |  |  |
| `voi_discount_rate` | _Text |  |  |  |
| `correlations` | list of Correlation |  |  | At most 100 entries |
| `evppi_groups` | list of EvppiGroup |  |  | At most 20 entries |
| `scenarios_probabilistic` | true or false |  |  |  |
| `thresholds` | list of Threshold |  |  | At most 20 entries |
| `two_way` | TwoWay, or null |  |  |  |

### StateRewardTree

| Field | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `root_id` | text | yes |  |  |
| `nodes` | list of StateTreeNode | yes |  | At least 3 entries, at most 500 entries |
| `branches` | list of StateTreeBranch | yes |  | At least 2 entries, at most 499 entries |

### StateTreeBranch

| Field | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `id` | text | yes |  |  |
| `name` | text | yes |  | At most 120 characters |
| `source` | text | yes |  |  |
| `target` | text | yes |  |  |

### StateTreeNode

| Field | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `id` | text | yes |  |  |
| `name` | text | yes |  | At most 120 characters |
| `kind` | one of `chance`, `terminal` | yes |  |  |

### Subgroup

| Field | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `id` | text | yes |  |  |
| `name` | _Text |  |  |  |
| `prevalence` | _Text |  |  |  |
| `justification` | text |  |  | At most 4000 characters |
| `overrides` | list of ScenarioOverride |  |  | At most 50 entries |

### SubgroupVersion

| Field | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `subgroup_id` | text | yes |  |  |
| `mode` | VariableMode |  | `"literal"` |  |
| `source` | text |  |  | At most 16384 characters |
| `references` | object: key to text |  |  |  |
| `lookup` | LookupTable, or null |  |  |  |
| `data` | VariableData, or null |  |  |  |
| `uncertainty` | VariableUncertainty, or null |  |  |  |

### SurvivalDistribution

Exponentialsurvival or weibullsurvival or gompertzsurvival or lognormalsurvival or loglogisticsurvival or gammasurvival or generalizedgammasurvival.

### SurvivalFit

| Field | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `family` | DistributionFamily | yes |  |  |
| `status` | one of `converged`, `failed` | yes |  |  |
| `distribution` | SurvivalDistribution, or null |  |  |  |
| `rmse` | number, or null |  |  |  |
| `log_likelihood` | number, or null |  |  |  |
| `aic` | number, or null |  |  |  |
| `bic` | number, or null |  |  |  |
| `n_records` | whole number, or null |  |  |  |
| `n_events` | whole number, or null |  |  |  |
| `message` | text |  |  | At most 2000 characters |
| `warnings` | list of text |  |  | At most 10 entries |
| `data_fingerprint` | text | yes |  |  |
| `method` | FittingMethod |  | `"probability-least-squares-v1"` |  |

### SurvivalFitPoint

| Field | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `time` | text |  |  | At most 200 characters |
| `probability` | text |  |  | At most 200 characters |

### SurvivalTimeUnit

One of `years`, `months`, `weeks`, `days`.

### Threshold

| Field | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `id` | text | yes |  |  |
| `variable_id` | _Text |  |  |  |
| `low` | _Text |  |  |  |
| `high` | _Text |  |  |  |
| `target` | one of `preferred`, `incremental` |  | `"preferred"` |  |
| `strategy_id` | _Text |  |  |  |

### TwoWay

| Field | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `first` | TwoWayAxis |  |  |  |
| `second` | TwoWayAxis |  |  |  |
| `points` | _Text |  | `"11"` |  |

### TwoWayAxis

| Field | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `variable_id` | _Text |  |  |  |
| `low` | _Text |  |  |  |
| `high` | _Text |  |  |  |

### UncertaintyDistribution

One of `beta`, `gamma`, `log-normal`, `normal`, `one-minus-gamma`.

### UncertaintyEntry

One of `standard-error`, `events`, `interval`, `parameters`.

### VariableDefinition

Formulabinding or customvariable.

### VariableMode

One of `literal`, `formula`, `lookup`, `vector`, `function`.

### VariableUncertainty

| Field | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `parameter_type` | ParameterType, or null |  |  |  |
| `low` | _Text |  |  |  |
| `high` | _Text |  |  |  |
| `distribution` | UncertaintyDistribution, or null |  |  |  |
| `entry` | UncertaintyEntry, or null |  |  |  |
| `standard_error` | _Text |  |  |  |
| `events` | _Text |  |  |  |
| `total` | _Text |  |  |  |
| `interval_low` | _Text |  |  |  |
| `interval_high` | _Text |  |  |  |
| `parameter_1` | _Text |  |  |  |
| `parameter_2` | _Text |  |  |  |

### WeibullSurvival

| Field | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `family` | always `weibull` |  | `"weibull"` |  |
| `shape` | number | yes |  | Above 0 |
| `scale` | number | yes |  | Above 0 |
