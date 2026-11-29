# NSF Geometric-Parameter Output Folder Guide for the Closed-Loop Case Study

## Purpose

This README is a navigation guide for the Excel result files from the closed-loop case study stored in the `NSF OUTPUTS` folder. It explains:

- how the folders and case names are organized;
- what each repeated Excel filename contains;
- what contact-point and flange-point files represent; and
- where to find final values, selected points, and iteration histories.

It does not describe the complete project methodology, fitting derivations, source code, or simulation setup.

## Folder Overview

| Folder | Contents | Number of case folders |
|---|---|---:|
| `StraightComponent_Results` | Results for individual straight hat-section components | 26 |
| `CurvedComponent_Results` | Results for individual 90-degree curved hat-section components | 21 |
| `L1_Assembly_(SubAssembly)_Results` | Results for closed L1 subassemblies made from straight and curved portions | 27 |
| `Full_Assembly_Results` | Results for full assemblies formed from the L1 and L2 subassemblies | 27 |

Open the folder matching the required geometry, then open the case folder matching the desired dimensions and material.

## Case-Folder Naming Convention

All dimensional fields are in millimeters unless otherwise stated.

### Straight components

`S_<length>_<hat width>_<material>_<thickness>_<depth>_<simulation export suffix>`

Example: `S_1000_30_DP590_1_25_T-30_Scenario_M-40_21_Sheet_NodeData`

- `S`: straight component
- `1000`: nominal component length
- `30`: hat-section width
- `DP590`: material
- `1`: sheet thickness
- `25`: hat-section depth
- remaining text: simulation/export metadata retained from the source data

### Curved components

`C_<radius>_<hat width>_<material>_<thickness>_<depth>_<simulation export suffix>`

Example: `C_200_30_DP590_1_25_T-30_Scenario_M-40_28_Sheet_NodeData`

- `C`: curved component
- `200`: nominal centerline radius
- remaining dimensional and material fields follow the straight-component convention

### L1 subassemblies

`L1_<radius>_<length>_<hat width>_<material>_<thickness>_<depth>`

Example: `L1_200_1000_40_DP590_1_55`

- `L1`: subassembly identifier
- `200`: nominal centerline radius
- `1000`: nominal straight length
- `40`: hat-section width
- `DP590`: material
- `1`: sheet thickness
- `55`: hat-section depth

### Full assemblies

`L1_<L1 fields>_L2_<L2 fields>`

Example: `L1_200_1000_40_DP590_1_55_L2_200_1000_40_DP590_1_55`

The first block identifies the L1 subassembly and the second identifies the L2 subassembly combined with it.

## Point-Data Terminology

### Contact points

For components and subassemblies, contact points are reduced point sets selected along the relevant hat-section bend or crest tracks. They represent the geometric locations used for zone, line, arc, and loop evaluations rather than every node in the original simulation export. Full-assembly calculations instead use selected flange or free-edge points, as described in the next section.

- `Inner`: track toward the inside of the component or loop.
- `Outer`: track toward the outside of the component or loop.
- `S` and `S2`: the two long straight portions of a subassembly.
- `C`, `C2`, `C3`, and `C4`: the four 90-degree curved portions.
- `PositiveYEnd`: the two curved portions forming the positive-Y 180-degree end.
- `NegativeYEnd`: the two curved portions forming the negative-Y 180-degree end.
- `TrueArc`: the actual curved portion.
- `VerticalOverlap`: curved-component extension associated with a vertical straight portion.
- `HorizontalOverlap`: curved-component extension associated with a top or bottom connector portion.
- `TopConnector` and `BottomConnector`: grouped horizontal-overlap points used as the two connector-line portions.

### Flange points

Flange or free-edge points are boundary points selected from the mating flanges of the L1 and L2 subassemblies in a full assembly. They are distinct from the bend-contact tracks used for components and subassemblies and carry the geometric information used for the full-assembly parameters. The points depicted along the inner and outer boundaries in Figure 3 of the geometric-parameter document are representative edge-point locations, not points from one specific data case.

- `flange_boundary_points.xlsx` contains the outer flange-boundary groups used for the full-assembly planar zone and side-line results.
- `aligned_flange_points_for_3d_3e.xlsx` contains the combined L1/L2 flange datasets used for the 180-degree-end and full-loop fits.
- `RigidAlignment` sheets record the rigid Z translation used to represent the two mating flanges as aligned.
- `Z before alignment` preserves the original coordinate, while `Rigid Z shift applied` records the applied alignment shift.

