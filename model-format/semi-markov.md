# Semi-Markov model: format reference

_Generated from the model contracts. Do not edit by hand: run `uv run python scripts/build_model_reference.py`._

## 1. The document

A model is written as one JSON document: the saved analysis file of the app, with every
input address in a readable form. The server translates it to the saved file and back
without changing anything else. The document has an optional `name` (the title shown in
the app) and a `model` object; section 8 lists every field.

A Semi-Markov model is a Markov cohort model with a second clock. A cohort moves between
health states in cycles of equal length, and a probability, cost or utility of a state
may depend on how long someone has been in that state. The app keeps track of time in
state itself: there are no tunnel states to write out. Everything a Markov cohort model
has is written the same way here.

### What this model type represents

- Two to twenty strategies and two to twenty health states, one of them dead.
- Cycles of one fixed length, in years or months, over a fixed number of cycles or a
  lifetime.
- Values that depend on time since the start, through `[Time]` and `[Cycle]`, on age
  (a starting age plus `[Time]`), and on time in the current state, through
  `[State time]`. A value may use both clocks at once.
- `[State time]` is 0 in the first cycle of a visit to a state, 1 in the second, and so
  on. It starts again at 0 every time the state is entered. Everyone starts the model
  with a State time of 0.
- Costs and utilities per cycle in a state, one-time costs and QALYs on entering a
  state, and a one-time cost per strategy at the start.
- A chance tree of care pathways inside a health state, subgroups of the population and
  extra outcomes in natural units.
- Costs and outcomes counted with a half-cycle correction or at the end of each cycle.

### What it does not represent

Say so when a model needs one of these; do not force it into this format.

- A value that depends on time in a state when no value does: use a Markov cohort
  model, which is simpler and gives the same results.
- A clock that keeps running across states, such as time since a first event that is
  followed by several states. Time in state restarts on every entry.
- A cohort that starts part-way through a stay in a state.
- Models built from survival curves by area under the curve (the app's Partitioned
  survival model), decision trees without states over time, individual-level
  simulation and discrete event simulation.
- More than one dead state, and a cost attached to one particular arrow. A one-time
  cost or QALY belongs to entering a state, from wherever.
- Other within-cycle corrections, such as Simpson's rule.
- A currency other than the app's label. Amounts are shown as CAD whatever is entered.
  Enter a publication's amounts as reported, never converted, and say which currency
  they are in in `notes / setting_description`.

A publication that writes tunnel states (Sick year 1, Sick year 2, ...) describes one
health state here: enter the state once and make its values depend on `[State time]`.

## 2. What is filled in for you

Only what carries no meaning is filled in, and each call lists what it filled:

- `format` (`cea-semi-markov-analysis`), `file_version`, `model_id` and `authoring_version`.
- `state_positions`: where the states sit on the diagram.
- `0` for a transition, starting share, one-time cost or one-time QALY the document does
  not list. A transition that is left out is an arrow that does not exist.
- `recurring_basis` as `per-cycle`, as in every new model in the app.
- The link from each `[Variable name]` in a formula to the input it names (`references`).

The app's own defaults apply to `cycle_unit` (years), `accrual_method` and `horizon_mode`
(fixed) when the document leaves them out, and each call says so.

Nothing else is guessed. A probability on an arrow that exists, a recurring cost, a utility
or a setting that is left out stays blank and is reported as missing. Enter the value the
publication reports, or ask the user. Never estimate a value.

## 3. Input addresses

An address is a group followed by ids, separated by ` / ` (space, slash, space). The ids
are the ids of the document's own strategies and states. The five settings keep their
dotted names. The table is the input catalog of the example in section 7:

