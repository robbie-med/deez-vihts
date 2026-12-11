# An Interactive Compartmental Pharmacokinetic Simulator of Cutaneous Synthesis and Oral Supplementation of Vitamin D

## Abstract

Vitamin D status is determined by the interplay of ultraviolet-B (UVB)-driven cutaneous synthesis, oral intake, body size, and slow whole-body kinetics. We present a deterministic, mass-balanced compartmental model of vitamin D3 (cholecalciferol) and serum 25-hydroxyvitamin D [25(OH)D], implemented as a dependency-free static web application. An empirical clear-sky UV-Index submodule drives a cutaneous previtamin D3 reservoir that approaches a photo-equilibrium plateau, so synthesis saturates within about one minimal erythemal dose and collapses in winter at high latitude. Metabolism includes saturable 25-hydroxylation, calibrated to the steady-state relation between serum D3 and 25(OH)D, and an indirect-response model of CYP24A1 induction; body size acts by volumetric dilution. The kinetic parameters are fitted to published trials of daily dosing, weekly 50,000 IU dosing, and single 100,000 IU doses. A measured starting 25(OH)D is treated as a persistent individual trait: the model fits a single factor so that the persona's own inputs sustain the measured level at the start date's season, rather than letting it wash out as a transient. This is an educational, semi-empirical tool calibrated to trial means; it has not been validated for predicting individual responses. All numbers are reproducible from `scripts/run-scenarios.mjs`.

## 1. Introduction

Vitamin D is unusual among vitamins in that the dominant source for most humans is not diet but cutaneous synthesis: UVB radiation (290–315 nm) photolyzes 7-dehydrocholesterol (7-DHC) in the skin to previtamin D3, which thermally isomerizes to cholecalciferol [1]. Cholecalciferol is hydroxylated in the liver to 25(OH)D, the major circulating form and the clinical biomarker of vitamin D status [1].

Serum 25(OH)D integrates inputs on very different timescales: a supplement dose is absorbed within hours, serum cholecalciferol clears within roughly a day, and 25(OH)D turns over with a half-life of about two weeks [11]. Cutaneous input varies strongly with latitude, season, cloud cover, sunscreen, pigmentation, and exposed area [5], and saturates: prolonged exposure converts previtamin D3 to inert photoproducts rather than producing more [7,8]. Larger bodies show lower 25(OH)D for the same input, which is explained by volumetric dilution rather than adipose sequestration [4].

The simulator makes these dynamics explicit. Up to four personas can be compared over horizons from 24 hours to a decade.

## 2. Methods

### 2.1 State variables

All amounts are in nmol to enforce mass balance (1 µg = 40 IU; 1 µg D3 = 2.600 nmol, molar mass 384.6 g/mol; 1 ng/mL 25(OH)D3 = 2.496 nmol/L, molar mass 400.6 g/mol):

| Variable | Description |
|---|---|
| $G$ | Gut D3 |
| $S$ | Cutaneous previtamin D3 reservoir |
| $D$ | Circulating D3 |
| $C_c$ | Central (serum) 25(OH)D |
| $C_p$ | Peripheral 25(OH)D |
| $E$ | Relative CYP24A1 activity (dimensionless) |

Concentrations are amount over volume, e.g. $[D] = D / V_D$.

### 2.2 Body size

Every volume and every clearance except hepatic 25-hydroxylation is scaled by $w = m_\text{body} / 75\text{ kg}$. 25-hydroxylation capacity is a property of the liver and is not scaled with total weight; if it were, a heavier body would convert more of a dose and the dilution effect would vanish once hydroxylation saturates. With this choice the 120 kg persona reaches ~60% of the 75 kg persona's rise from the same dose, close to the 75/120 = 0.63 of pure volumetric dilution found by Drincic et al. [4]. (An earlier version included a perfusion-limited adipose D3 compartment; with any realistic exchange rate it altered serum 25(OH)D by under 1%, and a peripheral compartment without its own elimination cannot change steady state, so it was removed.)

### 2.3 Skin

