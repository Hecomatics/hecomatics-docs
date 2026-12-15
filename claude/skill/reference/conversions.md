# Conversions

Use the app's formula functions inside the input or variable, so that the reported
number and the working both stay visible. The guide lists every function.

| From                             | To                                   | Formula in the app                         |
| -------------------------------- | ------------------------------------ | ------------------------------------------ |
| A rate per year                  | A probability per cycle of `t` years | `rate_to_prob([Rate], t)`                  |
| A probability over `a` years     | A probability over `b` years         | `rescale_prob([Probability], a, b)`        |
| A probability                    | A rate                               | `prob_to_rate([Probability], t)`           |
| A probability and a hazard ratio | The probability under treatment      | `apply_hr([Probability], [Hazard ratio])`  |
| A rate and a hazard ratio        | The probability under treatment      | `rate_to_prob([Rate] * [Hazard ratio], t)` |
| Odds                             | A probability                        | `odds_to_prob([Odds])`                     |

`t`, `a` and `b` are in the unit the reported figure uses. With monthly cycles and a
yearly rate, the cycle is `1/12` of a year: `rate_to_prob([Rate], 1/12)`.

## Rules of thumb

- A yearly probability is **not** divided by 12 for a monthly cycle. Use `rescale_prob`.
- A relative risk multiplies a probability directly. A hazard ratio does not: use
  `apply_hr`, or apply it to the rate before converting.
- A yearly **cost** is divided by the number of cycles in a year. A cost per event is
  multiplied by the probability of the event in a cycle.
- Several competing moves out of one state, each reported as a rate: convert each rate
  separately only if the paper does. If the paper says moves are conditional on
  surviving the cycle, multiply by the chance of surviving, for example
  `(1 - [Probability of death]) * rate_to_prob([Rate of progression], 1)`.
- A value that changes with age or time uses `[Time]` or `[Cycle]`, or a table or lookup
  as the guide describes. Do not replace it with an average.
- Keep the precision the paper reports. Do not round inputs.
