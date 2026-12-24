Dataset for the bi-objective optimization of a four-stage radial magnetorheological valve

Related article
Balancing maximum and zero-field pressure drops in a magnetorheological valve with four radial flow stages

Authors in manuscript order
Fuming Lan, Yanfang Yang, Liang Shu, Nan Li and Menglun Tao

Fuming Lan, Yanfang Yang, Nan Li and Menglun Tao
School of Transportation and Logistics Engineering, Wuhan University of Technology, Wuhan 430063, Hubei, China

Liang Shu
Zhejiang Key Laboratory of Smart Low-voltage Apparatus and New Energy Application, Wenzhou University, Wenzhou 325035, Zhejiang, China

Corresponding author
Liang Shu (shu22@wzu.edu.cn)

Funding
Zhejiang Provincial Talent Program (2023R5221)
National Natural Science Foundation of China (52575133)

License
Creative Commons Attribution 4.0 International (CC BY 4.0)
https://creativecommons.org/licenses/by/4.0/

1. Scope and use

The dataset covers valve design and optimization, magnetic field and pressure drop simulations, and comparisons of prototype pressure drops. The valve uses MRF-J25T magnetorheological fluid and a 600-turn excitation coil. The pressure drop curves cover 0–1.2 A in increments of 0.1 A. Flow rates range from 0.8 to 4.0 L/min. The simulation and prototype datasets are separate and should not be pooled as observations from a single experiment.

2. Files, worksheets and variables

01_CCD_and_response_surfaces.xlsx

T2_CCD_40_runs (Tables 1 and 2, Fig. 3)
Run numbers match the article. The dimensionless coded variables X₁–X₆ correspond, in order, to positioning disk thickness w, radius r₁ of damping disk I, central bore radius r₄, radial gap width g, thickness h of damping disk III and winding groove depth t. Table 1 maps each level to a physical dimension in mm. The center values are 10, 46, 8, 1.0, 10 and 7 mm. The corresponding increments are 1, 1, 1, 0.2, 1 and 1 mm. The 40 runs include six center runs. At 4.0 L/min, ΔPmax and ΔP₀ denote pressure drops in MPa at 1.2 and 0 A, respectively. The responses are transcribed from the article. No simulations were rerun for this worksheet.

T3_T4_Regression_ANOVA (Tables 3 and 4, Figs. 3 and 4)
Each model uses coded variables and lists an intercept, six linear terms, 15 pairwise interactions and six squared terms. Coefficients are in MPa. Multiply each term by its coefficient and sum the products to obtain the fitted response. Negative values are stored as numbers and displayed with a mathematical minus sign. F is the overall regression test statistic and P is its significance probability. R², adjusted R² and predicted R² are dimensionless. Predicted R² uses leave-one-out cross-validation. Inequalities for P values follow the article.

T6_T8_Optimization (Tables 6–8, Fig. 6)
Endpoint A maximizes ΔPmax and endpoint B minimizes ΔP₀. Pressure drops before and after local refinement are in MPa. The lower bound on ΔPmax is ε (MPa). Relative to the refined endpoint A, λmax is the percentage of maximum pressure drop retained, λ₀ is the percentage reduction in zero-field pressure drop and λrange is the percentage of adjustable range retained. A value of 93.68 denotes 93.68%. The adjustable range is ΔPadj = ΔPmax − ΔP₀. The selected design corresponds to ε = 27.039 MPa.

Fig6_Refined_Pareto_front (Fig. 6)
Fig5_Initial_Pareto_front (Fig. 5)
Candidate IDs refer to records in the same pooled set and do not indicate rank. Dimensions are in mm and predicted pressure drops in MPa. Only ε-constraint solutions have ε values. Blank entries indicate that ε does not apply. Fig. 5 lists 1165 initial non-dominated solutions and excludes the random starting population. Fig. 6 lists 1026 final non-dominated solutions, comprising 1006 retained NSGA-II solutions, one SQP endpoint and 19 ε-constraint solutions. Table 6 reports the dominated endpoint B. For refined endpoint A, Table 6 reports ΔPmax as 28.862783 MPa and the solution set records 28.8627838461539 MPa. Rounding the latter to six decimal places gives a difference of one unit in the last place. Both source values are preserved.

02_Simulation_data.xlsx

T10_T11_Simulation_summary (Tables 8, 10 and 11, Fig. 8)
The worksheet gives six dimensions for each design, the zero-field and maximum pressure drops and adjustable range at 4.0 L/min, and the pressure drops at 1.2 A for both flow rates. Pressure drops are in MPa. Percentage changes are relative to the baseline and follow the article.

Fig7d_Flux_density (Fig. 7(d))
The optimized valve operates at 4.0 L/min. Cumulative distance s along L₁–L₄, radial coordinate r and axial coordinate z are in mm. The three flux density columns give B in T at 0.4, 0.8 and 1.2 A. The 8001 points are ordered by increasing s. Segment boundaries are at 0, 42, 49.36, 90.86 and 97.18 mm. Adjacent segments share endpoints, which appear only once. To calculate a segment mean, integrate flux density over arc length using the trapezoidal rule and divide by the segment length.

Fig8_Simulated_pressure_drop (Fig. 8(a,b))
The first column gives current in A. The next four columns give inlet-to-outlet pressure drops in MPa for the baseline and optimized designs at 0.8 L/min, followed by the same pair at 4.0 L/min. Each column contains 13 converged cases, for 52 pressure drop values in total.

03_Prototype_tests.xlsx

Fig10_11_Optimized (Figs. 10 and 11(a–d))
Fig11_Baseline (Fig. 11(a–d))
The first column gives excitation current in A. The next four columns give pressure drop in MPa at 0.8, 1.6, 2.4 and 4.0 L/min, respectively. The optimized values retain three decimal places and the baseline values two. Match the two sheets by current and flow rate.

T12_T13_Prototype_summary (Tables 12 and 13)
The worksheet reports pressure drops at 1.2 and 0 A and the corresponding percentage changes. Percentage change = (optimized − baseline) / baseline × 100%. The calculation uses the two-decimal values in the article tables. Using the three-decimal curve data directly may give slightly different results. At 4.0 L/min, the baseline and optimized adjustable ranges are 6.28 and 20.57 MPa, respectively.

3. Citation and reuse

Cite the dataset title, authors and publication year. The dataset is publicly available in the GitHub repository at https://github.com/fuminglan1-blip/Dataset-for-the-bi-objective-optimization-of-a-four-stage-radial-magnetorheological-valve. Include a link to the CC BY 4.0 license and indicate whether you modified the data.
