# Decision tree: format reference

_Generated from the model contracts. Do not edit by hand: run `uv run python scripts/build_model_reference.py`._

## 1. The document

A model is written as one JSON document: the saved analysis file of the app, with each
value written where it is used. The document has an optional `name` (the title shown in
the app) and a `model` object whose `draft` holds the settings and the tree. Section 8
lists every field.

A decision tree starts at one decision node. One branch per strategy leaves it. After
that, chance nodes split the people by probability until every path ends at a terminal
node. Costs and outcomes are records attached to a node or a branch; a person collects
every record on their path, each at its own time.

### What this model type represents

- Two or more strategies under one decision node, each with its own subtree.
- Chance nodes with two or more branches, to any depth. The probabilities under one node
  add up to 1; one branch may be the calculated remainder.
- Costs at a point in time, attached to a node or a branch.
- Outcomes in one of two modes per strategy: QALYs entered directly at a point in time
  (`direct-qaly`), or a utility over a period from a start year to an end year
  (`utility-duration`).
- Life-years, outcomes in natural units, subgroups and cost categories.
- Discounting by the time of each record, with one rate for costs and one for outcomes.

### What it does not represent

Say so when a model needs one of these; do not force it into this format.

- Health states that people move between over many cycles. The app's Markov cohort model
  does this, and a tree cannot feed into one.
- Recurring events, or a risk that changes over time.
- A decision made later in the tree. There is one decision node, at the root.
- A currency other than the app's label. Amounts are shown as CAD whatever is entered.
  Enter a publication's amounts as reported, never converted, and say which currency
  they are in in `decision_problem / setting_description`.

## 2. What is filled in for you

Only what carries no meaning is filled in, and each call lists what it filled:

- `format` (`cea-decision-tree-analysis`) and `file_version`.
- `tree_schema_version`, `document_kind` and `perspective`, which have one allowed value.
- The saved input behind each value written in the tree, with the name the app gives it.
- The `unit` of a cost or outcome record (`CAD`, `QALY` or `life-year`).
- `branch_order`: the branches under each node in the order listed, a calculated one last.
- The link from each `[Variable name]` in a formula to the variable it names.

Nothing else is guessed. A probability, cost, outcome or time that is left out stays blank
and is reported as missing. A terminal node with no cost needs a cost record with the
amount 0, and every terminal node needs an outcome record. Enter the value the
publication reports, or ask the user. Never estimate a value.

## 3. Writing the tree

Every id is your own choice: lower-case words joined by hyphens work well. The four lists
of `decision_tree`:

- `nodes`: one `decision` node, then `chance` and `terminal` nodes. A node belongs to one
  strategy; two strategies with the same shape need two sets of nodes.
- `branches`: one `strategy-choice` branch from the decision node to the first node of
  each strategy, and `probability` branches from each chance node. Each node has exactly
  one branch arriving.
- `cost_accruals`: cost records. `target` says where: `{"kind": "node", "entity_id": ...}`
  for everyone who reaches that node, or `"kind": "branch"` for everyone who takes that
  branch.
- `strategy_outcomes`: one entry per strategy, with its `mode` and its records
  (`point_accruals` in `direct-qaly` mode, `utility_accruals` in `utility-duration` mode).
  Use the same mode for every strategy.

Values are written in place:

| Record | Value fields | Meaning |
| --- | --- | --- |
| probability branch | `probability` | The chance of this branch, from 0 to 1, or `"remainder"` for one minus the other branches of the node. |
| cost record | `amount`, `time` | The cost per person who reaches the target, and the years from the start at which it falls. |
| QALY record (`direct-qaly`) | `amount`, `time` | QALYs, not a utility: a utility of 0.8 for half a year is 0.4. `time` is when they are counted. |
| utility record (`utility-duration`) | `utility`, `start`, `end` | A utility weight per year, held from `start` to `end`, in years from the start of the tree. |

A record's own `description` says what the record is. A record with an amount of 0 still
has to be written where the app requires one.

## 4. Values, variables and formulas

A value is written in one of three ways:

- a number: `0.05`;
- text holding a number or a formula: `"0.05"`, `"[Risk] * 0.5"`;
- an object, when the value has a source note: `{"value": "0.05", "source": "Table 1"}`.