## Common Workbook Navigation

Many fitting workbooks use the same sheet structure:

- `Metadata`: nominal geometry, reference centers, tolerances, and fit identification.
- `Summary` or `FinalSummary`: final converged result for each fitted group.
- `InnerAssignments` / `OuterAssignments`: points assigned to each fit and their inclusion status.
- `InnerIterations` / `OuterIterations`: complete iteration-by-iteration convergence history.
- `AllIterations`: multiple fitting histories stored in one sheet.
- `FinalFittedLines`: final line from each iteration history.
- `AngleComponents`: reported angular comparisons.
- `RigidAlignment`: original mating-flange positions and applied rigid shifts.

For a final value, use `Summary`, `FinalSummary`, or `FinalFittedLines`. If a workbook provides only an iteration sheet, the row with the largest `iteration` number is the final recorded result.

### Coordinate and unit labels

- Coordinates, translations, radii, offsets, zone sizes, and distances are in millimeters.
- Output angles explicitly labeled `(deg)` are in degrees.
- Rotational SDT fields in detailed fitting histories may be stored in radians; use the sheet header and associated output file labels.
- Final reported results use the original global XYZ data frame.
- Columns ending in `_fit` retain intermediate values from the temporary right-handed fitting frame; use the corresponding columns without `_fit` for results transformed back to the original global XYZ frame.
- `L, M, N, P, Q, R` are the six reported Plucker-coordinate fields for a fitted line/profile.
- `Lsum` is the recorded least-squares error measure for that iteration.

## Straight-Component Files

| File | Contents |
|---|---|
| `contact_points.xlsx` | Selected inner and outer straight-component contact-point coordinates. |
| `1(a)_parameter_1_planar_zone.xlsx` | Planar-zone normal, plane offset, and zone size for the selected contact points. |
| `1(b)_parameter_2_fitted_lines.xlsx` | Flat `AllIterations` record containing the complete inner and outer line-fitting histories. |
| `1(b)_fitted_lines_combined.xlsx` | Inner and outer line iterations on separate sheets plus `FinalFittedLines`. Use this file for convenient final line results. |
| `1(c)_parameter_3_twist_angle.xlsx` | Twist angle between the fitted inner and outer lines, reported in degrees, with line-validity fields. |

## Curved-Component Files

| File | Contents |
|---|---|
| `contact_points.xlsx` | All selected inner/outer points, separated into true-arc, fit-arc, vertical-overlap, and horizontal-overlap sheets. |
| `1(d)_combined_zone_fit.xlsx` | Combined planar-zone normal, plane offset, and zone size. |
| `1(e)_separate_zone_fits.xlsx` | Separate inner and outer planar-zone results. |
| `1(f1)_arc_fit_normal_angles.xlsx` | The two requested angular components between the inner and outer fitted-arc normals; any scalar normal-angle field is retained as supplemental information. |
| `1(f2)_arc_fit_inner.xlsx` | Complete inner true-arc fitting history, including global SDTs, fitted radius, radius change, normal, and error. |
| `1(f2)_arc_fit_outer.xlsx` | Complete outer true-arc fitting history, including global SDTs, fitted radius, radius change, normal, and error. |
| `1(g)_cross_section_lines.xlsx` | Six selected points, three inner-to-outer cross-section lines, two-point line equations, and line-to-plane angles. |

## L1 Subassembly Files

