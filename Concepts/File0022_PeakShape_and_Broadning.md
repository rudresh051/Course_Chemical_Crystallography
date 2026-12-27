# **XRD Self-Study Notes: Peak Shape and Broadening**

Topic: Understanding why XRD peaks become broad and how peak width reveals crystallite size and microstrain.

## **1. Introduction: Why do XRD peaks have different widths?**

Two diffraction patterns from the same material, measured using the same instrument, can have:

- Sharp, needle-like peaks.
- Broad, hill-like peaks.

Even when the crystal structure and peak positions are identical, their peak widths can differ.

**Key concept:** Peak broadening contains important information about the material's microstructure, particularly crystallite size and lattice strain.

In XRD, we generally extract three important properties:

| Parameter      | What it tells us                                                    |
| -------------- | ------------------------------------------------------------------- |
| Peak position  | Information about lattice spacing and crystal structure             |
| Peak intensity | Information related to the structure factor                         |
| Peak width     | Information about crystallite size, strain and instrumental effects |

## **2. Understanding Peak Width**

### **2.1 Full Width at Half Maximum (FWHM)**

FWHM is the most common method of measuring XRD peak width.

**Definition:** The width of a diffraction peak measured at 50% of its maximum intensity.

![alt text](image-261.png)

A larger FWHM generally indicates greater peak broadening.

### **2.2 Integral Breadth**

Another method of measuring peak width is Integral Breadth.

$$ \beta = \frac{\text{Total area under peak}}{\text{Peak maximum intensity}} $$

It considers the entire peak area rather than measuring width at half maximum.

## **3. Types of Peak Shapes**

XRD peaks generally exhibit two types of mathematical characteristics.

![alt text](image-262.png)

**Gaussian profile**

- Rounded top.
- Faster-decaying tails.


**Lorentzian profile**

- Sharper top.
- Heavier tails.

Real XRD peaks generally contain a combination of Gaussian and Lorentzian characteristics.

### **Pseudo-Voigt Function**

The Pseudo-Voigt function combines Gaussian and Lorentzian profiles.

A mixing parameter, commonly represented by \\(\eta\\), controls their relative contributions.

- More Gaussian contribution → rounded peak profile.
- More Lorentzian contribution → sharper peak with heavier tails.

## **4. Three Main Sources of Peak Broadening**

The observed peak width is influenced by three contributions:

1. Instrumental broadening.
2. Wavelength broadening.
3. Sample broadening.

![alt text](image-263.png)

To understand the sample's properties, instrumental and wavelength contributions must first be accounted for.

## **5. Instrumental Broadening**

Instrument components influence the angular spread of X-rays reaching the detector.

Important components include:

- Divergence slit.
- Soller slit.
- Receiving slit.

### **Effect of slit width**

| Slit configuration | Result                             |
| ------------------ | ---------------------------------- |
| Narrower slits     | Higher resolution, lower intensity |
| Wider slits        | Lower resolution, higher intensity |

Soller slits also help reduce peak asymmetry caused by axial divergence.

### **Instrumental broadening and 2θ**

Instrumental FWHM typically increases with diffraction angle.

The relationship can be represented as:

$$ H^2 = U\tan^2\theta + V\tan\theta + W $$

Where:

- U, V and W are instrumental profile fitting parameters.
- \\(\theta\\) is the Bragg angle.

### **How to measure instrumental broadening?**

Use a standard reference material with:

- Known lattice parameters.
- Large crystallites.
- Minimal or negligible strain.

Examples mentioned in the video:

- Lanthanum hexaboride (LaB₆).
- Corundum.
- Silicon.

These standards help characterize the instrumental contribution because their intrinsic sample broadening is very small.

## **6. Wavelength Broadening: Kα1 and Kα2**

An ideal X-ray source would produce a single wavelength.

However, conventional X-ray sources commonly produce:

- Kα1 wavelength.
- Kα2 wavelength.

Their approximate intensity ratio is 2:1.

### **Why does this cause broadening?**

Two wavelengths mean two slightly different Bragg diffraction conditions.

Their effects depend on the diffraction angle:

| 2θ region    | Observed behaviour                    |
| ------------ | ------------------------------------- |
| Low angle    | Peaks overlap closely                 |
| Medium angle | A shoulder may appear                 |
| High angle   | Two distinct peaks may become visible |

### **How to handle Kα2?**

Two approaches:

1. Remove Kα2 through Kα2 stripping.
2. Model both Kα1 and Kα2 contributions during peak fitting.

**Important QA/scientific consideration:** Kα2 should not be mistaken for genuine sample peak broadening or a separate diffraction peak.

## **7. Sample Broadening**

After accounting for instrumental and wavelength effects, we can investigate broadening originating from the sample.

There are two major contributors:

1. Crystallite size.
2. Microstrain.

### **7.1 Crystallite Size Broadening**