The object may also carry `id`, `name`, `unit`, `required`, `illustrative`, `minimum` and
`maximum` of the saved input. A document read back shows them only where they differ from
what the app would create, so they can be left as they are.

- Discount rates are fractions here: `0.015` means 1.5% per year.
- Times are in years from the start of the tree. One week is `1/52`, written as a
  formula, or the number the publication gives.
- A value used in more than one place belongs in `model / variables` as a `custom`
  variable with `mode` `literal` and the number in `source`. Refer to it as
  `[Variable name]`. A custom variable with `mode` `formula` holds a formula.
- Names are matched without regard to upper and lower case and must be unique.
  A variable name cannot contain `+ - * / ^ ( ) , [ ] < >` or `=`, so no hyphens:
  write `Cost of resistant infection`, not `Cost of drug-resistant infection`.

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

- for a value in the tree, in its `source` (the object form of section 4), or in the
  `description` of its cost or outcome record;
- for a custom variable, in its `description`.

Write the table or page of the publication, or `Assumption agreed with the user`. A value
without a note is reported as a warning (`source_note_missing`); it does not stop a run.
A value of 0, a time, a formula and a calculated remainder need no note.

## 6. Messages and the comparison with a publication

Each message has a `severity` (error, warning or info), a `code`, the `address` it is
about, the plain `message` the app shows, and a `hint` on how to fix it. The address of
a value is the record that holds it, for example
`model / draft / decision_tree / cost_accruals / new-treatment / amount`. A model runs
when it has no errors.

The comparison takes the totals a publication reports for each strategy (cost, QALYs, life
years) and for pairs of strategies (incremental cost, QALYs, life years and the ICER), and
returns the model's figure beside each one with the difference. A figure `matches` within
1 percent of the reported one, is `close` within 5 percent, and `differs`
otherwise. The comparison reports only; it changes nothing in the model.

## 7. A complete small document

Every value below is fictional.

