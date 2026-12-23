# KMRL Train Induction Planning: Data Availability

**Assessment date:** 2026-12-23  
**Evidence basis:** Public sources listed in [`../research/source_registry.csv`](../research/source_registry.csv), with detailed findings in [`../research/research_findings.md`](../research/research_findings.md).

## Categories

- **Publicly available** — a public source states the parameter, with scope/date/confidence caveats in the notes.
- **Requires KMRL permission** — actual unit-level, operational, safety, contractual or facility records were not found publicly and should be requested through an authorized KMRL channel.
- **Can be derived from other data** — the quantity is computable only after obtaining the stated prerequisite data; derivation does not establish historical fact.
- **Must be simulated** — use synthetic values only for scenario testing if actual records are unavailable, and label all such data as simulated.

## Parameter-by-parameter assessment

| Requested parameter | Category | Evidence and limitation |
|---|---|---|
| Fleet size | Publicly available | KMRL’s project page says 25 trains; a 2026 maintenance tender copy also states 25 [S01-S03]. The tender PDF is third-party hosted. |
| Trainset configuration | Publicly available | KMRL tender copy states 3-car composition [S03]. |
| Trainset names | Publicly available | KMRL lists 25 river names [S01]. Treat these as names, not system IDs. |
| Numeric train/rake IDs, car IDs and serial numbers | Requires KMRL permission | No authoritative public mapping was found. |
| Rolling-stock specifications | Publicly available | KMRL, Alstom and the 2011 DPR publish partial specifications, but train length/capacity values conflict; confirm approved as-built values before modeling [S01, S04, S09]. |
| Fitness-check and A1-B5 service periodicities | Publicly available | Stated in the tender copy [S03, p. 2]. The contract copy is not authenticated against an official-hosted original; the annual schedule-count table also conflicts with the periodicities [S03, pp. 2-4]. |
| Actual per-train fitness status and certificate records | Requires KMRL permission | A schedule or system-level electrical clearance is not a train-by-train certificate/status record. |
| Publicly documented safety activity | Publicly available | KMRL report describes training, audits and drills; tender copy includes safety scope. Detailed operational release criteria were not found [S03, S08]. |
| Signalling/telecom clearance requirements and current sign-offs | Requires KMRL permission | Historical DPR describes proposed systems, but no current KMRL-specific induction/clearance workflow was verified. |
| System-level electrical clearance references | Publicly available | KMRL Annual Report reports two EIG references for electrical installation/third-rail energization [S06, p. 26]; underlying records were not separately inspected. |
| Maintenance location | Publicly available | Muttom Depot is named in the current tender copy [S03]. |
| As-built depot layout, actual inspection bay and stabling track arrangements | Requires KMRL permission | Public DPR layouts are historical design plans, not a current as-built drawing [S04, pp. 244-258]. |
| Inspection/workshop/stabling design assumptions | Publicly available | 2011 DPR includes planned bay dimensions, line counts and equipment; do not treat as installed capacity without confirmation [S04]. |
| Tender-documented maintenance and cleaning schedules | Publicly available | Current tender copy contains service periodicities, work scope and cleaning intervals [S03]. Actual completed job/cleaning events are not given. |
| Actual maintenance records, work orders, component histories and system-of-record details (including IBM Maximo) | Requires KMRL permission | No public Maximo reference or job-card data was verified; Annual Report describes other KMRL inventory/document tools [S06]. |
| Actual per-train mileage and component wear | Requires KMRL permission | Actual odometer/telemetry and inspection histories were not found publicly. |
| Mileage-based maintenance due state | Can be derived from other data | Derive only after obtaining each train’s mileage and the validated current maintenance rules/last-completed work. The DPR’s 2011 figures are not a substitute [S04]. |
| Bogie, brake, HVAC and damper wear/maintenance limits | Requires KMRL permission | Public sources mention work areas, but not verified current component-level wear limits/intervals. |
| Historical mileage-based planning values | Publicly available | The DPR gives conceptual 300 km/train/day and 5,000/15,000/420,000 km assumptions [S04, pp. 244-247]; they are dated design estimates. |
| Advertising formats/opportunity | Publicly available | KMRL public page offers train wraps, interior/digital displays and audio sponsorship [S10]. |
| Current branding allocation and actual advertising commitments | Requires KMRL permission | A 2023 secondary report claims exclusive train-branding rights up to seven years, but the executed contract and current train assignments were not found [S11]. |
| Cleaning procedures/frequency described in tender | Publicly available | Tender copy lists monthly internal/external cleaning, two-monthly underframe and six-monthly roof cleaning, among other items [S03, p. 21]. |
| Current cleaning plant throughput, capacity, availability and logs | Requires KMRL permission | The DPR lists planned washing equipment; no as-built capacity or completed cleaning records were found [S04, p. 257]. |
| Train requirement from a timetable/headway and turnaround inputs | Can be derived from other data | Requires a valid timetable, route/run time, turnaround/layover rules and operating window. KMRL’s GTFS download was not obtained; the site’s displayed link did not resolve to a feed [S10]. |
| Actual train-to-duty allocation, daily operations and fleet-availability history | Requires KMRL permission | Public report gives aggregate snapshots only, not unit-level daily history [S03, S07-S08]. |
| Aggregate 2024-25 operating snapshot | Publicly available | KMRL reports 15 operating trains and 99.98% punctuality; headway is stated as 7 minutes on page 3 and 7 minutes 30 seconds on page 7 [S07-S08]. |
| Failure, delay, cleaning or wear distributions for synthetic experiments | Must be simulated | No validated public per-train history was found. Clearly mark any scenario-generation values as simulated, never as KMRL observations. |

## Practical acquisition boundary

The public sources support a preliminary model schema and a few dated planning constraints, but not a factual train-by-train induction history. To build a KMRL-realistic operational dataset, request an authorized, appropriately scoped export of the fleet master, fitness status, maintenance/work orders, mileage, operating duties, depot geometry/capacity, cleaning records, advertising assignments and relevant clearance workflows. If access is not granted, keep only the source-backed values above and simulate the missing records transparently.
