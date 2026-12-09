# ASU Fitting Results from NSF Grant #2030093: GOALI/Collaborative Research: Curating Complex Data Sets for Machine Learning Applied to Flexible Assembly Design and Optimization; 07/01/2024 – 06/30/2025

# Geometric-Parameter Results and Independent Notebooks — Closed-Loop Case Study-(3)

## Purpose and scope

This guide helps readers locate and interpret the **geometric-parameter outputs** produced at Arizona State University (ASU) from finite-element-analysis (FEA) nodal-coordinate exports supplied by The Ohio State University (OSU). The guide supplies:

- the available component, subassembly and full-assembly configurations;
- a map from the **20 geometric-parameter identifiers**, `1(a)`–`1(g)`, `2(a)`–`2(h)`, and `3(a)`–`3(e)`, to their physical meanings;
- illustrated distinctions among source-data axes, local arc frames, temporary fitting frames, and reported output coordinates;
- navigation instructions for contact/flange points, fitted parameters, iteration histories, and notebook examples; and
- public-access/download instructions for a GitHub repository and Wix project page.

The separately supplied code notebooks illustrate **individual parameter calculations**. They are **not** the institutional end-to-end pipeline, the complete ASU/OSU simulation-to-analysis workflow, or an automatic reproduction package for all case folders. The FEA simulation process, original OSU nodal CSV exports, full workflow and proprietary institutional materials are **not included**. The notebooks and results are provided as-is and are not modified by this documentation.

For mathematical derivations and methodology, consult the master's thesis, particularly Chapters 2–4; for the formal parameter list and application, see **Chapter 5, pp. 88–91 and 96–123** (printed page numbers). The short explanations below are descriptive, not substitutes for those derivations.

## Public access and downloads