```json
{
  "name": "One treatment decision example",
  "model": {
    "draft": {
      "strategies": [
        {
          "id": "standard",
          "name": "Standard treatment"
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
      "economic_settings": {
        "cost_discount_rate": 0.015,
        "outcome_discount_rate": 0.015,
        "price_year": 2026,
        "time_horizon": {
          "value": 1,
          "unit": "year"
        },
        "willingness_to_pay": 50000
      },
      "decision_problem": {
        "target_population_description": "Fictional adults.",
        "setting_description": "Fictional example, not clinical evidence."
      },
      "decision_tree": {
        "nodes": [
          {
            "id": "decision",
            "name": "Treatment choice",
            "kind": "decision"
          },
          {
            "id": "standard-outcome",
            "name": "Outcome",
            "kind": "chance"
          },
          {
            "id": "standard-cured",
            "name": "Cured",
            "kind": "terminal"
          },
          {
            "id": "standard-not-cured",
            "name": "Not cured",
            "kind": "terminal"
          },
          {
            "id": "new-outcome",
            "name": "Outcome",
            "kind": "chance"
          },
          {
            "id": "new-cured",
            "name": "Cured",
            "kind": "terminal"
          },
          {
            "id": "new-not-cured",
            "name": "Not cured",
            "kind": "terminal"
          }
        ],
        "branches": [
          {
            "id": "choose-standard",
            "kind": "strategy-choice",
            "strategy_id": "standard",
            "source_node_id": "decision",
            "target_node_id": "standard-outcome"
          },
          {
            "id": "standard-cured-branch",
            "name": "Cured",
            "kind": "probability",
            "source_node_id": "standard-outcome",
            "target_node_id": "standard-cured",
            "probability": {
              "value": "0.6",
              "source": "Fictional. In a real model: the table and page of the publication."
            }
          },
          {
            "id": "standard-not-cured-branch",
            "name": "Not cured",
            "kind": "probability",
            "source_node_id": "standard-outcome",
            "target_node_id": "standard-not-cured",
            "probability": "remainder"
          },
          {
            "id": "choose-new",
            "kind": "strategy-choice",
            "strategy_id": "new",
            "source_node_id": "decision",
            "target_node_id": "new-outcome"
          },
          {
            "id": "new-cured-branch",
            "name": "Cured",
            "kind": "probability",
            "source_node_id": "new-outcome",
            "target_node_id": "new-cured",
            "probability": {
              "value": "0.8",
              "source": "Fictional. In a real model: the table and page of the publication."
            }
          },
          {
            "id": "new-not-cured-branch",
            "name": "Not cured",
            "kind": "probability",
            "source_node_id": "new-outcome",
            "target_node_id": "new-not-cured",
            "probability": "remainder"
          }
        ],
        "cost_accruals": [
          {
            "id": "standard-treatment",
            "name": "Treatment",
            "target": {
              "kind": "node",
              "entity_id": "standard-outcome"
            },
            "amount": {
              "value": "500",
              "source": "Fictional. In a real model: the table and page of the publication."
            },
            "time": 0
          },
          {
            "id": "standard-no-further-care",
            "name": "No further care",
            "target": {
              "kind": "node",
              "entity_id": "standard-cured"
            },
            "amount": 0,
            "time": 0
          },
          {
            "id": "standard-further-care",
            "name": "Further care",
            "target": {
              "kind": "node",
              "entity_id": "standard-not-cured"
            },
            "amount": "[Cost of further care]",
            "time": 0
          },
          {
            "id": "new-treatment",
            "name": "Treatment",
            "target": {
              "kind": "node",
              "entity_id": "new-outcome"
            },
            "amount": {
              "value": "2000",
              "source": "Fictional. In a real model: the table and page of the publication."
            },
            "time": 0
          },
          {
            "id": "new-no-further-care",
            "name": "No further care",
            "target": {
              "kind": "node",
              "entity_id": "new-cured"
            },
            "amount": 0,
            "time": 0
          },
          {
            "id": "new-further-care",
            "name": "Further care",
            "target": {
              "kind": "node",
              "entity_id": "new-not-cured"
            },
            "amount": "[Cost of further care]",
            "time": 0
          }
        ],
        "strategy_outcomes": [
          {
            "strategy_id": "standard",
            "mode": "direct-qaly",
            "point_accruals": [
              {
                "id": "standard-cured-qalys",
                "name": "QALYs",
                "target": {
                  "kind": "node",
                  "entity_id": "standard-cured"
                },
                "amount": {
                  "value": "0.9",
                  "source": "Fictional. In a real model: the table and page of the publication."
                },
                "time": 1
              },
              {
                "id": "standard-not-cured-qalys",
                "name": "QALYs",
                "target": {
                  "kind": "node",
                  "entity_id": "standard-not-cured"
                },
                "amount": {
                  "value": "0.6",
                  "source": "Fictional. In a real model: the table and page of the publication."
                },
                "time": 1
              }
            ]
          },
          {
            "strategy_id": "new",
            "mode": "direct-qaly",
            "point_accruals": [
              {
                "id": "new-cured-qalys",
                "name": "QALYs",
                "target": {
                  "kind": "node",
                  "entity_id": "new-cured"
                },
                "amount": {
                  "value": "0.9",
                  "source": "Fictional. In a real model: the table and page of the publication."
                },
                "time": 1
              },
              {
                "id": "new-not-cured-qalys",
                "name": "QALYs",
                "target": {
                  "kind": "node",
                  "entity_id": "new-not-cured"
                },
                "amount": {
                  "value": "0.6",
                  "source": "Fictional. In a real model: the table and page of the publication."
                },
                "time": 1
              }
            ]
          }
        ]
      }
    },
    "variables": [
      {
        "kind": "custom",
        "id": "cost-of-further-care",
        "name": "Cost of further care",
        "mode": "literal",
        "source": "3000",
        "unit": "CAD",
        "description": "Fictional. In a real model: the table and page of the publication."
      }
    ]
  }
}
```

## 8. Fields

The document is `SavedAnalysis`: `name`, `model` (an `EditorModel`), and the optional
`raw` and `branch_order` the app keeps. A type that is a name refers to the contract of
that name below. Where a contract lists `amount_input_id`, `elapsed_years_input_id`,
`utility_input_id`, `start_years_input_id`, `end_years_input_id` or
`probability_input_id`, that is the saved form: write the value fields of section 3
instead. A document read back may list `input_order` and `variable_order`; they keep the
saved order of the inputs and variables and can be left as they are or left out.