UV dose at the skin is counted in minimal erythemal doses (MED). With $\text{UVI}$ the UV index, 1 UVI-hour $= 0.9$ standard erythemal doses (SED), and the dose rate is

$$m = \frac{0.9 \cdot \text{UVI}}{\text{MED}_\text{type} \cdot \text{SPF}} \quad [\text{MED/h}]$$

with $\text{MED}_\text{type} = 2.5, 3, 4, 5, 8, 15$ SED for Fitzpatrick types I–VI. Previtamin D3 is formed from 7-DHC and photoconverted to lumisterol/tachysterol at rates both proportional to $m$, and leaves the reservoir by thermal isomerization and transfer to blood:

$$\frac{dS}{dt} = K_\text{pd}\, m\,\bigl(\phi(\alpha)\, S_\text{eq} - S\bigr) - K_\text{iso}\, S$$

$K_\text{pd} = 3$ per MED, so the reservoir is ~95% full after 1 MED. The plateau $S_\text{eq} = 1250\text{ nmol} \cdot f_\text{skin} \cdot f_\text{age}$ corresponds to ~20,000 IU for whole-body exposure of young skin [1]; $f_\text{age} = \max(0.25,\ 1 - 0.75\,(\text{age} - 20)/50)$ reflects the decline of epidermal 7-DHC with age. Because both formation and photoconversion scale with $m$, the plateau is independent of intensity and pigmentation. Darker skin or sunscreen only slows the approach to it [7]. $K_\text{iso} = 0.03$/h lumps isomerization and binding-protein transfer, so serum D3 peaks about a day after exposure.

At low solar elevation $\alpha$, ozone's longer slant path removes the short wavelengths that form previtamin D3 faster than the longer ones that photoconvert it, so the reachable plateau shrinks. This is modeled as

$$\phi(\alpha) = \min\!\left(1,\ \left(\frac{\sin\alpha}{0.9}\right)^{4}\right)$$

which reproduces the absence of synthesis at 42°N from November to February [5]. The reservoir equation is integrated exactly over each time step, since the photoreaction is too fast for explicit Euler at $\Delta t = 1$ h. Exposure is a window of the chosen length centered on solar noon.

### 2.4 Gut and circulating D3

$$\frac{dG}{dt} = \dot m_\text{diet} + \dot m_\text{oral} - K_a G, \qquad K_a = 0.1\text{ /h}$$

$$\frac{dD}{dt} = K_a G + K_\text{iso} S - V_{25} - CL_D\,[D], \qquad V_{25} = \frac{V_\text{max}\,[D]}{K_m + [D]} + k_\text{lin}\,[D]$$

25-hydroxylation has a high-affinity, low-capacity term (CYP2R1) that saturates at serum D3 of a few nmol/L and a low-affinity linear term (CYP27A1). This is the form Heaney et al. [10] found for the steady-state relation between serum D3 and 25(OH)D across inputs of 0–11,000 IU/day, $[C] = 0.433\,[D] + 87.8\,(1 - e^{-0.468 [D]})$ nmol/L: conversion is efficient at physiological inputs and much slower at supraphysiological ones, when D3 accumulates as the native compound. $V_\text{max} = 1.76$ nmol/h, $K_m = 1.7$ nmol/L, $k_\text{lin} = 0.011$ L/h, $V_D = 8.1\,w$ L, and $CL_D = 0.19\,w$ L/h (disposal other than 25-hydroxylation, including storage). With these values a single 100,000 IU dose gives serum D3 of ~520 nmol/L at day 1 that is back near baseline within 1–2 weeks (half-life ~1 day), as measured [10]. At low concentration about 90% of D3 is 25-hydroxylated; at the serum D3 reached during a weekly 50,000 IU regimen most of it is not. The D3 equation is integrated exactly at the current linearized rate.

The parameters of this section and of $CL_\text{24}$ and $CL_\text{other}$ below were fitted jointly to the trial data in Section 3.8.

### 2.5 25(OH)D and CYP24A1

