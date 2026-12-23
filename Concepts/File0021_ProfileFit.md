# Profile fit, Factors affecting peak brodening

## Intensities of diffracted beams

![alt text](image-259.png)

## Intensities of diffracted beams

![alt text](image-260.png)


## Summary - Profile Fit

# **Profile Fitting in XRD — Explained from First Principles**

Let's start from absolute zero. Before understanding profile fitting, you need to understand **what an XRD pattern actually represents, why peaks are formed, and what information is hidden inside those peaks.**

I'll explain this from the perspective of a manual QA tester working on Project, so that you can eventually understand what to validate in Le Bail, Pawley, and Rietveld refinement.

# **1. First, what happens in an XRD experiment?**

Imagine you have a small powder sample of a material, such as Zinc Oxide (ZnO).

Inside this powder, there are millions of tiny crystals. Each crystal contains atoms arranged in a regular, repeating three-dimensional structure.

[File:Interplanar spacing.png - Wikimedia Commons](https://images.openai.com/static-rsc-4/MUdoiJH9RWEhKS1Zm33JYitVNaQozfMAdBJmeRw3KdJwN0AeH3EwM2wsRlJbDtfaME-ilSeDHJY8IqdRXPtorUrfiVv6vrG7weuVjS7pIVNe4wmi5Wa-h0m2SXfw0eyDM_Co0V_wng1Q4vnX3h7fVGyTfoJjIEZ1JesYEyq0pzU?purpose=inline)

[commons.wikimedia.org](https://commons.wikimedia.org/wiki/File%3AInterplanar_spacing.png?utm_source=chatgpt.com)

When we direct X-rays towards this powder, the X-rays interact with the atoms in the crystal.

Some of the scattered X-rays reinforce each other in particular directions. This phenomenon is called **diffraction**.

The instrument measures the intensity of diffracted X-rays at different angles.

The result is an XRD pattern.

[RETRACTED: Green Synthesis of Zinc Oxide Nanoparticles: Fortification for Rice Grain Yield and Nutrients Uptake Enhancement | MDPI](https://images.openai.com/static-rsc-4/bycpVgkFYsF_f-mG1hdml1TGx9NShEFd17zCIoPYVxL1jj1_xJKNihMTUg5d06NJZzZSD8y1v3sx4p5EnSWSkGyQzCYYe0XjZEgQbS8s_ctADRNpoCoTV1QGYZWYOqmubkJapINWX3JS7wAkmg3dXgcohyuMpeEhUcywwZf6Brw?purpose=inline)

[mdpi.com](https://www.mdpi.com/1420-3049/26/3/584?utm_source=chatgpt.com)

The graph has two important axes:

- **X-axis (2θ):** Diffraction angle.
- **Y-axis (Intensity):** Strength of the detected diffracted X-rays.

Each peak represents diffraction from a particular set of crystal lattice planes.

So, an XRD pattern is essentially a fingerprint of the crystalline material.

# **2. Why do peaks have shapes?**

This is the most important concept.

Imagine one diffraction peak.

[Full-width at half-maximum (fwhm) · Issue #12368 · scipy/scipy · GitHub](https://images.openai.com/static-rsc-4/1XWUMvBcqQKKE94qmVB5op0DZjKYG1EdNceApztTHAzAKxc4W2oSnk6XLdwzg5brVjh0ixQM8VQvSAfaXguyG9yTDagsKqbqjGbargQqwtL-UDy57KC3mVTxxHogkQcTcxQsSmLCASUMHH2Bv2-n2_y4Rh6nHJFQGg3h48PkfMA?purpose=inline)

[github.com](https://github.com/scipy/scipy/issues/12368?utm_source=chatgpt.com)

A peak is not simply a vertical line.

It has a shape consisting of:

1. Peak position — where the peak occurs along 2θ.
2. Peak height — maximum intensity.
3. Peak width — how broad the peak is.
4. Peak area — integrated intensity under the peak.
5. Peak shape — how intensity is distributed around the peak centre.

Why does a peak have a width?

Because real diffraction measurements are influenced by several factors:

- Instrument resolution.
- Crystallite size.
- Microstrain.
- Defects and structural imperfections.
- Sample characteristics.
- Contributions from overlapping reflections.

For example:

A material with very large, well-ordered crystallites may produce relatively narrow peaks, while smaller crystallites can produce broader peaks.

Therefore, the shape of a diffraction peak contains scientific information.

# **3. Now, what is profile fitting?**

Suppose you have experimentally measured an XRD pattern.

You have thousands of measured data points.

Your software also has a theoretical model that predicts what the diffraction pattern should look like based on a crystal structure and other parameters.

The problem is:

**How closely does the theoretically calculated diffraction pattern match the experimentally measured diffraction pattern?**

This is where profile fitting comes in.

Profile fitting is the process of adjusting a mathematical diffraction model so that its calculated intensity-versus-angle curve matches the experimentally measured XRD pattern as closely as possible.

[Welcome to the WJP](https://images.openai.com/static-rsc-4/V-LgyrUZa2Hmbb0DaomcZpsVb-9pekf9jSrtmal-mNK-uSV9rVPVB9fkUClcUz1ueLbob_GySRK9tmphACNUdZWZkEviFFq1yjhGlVMImWqAW2GdYhMdQB8Y6JFjMZ1KIhjjG_2QHxaROtgRc5eq1nFeonqasgA7J8UIqiYP2c0?purpose=inline)

[wjphysics.com](https://wjphysics.com/?utm_source=chatgpt.com)

Think of it this way:

- Experimental pattern = What the instrument actually measured.
- Calculated pattern = What the mathematical model predicts.
- Fitted pattern = The calculated pattern after adjusting parameters to match the experiment.

The software tries to minimize the difference between the observed and calculated patterns.

# **4. How does the software actually fit a profile?**

Let's understand the mathematics.

Imagine your experimental XRD pattern contains one peak.

The software needs a mathematical function that describes the shape of that peak.

Two commonly used mathematical functions are:

### **A. Gaussian profile**

A Gaussian peak has a bell-shaped distribution.

[Bell Curve Generator — Normal Distribution | SciFig](https://images.openai.com/static-rsc-4/ktoez2hj9DIv8jcdqSqFLTyAdoFVPHIlCSTNZwjYkDmrnqGs6MMaRYfTmbAMoBCOoq_dDJzaPSDIqAA0Hh33y9BwL3PykCR9JyXCcJfjZXNNuHRuqBabxKSNSobHdNhiVjyg1Wm_dlgjLtcp1Vw9D8CRRz9nMKUc7hHTubtbMQs?purpose=inline)

[scifig.ai](https://scifig.ai/tools/bell-curve-generator?utm_source=chatgpt.com)

It can be represented as:

\\[ I(x)=A e^{-\frac{(x-\mu)^2}{2\sigma^2}} \\]

Where:

- \\(A\\) = Peak amplitude.
- \\(\mu\\) = Peak centre position.
- \\(\sigma\\) = Controls peak width.
- \\(x\\) = Diffraction angle.

### **B. Lorentzian profile**

A Lorentzian profile has a sharper centre and longer tails.

[4 | CHE155](https://images.openai.com/static-rsc-4/lbKRjzowMIJFRnrBllFg6Jqjno0mJfz4_NMKRNOTOnnqlvRHWxoxHqTqehWce7NiSjgMtgsQG1NapMUhgfKJLsEUV8gzjpe37vs__REfKQ5O3CdeXXIFP9vzBDoJ6qtjLM7GWds0uNNhTuOlf_SsQvLmZeSg4tqSRBdDB47SY-U?purpose=inline)

[leeping.github.io](https://leeping.github.io/che155/weeks/4.html?utm_source=chatgpt.com)

Its mathematical expression is:

\\[ I(x)=\frac{A}{1+\left(\frac{x-\mu}{\gamma}\right)^2} \\]

Where:

- \\(A\\) = Peak amplitude.
- \\(\mu\\) = Peak centre.
- \\(\gamma\\) = Width parameter.

In real XRD analysis, a commonly used function is the **Pseudo-Voigt profile**, which combines Gaussian and Lorentzian contributions.

\\[ P(x)=\eta L(x)+(1-\eta)G(x) \\]

Where:

- \\(L(x)\\) = Lorentzian contribution.
- \\(G(x)\\) = Gaussian contribution.
- \\(\eta\\) = Mixing parameter.

This helps describe real diffraction peak shapes more accurately.

**Important:** The software is not simply drawing curves. It is using mathematical functions to model the physical diffraction behaviour.

# **5. How does profile fitting work step by step?**

Let's take an example.

Suppose you upload a ZnO XRD pattern.

The experimental data looks like this:

[Columnar structure growth of Mn-doped ZnO (MZO) thin films by radio frequency co-sputtering and studies on films properties: Materials Technology: Vol 37 , No 2  - Get Access](https://images.openai.com/static-rsc-4/4qgIsBE5pOgP7jTyWttkxJ4KzagTpTbVxDXiKER017NsrNJrJMp97qthqnBgeiZ-tbviZQB0RRKIegObWF0pgbDL_p2cFOFl-U_yD1m6f0n9IKS4PLTuPR4A3w42G2NQ83o5WJBjZGP3OoXpJPsSWsLwwYJTQVURlBcmw95cB3g?purpose=inline)

[tandfonline.com](https://www.tandfonline.com/doi/full/10.1080/10667857.2020.1814053?utm_source=chatgpt.com)

The software starts with an initial theoretical model.

Let's say the model predicts a peak at 31.5°, but the experimental peak is at 31.8°.

The model also predicts a peak that is narrower than the experimental peak.

The software must adjust the model.

[(IUCr) Significance of diffraction peak shapes in determining crystallite size distribution: a peak shape analysis procedure for pseudo-Voigt profiles and its application](https://images.openai.com/static-rsc-4/KS7cSWobsL5OtZQYT9W5H39FxLr2FjJv6WFbG2Es-Rsy67c_kvfghpoB7f4bFNTtseefMPRmLpXLC4uGCxZTt1jOLNIJvMN49oLxvauZ0gaQ9CE9VjqGYTP1xUMKK_9_14KJK6NB3Ka4SMU6E_ZgtbDcTuqGO3lWk1vJOGXhxsE?purpose=inline)

[journals.iucr.org](https://journals.iucr.org/j/issues/2023/05/00/nb5359/nb5359fig3.html?utm_source=chatgpt.com)

The fitting process generally involves these steps:

**Step 1: Establish the initial model**

The software receives information such as:

- Crystal structure.
- Unit-cell parameters.
- Space group.
- Radiation wavelength.
- Initial peak positions and intensities.

**Step 2: Calculate the theoretical diffraction pattern**

Using the crystal structure and diffraction equations, the software predicts where reflections should occur and their approximate intensities.

**Step 3: Generate peak profiles**

The software assigns mathematical peak shapes to the predicted reflections.

**Step 4: Compare observed and calculated patterns**

At each measured 2θ point, it calculates the difference:

\\[ r_i=Y\_{obs,i}-Y\_{calc,i} \\]

Where:

- \\(Y\_{obs,i}\\) = Experimentally observed intensity.
- \\(Y\_{calc,i}\\) = Calculated intensity.
- \\(r_i\\) = Residual or difference.

**Step 5: Adjust parameters**

The software changes parameters such as:

- Peak positions.
- Peak widths.
- Peak shape.
- Scale factor.
- Background.
- Lattice parameters, depending on the refinement method.

**Step 6: Repeat the calculation**

It recalculates the pattern and checks whether the difference has decreased.

This process continues until a convergence criterion is reached or the maximum number of refinement cycles is exhausted.

# **6. How does the software decide whether the fitting is good?**

It uses mathematical error or agreement indicators.

One important concept is the residual sum of squares:

\\[ RSS=\sum\_{i=1}^{N}(Y\_{obs,i}-Y\_{calc,i})^2 \\]

The lower the RSS, the smaller the overall squared difference.

In XRD refinement, you will also encounter the following metrics:

| Metric   | Meaning                                              |
| -------- | ---------------------------------------------------- |
| Rwp      | Weighted profile residual                            |
| Rp       | Profile residual                                     |
| Rexp     | Expected residual                                    |
| GoF / χ² | Goodness-of-fit indicator                            |
| Residual | Difference between observed and calculated intensity |

A commonly used expression for weighted profile residual is:

\\[ R\_{wp}=100\sqrt{ \frac{\sum_i w_i(Y\_{obs,i}-Y\_{calc,i})^2} {\sum_i w_iY\_{obs,i}^2} } \\]

Here, \\(w_i\\) represents the statistical weight of each observation.

Generally, a lower Rwp indicates a better numerical match.

However, a low Rwp does not automatically mean that the crystal structure is scientifically correct. A model can fit the data numerically while still having incorrect structural assumptions.

# **7. Why is profile fitting required?**

This is the actual purpose of the entire process.

Imagine that you have an unknown crystalline material.

You can observe peaks in its XRD pattern, but simply observing the peaks doesn't tell you everything about its structure.

Profile fitting helps extract and evaluate important information.

[Advanced XRD peak broadening analysis of gallium-doped ZnO nanoparticles for crystallite size evaluation - PMC](https://images.openai.com/static-rsc-4/lKwEM9KBSkBgWE5-5IJhQg1gJpz8Sx3qFoJnlz3ueOPrhU9IdoK56RD5sbsZAMeUUP0r0J-s-g4lb1eJxe5UR2sTWSk68u7oq-7Et2330DwkxVs3_jR1O_VJgSyKgqzXIaP2LA2H2eZE1-71BvKLpCdEuk0fyF7650FejzwoaVU?purpose=inline)

**1. Improve peak position agreement**

Helps refine the predicted diffraction positions and lattice parameters.

[粉末 X 線回折の基礎知識【実践·データ解釈編】 | Chem-Station (ケムステ)](https://images.openai.com/static-rsc-4/68fvyMMuzTUVXr7Mx7-Gfn9wBEhmSmheOGu7BkKtyvGJG5-RlneAXpYtPjxViajpk7hd6EkvHONtt-PSousjr7fu1BFXwbu9sUpA3R_g76x8SV0dTH7BgRLeLZWQ7yEDB0PV19bwH636BxhZai2W3HUVWNAJOoM8nniMvjxoiGE?purpose=inline)

**2. Understand peak broadening**

Helps investigate crystallite size, microstrain and instrumental broadening.

[DIFFRAC.EVA | Bruker](https://images.openai.com/static-rsc-4/CrX6HKedy7RqUZcd-24N8Ad1SaUgBa5y6Itov1sqBsLrdNqAb5qZ2oWITJE70bcR9xEfFg78_xi9ZjESm4oSbLEUtNoQx6s0ks63-lm7_mv7z63k4lkLxrmGntDuLIY9OreKrMNluHsv-d4IS6fZyPtiBrfKUtWrU4_MrYpnq0s?purpose=inline)

**3. Resolve overlapping peaks**

Separates contributions from reflections that occur at similar diffraction angles.

[X-ray Diffraction Rietveld Refinement Rietveld Plot, Nature Chemistry 2025 | Plottie](https://images.openai.com/static-rsc-4/FQj0wPFJonMJUc7JW92ie5yxVVwDH-qBgUPyq4_KVjEMCX6-ez6J8_AyezO4GTlQ4GQl-DTa4aMU9PIsnoRMbWLM4Y9zSxfOJb8fmL9QBK_Banfg5lkUDlwSONlqw_P7CIXjYN_YfRwyaBqdfR0Y0zfVML25vNDva3y-TNtmrqg?purpose=inline)

**4. Evaluate a structural model**

Determines how well the proposed crystal structure explains the measured diffraction pattern.

[Fitting Full X-Ray Diffraction Patterns for Quantitative Analysis: A Method for Readily Quantifying Crystalline and Disordered Phases](https://images.openai.com/static-rsc-4/ud5TMmVLYhX6wJPhx2hgKYkwU_ZJqWyg3yUJpvnomYvqMJPrpXF2qltOGKDRhSgD6wjp97hX2Q0GfsQ-OBw5otBvdXJVhf9_pyYKa19MWjaH-iHLJPqK5rWQEeO0Go43GNpT7JmV3J37iP7JbiNAdiQ4M6xIQAXoERHl4HsI4KE?purpose=inline)

**5. Quantitative phase analysis**

In suitable Rietveld workflows, estimates the relative amounts of different crystalline phases.

# **8. Very important: Profile Fitting vs Le Bail vs Pawley vs Rietveld**

Since you are working on Project, this distinction is particularly important.

These terms are related, but they are not interchangeable.

All three methods can fit the entire diffraction pattern, but they differ in how they calculate reflection intensities.

**A. Le Bail refinement**

[(IUCr) BL-02: a versatile X-ray scattering and diffraction beamline for engineering applications at Indus-2 synchrotron source](https://images.openai.com/static-rsc-4/7TdCvwnoUaGHQI5KXleUoH90H9siY2LXjmkX1LPgrySkARaAAJqp_MbbMU9VbL6wcR56-WU23-Vh-uvfn1-EUGWsKSVU2XXolQFm7KPO_--EV8kyj-s_7927PHM4TWYMrU5uhHE1w3q2qp5X1We5CZ3nysDfY2x3ymmkV064dZ8?purpose=inline)

[journals.iucr.org](https://journals.iucr.org/s/issues/2021/04/00/ok5045/ok5045fig4.html?utm_source=chatgpt.com)

- Uses the unit cell and space group to determine allowed reflection positions.
- Extracts or adjusts individual reflection intensities to improve the pattern fit.
- Does not require a complete atomic structure model.
- Useful when the crystal structure is unknown or incomplete.

**B. Pawley refinement**

[advancedphotonsource.github.io](https://advancedphotonsource.github.io/GSAS-II-tutorials/CFsucrose/Charge%20Flipping%20-%20sucrose.htm?utm_source=chatgpt.com)

- Uses the unit cell and symmetry information.
- Refines individual reflection intensities along with profile and other parameters.
- Does not require a complete atomic coordinate model.
- Useful for evaluating unit-cell and profile agreement.

**C. Rietveld refinement**

[Figure 4 - from Electrochemical Performance of Orthorhombic](https://images.openai.com/static-rsc-4/0pO4vTXV9ylYc3K3nb6F9zSyC-pKBfSs5HgtW7HJR89G_evembZCwsJNTz_9ijh868XWpaDyjcJI_cSQHybdl5kuJ87IK5OAK-G5pXKMFTeUiRlNRqeY_3G4I6VjRWPQ6wtbeEcI2ayF692by5tRq6OtbgI_3SdLf2AVON7mvIs?purpose=inline)

[academia.edu](https://www.academia.edu/figures/41920457/figure-4-full-scan-xps-spectra-of-cspblis-xps-spectra-of-pb?utm_source=chatgpt.com)

- Uses a structural model containing atomic positions, occupancies and other structural information.
- Calculates reflection intensities using crystallographic structure factors.
- Refines structural parameters, profile parameters and other applicable parameters.
- Useful for determining and refining crystal structures and quantitative phase analysis.

The central distinction:

| Feature                           | Le Bail   | Pawley  | Rietveld                  |
| --------------------------------- | --------- | ------- | ------------------------- |
| Unit cell required                | Yes       | Yes     | Yes                       |
| Space group required              | Yes       | Yes     | Yes                       |
| Atomic coordinates required       | No        | No      | Yes                       |
| Individual reflection intensities | Extracted | Refined | Calculated from structure |
| Profile fitting                   | Yes       | Yes     | Yes                       |

One important nuance: Le Bail and Pawley are whole-pattern decomposition methods, not merely individual peak fitting. Their algorithms and constraints differ, even though their outputs can look similar.

# **9. What does this mean for Project testing?**

Let's translate the scientific concepts into things you can actually test through the application.

Suppose you have uploaded an XRD pattern and created a Fit using a known CIF file.

When you execute profile fitting or refinement, you should investigate the following:

| Test scenario          | What you should verify                                                                                                          |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| Initial fitting        | Verify that the application generates an initial calculated profile.                                                            |
| Observed vs calculated | Verify that both patterns are displayed on the same graph.                                                                      |
| Peak positions         | Verify that calculated peak positions correspond to the expected reflections.                                                   |
| Peak widths            | Verify that peak widths are adjusted during refinement where applicable.                                                        |
| Background             | Verify that the calculated background is displayed and updated correctly.                                                       |
| Residual curve         | Verify that the difference between observed and calculated patterns is displayed.                                               |
| Refinement cycles      | Verify that the application executes the configured number of refinement cycles or stops according to its convergence criteria. |
| Rwp                    | Verify that the Rwp value is displayed after refinement.                                                                        |
| GoF / χ²               | Verify that the goodness-of-fit metrics are calculated and displayed correctly.                                                 |
| Convergence            | Verify that the application handles successful convergence and non-convergence appropriately.                                   |
| Invalid structure      | Verify that the application handles incompatible or invalid structural inputs.                                                  |

Remember that checking whether Rwp is displayed is functional testing. Verifying whether its numerical value is scientifically correct requires an independently validated reference result.

# **10. Let's check your understanding**

Before moving towards more advanced concepts, try these five questions.

**Knowledge check**

0/5 answered

**1. What does the experimental XRD pattern represent?**

The theoretical crystal structure

Intensity of diffracted X-rays at different angles

Only the atomic positions

The chemical composition directly

**2. Why does an XRD peak have a width?**

Only because of background noise

Because all crystals have different chemical compositions

Because of instrumental and sample-related broadening effects

Because the software draws it

**3. What is the primary objective of profile fitting?**

To delete unwanted peaks

To match the calculated diffraction profile with the observed profile

To convert XRD into a CIF file

To identify chemical elements automatically

**4. Which refinement method requires an atomic structural model?**

Le Bail

Pawley

Rietveld

None of these

**5. Does a lower Rwp always prove that the crystal structure is correct?**

Yes, always

No, it only indicates better numerical agreement under the chosen model

Yes, if GoF is also low

No, because Rwp is unrelated to fitting

Submit answers

## **What I recommend learning next**

To understand Project's Analysis module properly, I would follow this sequence:

1. **Bragg's Law:** Why diffraction peaks occur at particular angles.
2. **Miller Indices (hkl):** What individual diffraction reflections represent.
3. **Unit Cell and Bravais Lattice:** How crystal geometry determines peak positions.
4. **Peak Indexing:** How an unknown diffraction pattern is associated with a possible unit cell.
5. **Profile Fitting:** How calculated and experimental patterns are matched.
6. **Le Bail and Pawley:** How reflection intensities are extracted or refined without atomic coordinates.
7. **Rietveld Refinement:** How the complete structural model is refined.

My suggestion: don't jump directly into Rietveld refinement. First understand **Bragg's Law, Miller indices and the relationship between unit-cell parameters and peak positions**. Those three concepts will make everything else significantly easier.