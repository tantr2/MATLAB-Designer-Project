# Cessna 172S Weight & Balance

MATLAB App Designer group project for **2145218 Scientific Programming**. Due **7 December 2026**.

## App concept

> **Concept only.** The diagram, CG graph, and displayed values illustrate the proposed app. The plotted point is a published handbook example. No live MATLAB output is shown.

Show a blueprint-style Cessna 172S NAV III loading diagram alongside an interactive **normal-category takeoff center-of-gravity (CG) chart**. As the user edits a load, update the loading totals and move the plotted CG point. Moving the same bag from Area A to Area B should shift the point aft at the same total weight.

![Cessna 172S concept mockup showing loading stations and a handbook sample point on the CG envelope](assets/C172S_Weight_and_Balance.png)

*Concept mockup using published handbook data.*

## Requirements checklist

### MATLAB app

- [ ] Build the app in MATLAB App Designer with a clear layout, labeled controls, and units.
- [ ] Load the Cessna 172S NAV III sample aircraft's basic empty weight, moment, and station arms from one POH revision.
- [ ] Add inputs for front-seat and rear-seat weights, usable fuel, and baggage in Areas A and B. Include sensible defaults and a **Load Example** button.
- [ ] Calculate and display each load's moment, total takeoff weight, total moment, and loaded CG.
- [ ] Show the aircraft loading schematic and at least one readable plot. For this app, plot takeoff weight against CG with labeled axes, units, a title, and a legend.
- [ ] Update the CG point when the inputs change and identify which limit is exceeded when the loading falls outside the normal-category envelope.
- [ ] Reject missing, nonnumeric, or negative inputs and enforce the fuel capacity and individual and combined baggage limits. Show the affected field and the allowed value or range, and block calculations until inputs are valid.

### Testing and hand-calculation validation

- [ ] Reproduce the POH sample takeoff result of **2,550 lb** and approximately **44.24 in aft of datum**. Document the expected result, app result, and any rounding tolerance.
- [ ] Test a typical load, a point on an envelope boundary, an overweight load, and an aft-CG load.
- [ ] Test missing or invalid inputs and exceeded baggage limits. Confirm the app shows the appropriate message and keeps running.
- [ ] Move the same bag from Area A to Area B and verify that total weight stays constant while CG moves aft.

### PDF report

- [ ] Write the **introduction** with the project's purpose and scope.
- [ ] Explain the **theory** with equations, assumptions, symbols, units, and POH references.
- [ ] Write a **user guide** showing how to enter a load and interpret the outputs and graph.
- [ ] Include **validation** comparing actual app outputs against hand calculations.
- [ ] Write the **conclusion** with results and possible improvements. Include all group members' names.

### Packaging and submission

- [ ] Package the app as one **.mlappinstall** file per group and verify it installs and runs in **MATLAB R2026a**.
- [ ] Export one final **PDF report** per group and check that both files open.
- [ ] Submit both files in **MyCourseville by 7 December 2026**.

## Calculation and verification

For each load, calculate moment as weight times arm. Add the basic empty moment and all loading moments, then divide by total weight to find loaded CG. Keep units consistent in pounds, inches, and pound-inches. The POH records moment divided by 1,000 in its sample table.

The POH example gives **2,550 lb**, **112,800 lb·in**, and **44.24 in aft of datum** after taxi fuel. Compare app results with the printed example and document any rounding tolerance. Also test an overweight case, an aft-CG case, a boundary point, and invalid baggage inputs.

This is a classroom model based on the POH sample aircraft. Use the aircraft's actual records and approved materials for operational weight and balance.

## Reference

[Cessna 172S NAV III Pilot’s Operating Handbook](https://edwardsfss.com/wp-content/uploads/2024/01/Cessna-172-Pilot-Operating-Handbook.pdf#page=190), Sections 2 and 6, Figures 6-3, 6-5, and 6-8.