$$\frac{dC_c}{dt} = V_{25} - Q_{25}\bigl([C_c] - [C_p]\bigr) - \bigl(CL_\text{24}\,E + CL_\text{other}\bigr)[C_c], \qquad \frac{dC_p}{dt} = Q_{25}\bigl([C_c] - [C_p]\bigr)$$

$$S_c = H_\text{min} + \frac{(H_\text{max} - H_\text{min})\,[C_c]^\gamma}{EC_{50}^\gamma + [C_c]^\gamma}, \qquad \frac{dE}{dt} = K_\text{out}\,(S_c - E)$$

with $V_c = 4.35\,w$ L, $V_p = 6.87\,w$ L, $Q_{25} = 0.0507\,w$ L/h, $CL_\text{other} = 0.020\,w$ L/h, $CL_\text{24} = 0.0022\,w$ L/h, $H_\text{min} = 0.1$, $H_\text{max} = 1$, $EC_{50} = 55$ nmol/L, $\gamma = 2.5$, $K_\text{out} = 0.02$/h. The shape of the induction curve (maximal above ~50 ng/mL, ~90% suppressed below 10–20 ng/mL) follows Shahidzadeh Yazdi et al. [6]. Total clearance gives a 25(OH)D half-life of ~15 days at 29–69 nmol/L, matching deuterated-tracer measurements (15.1 ± 3.1 days, no difference between those two levels) [11]. Because that half-life barely changes with level, induction is a small part of total clearance (~10%).

### 2.6 Initialization and the measured starting level

Before day zero the persona's baseline lifestyle (diet and sun, no supplements) is run for two years, ending on the chosen start date, so the initial state lies on the periodic steady state for that season.

If a measured starting 25(OH)D is entered, a single individual factor is fitted so that this burn-in ends at the measured level. Treating the measurement merely as an initial condition would be wrong: with a ~2-week half-life, any starting value is forgotten within 2–3 months and the curve converges to whatever the inputs imply. A person measured at 5 ng/mL would then "normalize" on their own. One measurement cannot distinguish the cause of the gap, so the user chooses:

- **Dose response** (default): the factor $r$ multiplies the 25-hydroxylated fraction of *all* D3, supplements included (implemented through $CL_D = k_{25}(1/(r f_\text{ref}) - 1)$ with $k_{25} = V_\text{max}/K_m + k_\text{lin}$, which keeps mass balance). This represents malabsorption, genotype, or other poor response; supplements are blunted accordingly. Since about 90% of a low D3 input is already converted, $r$ can only reach about 1.1; a measured level above what the inputs can sustain is better explained with the sun + diet mode. $0.02 \le r \le 1.1$.
- **Sun + diet only**: the factor multiplies baseline diet and skin synthesis, i.e. the person's effective exposure differs from what was entered, and supplements act at full strength.

Because the steady-state level is close to proportional to either factor, a multiplicative fixed-point iteration converges in a few burn-ins. If the inputs cannot sustain the measured level even at the factor's bound (for example zero diet and no sun), the model starts at the measured level and lets it drift, and the UI says so.

The shaded band re-runs the persona as a 0.8× and 1.25× responder. With a measured start, all three runs begin at the measurement.

### 2.7 Integration

Fixed-step explicit Euler for $G$, $C_c$, $C_p$ and $E$ with $\Delta t = 0.1$ h (≤ 7 days), 0.5 h (≤ 30 days) or 1 h, and exact exponential steps for $S$ and $D$.

## 3. Results

All numbers below are produced by `node scripts/run-scenarios.mjs`.

### 3.1 The classic three-way comparison

Three personas at 40°N from January 1, no supplement, 400 IU/day diet, age 40: **Outdoor** (75 kg, 2 h midday sun daily, 25% skin, type III), **Obese** (120 kg, same sun), **Indoor** (75 kg, no sun).

| Persona | Min | Mean | Max | Year-end (ng/mL) | Skin synthesis |
|---|---|---|---|---|---|
| Outdoor | 19.3 | 28.2 | 34.5 | 19.5 | 356,000 IU/yr |
| Obese | 11.1 | 16.5 | 20.4 | 11.2 | 356,000 IU/yr |
| Indoor | 15.7 | 15.7 | 15.7 | 15.7 | 0 |

