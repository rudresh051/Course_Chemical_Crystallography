# Tutorial-10 Factors contributing to peak broadening

## **1. What is Peak Broadening?**

Peak broadening refers to an increase in the width of an XRD diffraction peak. Instead of appearing sharp and narrow, the peak becomes wider.

It provides information about:

- Crystallite size.
- Lattice strain (microstrain).
- Crystal defects and imperfections.
- Instrumental characteristics.
- Compositional variations.

**FWHM (Full Width at Half Maximum):** The width of a diffraction peak measured at half of its maximum intensity.

## **2. Major Factors Contributing to Peak Broadening**

### **A. Crystallite Size (Size Broadening)**

Crystallite size refers to the size of a region having a continuous, ordered crystal structure.

- Small crystallites → Broader peaks.
- Large crystallites → Narrower peaks.

**Scherrer Equation:**

$$ D=\frac{K\lambda}{\beta\cos\theta} $$

Where:

- D = Crystallite size.
- K = Shape factor (usually 0.9).
- λ = X-ray wavelength.
- β = Corrected peak broadening (radians).
- θ = Bragg angle.

**Remember:** Peak width increases as crystallite size decreases.

### **B. Microstrain (Lattice Strain Broadening)**

Microstrain refers to variations in the spacing between crystal lattice planes.

Causes include:

- Atomic displacement.
- Dislocations.
- Vacancies.
- Substitution of different atoms.
- Internal stresses.

These variations cause diffraction at slightly different angles, resulting in broader peaks.

**Strain broadening equation:**

$$ \beta\_{\text{strain}}=4\epsilon\tan\theta $$

Where:

- β = Strain-related broadening.
- ε = Microstrain.
- θ = Bragg angle.

### **C. Instrumental Broadening**

Peak broadening introduced by the XRD instrument rather than the sample itself.

Causes include:

- X-ray source characteristics.
- Beam divergence.
- Detector resolution.
- Slit configuration.
- Instrument alignment.

**Correction:** Use a standard reference material to estimate instrumental broadening.

For Gaussian peak profiles:

$$ \beta_s^2=\beta_o^2-\beta_i^2 $$

Where:

- βs = Sample broadening.
- βo = Observed broadening.
- βi = Instrumental broadening.

Note: The correction depends on the peak-shape model.

### **D. Crystal Defects and Imperfections**

Real crystals contain imperfections that disturb their regular atomic arrangement.

Examples:

- Dislocations.
- Vacancies.
- Grain boundaries.
- Stacking faults.
- Twin boundaries.

These defects can cause peak broadening, shifting, asymmetry, or diffuse scattering.

### **E. Compositional and Structural Inhomogeneity**

Different regions of a material may have slightly different chemical compositions or lattice parameters.

This produces variations in diffraction angles and can contribute to peak broadening.

## **3. Summary Table**

| Factor                   | Effect on XRD peaks               |
| ------------------------ | --------------------------------- |
| Small crystallite size   | Broader peaks                     |
| Large crystallite size   | Narrower peaks                    |
| Microstrain              | Broader peaks                     |
| Instrumental effects     | Additional broadening             |
| Crystal defects          | Broadening or distortion          |
| Stacking faults          | Broadening, shifting or asymmetry |
| Compositional variations | Broadening or distortion          |

## **4. Williamson-Hall Method**

The Williamson-Hall method helps distinguish crystallite size broadening from strain broadening.

**Equation:**

$$ \beta\cos\theta = \frac{K\lambda}{D}+4\epsilon\sin\theta $$

It follows the straight-line equation:

$$ y=c+mx $$

| Parameter | Meaning          |
| --------- | ---------------- |
| Y-axis    | β cos θ          |
| X-axis    | 4 sin θ          |
| Intercept | \\(K\lambda/D\\) |
| Slope     | Microstrain (ε)  |

By analysing multiple diffraction peaks, we can estimate crystallite size and microstrain.

## **5. Peak Broadening vs Peak Shifting**

| Peak Broadening                                                    | Peak Shifting                                                                    |
| ------------------------------------------------------------------ | -------------------------------------------------------------------------------- |
| Peak becomes wider.                                                | Peak moves to another 2θ position.                                               |
| Measured using FWHM.                                               | Measured using peak position.                                                    |
| Associated with crystallite size, strain and instrumental effects. | Often associated with changes in lattice spacing, strain or sample displacement. |

## **6. Relevance to FC Cubic XRD Pipeline**

| Functionality        | Relationship with peak broadening                                                    |
| -------------------- | ------------------------------------------------------------------------------------ |
| Peak Listing         | Identifies diffraction peaks and their widths.                                       |
| Peak Fitting         | Determines peak position, intensity, FWHM and peak shape.                            |
| Peak Indexing        | Primarily uses peak positions and d-spacing, not peak widths.                        |
| Background Removal   | Removes background contribution; does not directly correct physical peak broadening. |
| Le Bail Fitting      | Refines calculated diffraction profiles against observed patterns.                   |
| Phase Identification | Uses diffraction patterns to identify crystalline phases.                            |

## **7. Key Takeaways**

1. **FWHM** measures diffraction peak width.
2. Smaller crystallites produce broader peaks.
3. Microstrain causes variations in lattice spacing and broadens peaks.
4. Instruments themselves contribute to peak broadening.
5. Crystal defects can cause broadening and peak distortion.
6. Scherrer equation estimates crystallite size.
7. Williamson-Hall method helps separate size and strain contributions.
8. Peak broadening and peak shifting are different phenomena.

**Important concepts to remember:** FWHM, Crystallite Size, Microstrain, Instrumental Broadening, Scherrer Equation and Williamson-Hall Method.