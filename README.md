# Cessna 172S Weight & Balance

MATLAB App Designer group project for **2145218 Scientific Programming**. Due **7 December 2026**.

## App concept

> **Concept only.** The diagram, CG graph, and displayed values illustrate the proposed app. The plotted point is a published handbook example. No live MATLAB output is shown.

Show a blueprint-style Cessna 172S NAV III loading diagram alongside an interactive **normal-category takeoff center-of-gravity (CG) chart**. As the user edits a load, update the loading totals and move the plotted CG point. Moving the same bag from Area A to Area B should shift the point aft at the same total weight.

![Cessna 172S concept mockup showing loading stations and a handbook sample point on the CG envelope](assets/C172S_Weight_and_Balance.png)

*Concept mockup using published handbook data.*

## First version

- Use one sample aircraft with fixed station arms from the Pilot’s Operating Handbook (POH).
- Accept front- and rear-seat weights, usable fuel, and weights for baggage areas A and B.
- Show each item's moment, total takeoff weight, total moment, and CG in inches aft of datum.
- Plot the normal-category envelope with CG on the horizontal axis and loaded weight on the vertical axis. Show the current loading and identify which limits are exceeded.
- Include a **Load Example** control. Validate missing or invalid values and check both individual and combined baggage limits.
- Use the blueprint as the station reference and redraw the CG point in MATLAB when inputs change.

## Calculation and verification

For each load, calculate moment as weight times arm. Add the basic empty moment and all loading moments, then divide by total weight to find loaded CG. Keep units consistent in pounds, inches, and pound-inches. The POH records moment divided by 1,000 in its sample table.

The POH example gives **2,550 lb**, **112,800 lb·in**, and **44.24 in aft of datum** after taxi fuel. Compare app results with the printed example and document any rounding tolerance. Also test an overweight case, an aft-CG case, a boundary point, and invalid baggage inputs.

This is a classroom model based on the POH sample aircraft. Use the aircraft's actual records and approved materials for operational weight and balance.

## Course submission

Submit one MATLAB R2026a-compatible **.mlappinstall** and one **PDF report** per group through MyCourseville. The report should include an introduction, theory and assumptions, a user guide, hand-calculation validation, and a conclusion. Include all group members' names.

## Reference

[Cessna 172S NAV III Pilot’s Operating Handbook](https://edwardsfss.com/wp-content/uploads/2024/01/Cessna-172-Pilot-Operating-Handbook.pdf#page=190), Sections 2 and 6, Figures 6-3, 6-5, and 6-8.
