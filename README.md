# KMRL Train Induction Planner

A planned decision-support tool that decides, for the next day, which metro trains go into **service**, which wait on **standby** and which are held for **maintenance**, with a reason for each.

Based on SIH 2025 problem statement SIH25081 (Kochi Metro Rail Limited). Independent project, not affiliated with KMRL or an SIH winner. All train-level records used for testing will be synthetic.

## Status

**Research and planning stage. No checker, optimiser or dashboard has been built yet.**

- [x] Problem chosen
- [x] Public-source research, data gaps and availability assessment
- [x] Implementation plan and data request checklist
- [ ] `assumptions.md`
- [ ] Synthetic data generator (10 trains first)
- [ ] Eligibility checker and tests
- [ ] Rule-based baseline
- [ ] Optimiser
- [ ] Explanations, what-if and replanning
- [ ] Interface
- [ ] Machine-learning feedback loop

## Planning factors

| Factor | Role |
|---|---|
| Fitness certificates (Rolling-Stock, Signalling, Telecom) | Hard rule |
| Blocking job cards | Hard rule |
| Mileage balancing | Objective |
| Branding commitments | Objective |
| Cleaning slots | Resource limit and objective |
| Stabling geometry | Physical limit; less shunting is an objective |

A missing or expired clearance blocks a train. No other score can override it.

## Working assumptions

| Item | Value | Basis |
|---|---|---|
| Fleet | 25 trains, 3 cars each (configurable) | KMRL project page, tender copy |
| Daily service demand | 15 (configurable) | 2024-25 operating snapshot |
| Fitness check interval | 15 days | Third-party-hosted tender copy |
| Depot layout | Historical design | 2011 project report |

## Known limitations

- No public per-train certificates, job cards, mileage or cleaning logs were found.
- Current depot geometry and branding assignments are unverified.
- The archived problem statement says four-car trainsets; other sources say three. Unresolved.
- Simulation results cannot support claims about real-world savings, accuracy or safety.

## Planned stack

Python, OR-Tools CP-SAT, FastAPI, PostgreSQL and a web dashboard.

## Research files

- `research/research_findings.md`
- `research/source_registry.csv`
- `research/data_gaps.md`
- `reports/data_availability.md`
- `reports/kmrl_data_request.md`
- `raw/public_documents/`

## Next milestone

Check 10 synthetic trains and report each as eligible or blocked, with every reason. Test expired and missing clearances, an open blocking job card and combined failures.