### EditorModel

| Field | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `initial_age` | text |  |  | Initial cohort age in years; defaults to zero when omitted. (at most 100 characters) |
| `draft` | EditorDraft | yes |  | The decision problem, the settings and the tree. |
| `inactive_outcomes` | list of OutcomeDraft |  |  | Kept by the app when a strategy changes outcome mode; leave out. |
| `inactive_inputs` | list of LocalInput |  |  | Kept by the app with inactive_outcomes; leave out. |
| `variables` | list of VariableDefinition |  |  | Named values and formulas; see section 4. |
| `variable_label_numbers` | object: key to whole number |  |  | Kept by the app; leave out. |
| `sensitivity` | SensitivitySettings, or null |  |  | Settings of the sensitivity analyses; leave out when not asked for. |
| `subgroups` | list of Subgroup |  |  | At most 8 entries |
| `cost_categories` | list of CostCategory |  |  | At most 10 entries |

### EditorDraft

| Field | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `schema_version` | always `1.0` |  | `"1.0"` |  |
| `tree_schema_version` | always `2.0` | yes |  | Filled in. |
| `model_id` | always `decision-tree` |  | `"decision-tree"` |  |
| `strategies` | list of Strategy | yes |  | The options compared, each with an id and a name. (at least 2 entries) |
| `comparator` | Comparator | yes |  | The strategy the others are compared with. |
| `parameter_values` | list of ParameterValue |  |  | Always empty; leave out. (at most 0 entries) |
| `input_origin` | one of `user`, `illustrative`, `mixed` |  | `"user"` | `user` for values from a publication or the user; `illustrative` only for made-up teaching values. |
| `document_kind` | always `decision-tree-editor-draft` | yes |  | Filled in. |
| `economic_settings` | DraftEconomicSettings |  |  |  |
| `decision_problem` | DraftDecisionContext | yes |  |  |
| `decision_tree` | Tree | yes |  |  |

### DraftEconomicSettings

| Field | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `jurisdiction` | text |  | `"CA"` |  |
| `currency` | text |  | `"CAD"` | Always CAD: the app's label for money, whatever is entered. |
| `primary_effectiveness_measure` | one of `QALY`, `life_year` |  | `"QALY"` |  |
| `cost_discount_rate` | number, or null |  | `0.015` | A fraction per year: 0.015 means 1.5%. Not a percentage. |
| `outcome_discount_rate` | number, or null |  | `0.015` | A fraction per year: 0.015 means 1.5%. Not a percentage. |
| `price_year` | whole number, or null |  |  | A whole year, or null. |
| `time_horizon` | DraftTimeQuantity, or null |  |  | How long the tree covers. Required, and in years. |
| `cycle_length` | DraftTimeQuantity, or null |  |  | Not used by a decision tree; leave out. |
| `willingness_to_pay` | number, or null |  |  | Cost per QALY threshold; leave out when none is given. |
| `additional_willingness_to_pay` | list of number |  |  |  |
| `cohort_size` | whole number, or null |  |  | Not used by a decision tree; leave out. |

### DraftTimeQuantity

| Field | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `value` | number, or null |  |  |  |
| `unit` | one of `day`, `week`, `month`, `year` | yes |  |  |

### DraftDecisionContext

| Field | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `perspective` | always `publicly-funded-health-care-payer`, or null |  |  | Filled in; the app offers one perspective. |
| `perspective_description` | text, or null |  |  |  |
| `target_population_description` | text, or null |  |  |  |
| `setting_description` | text, or null |  |  | Free text. Say here which currency and price year a publication's amounts are in. |

### Tree

| Field | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `nodes` | list of DecisionTreeV2Node | yes |  |  |
| `branches` | list of DecisionTreeV2Branch | yes |  |  |
| `inputs` | list of LocalInput | yes |  |  |
| `cost_accruals` | list of PointCost | yes |  |  |
| `strategy_outcomes` | list of DirectOutcomes or UtilityOutcomes | yes |  |  |
| `natural_accruals` | list of PointNaturalUnit |  |  |  |
| `natural_outcomes` | list of NaturalOutcomeDefinition |  |  | At most 4 entries |