The outdoor persona peaks in late summer and falls toward insufficiency by late winter; the obese persona's levels are about 60% of the outdoor persona's throughout.

### 3.2 A profoundly low measured starting level stays low

Outdoor persona, measured at 5 ng/mL on January 1 (fitted factor 0.23 in dose-response mode, 0.20 in sun + diet mode):

| Scenario | d0 | d90 | d180 | d270 | d365 | d730 |
|---|---|---|---|---|---|---|
| No supplement, dose-response fit | 5.0 | 9.1 | 14.0 | 11.2 | 5.0 | 5.0 |
| No supplement, sun + diet fit | 5.0 | 9.9 | 16.9 | 12.8 | 5.0 | 5.0 |
| 4000 IU/d, dose-response fit | 5.0 | 20.4 | 22.5 | 21.5 | 19.5 | 17.5 |
| 4000 IU/d, sun + diet fit | 5.0 | 40.2 | 41.6 | 41.2 | 40.6 | 39.6 |

Without treatment the person follows their own, scaled-down seasonal cycle and returns to 5 ng/mL each winter. The response to supplementation depends on which explanation is chosen. (In the 730-day supplemented runs the 104-week supplement phase ends on day 728, so d730 already reflects two days off.)

### 3.3 Oral dose response and body size

1000 IU/day for 180 days, no sun:

| Persona | Control | Dosed | Dose-attributable rise |
|---|---|---|---|
| 75 kg, 1500 IU/d diet | 31.3 | 35.6 | +4.3 ng/mL |
| 75 kg, 400 IU/d diet | 15.7 | 30.7 | +15.0 ng/mL |
| 120 kg, 400 IU/d diet | 8.9 | 18.1 | +9.2 ng/mL |

The same 1000 IU raises a low baseline far more than a replete one, because 25-hydroxylation is already partly saturated at the higher input. This spans the published range: Vieth et al. found +11 ng/mL from 16 ng/mL [3] and Heaney et al. +7 ng/mL from 28 ng/mL [2]. The 120 kg persona responds with 61% of the 75 kg rise, close to pure dilution (63%) [4].

### 3.4 Latitude and season

Daily skin synthesis (IU/day; 2 h midday window, 25% skin, type III, age 40):

| Latitude | Jan 15 | Mar 20 | Jun 21 | Sep 22 | Dec 21 |
|---|---|---|---|---|---|
| 0° | 1,813 | 1,815 | 1,774 | 1,815 | 1,774 |
| 20°N | 800 | 1,813 | 1,815 | 1,813 | 698 |
| 35°N | 235 | 1,091 | 1,814 | 1,114 | 184 |
| 40°N | 128 | 829 | 1,814 | 850 | 94 |
| 50°N | 20 | 403 | 1,668 | 417 | 11 |
| 60°N | 0 | 138 | 1,094 | 146 | 0 |

Where the sun is high, the plateau caps synthesis at the same value regardless of latitude. At high latitude in winter it collapses.

### 3.5 Exposure time, pigmentation and sunscreen

Daily synthesis at 40°N on June 21 (IU/day, 25% skin, age 40):

| Minutes | Type I | Type III | Type VI | Type III, SPF 15 |
|---|---|---|---|---|
| 10 | 1,611 | 1,443 | 760 | 253 |
| 20 | 1,726 | 1,664 | 1,130 | 456 |
| 30 | 1,743 | 1,720 | 1,340 | 622 |
| 60 | 1,770 | 1,764 | 1,617 | 972 |
| 120 | 1,819 | 1,814 | 1,763 | 1,340 |
| 240 | 1,760 | 1,772 | 1,801 | 1,604 |

For fair skin, 10–20 minutes of summer midday sun gets most of the achievable synthesis. Type VI skin needs about an hour to reach the same plateau, consistent with Clemens et al. [7]. Very long windows slightly reduce yield for fair skin: early- and late-day sun has a lower plateau and photoconverts part of the reservoir.

