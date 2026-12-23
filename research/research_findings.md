# KMRL Train Induction Planning: Public Research Findings

**Research date:** 2026-12-23  
**Scope:** Publicly accessible KMRL-specific material first; non-KMRL sources are included only as supplier/industry context. No private systems or records were accessed.

The source IDs below resolve to original URLs and confidence/verification notes in [`source_registry.csv`](source_registry.csv). Downloaded originals and page captures are in [`raw/public_documents/`](../raw/public_documents/). “Verified” below means that the cited source states the fact; it does not make a historical design proposal an as-built fact or a tender requirement a completed maintenance record.

## Executive summary

- The current KMRL project page and a 2026 KMRL maintenance tender listing/copy describe a fleet of **25 trains, each in a 3-car composition**. KMRL publishes train names, but no stable rake numbers, car serials or asset IDs were found.
- KMRL’s 2024-25 O&M report states that **15 trains were operating**. It reports 7 minutes on page 3 and 7 minutes 30 seconds on page 7, so the precision is inconsistent. This is an operating snapshot, not a 25-train availability history or a record of each train’s fitness.
- The 2026 tender copy lists Train Fitness Check and A1-B5 intervals and cleaning frequencies. The copy is hosted outside KMRL; KMRL’s public tender index confirms the tender title and reference, but an official-hosted copy was not retrieved. One annual-schedule table in the copy does not reconcile with the stated periodicities and should not be used for workload calculations until confirmed by KMRL.
- KMRL’s 2011 DPR contains detailed **conceptual** maintenance-depot layouts, equipment, mileage assumptions and maintenance intervals. Those are design planning assumptions, not verified present-day depot geometry, installed capacities or current maintenance rules.
- Public sources provide limited safety and system-level clearance information. KMRL’s 2024-25 Annual Report reports EIG clearances for electrical installations/third-rail energization. No current train-by-train fitness certificates or complete signalling/telecom induction-clearance workflow were located.
- No public per-set odometer, duty allocation, completed job card, defect, availability, component wear, or cleaning log was found. IBM Maximo use was not verified; KMRL sources mention other digital inventory/document systems.

## Source notes