| **Resource**         | **Purpose**                                                                                | **Access**                            |
|----------------------|--------------------------------------------------------------------------------------------|---------------------------------------|
| GitHub repository    | Public navigation and downloads of approved, standalone notebooks, results and this README | [https://github.com/kathanpatel233213/Geometric_Parameters_Fitting_Results](https://github.com/kathanpatel233213/Geometric_Parameters_Fitting_Results)                   |
| Wix research website | Overview of the work, selected figures and links to source materials                       | [https://geometricresearch.wixsite.com/geometric-parameters](https://geometricresearch.wixsite.com/geometric-parameters)                   |
| Thesis               | Detailed derivations, figures, algorithms and conclusions                                  | [https://keep.lib.asu.edu/items/205414](https://keep.lib.asu.edu/items/205414) |

**GitHub — download the repository:** From the repository's main page choose **Code → Download ZIP**, then extract the ZIP without changing folder names. To obtain one notebook or workbook, browse to its folder and use GitHub's file download/raw-file option. Developers may clone the published repository with `git clone <repository-url>` once a URL is confirmed. Excel results can be inspected without running any notebooks.

**Wix — read and navigate:** The future Wix page will provide the research overview and links to GitHub and the official thesis. The **repository**, not Wix, will be the primary download location for approved files. No public URL is assumed in this working version.

**OSU source data:** OSU Source Data (Case Study 3): The original FEA nodal-coordinate datasets used in this research were generated and provided by The Ohio State University (OSU) as part of the NSF GOALI collaborative research project. The dataset, titled Study 3: Full Loop Assembly, is stored separately on Amazon Web Services (AWS) S3 and contains the simulation data for individual components, subassemblies, and full assemblies. These source datasets are not included in this GitHub repository. Researchers seeking access to the original OSU data should obtain the necessary authorization and download instructions from the OSU research team.

## Simulations, design factors and available case coverage

The nominal design factors follow the OSU Study 3 V1 guide and thesis Table 5.1. Values refer to component/assembly **design names**, not measured post-springback dimensions.

| **Design factor**                            | **Recorded nominal levels** | **Unit** |
|----------------------------------------------|-----------------------------|----------|
| Curved-component/loop centerline radius, `R` | 200, 400, 600               | mm       |
| Straight-component nominal length, `L`       | 600, 800, 1000              | mm       |
| Hat-section width, `W`                       | 30, 40, 50                  | mm       |
| Hat-section depth, `D`                       | 25, 40, 55                  | mm       |
| Material                                     | DP590                       | —        |
| Sheet thickness, `t`                         | 1                           | mm       |

Four independent three-level dimensional factors define **3 × 3 × 3 × 3 = 81 theoretical combinations** for a closed-loop design. This is a potential design space, **not** a statement that 81 full assemblies were successfully simulated or included.

| **ASU output category (folder)**        | **Available case folders** | **Design dimensions present**                     | **Result files per case** | **Total result workbooks** |
|-----------------------------------------|----------------------------|---------------------------------------------------|---------------------------|----------------------------|
| `StraightComponent_Results`             | **26**                     | `L`, `W`, `D`                                     | 5                         | 130                        |
| `CurvedComponent_Results`               | **21**                     | `R`, `W`, `D`                                     | 7                         | 147                        |
| `L1_Assembly_(SubAssembly)_Results` | **27**                     | `R`, `L`, `W`, `D`                                | 14                        | 378                        |
| `Full_Assembly_Results`                 | **27**                     | `R`, `L`, `W`, `D`; identical L1/L2 design fields | 12                        | 324                        |
| **Total**                               | **101**                    | —                                                 | —                         | **979**                    |

**Why 27 rather than 81?** OSU calls the available source a *partial factorial dataset*: not every theoretical design point is represented at every level. The thesis further notes that **some dimensional combinations could not be successfully simulated because of material wrinkling** (Chapter 5, p. 85). Accordingly, the released ASU output archive provides 27 L1 and 27 matching full-assembly configurations, rather than all 81 possibilities.

### Exact 27 available L1 and full-assembly design combinations

The L1 and final-assembly results contain the **same 27 nominal configurations**. In each final assembly, the upper `L2` fields match the lower `L1` fields; the displayed values are in millimeters, with DP590 material and 1 mm thickness throughout.

![Figure 1: Hat-section cross-section dimensions and selected flange/contact points](readme_assets/fig_1_hat_section_dimensions.png)

Figure 1- Nominal hat-section showing cross-section dimensions

| **Case** | **Radius** `R` of curved | **Length** `L` of straight | **Width** `W` of Hat | **Depth** `D` of Hat |
|----------|----------------------------------|------------------------------------|------------------------------|--------------------------|
| 01       | 200                              | 1000                               | 40                           | 55                       |
| 02       | 200                              | 1000                               | 50                           | 25                       |
| 03       | 200                              | 600                                | 30                           | 25                       |
| 04       | 200                              | 600                                | 40                           | 40                       |
| 05       | 200                              | 600                                | 50                           | 40                       |
| 06       | 200                              | 800                                | 30                           | 25                       |
| 07       | 200                              | 800                                | 30                           | 40                       |
| 08       | 200                              | 800                                | 40                           | 25                       |
| 09       | 200                              | 800                                | 50                           | 40                       |
| 10       | 400                              | 1000                               | 30                           | 25                       |
| 11       | 400                              | 1000                               | 40                           | 25                       |
| 12       | 400                              | 1000                               | 50                           | 55                       |
| 13       | 400                              | 600                                | 30                           | 55                       |
| 14       | 400                              | 600                                | 40                           | 25                       |
| 15       | 400                              | 600                                | 50                           | 55                       |
| 16       | 400                              | 800                                | 30                           | 55                       |
| 17       | 400                              | 800                                | 40                           | 55                       |
| 18       | 400                              | 800                                | 50                           | 25                       |
| 19       | 600                              | 1000                               | 30                           | 55                       |
| 20       | 600                              | 1000                               | 40                           | 40                       |
| 21       | 600                              | 1000                               | 50                           | 40                       |
| 22       | 600                              | 600                                | 30                           | 40                       |
| 23       | 600                              | 600                                | 40                           | 55                       |
| 24       | 600                              | 600                                | 50                           | 25                       |
| 25       | 600                              | 800                                | 30                           | 25                       |
| 26       | 600                              | 800                                | 40                           | 40                       |
| 27       | 600                              | 800                                | 50                           | 55                       |

## Reference geometry, origins and coordinate frames

**Read this section before interpreting SDTs, fitted radii, line directions or zone normals.** The images below are carefully cropped from the author's submitted thesis (original thesis figure numbers and printed page numbers retained). They illustrate geometry and **frame conventions**; they are not a promise that the plotted dots are measurements from every case in the archive.

### Nominal loop and computational frames — Figure 4.2 (thesis p. 68)

![Thesis Figure 4.2: Nominal closed loop and computational reference frames](readme_assets/fig_4_2_nominal_loop.png)

**Figure 4.2.** A nominal loop with segments `S1`–`S8`, four local arc centers (`C1`–`C4`), a **source/data frame** (marked `d`), and a **common frame** used in the closed-loop S&R formulation (`[K]`, axes `x_n`, `z_n`). The local frames are needed when assembling line/arc equations into a common fit. The dimensions shown in this **illustrative 200 mm-radius, 1000 mm-length diagram** are not universal for all cases. Section 4.2 of the thesis establishes these transformations.

### Straight component — Figure 5.4 (thesis p. 97)

![Thesis Figure 5.4: Straight-component inner and outer contact points](readme_assets/fig_5_4_straight_contact_points.png)

**Figure 5.4.** The two *contact-point* tracks (inner and outer) and their combined planar-zone reference. It supports straight-component parameters `1(a)`–`1(c)`; the inset depicts a simulated hat-section in its free state. The displayed axes provide orientation for the original component data and are not a replacement for the full case-specific coordinate metadata.

### Curved component — Figure 5.7 (thesis p. 101)

![Thesis Figure 5.7: Curved-component contact points and planar-zone reference](readme_assets/fig_5_7_curved_contact_points.png)

**Figure 5.7.** A 90° curved hat-section, inner/outer contact points, **local arc center** `C1`, source-data axis directions and combined zone normal. For arc calculations, each geometric radius is interpreted relative to its appropriate reference center. This diagram grounds `1(d)`–`1(g)`; individual and combined arc-fit frames are discussed in the thesis.

### Six-part L1 subassembly: data frame — Figure 5.12 (thesis p. 108)

![Thesis Figure 5.12: L1 subassembly data frame and straight-section zone planes](readme_assets/fig_5_12_subassembly_data_frame.png)

**Figure 5.12 — data-frame reference.** Separate planar zones for the two opposing straight portions (`S1`, `S5`) and the angle between their normals. The central and inset X–Y axes indicate the **data-frame orientation** used to interpret component-side locations and angular comparisons (`2(a)`–`2(c)`). Do not read the page's diagonal placement as a rotation of the source-data axes themselves.

### Six-part L1 subassembly: loop-fitting/result reference — Figure 5.17 (thesis p. 116)

![Thesis Figure 5.17: Subassembly inner and outer full-loop fitting reference](readme_assets/fig_5_17_subassembly_loop_fit.png)

**Figure 5.17 — full-loop result reference.** The inner and outer contact tracks around the closed loop, with a reference-axis triad shown alongside the fitted geometry. Use this with `2(h)` to interpret the **reported loop-fit quantities** after the notebook's local/common-frame calculations have been expressed in the output convention. The detailed difference between temporary `_fit` values and global fields is explained below.

### Twelve-part full assembly: aligned data frame — Figure 5.19 (thesis p. 119)

![Thesis Figure 5.19: Full assembly aligned data-frame reference](readme_assets/fig_5_19_assembly_data_frame.png)

**Figure 5.19 — data-frame reference.** The stacked L1/L2 assembly, two opposing **aggregated straight-side** flange-point groups, fitted lines, and reference X–Y axes. It supports `3(a)`–`3(c)`. The original L1/L2 Z coordinates and any **rigid Z translation used to align mating flanges** must be distinguished from each other in the input workbooks.

### Twelve-part full assembly: inner/outer loop-fitting result frame — Figure 5.22 (thesis p. 123)

![Thesis Figure 5.22: Full assembly flange-boundary loop-fit reference](readme_assets/fig_5_22_assembly_loop_fit.png)

**Figure 5.22 — full-loop result reference.** The closed inner and outer **flange-boundary** point sets used for `3(e)`, shown with the reference-axis triad for interpreting the loop fits. These are **flange/free-edge** points, not the contact-crest points used at the component and L1-subassembly stages. The nominal starting radii for `3(e)` are **edge-derived radii**, not simply the case-name centerline radius `R`.

**Naming crosswalk — component labels versus geometric segments:** Thesis Figure 4.2 uses `S1`–`S8` for the **eight fitted profile segments** (four true curved segments, two long straight portions and two connector-line portions). Some selected-point workbooks instead use source-object identifiers such as `S` and `S2` for the **two physical straight components** and `C`, `C2`, `C3`, `C4` for **four physical curved components**. Thus a workbook object named `S2` should **not** be equated automatically with fitted segment `S2` of Figure 4.2, which denotes a curved arc. Use the workbook's grouping fields and the figure's segment labels in their respective contexts.

### How to read coordinate and unit fields

1.  **Source/export data frame.** OSU nodal coordinates are supplied in an X–Y–Z convention. The original source CSV files s are **not distributed** here; the supplied point workbooks are derived selections. See Figures 4.2, 5.12 and 5.19 for contextual data axes.
2.  **Geometric reference centers and local frames.** Curved components have inferred local centers; the subassembly and full-loop S&R formulations may formulate arcs in frames at `C1`–`C4` and combine their equations in a common fitting frame (Figure 4.2; thesis Chapter 4). Origins and axis directions must be taken from the individual calculation, not inferred from the figure's position on the page.
3.  **Temporary iterative fitting frame.** Several arc/discontinuous-loop notebooks use a temporary right-handed fitting-frame convention. Where present, columns with `_fit` are **intermediate fitting-frame values**. The corresponding un-suffixed SDT / Plücker fields are converted for reporting in the global XYZ convention. Do **not** numerically compare a `_fit` component with an un-suffixed component as if they shared axes and origins.
4.  **Full-assembly rigid alignment.** `RigidAlignment` sheets document an applied Z translation used to represent the two mating flanges together. A point's **aligned Z** is not its untouched source/export Z. Inspect `Z before alignment` and `Rigid Z shift applied` in the relevant workbook.
5.  **Reported results.** Figures 5.17 and 5.22 provide the visual reference for the complete subassembly and assembly loop fits. Interpret final reported SDTs, normals and differences using their **worksheet headers**, any global-versus-`_fit` suffix, and the relevant frame/origin from the calculation. Figure axes illustrate conventions; the actual workbook fields govern numerical use.

Coordinates, translation terms, radii, offsets and zone widths are in **mm**. Final angles explicitly labeled `(deg)` are in degrees; SDT rotational terms may be in **radians**. Plücker coordinates `L, M, N, P, Q, R` represent a line's direction and moment, while the **case-name radius** `R` is a separate quantity. `Lsum` denotes a least-squares residual measure, **not** zone magnitude.

## Geometric-parameter definitions and cross-references

The following tables explain *what is being measured*, based on the parameter inventory on **thesis pp. 88–91**, the detailed applications in Chapter 5, and the released result filenames. `1(f)` is one research parameter but has multiple output workbooks (`f1` and `f2`); similarly, some other parameters produce separate end/edge workbooks.

![Figure 2: A straight and a curved hat-section component](readme_assets/fig_2_straight_and_curved_components.png)

\(a\)

\(b\)

Figure 2- (a) One straight component. (b) One 90° arc-component.

![Figure 3: Subassembly made from straight and curved hat-section components](readme_assets/fig_3_subassembly_example.jpeg)

Figure 3- Subassembly made from the components in Figure 2

### 1. Individual straight and curved components (thesis §5.2.1, pp. 96–105)

| **ID** | **What the geometric parameter represents**                                                                                                                                                                                                                                                                                       | **Main released output(s)**                                                                      | **Thesis Figure** |
|--------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------|-------------------|
| `1(a)` | **Combined straight planar zone:** zone magnitude (width) and normal vector for the **two contact-point tracks together** on one straight component; measures deviation from a shared plane.                                                                                                                                      | `1(a)_parameter_1_planar_zone.xlsx`                                                              | 5.4               |
| `1(b)` | **Two 3D straight-line fits:** a separately fitted line for each inner and outer track, with line parameters/SDT and fitting history.                                                                                                                                                                                             | `1(b)_parameter_2_fitted_lines.xlsx`, `1(b)_fitted_lines_combined.xlsx`                          | 5.4, thesis 5.5   |
| `1(c)` | **Straight-component twist:** angle between the two fitted line directions from `1(b)`; describes relative longitudinal twist.                                                                                                                                                                                                    | `1(c)_parameter_3_twist_angle.xlsx`                                                              | thesis 5.6        |
| `1(d)` | **Combined curved planar zone:** magnitude and normal of one planar zone fitted to **all inner and outer contact points** on a 90° curved component.                                                                                                                                                                              | `1(d)_combined_zone_fit.xlsx`                                                                    | 5.7               |
| `1(e)` | **Separate curved planar zones:** individual inner and outer track zone widths and normals, making side-to-side plane differences visible.                                                                                                                                                                                        | `1(e)_separate_zone_fits.xlsx`                                                                   | 5.7, thesis 5.8   |
| `1(f)` | **Independent inner/outer arc fits and their normal-angle components:** S&R arc fitting yields fitted-arc normals, radius and radius change; the parameter of interest is the **two projected angle components** between the fitted inner and outer arc-plane normals. Some files also retain a scalar/extra angle for reference. | `1(f``1)_arc_fit_normal_angles.xlsx`, `1(f``2)_arc_fit_inner.xlsx`, `1(f``2)_arc_fit_outer.xlsx` | thesis 5.9        |
| `1(g)` | **Three two-point cross-section lines:** angles between lines `1–2`, `3–4`, `5–6` (each joining opposite contact points) and the **reference plane from** `1(d)`.                                                                                                                                                                 | `1(g)_cross_section_lines.xlsx`                                                                  | thesis 5.10       |

### 2. Six-part closed-loop L1 subassemblies (thesis §5.2.2, pp. 106–116)

| **ID** | **What the geometric parameter represents**                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   | **Main released output(s)**                                                                                                               | **Thesis Figure** |
|--------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------|-------------------|
| `2(a)` | **Combined straight-side planar zone:** one zone magnitude and normal for all four contact tracks on the two opposite straight portions (`S1` and `S5`).                                                                                                                                                                                                                                                                                                                                                                                      | `2(a)_combined_straight_zone_fit.xlsx`                                                                                                    | 5.12, thesis 5.11 |
| `2(b)` | **Two separate straight-side planar zones:** a normal and width for each straight portion (two contact tracks per portion).                                                                                                                                                                                                                                                                                                                                                                                                                   | `2(b)_straight_portion_zone_fits.xlsx`                                                                                                    | 5.12              |
| `2(c)` | **Straight-side twist:** the acute angle between the two straight-side normals obtained in `2(b)`.                                                                                                                                                                                                                                                                                                                                                                                                                                            | `2(c)_straight_normal_twist_angle.xlsx`                                                                                                   | 5.12              |
| `2(d)` | **Combined planar zone at each 180° end:** one width and normal from both inner and outer contact tracks across the two 90° sections at each of the positive-Y and negative-Y ends.                                                                                                                                                                                                                                                                                                                                                           | `2(d)_combined_180_end_zone_fits.xlsx`                                                                                                    | thesis 5.13       |
| `2(e)` | **Discontinuous paired true-arc fits:** the two curved segments at the positive-Y end (`S2` + `S4`) are solved together; likewise the negative-Y end (`S6` + `S8`). Straight and connector portions are excluded from the **documented true-arc fits**. Inner/outer fits yield SDT, fitted radius/radius change, normals and angle components. The early thesis specification calls for angular comparisons with the common `2(a)` straight-zone reference; the detailed results describe the arc fits and their measured normal comparisons. | `2(e)_PositiveYEnd_discontinuous_arc_fit.xlsx`, `2(e)_NegativeYEnd_discontinuous_arc_fit.xlsx`, `2(e)_discontinuous_arc_fit_summary.xlsx` | 4.2, thesis 5.14  |
| `2(f)` | **Four edge-specific 180°-end planar zones:** a separate inner and outer zone at **each** of the positive-Y and negative-Y ends (four fits total).                                                                                                                                                                                                                                                                                                                                                                                            | `2(f)_inner_outer_180_end_zone_fits.xlsx`                                                                                                 | thesis 5.15       |
| `2(g)` | **End-zone normal comparisons:** projected X- and Y-angle components between each end's **combined** `2(d)` **zone normal** and its inner/outer `2(f)` normal; four reference/edge comparisons in total. See clarification below about the earlier thesis list.                                                                                                                                                                                                                                                                               | `2(g)_180_end_normal_angle_components.xlsx`                                                                                               | thesis 5.16       |
| `2(h)` | **Complete inner and outer subassembly loop fits:** separate S&R solutions for the inner and outer closed-loop contact profiles, incorporating line/arc and connector regions in the full-profile formulation. Outputs include radius change, full-loop SDTs and inner/outer normal-angle components.                                                                                                                                                                                                                                         | `2(h)_inner_full_loop_fit.xlsx`, `2(h)_outer_full_loop_fit.xlsx`, `2(h)_fit_angle_components.xlsx`                                        | 4.2, 5.17         |

**Source-wording clarification for** `2(g)`**:** The initial parameter list on thesis p. 90 says to compare the `2(a)` normal with the normals from `2(f)`, but the detailed description on **p. 114**, the supplied standalone `2(g)` notebook, and the released output are based on `2(d)` **versus** `2(f)`. This README describes the **actual calculated comparison** and retains this distinction for academic review; it has not altered either source. The wording for `2(f)` likewise follows the detailed four-fits/two-ends output organization rather than interpreting the earlier compact list as four unrelated 90° components.

### 3. Full twelve-part L1 + L2 assemblies (thesis §5.2.3, pp. 117–123)

| **ID** | **What the geometric parameter represents**                                                                                                                                                                                                                                                                                                                            | **Main released output(s)**                                                                                                  | **Thesis Figure** |
|--------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------|-------------------|
| `3(a)` | **Combined straight-flange planar zone:** zone width and normal for the outer free-edge/flange points from the four straight portions of the assembled upper and lower loops.                                                                                                                                                                                          | `3(a)_combined_flange_zone_fit.xlsx`                                                                                         | 5.19, thesis 5.18 |
| `3(b)` | **Two aggregated straight-flange line fits:** one line for the most-negative-X flange points and one for the most-positive-X points, with L1 and L2 aligned and grouped on each side; outputs include fitted-line SDT and iterations.                                                                                                                                  | `3(b)_aggregated_side_line_fit.xlsx`, `3(b)_aggregated_side_line_fit_combined.xlsx`                                          | 5.19              |
| `3(c)` | **Full-assembly straight-side twist:** angular comparison between the two lines from `3(b)`. Signed comparison fields should be read using their headers.                                                                                                                                                                                                              | `3(c)_straight_line_twist_angle.xlsx`                                                                                        | thesis 5.20       |
| `3(d)` | **Discontinuous paired 180° end fits:** at each positive-/negative-Y end, fit the two true curved flange-edge portions together, omitting the intervening straight connector from the **true-arc** equations; obtain the end SDT and fitted edge radius/radius change.                                                                                                 | `3(d)_PositiveYEnd_combined_flange_fit.xlsx`, `3(d)_NegativeYEnd_combined_flange_fit.xlsx`, `3(d)_fit_angle_components.xlsx` | 4.2, thesis 5.21  |
| `3(e)` | **Inner and outer full-assembly flange loops:** separate complete inner/outer S&R line-profile fits using aligned L1/L2 flange-boundary points; each fit has an SDT and a **size change relative to its calculated initial flange-edge radius**. The additional comparison workbook reports signed inner/outer rotation differences and geometric-center distance `D`. | `3(e)_inner_full_loop_fit.xlsx`, `3(e)_outer_full_loop_fit.xlsx`, `3(e)_Twist_Difference.xlsx`                               | 5.22              |

The additional `3(e)` workbook field **geometric-center distance** `D` should not be confused with the **case-folder hat-section depth** `D`. The above `3(e)` **size change** is not interchangeable with the nominal case-folder centerline radius or the initial edge-derived radius. Refer to the relevant `Metadata` and `FinalSummary` fields before comparing cases.

## Notebook relationships and use with other coordinate datasets

There are **24 Jupyter notebooks** in the supplied code ZIP: 20 parameter notebooks (3 straight, 4 curved, 8 subassembly, 5 full assembly) and **four** `00_` **point-selection/extraction notebooks**, plus 25 representative example Excel files. The example workbooks inside the code ZIP are **not** the full 979-file batch output archive and may use different output filenames.

| **Notebook group**       | **Logical relationships among *standalone* parameter calculations**                                                                                                                                                | **Inputs or assumptions to check**                                                                                                               |
|--------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------|
| `01_Straight_Components` | Extract/prepare two contact tracks → `1(a)` common zone and `1(b)` separate lines → `1(c)` twist from the fitted lines.                                                                                            | Straight-hat geometry, correct inner/outer point assignment, sample ordering, source axes and paths.                                             |
| `02_Curved_Components`   | Prepare ordered inner/outer curved tracks and a local center → `1(d)` common zone, `1(e)` separate zones, `1(f)` independent arc fits/normal angles; `1(g)` uses paired cross-section points and the `1(d)` plane. | Correct 90° region, inferred/defined arc center, point ordering, radius convention and paths.                                                    |
| `03_Subassemblies`       | Prepare straight/curved contact groups → `2(a)`–`2(d)` zones/twist; `2(e)` paired-end fits; `2(f)` inner/outer end zones → `2(g)` end-normal comparisons; `2(h)` independent inner/outer complete-loop fits.       | Segment labeling, loop geometry, local `C1`–`C4` references, connector inclusion/exclusion for each parameter, available source/selected points. |
| `04_Full_Assemblies`     | Prepare and align L1/L2 flange-edge selections → `3(a)` zone, `3(b)` side-line fits → `3(c)` twist; separately, `3(d)` paired true arcs and `3(e)` complete inner/outer flange-loop fits.                          | Mating-flange selections, alignment shift, edge-derived radii, common frame, source naming and paths.                                            |

**Not a callable pipeline:** Arrows in the table indicate conceptual/parameter dependencies, **not an executable ASU master workflow**. The project-specific computational pipeline, orchestration and simulation workflow are not distributed. Some notebook examples contain extraction logic, local file searches and fixed sample radii; their contents are retained exactly as supplied. In particular, the standalone `2(e)` **example notebook** still contains an arc/line/arc-style region-assignment routine for its selected demonstration, whereas the **released batch** `2(e)` **results and the detailed thesis description** describe the paired **discontinuous true-arc** fits. Thus that demonstration notebook must **not** be advertised as a drop-in regeneration program for every corresponding batch workbook.

**How to adapt a parameter notebook:** Researchers with permission to use their own conforming FEA/coordinate data can supply equivalent point data, point groups and column formats, and set file paths to files on their own machine. The existing absolute **Windows paths are examples, not required locations**. Additional code adaptation may be necessary if column names, handedness, axes, part orientation, units, nominal dimensions or arc/segment ordering differ. A source dataset must match the profile and geometric assumptions of the **specific parameter notebook**; arbitrary nodal files cannot be dropped in without selecting the correct contact/flange locations and checking frames. No dataset or script modification is performed as part of this README update.

**Public distribution note:** Before publication, confirm that the notebooks (including any `00_` extraction examples), selected derived point workbooks, Excel result files, and extracted thesis figures are approved for public release. Do not expose OSU-controlled FEA exports, credentials or unapproved ASU workflow material.

## Folder Overview

| **Folder**                              | **Contents**                                                               | **Number of case folders** |
|-----------------------------------------|----------------------------------------------------------------------------|----------------------------|
| `StraightComponent_Results`             | Results for individual straight hat-section components                     | 26                         |
| `CurvedComponent_Results`               | Results for individual 90-degree curved hat-section components             | 21                         |
| `L1_Assembly_(SubAssembly)_Results` | Results for closed L1 subassemblies made from straight and curved portions | 27                         |
| `Full_Assembly_Results`                 | Results for full assemblies formed from the L1 and L2 subassemblies        | 27                         |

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

For components and subassemblies, contact points are reduced point sets selected along the relevant hat-section bend/crest tracks. They represent the geometric locations used for zone, line, arc, and loop evaluations rather than every node in the original simulation export. Full-assembly calculations instead use selected flange or free-edge points, as described in the next section.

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

Flange or free-edge points are boundary points selected from the mating flanges of the L1 and L2 subassemblies in a full assembly. They are distinct from the bend-contact tracks used for components and subassemblies and carry the geometric information used for the full-assembly parameters. The points in thesis Figures 5.19 and 5.22 illustrate representative flange-edge selections and geometry; do not assume that each plotted point is from a single listed case.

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

For a final reported value, use `Summary`, `FinalSummary`, or `FinalFittedLines` as appropriate. If only an iteration sheet is available, select the largest `iteration` **within the relevant fit/edge/group**, not across unrelated groups. The last *recorded* iteration is not, by itself, proof of mathematical convergence; consult any stopping-status or tolerance fields when available.

### Coordinate and unit labels

- Coordinates, translations, radii, offsets, zone sizes, and distances are in millimeters.
- Output angles explicitly labeled `(deg)` are in degrees.
- Rotational SDT fields in detailed fitting histories may be stored in radians; use the sheet header and associated output file labels.
- Where a workbook supplies transformed global-frame fields, use those fields for reporting in the global XYZ convention; do not interpret temporary fitting-frame fields as the source-data frame. See **Coordinate frames** above and the workbook's own `Metadata` / `RigidAlignment` sheets.
- Columns ending in `_fit` retain intermediate values from the temporary right-handed fitting frame; use the corresponding columns without `_fit` for results transformed back to the original global XYZ frame.
- `L, M, N, P, Q, ``R` are six Plücker-coordinate fields (direction and moment) associated with the fitted line/profile; distinguish these field names from the nominal radius `R` in a case name.
- `Lsum` is the recorded least-squares sum/error measure for the corresponding iteration; it is not a zone width.

## Straight-Component Files

| **File**                             | **Contents**                                                                                                                 |
|--------------------------------------|------------------------------------------------------------------------------------------------------------------------------|
| `contact_points.xlsx`                | Selected inner and outer straight-component contact-point coordinates.                                                       |
| `1(a)_parameter_1_planar_zone.xlsx`  | Planar-zone normal, plane offset, and zone size for the selected contact points.                                             |
| `1(b)_parameter_2_fitted_lines.xlsx` | Flat `AllIterations` record containing the complete inner and outer line-fitting histories.                                  |
| `1(b)_fitted_lines_combined.xlsx`    | Inner and outer line iterations on separate sheets plus `FinalFittedLines`. Use this file for convenient final line results. |
| `1(c)_parameter_3_twist_angle.xlsx`  | Twist angle between the fitted inner and outer lines, reported in degrees, with line-validity fields.                        |

## Curved-Component Files

| **File**                             | **Contents**                                                                                                                                                |
|--------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `contact_points.xlsx`                | All selected inner/outer points, separated into true-arc, fit-arc, vertical-overlap, and horizontal-overlap sheets.                                         |
| `1(d)_combined_zone_fit.xlsx`        | Combined planar-zone normal, plane offset, and zone size.                                                                                                   |
| `1(e)_separate_zone_fits.xlsx`       | Separate inner and outer planar-zone results.                                                                                                               |
| `1(f``1)_arc_fit_normal_angles.xlsx` | The two requested angular components between the inner and outer fitted-arc normals; any scalar normal-angle field is retained as supplemental information. |
| `1(f``2)_arc_fit_inner.xlsx`         | Complete inner true-arc fitting history, including global SDTs, fitted radius, radius change, normal, and error.                                            |
| `1(f``2)_arc_fit_outer.xlsx`         | Complete outer true-arc fitting history, including global SDTs, fitted radius, radius change, normal, and error.                                            |
| `1(g)_cross_section_lines.xlsx`      | Six selected points, three inner-to-outer cross-section lines, two-point line equations, and line-to-plane angles.                                          |

## L1 Subassembly Files

| **File**                                       | **Contents**                                                                                                                                                |
|------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `straight_contact_points.xlsx`                 | Contact points for `S`, `S2`, and their combined dataset.                                                                                                   |
| `curved_contact_points.xlsx`                   | Contact points for `C` through `C4`, grouped 180-degree ends, true arcs, overlap regions, connector groups, and inferred arc centers.                       |
| `2(a)_combined_straight_zone_fit.xlsx`         | One planar-zone result for the combined straight portions.                                                                                                  |
| `2(b)_straight_portion_zone_fits.xlsx`         | Separate planar-zone results for `S` and `S2`.                                                                                                              |
| `2(c)_straight_normal_twist_angle.xlsx`        | Twist angle between the two straight-portion zone normals.                                                                                                  |
| `2(d)_combined_180_end_zone_fits.xlsx`         | One planar-zone result for each complete 180-degree end.                                                                                                    |
| `2(e)_PositiveYEnd_discontinuous_arc_fit.xlsx` | Detailed inner and outer discontinuous true-arc fit for the positive-Y end, including assignments, final summaries, and iterations.                         |
| `2(e)_NegativeYEnd_discontinuous_arc_fit.xlsx` | Detailed inner and outer discontinuous true-arc fit for the negative-Y end.                                                                                 |
| `2(e)_discontinuous_arc_fit_summary.xlsx`      | Combined final results, angle components, and all iterations from both 180-degree-end fits.                                                                 |
| `2(f)_inner_outer_180_end_zone_fits.xlsx`      | Separate inner and outer planar-zone results for each 180-degree end.                                                                                       |
| `2(g)_180_end_normal_angle_components.xlsx`    | X- and Y-angle components comparing the combined-end `2(d)` reference normal with the separate inner/outer `2(f)` normals (see cross-reference note above). |
| `2(h)_inner_full_loop_fit.xlsx`                | Complete inner full-loop fit, point assignments, final summary, and iteration history.                                                                      |
| `2(h)_outer_full_loop_fit.xlsx`                | Complete outer full-loop fit, point assignments, final summary, and iteration history.                                                                      |
| `2(h)_fit_angle_components.xlsx`               | Angular comparison between the inner and outer full-loop fitted-profile normals.                                                                            |

## Full-Assembly Files

| **File**                                      | **Contents**                                                                                                                                                                                                     |
|-----------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `flange_boundary_points.xlsx`                 | Aligned L1/L2 outer flange-boundary points, left/right side groups, line-fit groups, and rigid-alignment information used for `3(a)` through `3(c)`.                                                             |
| `aligned_flange_points_for_3d_3e.xlsx`        | Aligned inner/outer flange datasets for all straight and curved portions, fitted arc centers, radius calculations, and rigid-alignment information used for `3(d)` and `3(e)`.                                   |
| `3(a)_combined_flange_zone_fit.xlsx`          | Full-assembly flange planar-zone normal, plane offset, and zone size.                                                                                                                                            |
| `3(b)_aggregated_side_line_fit.xlsx`          | Flat iteration record for the two aggregated full-assembly side-line fits.                                                                                                                                       |
| `3(b)_aggregated_side_line_fit_combined.xlsx` | Separate most-negative-X and largest-X line histories plus `FinalFittedLines`. Use this file for convenient final line results.                                                                                  |
| `3(c)_straight_line_twist_angle.xlsx`         | Twist-angle and signed angular comparison between the two flange-fitted side lines.                                                                                                                              |
| `3(d)_PositiveYEnd_combined_flange_fit.xlsx`  | Detailed inner and outer combined-flange fit for the positive-Y 180-degree end.                                                                                                                                  |
| `3(d)_NegativeYEnd_combined_flange_fit.xlsx`  | Detailed inner and outer combined-flange fit for the negative-Y 180-degree end.                                                                                                                                  |
| `3(d)_fit_angle_components.xlsx`              | X- and Y-angle components and acute normal-angle comparisons for the `3(d)` fits.                                                                                                                                |
| `3(e)_inner_full_loop_fit.xlsx`               | Complete inner full-assembly loop fit, assignments, final summary, and iteration history.                                                                                                                        |
| `3(e)_outer_full_loop_fit.xlsx`               | Complete outer full-assembly loop fit, assignments, final summary, and iteration history.                                                                                                                        |
| `3(e)_Twist_Difference.xlsx`                  | Final global-frame inner and outer SDTs, signed outer-minus-inner `deltathetax` and `deltathetay` differences in degrees, and geometric-center distance `D` in millimeters. Values are stored as static results. |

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