**Why do smaller crystallites produce broader peaks?**

Consider two situations:

- Large crystals contain many repeating atomic planes. Their diffraction contributions produce highly concentrated intensity around the Bragg angle.
- Small crystallites contain fewer repeating planes. Their diffraction contributions produce a broader intensity distribution around the Bragg angle.

Therefore:

- Larger crystallites → sharper diffraction peaks.
- Smaller crystallites → broader diffraction peaks.

### **Scherrer Equation**

The Scherrer equation estimates crystallite size from diffraction peak broadening.

$$ \boxed{D = \frac{K\lambda}{\beta\cos\theta}} $$

Where:

| Symbol | Meaning                                                        |
| ------ | -------------------------------------------------------------- |
| D      | Average crystallite size                                       |
| K      | Shape factor, typically 0.9                                    |
| λ      | X-ray wavelength                                               |
| β      | Sample peak broadening (corrected for instrumental broadening) |
| θ      | Bragg angle                                                    |

**Important conditions:**

- β must be expressed in radians.
- θ is the Bragg angle, not 2θ.
- Instrumental broadening must be removed or corrected.
- K is typically assumed to be 0.9, depending on crystallite shape and assumptions.

**Important distinction: Particle size ≠ Crystallite size.**

A single particle can contain multiple crystalline domains.

XRD measures the coherent diffraction domain size rather than necessarily measuring the physical particle diameter.

The video also highlights that the Scherrer method has limitations and that size-related broadening becomes difficult to distinguish from instrumental broadening for sufficiently large crystallites (approximately above 100–200 nm in the discussed context).

### **7.2 Microstrain Broadening**

Strain refers to deformation or changes in lattice spacing.

There are two relevant concepts:

**Uniform strain:**

- The lattice expands or contracts uniformly.
- Can shift diffraction peak positions.

**Microstrain:**

- Different regions of the lattice experience different tensile or compressive strain.
- Can originate from dislocations, point defects and grain boundaries.
- Different regions satisfy Bragg's condition at slightly different angles.
- Produces broader diffraction peaks.

### **Microstrain Equation**

$$ \boxed{\beta\_{\text{strain}} = 4\epsilon\tan\theta} $$

Where:

- β = Peak broadening due to strain.
- ε = Microstrain.
- θ = Bragg angle.

## **8. Separating Crystallite Size and Microstrain**

This is one of the most important concepts in the video.

Both crystallite size and microstrain cause peak broadening, but their angular dependencies are different.

| Parameter        | Angular dependency |
| ---------------- | ------------------ |
| Crystallite size | \\(1/\cos\theta\\) |
| Microstrain      | \\(\tan\theta\\)   |

This difference allows us to estimate their individual contributions.

### **Williamson–Hall Method**

The Williamson–Hall equation combines size and strain broadening:

$$ \boxed{\beta\cos\theta = \frac{K\lambda}{D}+4\epsilon\sin\theta} $$

Rearranging it into a straight-line equation:

$$ y = mx+c $$

Where:

$$ y=\beta\cos\theta $$

$$ x=\sin\theta $$

$$ m=4\epsilon $$

$$ c=\frac{K\lambda}{D} $$