### 3.6 Decay

With no inputs from a measured 32 ng/mL: 12.0 ng/mL at day 21, 5.5 at day 42, 2.5 at day 63, a half-life of ~14 days. Real declines after stopping supplements are often slower, because stored D3 continues to be released (see Limitations).

### 3.7 Loading then maintenance

Indoor persona measured at 12 ng/mL (sun + diet fit), 50,000 IU weekly for 8 weeks, then 1000 IU daily: 36.5 ng/mL at day 28, 42.9 at day 56, easing to 30.0 by day 180 and 29.7 at one year.

### 3.8 Validation against trials

Indoor 75 kg persona with the trial's baseline entered as the measured start (sun + diet fit). Observed values are trial means.

| Trial | Regimen | Baseline | Model | Observed |
|---|---|---|---|---|
| Ponda 2012 [9] | 50,000 IU/wk × 8 wk | 13.4 | 37.0 (wk 4), 43.2 (wk 8) | 37.0 (wk 4), 43.0 (wk 8) |
| Khawaja 2016 [12] | 50,000 IU/wk × 8 wk | 11.4 | 42.8 (wk 8) | 51.2 (wk 8) |
| Ilahi 2008 [13] | 100,000 IU once | 27.1 | peak 43.7 | peak 42.0 |
| Heaney 2008 [10] | 100,000 IU once | | serum D3 516 nmol/L at day 1, 6 at day 14 | 521 nmol/L at day 1, near baseline by day 7–14 |
| Vieth 2001 [3] | 1000 IU/d, 4 mo | 16.3 | 30.7 | 27.5 |
| Vieth 2001 [3] | 4000 IU/d, 4 mo | 16.3 | 41.4 | 38.6 |
| Gallagher 2012 [14] | 4800 IU/d, 12 mo | 15.6 | 43.7 | plateau ~45 above 3200 IU/d |
| Jones 2014 [11] | 25(OH)D3 tracer | | half-life 14.5 d | 15.1 ± 3.1 d |

The earlier calibration (serum D3 half-life under 1 hour, saturation constant of 50 nmol/L that serum D3 never reached, 25(OH)D half-life ~35 days) gave 57.9 ng/mL at week 8 of the Ponda regimen, a 100,000 IU peak of 76.5, serum D3 of 13 nmol/L one day after that dose, and 66.6 ng/mL on 4800 IU/d. With a measured start in the default dose-response mode, the response factor could also exceed 1 and amplify supplements up to 5.5-fold (an indoor persona measured at 12 ng/mL reached 81.5 ng/mL at week 8).

## 4. Discussion

The model reproduces oral dose response including its flattening at high doses [2,3,14], the response to weekly and single large boluses [9,12,13], the serum D3 time course after a bolus [10], volumetric dilution with body size [4], the 25(OH)D tracer half-life [11], the vitamin D winter [5], saturation of cutaneous synthesis [8], and slower synthesis in darker skin [7]. The most important structural decision is how a measured starting level is used. Fitting a persistent factor makes the simulated person's deficiency a property of the person rather than an artifact that decays away, and exposes the one choice the data cannot make (poor response versus low effective exposure) to the user.

Saturable 25-hydroxylation is the dominant nonlinearity: it is what keeps a 50,000 IU weekly regimen from producing proportionally more 25(OH)D than a daily one, and what flattens the daily dose response above ~3000 IU/day. CYP24A1 induction, by contrast, contributes only ~10% of 25(OH)D clearance, as the tracer half-life does not change between 29 and 69 nmol/L [11].

## 5. Limitations

- **Single measurement**: one 25(OH)D value identifies one factor. It cannot separate absorption, genotype, and unreported exposure. The fit mode is a modeling assumption, not an inference.
- **Skin calibration**: the plateau size (~20,000 IU per whole-body MED) and the spectral factor $\phi$ are empirical and uncertain by a factor of ~2.
- **No long-term tissue stores**: D3 that is not 25-hydroxylated is treated as lost. In reality much of it is stored in fat and released slowly [2,10], which prolongs levels after supplements stop and delays the seasonal trough. The model's declines after stopping are therefore faster than observed.
- **Trial calibration**: the kinetic parameters were fitted to the mean responses of a handful of trials in adults. Individual responses vary about twofold.
- **Constant environment**: cloud cover, clothing and time outdoors are fixed averages.
- **Body size**: dilution is scaled by total weight. Lean-mass or BMI-specific effects beyond dilution are not modeled.