### DecisionNode

| Field | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `id` | text | yes |  |  |
| `name` | text | yes |  |  |
| `kind` | always `decision` |  | `"decision"` |  |

### ChanceNode

| Field | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `id` | text | yes |  |  |
| `name` | text | yes |  |  |
| `kind` | always `chance` |  | `"chance"` |  |

### TerminalNode

| Field | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `id` | text | yes |  |  |
| `name` | text | yes |  |  |
| `kind` | always `terminal` |  | `"terminal"` |  |

### StrategyChoiceBranch

| Field | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `id` | text | yes |  |  |
| `kind` | always `strategy-choice` |  | `"strategy-choice"` |  |
| `strategy_id` | text | yes |  |  |
| `source_node_id` | text | yes |  |  |
| `target_node_id` | text | yes |  |  |

### ProbabilityBranch

| Field | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `id` | text | yes |  |  |
| `name` | text | yes |  |  |
| `kind` | always `probability` |  | `"probability"` |  |
| `source_node_id` | text | yes |  |  |
| `target_node_id` | text | yes |  |  |
| `probability_input_id` | text | yes |  | Saved form only. Write `probability` instead (section 3). |
| `probability_mode` | one of `input`, `remainder` |  | `"input"` | Saved form only. Write `probability` instead (section 3). |

### AccrualTarget

| Field | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `kind` | one of `node`, `branch` | yes |  |  |
| `entity_id` | text | yes |  |  |

### PointCost

| Field | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `id` | text | yes |  |  |
| `name` | text | yes |  |  |
| `description` | text, or null |  |  |  |
| `target` | AccrualTarget | yes |  |  |
| `illustrative` | true or false |  | `false` |  |
| `negative_value_explanation` | text, or null |  |  |  |
| `measure` | always `cost` |  | `"cost"` |  |
| `amount_input_id` | text | yes |  |  |
| `elapsed_years_input_id` | text | yes |  |  |
| `unit` | text | yes |  |  |
| `category_id` | text, or null |  |  |  |

### DirectOutcomes

| Field | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `strategy_id` | text | yes |  |  |
| `mode` | always `direct-qaly` |  | `"direct-qaly"` |  |
| `point_accruals` | list of PointQALY or PointLifeYear or PointNaturalUnit | yes |  |  |

### PointQALY

| Field | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `id` | text | yes |  |  |
| `name` | text | yes |  |  |
| `description` | text, or null |  |  |  |
| `target` | AccrualTarget | yes |  |  |
| `illustrative` | true or false |  | `false` |  |
| `negative_value_explanation` | text, or null |  |  |  |
| `measure` | always `QALY` |  | `"QALY"` |  |
| `amount_input_id` | text | yes |  |  |
| `elapsed_years_input_id` | text | yes |  |  |
| `unit` | text | yes |  |  |

### UtilityOutcomes

| Field | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `strategy_id` | text | yes |  |  |
| `mode` | always `utility-duration` |  | `"utility-duration"` |  |
| `utility_accruals` | list of UtilityAccrual | yes |  |  |

### UtilityAccrual

| Field | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `id` | text | yes |  |  |
| `name` | text | yes |  |  |
| `description` | text, or null |  |  |  |
| `target` | AccrualTarget | yes |  |  |
| `illustrative` | true or false |  | `false` |  |
| `negative_value_explanation` | text, or null |  |  |  |
| `utility_input_id` | text | yes |  |  |
| `start_years_input_id` | text | yes |  |  |
| `end_years_input_id` | text | yes |  |  |

### LocalInput

| Field | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `id` | text | yes |  |  |
| `name` | text | yes |  |  |
| `description` | text, or null |  |  |  |
| `value` | number, or null |  |  |  |
| `quantity` | Quantity | yes |  |  |
| `unit` | text | yes |  |  |
| `required` | true or false |  | `true` |  |
| `illustrative` | true or false |  | `false` |  |
| `minimum` | number, or null |  |  |  |
| `maximum` | number, or null |  |  |  |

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

### FormulaBinding

| Field | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `kind` | always `binding` |  | `"binding"` |  |
| `id` | text | yes |  |  |
| `source` | text | yes |  | At most 16384 characters |
| `references` | object: key to text |  |  |  |