[Williamson-hall plot? | ResearchGate](https://images.openai.com/static-rsc-4/HxEhLpC3ILPMisy5FrOQbjjcEJDcz0Tr7sMsTNJ6RimAvYZ-Is1qDWI33bxUExfywYU-IueKcKS8oFRfzltyt-0dTzStHv-67yokLGClS-3wOFx_UWt1ITQc2vy0dGtnORD1MZ9EunSLkV2-_pGsHGL9hsYS77pCSf5wW3DlJCA?purpose=inline)

[researchgate.net](https://www.researchgate.net/post/Williamson-hall-plot?utm_source=chatgpt.com)

### **Interpretation of Williamson–Hall Plot**

| Plot behaviour                    | Interpretation                                   |
| --------------------------------- | ------------------------------------------------ |
| Horizontal line                   | Broadening predominantly due to crystallite size |
| Line through origin               | Broadening predominantly due to microstrain      |
| Both non-zero slope and intercept | Contributions from both size and strain          |

From the plot:

**Microstrain:**

$$ \epsilon = \frac{\text{Slope}}{4} $$

**Crystallite size:**

$$ D = \frac{K\lambda}{\text{Intercept}} $$

### **Important limitation**

The simple addition of size and strain contributions assumes Lorentzian broadening.

For Gaussian contributions, the widths combine differently, generally through addition of squared widths.

Williamson–Hall is a useful diagnostic method, but it is not always the final or most accurate representation of sample broadening.

## **9. Understanding Sharp vs Broad Peaks**

[Checking your browser - reCAPTCHA](https://images.openai.com/static-rsc-4/PakbZXDPXum5Cmq0nBSE5r4fpfeUpnD9pZqqB01Yzvy7rKdx0TCE1rGHTLYJSNEqIVhnV44BkD9b4l0SeyTD5wyypnPeGI8QZ1j7x7HXf5Ft7AdSiNw_6VyzpSFdNyd-v28II-pzJ10UdojSdlF4RBchnLACGCOsbNZDel5mM4E?purpose=inline)

**Sharp peaks**

- Larger crystallites.
- Better crystalline ordering.
- Lower size-related broadening.

[Figure 1 - from Nanocrystalline versus Microcrystalline](https://images.openai.com/static-rsc-4/i-h78uxV00_Cj5HRPsijsH50PvunNDVKHNXYwrGEZhQTU7gULFIAsGhvVLi1TBG2ic5ZX2AVO8HKvo_Ho1PlksqjgIXrJAugNOKuUwgFY1lQ7hoetRPSCcAZZpWa6fFGpTz6AdLJNmB4j4rJrW_4jka-rlwk0d6LKJWHBeJfqYc?purpose=inline)

**Broad peaks**

- Smaller crystallites.
- Possible microstrain.
- Greater sample-related broadening.

Remember: Broad peaks do not automatically mean smaller crystallites. Microstrain, instrument effects and wavelength contributions must also be considered.

## **10. Connection with Rietveld Refinement**

The video concludes by introducing Rietveld refinement.

Instead of fitting individual diffraction peaks separately, Rietveld refinement fits the entire diffraction pattern.

It accounts for contributions such as:

- Instrumental broadening.
- Wavelength effects.
- Crystallite size.
- Microstrain.

This allows a more comprehensive analysis of the diffraction pattern.

# **11. Important Formulas – Quick Revision Sheet**

| Concept                         | Formula                                              |
| ------------------------------- | ---------------------------------------------------- |
| Integral Breadth                | Area / Maximum intensity                             |
| Instrumental broadening         | \\(H^2=U\tan^2\theta+V\tan\theta+W\\)                |
| Scherrer equation               | \\(D=K\lambda/(\beta\cos\theta)\\)                   |
| Strain broadening               | \\(\beta=4\epsilon\tan\theta\\)                      |
| Williamson–Hall                 | \\(\beta\cos\theta=K\lambda/D+4\epsilon\sin\theta\\) |
| Microstrain from slope          | \\(\epsilon=m/4\\)                                   |
| Crystallite size from intercept | \\(D=K\lambda/c\\)                                   |

# **12. Relevance to FC Cubic XRD Analysis Pipeline**

These concepts are directly relevant to the Crystallite Size Calculation (Scherrer Method) feature in the Quantitative Analysis module.

| FC Cubic functionality              | Scientific concept                                         |
| ----------------------------------- | ---------------------------------------------------------- |
| Peak detection                      | Identifying diffraction peaks                              |
| Peak fitting                        | Determining peak position, intensity and FWHM              |
| Individual peak fitting             | Calculating peak-wise crystallite size                     |
| Grouped peak fitting                | Calculating crystallite size using multiple selected peaks |
| Whole-pattern fitting (PV / PV-all) | Modelling diffraction peak profiles                        |
| Shape factor                        | Scherrer constant K                                        |
| Wavelength configuration            | λ in Scherrer equation                                     |
| Instrumental broadening correction  | Removing instrument contribution from measured FWHM        |
| Crystallite size results            | Estimating coherent diffraction domain size                |

**Important testing distinction:** A successful calculation and display of crystallite size is functional validation. Verifying that the calculated value agrees with an independently established scientific reference, under the correct assumptions and corrections, is scientific validation.

# **13. Self-Assessment Questions**

Try answering these without referring to the notes.

**Knowledge check**

0/8 answered

**1. What does FWHM represent?**

Maximum peak intensity

Width at 50% of maximum intensity

Total peak area

**2. Which peak profile has heavier tails?**

Gaussian

Lorentzian

Both have identical tails

**3. What is the approximate Kα1:Kα2 intensity ratio?**

1:1

2:1

1:2

**4. What happens to peak width when crystallite size decreases?**

Peak becomes broader

Peak becomes narrower

Peak position always shifts

**5. What is the difference between particle size and crystallite size?**

They are always identical

One particle can contain multiple crystallites

Crystallite size is always larger

**6. Which equation estimates crystallite size?**

Bragg's law

Scherrer equation

Williamson–Hall equation only

**7. What does microstrain cause?**

Only intensity reduction

Peak broadening due to variations in lattice spacing

Only uniform peak shifting

**8. In a Williamson–Hall plot, what does the slope represent?**

4 times microstrain

Crystallite size

Instrumental resolution

**Final takeaway:** XRD peak width is not merely a graphical characteristic. It is a source of microstructural information. By understanding instrumental broadening, wavelength effects, crystallite size and microstrain, we can extract much more information from an XRD diffraction pattern.