- **[S01]** [KMRL project page](https://corporate.kochimetro.org/the-project) — saved page: `raw/public_documents/kmrl_project_webpage.html`.
- **[S02]** [KMRL tender listing, ref. 2526-0313-TEND](https://kochimetro.org/tenders/index.php?search_not_ref=2526-0313-tend) — saved page: `raw/public_documents/kmrl_tender_index_2526-0313.html`.
- **[S03]** [TenderFiles-hosted rolling-stock maintenance tender copy](https://www.tenderfiles.com/TenderDocument/32026/12/3cab9f85-60b0-4d88-8c3e-60877692fc81?FileName=1773138438.pdf) — saved copy: `raw/public_documents/kmrl_rolling_stock_maintenance_tender_2526-0313_copy.pdf`. This is not an official-hosted original.
- **[S04]** [KMRL Phase I DPR (August 2011)](https://www.kochimetro.org/wp-content/uploads/dpr.pdf) — saved PDF: `raw/public_documents/kmrl_phase1_dpr.pdf`.
- **[S05]** [KMRL Phase I EIA executive summary (August 2014)](https://kochimetro.org/wp-content/uploads/2015/03/Executive_Summary_DP_Corrected.pdf.pdf) — saved PDF: `raw/public_documents/kmrl_phase1_eia_executive_summary.pdf`.
- **[S06]** [KMRL Annual Report 2024-25](https://s3-ap-south-1.amazonaws.com/kmrldata/wp-content/uploads/2025/12/04091148/14th-Annual-Report-English-Version.pdf) — saved PDF: `raw/public_documents/kmrl_annual_report_2024-25.pdf`.
- **[S07]** [KMRL O&M Sustainability Report 2024-25, page 3](https://kochimetro.org/emp_portal/Sattva25/files/basic-html/page3.html) — saved HTML page: `raw/public_documents/kmrl_sattva_2024-25_page3.html`.
- **[S08]** [KMRL O&M Sustainability Report 2024-25, page 7](https://kochimetro.org/emp_portal/Sattva25/files/basic-html/page7.html) — saved HTML page: `raw/public_documents/kmrl_sattva_2024-25_page7.html`.
- **[S09]** [Alstom Kochi Metropolis design release (4 September 2015)](https://www.alstom.com/press-releases-news/2015/9/alstoms-metropolis-for-kochi-design-unveiled-for-the-first-time) — saved HTML: `raw/public_documents/alstom_kochi_metropolis_design_release_2015.html`.
- **[S10]** [KMRL commercial/business page](https://corporate.kochimetro.org/business) — saved HTML: `raw/public_documents/kmrl_advertising_webpage.html`.
- **[S11]** [Media4Growth report on train branding rights (11 April 2023)](https://www.media4growth.com/ooh-industry/contracts-investments/podhigai-ads-wins-exclusive-kochi-metro-train-branding-rights-up-to-7-years-6716-60208) — saved HTML: `raw/public_documents/media4growth_kochi_train_branding_2023.html`. Secondary source.
- **[S12]** [RDSO metro safety/technical-clearance procedure URL](https://rdso.indianrailways.gov.in/works/uploads/File/Procedure%20for%20Safety%20Certification%20and%20Technical%20Clearance%20of%20Metro%20Systems.pdf) — direct retrieval returned HTTP 403; not inspected or used as evidence.

## 1. Trainset master information

### Fleet and identifiers

The KMRL project page says there are 25 named trains and lists the names **KRISHNA, TAPTI, NILA, SARAYU, ARUTH, VAIGAI, JHANAVI, DHWANIL, BHAVANI, PADMA, MANDAKINI, YAMUNA, PERIYAR, KABANI, VAAYU, KAVERI, SHIRIYA, PAMPA, NARMADA, MAHE, MAARUT, SABARMATHI, GODHAVARI, GANGA, and PAVAN** [S01]. These are public train names, not confirmed unique fleet-system IDs.

The 2026 tender copy says KMRL has 25 Alstom trains in 3-car composition at Muttom Depot [S03, p. 2]. The KMRL tender index identifies the associated maintenance procurement as ref. 2526-0313-TEND, published 10 March 2026 [S02]. The PDF itself came from a third-party host, so the fleet statement is useful but should be treated as medium-confidence until the original KMRL/GeM attachment is obtained. No physical train numbers, car numbers, serial numbers, or current per-train status records were found.

### Publicly stated specifications and conflicts

KMRL’s project page gives a 66.55 m, 3-coach train, 90 km/h design speed, 35 km/h average speed, and 975 passenger crush capacity per train [S01]. Alstom’s 2015 supplier release describes a 3-car train of about 65 m, open gangway and 136 seats per car [S09]. The KMRL 2011 DPR’s proposed design states 55.5 m train length, 2.7 m width, 3.9 m coach height, 13 t axle load, 180 kW traction motors, regenerative braking, air conditioning, 90 km/h design speed and 80 km/h maximum running speed [S04, p. 14].

These are not a single reconciled specification set: train length differs (55.5/approximately 65/66.55 m), and the DPR’s 600-passenger 3-car design figure [S04, p. 6] differs from KMRL’s current page’s 975 passengers per train [S01]. Alstom’s release says “975 passengers per car,” which conflicts with KMRL’s “per train” figure and is not adopted as a model input [S09]. The 2011 DPR also describes 25 kV AC overhead traction, while KMRL’s 2024-25 Annual Report refers to commissioned third-rail traction and 750 V DC equipment [S04, pp. 6, 230; S06, p. 26]. Do not reuse the DPR’s traction or OHE-specific depot assumptions as current operating rules. Retain the other DPR values as historical design claims and seek approved as-built specifications before engineering or capacity decisions.

## 2. Fitness, safety and signalling/telecom

- The 2026 tender copy lists a Train Fitness Check (TFC) every 15 days, and specifies that maintenance tasks include fitness/service checks and shunting [S03, pp. 1-2]. A periodicity is not proof that any individual train passed a check or is available for service.
- KMRL’s Annual Report 2024-25 reports EIG clearances for energization of electrical installations and the third-rail traction system, referencing `KMRL/EIG-3/PROJ/ASSTSS/2023/002` dated 18 November 2023 and `KMRL/EIG/PROJ/3rd RAIL/2023/02` dated 7 December 2023 [S06, p. 26]. These are reported system/electrical clearances, not train fitness certificates or signalling/telecom clearances; the underlying clearance documents were not separately inspected.
- KMRL’s O&M Sustainability Report says it conducted 216 training batches and carried out safety audits, mock drills and multi-agency security exercises [S08]. It does not publish participant-, train- or certificate-level records.
- The 2011 DPR describes proposed train protection/signalling and depot design arrangements [S04, pp. 6, 98-100, 254]. These are historical design content, not confirmed current operating rules. In particular, do not treat DPR design assumptions as the current KMRL signalling or electrical isolation procedure.
- No current public KMRL induction checklist covering train fitness authorization, signalling/telecom clearance, worksite isolation, return-to-service authorization, or per-set certificate status was found. The RDSO procedure URL in [S12] could not be inspected (HTTP 403) and contributes no verified finding.

## 3. Maintenance and maintenance systems

The 2026 tender copy gives these adopted periodicities [S03, p. 2]:

| Activity | Tender periodicity |
|---|---:|
| Train Fitness Check | 15 days |
| A1 service check | 15 days |
| A2 service check | 1 month |
| B1 service check | 2 months |
| B2 service check | 6 months |
| B3 service check | 12 months |
| B4 service check | 18 months |
| B5 service check | 36 months |
| Train shunting | Average 9 shunts/day (tender planning figure) |

The tender scope describes preventive maintenance, corrective work, periodic overhauling support, consumables, qualified personnel and maintenance at Muttom Depot [S03]. It describes a six-year contract with a one-year extension option [S03, p. 1]; this procurement text is not proof of contract award, execution, or completed work. Its schedule table gives annual schedule counts (including 60 TFC and 300 A1 checks) that do not reconcile with 25 trains and the stated 15-day periodicities [S03, pp. 2-4]. Do not use the annual totals as a workload baseline without KMRL clarification.

KMRL’s 2024-25 Annual Report describes a depot document-management optimizer, K-DIMS for inventory/custody-store activity, and an onboard ATC simulator developed by its STC team [S06, pp. 20-21]. These are documented digital systems; they do not establish use of IBM Maximo. No KMRL public IBM Maximo reference or Maximo job-card export was verified. The Annual Report’s references to these systems also do not expose live fleet or maintenance records.

## 4. Mileage and component wear

The 2011 DPR says its depot maintenance planning assumed approximately 300 km running per train per day. Its conceptual schedule includes an A check at 5,000 km (approximately 15 days), a B check at 15,000 km (approximately 45 days), and intermediate overhaul at 420,000 km (approximately 3.5 years) [S04, pp. 244-247]. Those are dated design assumptions; the newer tender uses day/month service intervals, not a current public per-train odometer series [S03, p. 2].

The tender includes bogie/underframe work, HVAC cleaning/repair support and periodic-overhaul tasks [S03, pp. 1, 21, and annexures], but the documents reviewed do not supply current component-specific wear limits or confirmed bogie, brake, HVAC or damper mileage intervals. The Annual Report/O&M report discusses maintenance initiatives but not per-train component histories [S06-S08]. Actual wear state cannot be computed without actual per-set usage and maintenance data; synthetic failure/wear inputs must be explicitly labelled simulated.

## 5. Branding and advertising

KMRL’s business page offers train and station advertising, including full train wraps, interior panels, digital displays and audio sponsorships [S10]. It is an offer of advertising inventory, not evidence that a specific train is currently committed or branded.

Media4Growth reported on 11 April 2023 that Podhigai Ads had exclusive Kochi Metro train-branding rights “up to 7 years” [S11]. This is secondary reporting. The underlying KMRL tender/contract, effective dates, extensions, minimum advertising commitments, individual train allocations, campaign blackout periods and current assignment status were not located. Do not schedule train unavailability from this report alone.

## 6. Cleaning

The 2026 tender copy specifies heavy internal and external train cleaning monthly, light underframe cleaning every two months, heavy roof cleaning every six months, and WFL deposit cleaning every three or four months per train [S03, p. 21]. The cleaning section is described as optional in the scope, so it is not evidence that the services were contracted or performed at those frequencies.

The 2011 DPR conceptual plant list includes one run-through automatic washing plant for metro cars and one rail-fed bogie wash plant [S04, p. 257]. The DPR also describes local cleaning/water connections at stabling lines and cleaning provisions for HVAC filters [S04, pp. 248-249]. This is planned equipment and layout, not a verified current inventory. No measured cleaning throughput, unit turnaround time, equipment uptime, staffing roster or cleaning-completion log was found.

## 7. Depot, inspection bays, stabling and shunting

The current tender copy identifies Muttom Depot as the rolling-stock maintenance location [S03, p. 2]. The 2011 DPR describes a conceptual depot-cum-workshop: an inspection shed 145 m x 21 m with an initial 3-line bay (two 3-car trains on each line), a workshop shed of similar size, and a 145 m x 57 m stabling shed planned for 11 lines / 22 trains with future expansion [S04, pp. 247-256]. It also lists test, wheel-lathe, lifting, washing and bogie equipment [S04, pp. 252, 254-258].

The DPR’s layouts and capacity are historical planning inputs; the reviewed documents do not provide a current as-built yard drawing, actual line/track IDs, current bay occupancy, turnouts/routes, stabling assignments, or shunting movement logs. Its depot assumptions should not be treated as current track geometry or clearance rules. The 2014 EIA summary notes the Muttom site’s low-lying/waterlogging context and drainage planning [S05, p. 7], but this is environmental project documentation, not a current depot condition report.

## 8. Operations and availability

KMRL’s O&M Sustainability Report 2024-25 reports 15 trains operating [S07-S08]. Page 3 describes the headway as 7 minutes; page 7 says 7 minutes 30 seconds, so preserve the difference rather than presenting both as an exact same measure. Page 7 also reports 99.98% punctuality and safety/training activity [S08]. These are aggregate report statements for the report period; they do not give fleet availability, per-day deployed sets, spares, cancellations, failure-related removals or unit-specific delay.

The tender copy describes revenue service as 06:00-23:00 and an average of nine train shunts per day [S03, p. 2]. These are tender planning statements, not verified actual train duties or daily shunting history. KMRL’s business page advertises GTFS static/realtime data [S10], but its displayed download link did not lead to a GTFS package during this review; no GTFS data was ingested.

Annual reports and project publications provide some dated public operating context, but no train-level operational history, daily fleet availability curve, set-wise mileage or maintenance completion history was found. A headway/timetable and route distance could support a derived train requirement if actual timetable and turnback assumptions are supplied; it cannot establish the historical roster or condition of any KMRL train.

## Modeling guardrails

1. Use 25 three-car trains as a **public KMRL-stated fleet baseline**, but do not fabricate numeric rake IDs; keep public train names separate from asset identifiers.
2. Keep the 2011 DPR’s bay geometry, mileage and maintenance frequencies in a **historical design-input** table. Do not assume they describe the current as-built depot or current maintenance policy.
3. Use current tender periodicities only as tender-documented planning rules, noting the third-party copy and internal annual-count inconsistency.
4. Treat train-level fitness, duty, odometer, fault, cleaning, branding and stabling records as unavailable until KMRL permission or another authoritative public source provides them.
5. Any synthetic records or wear/failure rates used for experimentation must be marked **simulated**, not presented as KMRL history.