| File | Contents |
|---|---|
| `straight_contact_points.xlsx` | Contact points for `S`, `S2`, and their combined dataset. |
| `curved_contact_points.xlsx` | Contact points for `C` through `C4`, grouped 180-degree ends, true arcs, overlap regions, connector groups, and inferred arc centers. |
| `2(a)_combined_straight_zone_fit.xlsx` | One planar-zone result for the combined straight portions. |
| `2(b)_straight_portion_zone_fits.xlsx` | Separate planar-zone results for `S` and `S2`. |
| `2(c)_straight_normal_twist_angle.xlsx` | Twist angle between the two straight-portion zone normals. |
| `2(d)_combined_180_end_zone_fits.xlsx` | One planar-zone result for each complete 180-degree end. |
| `2(e)_PositiveYEnd_discontinuous_arc_fit.xlsx` | Detailed inner and outer discontinuous true-arc fit for the positive-Y end, including assignments, final summaries, and iterations. |
| `2(e)_NegativeYEnd_discontinuous_arc_fit.xlsx` | Detailed inner and outer discontinuous true-arc fit for the negative-Y end. |
| `2(e)_discontinuous_arc_fit_summary.xlsx` | Combined final results, angle components, and all iterations from both 180-degree-end fits. |
| `2(f)_inner_outer_180_end_zone_fits.xlsx` | Separate inner and outer planar-zone results for each 180-degree end. |
| `2(g)_180_end_normal_angle_components.xlsx` | X- and Y-angle components comparing the relevant 180-degree-end zone normals. |
| `2(h)_inner_full_loop_fit.xlsx` | Complete inner full-loop fit, point assignments, final summary, and iteration history. |
| `2(h)_outer_full_loop_fit.xlsx` | Complete outer full-loop fit, point assignments, final summary, and iteration history. |
| `2(h)_fit_angle_components.xlsx` | Angular comparison between the inner and outer full-loop fitted-profile normals. |

## Full-Assembly Files

| File | Contents |
|---|---|
| `flange_boundary_points.xlsx` | Aligned L1/L2 outer flange-boundary points, left/right side groups, line-fit groups, and rigid-alignment information used for `3(a)` through `3(c)`. |
| `aligned_flange_points_for_3d_3e.xlsx` | Aligned inner/outer flange datasets for all straight and curved portions, fitted arc centers, radius calculations, and rigid-alignment information used for `3(d)` and `3(e)`. |
| `3(a)_combined_flange_zone_fit.xlsx` | Full-assembly flange planar-zone normal, plane offset, and zone size. |
| `3(b)_aggregated_side_line_fit.xlsx` | Flat iteration record for the two aggregated full-assembly side-line fits. |
| `3(b)_aggregated_side_line_fit_combined.xlsx` | Separate most-negative-X and largest-X line histories plus `FinalFittedLines`. Use this file for convenient final line results. |
| `3(c)_straight_line_twist_angle.xlsx` | Twist-angle and signed angular comparison between the two flange-fitted side lines. |
| `3(d)_PositiveYEnd_combined_flange_fit.xlsx` | Detailed inner and outer combined-flange fit for the positive-Y 180-degree end. |
| `3(d)_NegativeYEnd_combined_flange_fit.xlsx` | Detailed inner and outer combined-flange fit for the negative-Y 180-degree end. |
| `3(d)_fit_angle_components.xlsx` | X- and Y-angle components and acute normal-angle comparisons for the `3(d)` fits. |
| `3(e)_inner_full_loop_fit.xlsx` | Complete inner full-assembly loop fit, assignments, final summary, and iteration history. |
| `3(e)_outer_full_loop_fit.xlsx` | Complete outer full-assembly loop fit, assignments, final summary, and iteration history. |
| `3(e)_Twist_Difference.xlsx` | Final global-frame inner and outer SDTs, signed outer-minus-inner `deltathetax` and `deltathetay` differences in degrees, and geometric-center distance `D` in millimeters. Values are stored as static results. |

## Quick Lookup

- Need the selected geometric points: open a `contact_points`, `flange_boundary_points`, or `aligned_flange_points` workbook.
- Need only a final fit: open the `Summary`, `FinalSummary`, or `FinalFittedLines` sheet.
- Need convergence history: open an `Iterations` or `AllIterations` sheet.
- Need the fitted radius or radius change: open the applicable arc/full-loop fit `Summary` or final iteration row.
- Need a planar-zone size or normal: open the corresponding zone-fit workbook.
- Need an angle: open the parameter file containing `twist_angle`, `normal_angles`, or `angle_components`.
- Need the new inner/outer full-loop SDT difference: open `3(e)_Twist_Difference.xlsx`.

## Notes

- Each case folder is self-contained; Excel files can be opened independently.
- Positive and negative signs are meaningful for outputs explicitly labeled as signed.
- Do not infer units from magnitude alone; use the column header.
- Simulation/export suffixes are retained only to preserve traceability to the original exported dataset.
