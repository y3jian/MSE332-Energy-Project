# AI usage statement

This statement says what AI was used for and what the team did.

**Tool:** Claude Code (Anthropic, Claude Opus model), run in this repository by P4.

## What the AI was used for
- **Code:** generating boilerplate code from the team's written formulation (`docs/formulation.md`) into Gurobi (`gurobipy`) code in `model/`. Improved the case runner `analysis/run_cases.ipynb` (adding figures and tables and expanding on sensitivity cases).
- **Checking:** writing the validation checks (energy balance, battery limits, daily flexibility sum, Gurobi constraint violations), and pointing out where the documents disagreed or a value was missing.
- **Documentation:** editing the Markdown file drafts for wording and grammar (`docs/`, `analysis/findings.md`).

## What the team did
- Wrote the formulation: sets, variables, objective and constraints.
- Chose every parameter value and its source.
- Made every modelling decision. The AI was told not to fill gaps itself: missing values were left blank until a team member answered. Examples are ε = 0.10, B^Test = 4,000 kWh, M = 10 CAD/kWh, the export credit cap and the choice of baseline.
- Reviewed the code and results, and asked for changes where something was wrong or missing.
- Wrote the report and all of its content, including numbers, interpretation and conclusion.

## How AI output was checked
- Every model run is checked by Gurobi (constraint, bound and binary violations) and by our own validation checks (see `analysis/findings.md`, section 9).
- Key results were checked by hand where possible. For example, unmet demand in a complete outage equals that day's demand minus PV.
- Team members compared the code with the formulation and reviewed the results before they went into the report.