| Address in the example | Name in the app | Unit | Enter it? | Allowed |
| --- | --- | --- | --- | --- |
| `settings.cycle_length` | Cycle length | years | yes | A number above 0, in the model's cycle_unit. |
| `settings.cycle_count` | Number of cycles | cycles | yes | A whole number from 1 to 10,000. |
| `settings.cost_rate` | Cost discount rate | % per year | yes | A percentage per year, 0 or more: enter 1.5 for 1.5%. |
| `settings.outcome_rate` | Outcome discount rate | % per year | yes | A percentage per year, 0 or more: enter 1.5 for 1.5%. |
| `settings.wtp` | Willingness to pay | CAD/QALY | optional | A number of 0 or more, in currency per QALY. |
| `settings.horizon` | Calculated horizon | years | no, calculated |  |
| `initial / standard / well` | Standard care → Initial share → Well | proportion | optional, 0 when left out | A share from 0 to 1, or a formula. The shares of one strategy add up to 1. |
| `upfront / standard` | Standard care → Upfront cost | CAD/person | optional, 0 when left out | A number in the model's currency, or a formula. A negative cost also needs input_notes / <address> / negative_value_explanation. |
| `transition / standard / well / well` | Standard care → Well → Well | probability per cycle | no, calculated |  |
| `transition / standard / well / sick` | Standard care → Well → Sick | probability per cycle | optional, 0 when left out | A number from 0 to 1, or a formula. The probabilities of leaving one state must not add up to more than 1; staying is calculated as the remainder. |
| `reward / standard / well / entry_cost` | Standard care → Well → One-time entry cost | CAD/entry | optional, 0 when left out | A number in the model's currency, or a formula. A negative cost also needs input_notes / <address> / negative_value_explanation. |
| `reward / standard / well / entry_qaly` | Standard care → Well → One-time entry QALYs | QALY/entry | optional, 0 when left out | A number of QALYs, or a formula. |
| `reward / standard / well / annual_cost` | Standard care → Well → Cost per cycle | CAD/cycle | yes | A number in the model's currency, or a formula. A negative cost also needs input_notes / <address> / negative_value_explanation. |
| `reward / standard / well / utility` | Standard care → Well → Utility | dimensionless | yes | A number of at most 1 (1 is full health, 0 is dead), or a formula. A negative utility also needs input_notes / <address> / negative_value_explanation. |
| `transition / standard / dead / well` | Standard care → Dead → Well | probability per cycle | no, calculated |  |
| `reward / standard / dead / annual_cost` | Standard care → Dead → Cost per cycle | CAD/cycle | no, calculated |  |
| `reward / standard / dead / utility` | Standard care → Dead → Utility | dimensionless | no, calculated |  |

Values are per cycle, not per year, unless the unit says otherwise: a transition is the
probability of moving during one cycle. The probability of staying in a state is always
calculated as what remains, so it is never entered.

Further address forms, for models that use those parts:

| Address | Meaning |
| --- | --- |
| `tree / <strategy> / <state> / <node id> / tree_cost` | Cost per cycle at a point of a care pathway (state_trees). |
| `tree / <strategy> / <state> / <node id> / tree_utility` | Utility at an end point of a care pathway. |
| `tree / <strategy> / <state> / <branch id> / tree_probability` | Probability of one branch; the last branch of a point is calculated. |
| `reward / <strategy> / <state> / natural_rate:<outcome id>` | Amount of a natural-unit outcome per cycle in a state. |
| `reward / <strategy> / <state> / entry_natural:<outcome id>` | Amount of a natural-unit outcome each time the state is entered. |
| `<cost address> / (part) / <part id>` | One part of a cost that cost_allocations splits into parts. |

## 4. Values, variables and formulas

- Every value in `raw` is text holding a plain number: `"0.15"`, `"2000"`. No thousands
  separators, units or percent signs. A JSON number is accepted and stored as the same
  text.
- Discount rates are percentages: `"1.5"` means 1.5% per year.
- A value used in more than one place belongs in `variables` as a `custom` variable with
  `mode` `literal` and the number in `source`. Refer to it as `[Variable name]`.
- A formula may be written directly as an input's value. It is stored as a `binding` in
  `variables` with the input's address as its `id`; a document read back shows it there.
- **A value by time in state** is a function variable called with `[State time]`:
  `"[Recovery by year in state]([State time])"`. The function is a `custom` variable
  with `mode` `function` and, in `data`, `function_method` `manual`, a list of `points`
  (`x` the time in state, `y` the value), `interpolation` `step` and `hold_last` true.
  With step, each `y` applies from its `x` until the next. Or write a formula of
  `[State time]` directly, for example a Weibull hazard with scale and shape:
  `rate_to_prob((([State time] + 1) * [Scale]) ^ [Shape] - ([State time] * [Scale]) ^ [Shape], 1)`.
- **A value by age or time since the start** uses `[Time]` in the same way. Set
  `initial_age` and use `[Initial age] + [Time]` for the age. A publication's own life
  table is a function variable with `x` the age.
- Names are matched without regard to upper and lower case and must be unique. The
  built-in names are `[Time]`, `[Cycle]`, `[State time]` and `[Initial age]`.
- Lookups, survival functions, care pathways inside a state, subgroups, cost categories
  and the sensitivity settings use the contracts in section 8. The bundled examples show
  each of them in use.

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

## 5. Source notes

Every value that is entered says where it comes from:

- for a model input, in `input_notes / <address> / description`;
- for a custom variable, in its `description`.

Write the table or page of the publication, or `Assumption agreed with the user`. A value
without a note is reported as a warning (`source_note_missing`); it does not stop a run.
A value of 0 and a formula need no note.

