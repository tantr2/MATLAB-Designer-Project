# Cessna 172S NAV III Weight & Balance

MATLAB App Designer project for **2145218 Scientific Programming**. Submission deadline **7 December 2026**.

| Group member | Student ID |
| --- | --- |
| Bannawat Luechoowong | 6838166921 |
| Chiraphon Suphagrum | 6838038221 |

## Submission files

| Deliverable | File |
| --- | --- |
| Group project report | [Thames_Cessna_172S_Weight_Balance Report.pdf](Thames_Cessna_172S_Weight_Balance%20Report.pdf) |
| Editable MATLAB app | [weight_app.mlapp](MATLAB/weight_app.mlapp) |
| Required loading-station image | [C172S_Loading_Stations.png](MATLAB/C172S_Loading_Stations.png) |
| Development record | [DEVELOPMENT.md](DEVELOPMENT.md) |

**Installer status:** An app installer has yet to be uploaded to this repository. The course requires one installation file and one PDF report per group through MyCourseville. Packaging and installation instructions appear below. MyCourseville submission is tracked outside this repository.

The group report linked above includes the named authors, the implemented interface, theory, a user guide, hand calculations and screenshots of validation messages. The earlier [supporting report](C172S_Weight_and_Balance_Report.pdf) is retained as project history.

## Purpose and implemented components

The app calculates how passenger, baggage and fuel loading affect the longitudinal center of gravity (CG) of a sample Cessna 172S NAV III aircraft.

| Component | What it provides |
| --- | --- |
| Six numeric inputs | Front seats, rear seats, baggage A and B in lb; takeoff fuel and fuel burned before landing in US gal. |
| Calculate button | Recomputes the weights, moments, CG positions and envelope checks. |
| Load POH Example button | Populates the published sample takeoff loading. The fuel-burn field keeps the value already entered. |
| Takeoff CG graph | Aircraft weight against CG, with the normal-category envelope, takeoff point and fuel-burn path. |
| Projected landing CG graph | Landing weight and CG after the entered fuel burn, with a separate envelope check. |
| Fuel-burn summary graph | CG versus fuel burned and the signed CG shift from takeoff to landing. |
| Loading table | Basic empty aircraft, individual payload items, total payload, zero fuel, takeoff fuel, takeoff condition, fuel burned, remaining fuel and projected landing. |
| Loading-station schematic | The datum and reference arms, labeled in inches aft of datum. |
| Input validation | Actionable alerts for fuel and baggage limits. Invalid entries clear the previous graphs and table. |

All six inputs have value-change callbacks in the current source. Press Enter or leave an edited field to commit a change and refresh the results.

## Run the source in MATLAB

Use **MATLAB R2026a** with App Designer.

1. On this repository page, select **Code → Download ZIP**, then extract the ZIP.
2. Keep `weight_app.mlapp` and `C172S_Loading_Stations.png` together in the extracted `MATLAB` folder.
3. In MATLAB, browse to that folder in the **Files / Current Folder** panel.
4. Open `weight_app.mlapp` in App Designer and click **Run**.
5. Click **Load POH Example**, enter **12** for fuel burned, then click **Calculate**.

The graphs and table populate after a calculation. If the aircraft picture is missing, check that the PNG remains alongside the app.

## Install and launch a packaged app

Once the group supplies the packaged installer, install it in MATLAB R2026a.

1. Open MATLAB and select **Apps → Install App**.
2. Select the packaged `.mltbx` file and follow the installer prompts. Alternatively, double-click the package in MATLAB’s Files panel.
3. Open the **Apps** tab and click the installed app’s icon.
4. Use **Load POH Example** and the 12 US gal fuel-burn case below to check the installed copy, including the aircraft image.

### Create the installer