Further contracts, in alphabetical order.

### Comparator

| Field | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `strategy_id` | text | yes |  |  |

### Correlation

| Field | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `first` | text |  |  | At most 200 characters |
| `second` | text |  |  | At most 200 characters |
| `value` | _Text |  |  |  |

### CostCategory

| Field | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `id` | text | yes |  |  |
| `name` | text | yes |  | At most 120 characters |

### DecisionTreeV2Branch

Strategychoicebranch or probabilitybranch.

### DecisionTreeV2Node

Decisionnode or chancenode or terminalnode.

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

### FunctionPoint

| Field | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `x` | text |  |  | At most 200 characters |
| `y` | text |  |  | At most 200 characters |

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

### OutcomeDraft

Directoutcomes_union_str__nonetype__ or utilityoutcomes_union_str__nonetype__.

### ParameterForm

One of `flexsurv`, `ph`.

### ParameterScalar

Number or whole number or true or false or text.

### ParameterScope

Sharedscope or strategyscope.

### ParameterType

One of `probability`, `utility`, `cost`, `relative-effect`, `rate`, `other`.

### ParameterValue

| Field | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `parameter_id` | text | yes |  |  |
| `scope` | ParameterScope | yes |  |  |
| `value` | ParameterScalar, or null | yes |  |  |
| `illustrative` | true or false |  | `false` |  |

### PatientFitPoint

| Field | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `time` | text |  |  | At most 200 characters |
| `event` | text |  |  | At most 200 characters |

### PointLifeYear

| Field | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `id` | text | yes |  |  |
| `name` | text | yes |  |  |
| `description` | text, or null |  |  |  |
| `target` | AccrualTarget | yes |  |  |
| `illustrative` | true or false |  | `false` |  |
| `negative_value_explanation` | text, or null |  |  |  |
| `measure` | always `life_year` |  | `"life_year"` |  |
| `amount_input_id` | text | yes |  |  |
| `elapsed_years_input_id` | text | yes |  |  |
| `unit` | text | yes |  |  |

### PointNaturalUnit

| Field | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `id` | text | yes |  |  |
| `name` | text | yes |  |  |
| `description` | text, or null |  |  |  |
| `target` | AccrualTarget | yes |  |  |
| `illustrative` | true or false |  | `false` |  |
| `negative_value_explanation` | text, or null |  |  |  |
| `measure` | always `natural_unit` |  | `"natural_unit"` |  |
| `outcome_id` | text | yes |  |  |
| `amount_input_id` | text | yes |  |  |
| `elapsed_years_input_id` | text | yes |  |  |
| `unit` | text | yes |  |  |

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

### Quantity

One of `probability`, `cost`, `qaly`, `elapsed-years`, `utility`, `life-year`, `natural-unit`.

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

### SharedScope

| Field | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `kind` | always `shared` | yes |  |  |

### Strategy

| Field | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `id` | text | yes |  |  |
| `name` | text | yes |  |  |

### StrategyScope

| Field | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `kind` | always `strategy` | yes |  |  |
| `strategy_id` | text | yes |  |  |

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

### VariableData

| Field | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| `function_method` | one of `formula`, `import`, `manual`, `fit`, `patient_fit`, `published` |  | `"formula"` |  |
| `vector_method` | one of `manual`, `import` |  | `"manual"` |  |
| `values` | list of text |  |  | At most 10000 entries |
| `filename` | text |  |  | At most 500 characters |
| `points` | list of FunctionPoint |  |  | At most 10000 entries |
| `interpolation` | one of `linear`, `step` |  | `"linear"` |  |
| `hold_last` | true or false |  |  |  |
| `fitting_points` | list of SurvivalFitPoint |  |  | At most 1000 entries |
| `patient_points` | list of PatientFitPoint |  |  | At most 10000 entries |
| `selected_fit` | SurvivalFit, or null |  |  |  |
| `published` | PublishedSurvival, or null |  |  |  |
| `sample_parameters` | true or false |  |  |  |
| `function_source` | text |  |  | At most 16384 characters |
| `number_formula` | true or false |  | `false` |  |
| `number_source` | text |  |  | At most 16384 characters |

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