A negative value, such as a one-time utility decrement entered as a negative one-time
QALY, is refused until `input_notes / <address> / negative_value_explanation` says why it
is negative.

## 6. Messages and the comparison with a publication

Each message has a `severity` (error, warning or info), a `code`, the `address` it is
about, the plain `message` the app shows, what is `allowed` there, and a `hint` on how to
fix it. A model runs when it has no errors.

The comparison takes the totals a publication reports for each strategy (cost, QALYs, life
years) and for pairs of strategies (incremental cost, QALYs, life years and the ICER), and
returns the model's figure beside each one with the difference. A figure `matches` within
1 percent of the reported one, is `close` within 5 percent, and `differs`
otherwise. The comparison reports only; it changes nothing in the model.

## 7. A complete small document

Every value below is fictional.

```json
{
  "name": "Time in state example",
  "model": {
    "strategies": [
      {
        "id": "standard",
        "name": "Standard care"
      },
      {
        "id": "treatment",
        "name": "Treatment"
      }
    ],
    "comparator": {
      "strategy_id": "standard"
    },
    "states": [
      {
        "id": "well",
        "name": "Well",
        "role": "living"
      },
      {
        "id": "sick",
        "name": "Sick",
        "role": "living"
      },
      {
        "id": "dead",
        "name": "Dead",
        "role": "dead"
      }
    ],
    "cycle_unit": "years",
    "input_origin": "illustrative",
    "notes": {
      "price_year": "2026",
      "target_population_description": "Fictional adults aged 50.",
      "setting_description": "Fictional example, not clinical evidence."
    },
    "variables": [
      {
        "kind": "custom",
        "id": "risk-of-sickness",
        "name": "Risk of sickness",
        "mode": "literal",
        "source": "0.1",
        "unit": "probability per year",
        "description": "Fictional. In a real model: the table and page of the publication."
      },
      {
        "kind": "custom",
        "id": "hr-death",
        "name": "Hazard ratio for death",
        "mode": "literal",
        "source": "0.7",
        "unit": "ratio",
        "description": "Fictional. In a real model: the table and page of the publication."
      },
      {
        "kind": "custom",
        "id": "recovery",
        "name": "Recovery by year in state",
        "mode": "function",
        "source": "",
        "unit": "probability per year",
        "description": "Fictional. By year in state: the first value applies in the first year of a visit, the next from the second year; the last continues.",
        "data": {
          "function_method": "manual",
          "interpolation": "step",
          "hold_last": true,
          "points": [
            {
              "x": "0",
              "y": "0.3"
            },
            {
              "x": "1",
              "y": "0.15"
            },
            {
              "x": "2",
              "y": "0.05"
            }
          ]
        }
      },
      {
        "kind": "custom",
        "id": "death-sick",
        "name": "Death while sick",
        "mode": "function",
        "source": "",
        "unit": "probability per year",
        "description": "Fictional. By year in state: the first value applies in the first year of a visit, the next from the second year; the last continues.",
        "data": {
          "function_method": "manual",
          "interpolation": "step",
          "hold_last": true,
          "points": [
            {
              "x": "0",
              "y": "0.2"
            },
            {
              "x": "1",
              "y": "0.1"
            },
            {
              "x": "3",
              "y": "0.05"
            }
          ]
        }
      },
      {
        "kind": "custom",
        "id": "cost-sick",
        "name": "Cost by year in state",
        "mode": "function",
        "source": "",
        "unit": "CAD/cycle",
        "description": "Fictional. By year in state: the first value applies in the first year of a visit, the next from the second year; the last continues.",
        "data": {
          "function_method": "manual",
          "interpolation": "step",
          "hold_last": true,
          "points": [
            {
              "x": "0",
              "y": "12000"
            },
            {
              "x": "1",
              "y": "4000"
            }
          ]
        }
      }
    ],
    "raw": {
      "settings.cycle_length": "1",
      "settings.cycle_count": "20",
      "settings.cost_rate": "1.5",
      "settings.outcome_rate": "1.5",
      "settings.wtp": "50000",
      "initial / standard / well": "1",
      "initial / treatment / well": "1",
      "transition / standard / well / sick": "[Risk of sickness]",
      "transition / standard / well / dead": "0.01",
      "transition / standard / sick / well": "[Recovery by year in state]([State time])",
      "transition / standard / sick / dead": "[Death while sick]([State time])",
      "transition / treatment / well / sick": "[Risk of sickness]",
      "transition / treatment / well / dead": "0.01",
      "transition / treatment / sick / well": "[Recovery by year in state]([State time])",
      "transition / treatment / sick / dead": "apply_hr([Death while sick]([State time]), [Hazard ratio for death])",
      "reward / standard / well / annual_cost": "500",
      "reward / standard / well / utility": "0.9",
      "reward / standard / sick / annual_cost": "[Cost by year in state]([State time])",
      "reward / standard / sick / utility": "0.6",
      "reward / standard / sick / entry_cost": "2000",
      "reward / treatment / well / annual_cost": "500",
      "reward / treatment / well / utility": "0.9",
      "reward / treatment / sick / annual_cost": "[Cost by year in state]([State time]) + 3000",
      "reward / treatment / sick / utility": "0.6",
      "reward / treatment / sick / entry_cost": "2000"
    },
    "input_notes": {
      "settings.cycle_length": {
        "description": "Fictional. In a real model: the table and page of the publication."
      },
      "settings.cycle_count": {
        "description": "Fictional. In a real model: the table and page of the publication."
      },
      "settings.cost_rate": {
        "description": "Fictional. In a real model: the table and page of the publication."
      },
      "settings.outcome_rate": {
        "description": "Fictional. In a real model: the table and page of the publication."
      },
      "settings.wtp": {
        "description": "Fictional. In a real model: the table and page of the publication."
      },
      "initial / standard / well": {
        "description": "Fictional. In a real model: the table and page of the publication."
      },
      "initial / treatment / well": {
        "description": "Fictional. In a real model: the table and page of the publication."
      },
      "transition / standard / well / dead": {
        "description": "Fictional. In a real model: the table and page of the publication."
      },
      "transition / treatment / well / dead": {
        "description": "Fictional. In a real model: the table and page of the publication."
      },
      "reward / standard / well / annual_cost": {
        "description": "Fictional. In a real model: the table and page of the publication."
      },
      "reward / standard / well / utility": {
        "description": "Fictional. In a real model: the table and page of the publication."
      },
      "reward / standard / sick / utility": {
        "description": "Fictional. In a real model: the table and page of the publication."
      },
      "reward / standard / sick / entry_cost": {
        "description": "Fictional. In a real model: the table and page of the publication."
      },
      "reward / treatment / well / annual_cost": {
        "description": "Fictional. In a real model: the table and page of the publication."
      },
      "reward / treatment / well / utility": {
        "description": "Fictional. In a real model: the table and page of the publication."
      },
      "reward / treatment / sick / utility": {
        "description": "Fictional. In a real model: the table and page of the publication."
      },
      "reward / treatment / sick / entry_cost": {
        "description": "Fictional. In a real model: the table and page of the publication."
      }
    }
  }
}
```