1. Open the current `MATLAB/weight_app.mlapp` in App Designer.
2. Select **Designer → Share → MATLAB App**.
3. Enter the app details and verify that `C172S_Loading_Stations.png` appears among the required files. Add it if needed.
4. Click **Package**. MATLAB R2026a places the `.mltbx` and packaging log in the `release` folder beside the app.
5. Install the package and exercise the sample and invalid-input cases before uploading the installer.

The assignment brief names **.mlappinstall**. MATLAB R2026a creates **.mltbx** for a new app package. The group should confirm the accepted extension with the instructor before submitting. [MATLAB R2026a packaging and installation documentation](https://www.mathworks.com/help/releases/R2026a/matlab/creating_guis/package-apps-in-app-designer.html)

## Theory, aircraft data and assumptions

The sample basic empty aircraft has a weight of **1,642 lb** and a moment of **62,600 lb·in**. Front and rear seating arms are **37 in** and **73 in**. Baggage A and B arms are **95 in** and **123 in**. Usable fuel has an arm of **48 in** and is modeled at **6 lb/US gal**. Passenger and baggage positions stay fixed during the fuel-burn calculation.

For each item, `moment = weight × arm`. Aircraft CG is `total moment / total weight`. The zero-fuel condition combines the basic empty aircraft with passengers and baggage. Takeoff adds usable fuel. Landing subtracts the burned fuel and its moment.

The forward limit is **35.0 in** through **1,950 lb**, increasing linearly to **41.0 in** at **2,550 lb**. The aft limit is **47.3 in**. The maximum takeoff and landing weight in this model is **2,550 lb**. The graphs use the handbook envelope’s 1,500 lb lower plotting edge and include boundary points through `inpolygon`.

The report defines the equations, symbols and units in Sections 2–4. This educational model uses the handbook’s sample aircraft and fixed station arms.

## Validation and expected results

Start with **Load POH Example**, then set fuel burned to **12 US gal**.

| Input | Value |
| --- | --- |
| Front seats | 340 lb |
| Rear seats | 310 lb |
| Baggage A / B | 56 lb / 0 lb |
| Takeoff usable fuel | 202 / 6 US gal, displayed as about 33.67 |
| Fuel burned before landing | 12 US gal |

| Quantity | Hand calculation / expected output |
| --- | --- |
| Payload | 340 + 310 + 56 = **706 lb** |
| Zero-fuel weight / moment | **2,348 lb / 103,130 lb·in** |
| Zero-fuel CG | 103,130 / 2,348 = **43.92 in** |
| Takeoff weight / moment | **2,550 lb / 112,826 lb·in** |
| Takeoff CG | 112,826 / 2,550 = **44.25 in**, within the envelope |
| Burned / remaining fuel | **72 lb / 130 lb** |
| Landing weight / moment | **2,478 lb / 109,370 lb·in** |
| Landing CG | 109,370 / 2,478 = **44.14 in**, within the envelope |
| CG shift | Approximately **−0.11 in**, meaning forward |

Figure 1 and Section 7 of the group report compare these values with actual app outputs. The handbook’s rounded moment table yields **44.24 in** at takeoff; calculation from the individual arms yields **44.25 in** at two decimal places.

The takeoff CG is **44.25 in aft of datum**, about **3.75 in forward of the 48 in fuel arm**. Removing fuel at that arm moves the CG forward in this example.

| Invalid input | Expected response |
| --- | --- |
| Negative or nonfinite value | Numeric-input warning and cleared output. |
| Takeoff fuel above 53 US gal | Takeoff fuel limit warning. |
| Fuel burned above takeoff fuel | Fuel-burn warning. |
| Baggage B above 50 lb | Baggage B limit warning. |
| Combined baggage above 120 lb | Combined baggage limit warning. |

Figures 2 and 3 of the group report show the baggage B and excess-fuel-burn alerts. A valid numeric loading outside the envelope is displayed with **Outside envelope**.

## Course requirements and evidence

| Required component | Evidence |
| --- | --- |
| Interactive App Designer application | Six inputs, two buttons and value-change callbacks in the app source. |
| Correct numerical calculations | Report Sections 3 and 7, equations and hand-calculation comparison. |
| At least one labeled graphical plot | Three calculated plots with axes, units and titles; envelope plots also have legends. |
| Input validation and error handling | Checks in the Calculate callback; alert screenshots in the report. |
| Organized interface with units | Figure 1, the input labels, schematic, output table and graph labels. |
| Report introduction and scope | Section 1. |
| Theory, assumptions, symbols and units | Sections 2–4. |
| User guide | Section 5 and the run/install instructions above. |
| Validation against hand calculations | Section 7. |
| Conclusion and possible improvements | Section 8 gives the conclusion. Improvements are described below. |
| All group members named | Report cover and the member table above. |
| R2026a-compatible installation file | Upload the packaged installer and verify its installation. |
| One installer and one PDF in MyCourseville | Complete the course submission by 7 December 2026. |

## Conclusion and potential improvements

The demonstrated run reproduces the hand calculations to the displayed precision and shows the forward CG shift caused by fuel burn. Future improvements could add adjustable seat arms, field-specific negative-input messages, a reset for the fuel-burn field when loading the example, and a compact layout for smaller screens.

## Development and original concept

[Development history](DEVELOPMENT.md) records the feature additions in order. The original [concept mockup](assets/C172S_Weight_and_Balance.png) illustrates the planned layout. The group report’s figures show the implemented app.

## Reference

Cessna Aircraft Company. *Cessna Model 172S NAV III Pilot’s Operating Handbook*, publication 172SPHAUS-05, Sections 2 and 6, Figures 6-3, 6-5 and 6-8. [View handbook](https://edwardsfss.com/wp-content/uploads/2024/01/Cessna-172-Pilot-Operating-Handbook.pdf#page=190)

## Work distribution

The following distribution follows the files and messages recorded in the GitHub history. Dates use Bangkok time.

| Group member | GitHub account | Recorded contributions | Commit evidence |
| --- | --- | --- | --- |
| Chiraphon Suphagrum — 6838038221 | `tantr2` | Set up the repository and project concept, added the loading-station visual and requirements checklist, and uploaded the first complete App Designer implementation with the takeoff, landing and fuel-burn graphs, loading table and validation logic. Added the supporting report and development record, revised the app layout, and prepared the README submission guide. Recorded on 4–6 December 2026. | [Concept and visual](https://github.com/tantr2/MATLAB-Designer-Project/commit/cf13e85a1c7407debcbf1cf457ca76c8ac3defc1), [initial app and supporting report](https://github.com/tantr2/MATLAB-Designer-Project/commit/fcc24eb2db06dcc44ad793f317a5cc5844eb065e), [layout revision](https://github.com/tantr2/MATLAB-Designer-Project/commit/738930784c49f4be1d1173ca11fdbbbabafcfb6f), [submission guide](https://github.com/tantr2/MATLAB-Designer-Project/commit/e287dba8a23123ec763446ced2c4f1ab465f92ef) |
| Bannawat Luechoowong — 6838166921 | `ThamesL` | Revised the app by resizing the loading table and connecting the fuel-burn value-change callback. Prepared and uploaded the group PDF report with both members’ names, theory, user guide, hand-calculation validation and screenshots. Recorded on 5 December 2026. | [Table and fuel-burn callback update](https://github.com/tantr2/MATLAB-Designer-Project/commit/f026ac2b49ddc0366bd1c8aab07c13ad9c7833f9), [group report upload](https://github.com/tantr2/MATLAB-Designer-Project/commit/9ef7d807516fccc4e04c79d8377e5f769bf43bee) |

The app was initially uploaded as a complete `.mlapp` snapshot. Its incremental feature sequence is described in [DEVELOPMENT.md](DEVELOPMENT.md). Commit dates record repository activity; the entries above attribute the documented changes and uploads.
