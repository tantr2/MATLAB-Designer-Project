# Development progress

**Week ending 4 December 2026.** This is a retrospective of the project work available for this update. The repository setup, concept graphic, feature sequence and submitted source are documented on 4 December. The uploaded App Designer file records creation at **14:51** and the final layout save at **15:58** Bangkok time. Individual stages are listed in implementation order.

| Stage | What I added and checked |
| --- | --- |
| 1. Scope and layout | I chose the Cessna 172S sample and planned a loading-station schematic next to a normal-category CG envelope. I added the project brief, concept mockup and requirements checklist to the repository. |
| 2. Inputs and calculation | I created numeric fields for the front and rear seats, fuel, and baggage A and B. I wired the Calculate button to the weight-and-moment calculation and corrected the field names. The first popup showed 2,192 lb and 38.90 in. |
| 3. Takeoff plot | I added the takeoff envelope and a point showing the current loading. I connected the plot to the App Designer axes and added an envelope status. A 400 lb rear-seat test put the aircraft over the weight limit at 2,592 lb. |
| 4. Validation and example | I added fuel and baggage limits and a Load POH Example button. Then I added value-change callbacks to the five original inputs so their edits could redraw the output. |
| 5. Loading schematic | I added the Cessna loading-station image and labeled every reference arm in inches. The schematic explains why the same weight gives a different moment at a different station. |
| 6. Fuel burn and landing | I added fuel burned, computed remaining fuel and its moment, and drew the CG path between takeoff and projected landing. I added a separate landing envelope graph. |
| 7. Loading table and summary plot | I added the payload, zero-fuel, takeoff, fuel and landing data to the table. I gave the envelope plots common axis limits and added the CG-versus-fuel-burn graph. |
| 8. Documented run | With the POH loading and 12 US gal burned, the app showed 2,550 lb at 44.25 in at takeoff and 2,478 lb at 44.14 in for landing, a 0.11 in forward shift. The report compares those outputs with hand calculations. |
| 9. Final layout | I aligned and resized the takeoff and landing plot panels, aligned the CG trend plot, and repositioned the controls, loading table and schematic. The App Designer source comparison shows the same calculation callbacks. |

[App source](MATLAB/weight_app.mlapp) · [Loading schematic](MATLAB/C172S_Loading_Stations.png) · [Report and actual app screenshot](C172S_Weight_and_Balance_Report.pdf)

## Remaining before submission

- Exercise the invalid-input cases in the final build and record those runs. The source contains the checks.
- Add the full group member names to the report.
- Confirm the installer format accepted by the course and verify installation with the schematic included. The ZIP supplied for this update contains an editable .mlapp and the image.