## 6. Conclusion

A compact, mass-balanced model with a saturating skin reservoir, weight-scaled kinetics and a persistent individual factor fitted to a measured level reproduces the main behaviors of vitamin D status in a transparent, interactive form. It is a semi-empirical educational model, not a clinically validated predictor, and should not be used for medical advice.

## References

1. Holick MF. Vitamin D deficiency. *N Engl J Med.* 2007;357:266-281.
2. Heaney RP, et al. Human serum 25-hydroxycholecalciferol response to extended oral dosing with cholecalciferol. *Am J Clin Nutr.* 2003;77(1):204-210.
3. Vieth R, Chan PC, MacFarlane GD. Efficacy and safety of vitamin D3 intake exceeding the lowest observed adverse effect level. *Am J Clin Nutr.* 2001;73(2):288-294. doi:10.1093/ajcn/73.2.288
4. Drincic AT, Armas LAG, Van Diest EE, Heaney RP. Volumetric dilution, rather than sequestration best explains the low vitamin D status of obesity. *Obesity.* 2012;20(7):1444-1448.
5. Webb AR, Kline L, Holick MF. Influence of season and latitude on the cutaneous synthesis of vitamin D3. *J Clin Endocrinol Metab.* 1988;67(2):373-378.
6. Shahidzadeh Yazdi Z, Streeten EA, Whitlatch HB, et al. Critical role for 24-hydroxylation in homeostatic regulation of vitamin D metabolism. *J Clin Endocrinol Metab.* 2025;110(2):e443-e455. doi:10.1210/clinem/dgae156
7. Clemens TL, Adams JS, Henderson SL, Holick MF. Increased skin pigment reduces the capacity of skin to synthesise vitamin D3. *Lancet.* 1982;1(8263):74-76.
8. MacLaughlin JA, Anderson RR, Holick MF. Spectral character of sunlight modulates photosynthesis of previtamin D3 and its photoisomers in human skin. *Science.* 1982;216(4549):1001-1003.
9. Ponda MP, Dowd K, Finkielstein D, Holt PR, Breslow JL. The short-term effects of vitamin D repletion on cholesterol: a randomized, placebo-controlled trial. *Arterioscler Thromb Vasc Biol.* 2012;32(10):2510-2515. doi:10.1161/ATVBAHA.112.254110
10. Heaney RP, Armas LAG, Shary JR, Bell NH, Binkley N, Hollis BW. 25-Hydroxylation of vitamin D3: relation to circulating vitamin D3 under various input conditions. *Am J Clin Nutr.* 2008;87(6):1738-1742. doi:10.1093/ajcn/87.6.1738
11. Jones KS, Assar S, Harnpanich D, et al. 25(OH)D2 half-life is shorter than 25(OH)D3 half-life and is influenced by DBP concentration and genotype. *J Clin Endocrinol Metab.* 2014;99(9):3373-3381. doi:10.1210/jc.2014-1714
12. Khawaja N, Liswi M, El-Khateeb M, et al. Vitamin D dosing strategies among Jordanians with hypovitaminosis D. *J Pharm Pract.* 2016. doi:10.1177/0897190015626334
13. Ilahi M, Armas LAG, Heaney RP. Pharmacokinetics of a single, large dose of cholecalciferol. *Am J Clin Nutr.* 2008;87(3):688-691. doi:10.1093/ajcn/87.3.688
14. Gallagher JC, Sai A, Templin T, Smith L. Dose response to vitamin D supplementation in postmenopausal women: a randomized trial. *Ann Intern Med.* 2012;156(6):425-437. doi:10.7326/0003-4819-156-6-201203200-00005
