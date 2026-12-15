# Hecomatics documents

Public documents for **Hecomatics™**, the Health Economic Modelling & Informatics
Platform. Hecomatics is a web platform for building and running
cost-effectiveness analyses without writing calculation code. An invite-only
pilot runs at [app.hecomatics.com](https://app.hecomatics.com).

| Document                                                             | What it is                                                                                   |
| -------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| [User manual (PDF)](manual/hecomatics-user-manual.pdf)               | Every model type, sensitivity analysis, value of information, files and exports.             |
| [Hecomatics with Claude (PDF)](claude/hecomatics-with-claude.pdf)    | How to connect Claude to your Hecomatics account.                                            |
| [Model format references](model-format/)                             | How each model type is written when Claude works on it: [decision tree](model-format/decision-tree.md), [Markov cohort](model-format/cohort-state-transition.md), [partitioned survival](model-format/partitioned-survival.md), [Semi-Markov](model-format/semi-markov.md). |

The user manual is a large file. If GitHub does not show it, use the download
button on its page.

## Using Hecomatics with Claude

1. In Claude, add a custom connector with the address `https://app.hecomatics.com/mcp`
   and sign in with your Hecomatics account.
2. Ask Claude to build, change or check a model, or to recreate one from a published paper.

The guide above gives each step with the menu names. A Hecomatics account is
needed; accounts are by invitation during the pilot.

## Ownership and use

Copyright © 2026 Javad Taleshi. All rights reserved. Hecomatics™ is a trademark
of Javad Taleshi. You may read, download and share these documents unchanged.
The Hecomatics source code is private and is not licensed for reuse. The full notice is in
[NOTICE.md](NOTICE.md).

Examples in the platform and in these documents are illustrative. They are not
clinical evidence or recommended values.