## 8. Fields

The model object is `SemiMarkovDraft`. A type that is a name refers to the contract of
that name below.

### SemiMarkovDraft

| Field | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `strategies` | list of Strategy | yes |  | The strategies compared: two to twenty, each with an id and a name. (at least 2 entries, at most 20 entries) |
| `comparator` | Comparator | yes |  | The strategy every other strategy is compared with. |
| `model_id` | always `semi-markov` |  | `"semi-markov"` | Always semi-markov. May be left out. |
| `authoring_version` | one of `1.0`, `1.1`, `1.2`, `1.3`, `1.4`, `1.5`, `1.6`, `1.7`, `1.8`, `1.9`, `2.0`, `2.1`, `2.2`, `2.3`, `2.4`, `2.5` |  | `"1.0"` | Leave out: it is chosen from what the model holds. |
| `clock_semantics` | always `elapsed-years-residence-reset-on-entry` |  | `"elapsed-years-residence-reset-on-entry"` | Leave out. State time counts from the cycle someone enters a state and starts again at 0 on every new entry. |
| `states` | list of HealthState | yes |  | The health states: two to twenty. Exactly one has the role dead; the others are living. (at least 2 entries, at most 20 entries) |
| `state_trees` | object: key to StateRewardTree |  |  | Optional care pathways inside a health state, keyed by state id. |
| `accrual_method` | AccrualMethod |  | `"half-cycle-discounted-endpoints"` | How costs and outcomes are counted within a cycle. |
| `initial_age` | text |  | `"0"` | Age of the cohort at the start, in years, as text. Needed only for age-based lookups such as background mortality. (at most 100 characters) |
| `raw` | object: key to text | yes |  | The model inputs: readable address to value, as text. See sections 3 and 4. |
| `variables` | list of VariableDefinition |  |  | Named variables (kind custom) and formulas stored on a model input (kind binding). (at most 50000 entries) |
| `inactive_literals` | object: key to text |  |  | Leave out. The app keeps a variable's last number here when it is switched to a formula. |
| `input_notes` | object: key to CohortInputNotes |  |  | Notes per model input, keyed by the same address as raw. description holds the source note. |
| `notes` | CohortNotes |  |  | Context of the analysis: price year, perspective, population and setting. |
| `review_ids` | list of text |  |  | Leave out. Addresses of inputs the app marks for review. (at most 50000 entries) |
| `state_positions` | object: key to CohortStatePosition |  |  | Leave out: positions on the diagram are filled in. |
| `input_origin` | one of `user`, `illustrative`, `mixed` |  | `"user"` | user for inputs from the user's own sources, illustrative for teaching values, mixed for both. |
| `horizon_mode` | one of `fixed`, `lifetime` |  |  | fixed runs settings.cycle_count cycles. lifetime runs until the share alive falls to lifetime_threshold_percent. |
| `lifetime_threshold_percent` | text |  |  | With horizon_mode lifetime: stop when this percentage of the cohort is still alive. Text. (at most 100 characters) |
| `cycle_unit` | CycleUnit |  |  | The unit of settings.cycle_length and of the built-in Time and State time. |
| `recurring_basis` | RecurringBasis |  |  | per-cycle: recurring state costs are amounts per cycle. Filled in as per-cycle when left out. per-year exists only for files saved before 2026-11-15. |
| `sensitivity` | SensitivitySettings, or null |  |  | Settings of the sensitivity analyses. Not needed for the base case. |
| `additional_willingness_to_pay` | list of number |  |  | Extra willingness-to-pay thresholds for the results tables. (at most 8 entries) |
| `subgroups` | list of Subgroup |  |  | Named subgroups of the population, each with its share. (at most 8 entries) |
| `natural_outcomes` | list of NaturalOutcomeDefinition |  |  | Extra outcomes in natural units, such as events or hospital days. (at most 4 entries) |
| `cost_categories` | list of CostCategory |  |  | The analysis's own cost categories. (at most 10 entries) |
| `cost_allocations` | object: key to CostAllocation |  |  | Per cost input: its category, or the parts it is the sum of. |

### Strategy

| Field | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `id` | text | yes |  |  |
| `name` | text | yes |  |  |

### Comparator

| Field | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `strategy_id` | text | yes |  |  |

### HealthState

| Field | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `id` | text | yes |  |  |
| `name` | text | yes |  |  |
| `role` | one of `living`, `dead` | yes |  |  |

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
| `function_method` | one of `formula`, `import`, `manual`, `fit`, `patient_fit`, `published` |  | `"formula"` | manual: a table of points. formula: the formula in the variable's source, with x as the argument. published: parameters of a survival family. |
| `vector_method` | one of `manual`, `import` |  | `"manual"` |  |
| `values` | list of text |  |  | At most 10000 entries |
| `filename` | text |  |  | At most 500 characters |
| `points` | list of FunctionPoint |  |  | For manual: x (time in the cycle unit) and y, as text, in increasing x. (at most 10000 entries) |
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

### CohortInputNotes

| Field | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `description` | text |  |  |  |
| `negative_value_explanation` | text |  |  |  |

### CohortNotes

| Field | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `price_year` | text |  |  | A whole year such as 2022, and nothing else. Leave out when unknown. |
| `perspective` | always `publicly-funded-health-care-payer` |  | `"publicly-funded-health-care-payer"` | The only value the app has. Describe another one in perspective_description. |
| `perspective_description` | text |  |  | The perspective in words, for example a societal perspective. |
| `target_population_description` | text |  |  | Who the cohort is: age, condition, country. |
| `setting_description` | text |  |  | The setting and the source of the model. Say here which currency the amounts are in. |

Further contracts, in alphabetical order.

### AccrualMethod

One of `half-cycle-discounted-endpoints`, `end-of-cycle`.

### CohortStatePosition

| Field | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `x` | number | yes |  | At least 100, at most 900 |
| `y` | number | yes |  | At least 70, at most 570 |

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

### CycleUnit

One of `years`, `months`.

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

### PublishedParameter

One of `rate`, `shape`, `scale`, `mu`, `sigma`, `q`, `lambda`, `gamma`.

### PublishedSurvival

| Field | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `family` | DistributionFamily |  | `"weibull"` |  |
| `form` | ParameterForm |  | `"flexsurv"` |  |
| `time_unit` | SurvivalTimeUnit |  | `"years"` |  |
| `parameters` | object: key to text |  |  |  |
| `standard_errors` | object: key to text |  |  |  |
| `correlations` | object: key to text |  |  |  |

### RecurringBasis

One of `per-year`, `per-cycle`.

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
