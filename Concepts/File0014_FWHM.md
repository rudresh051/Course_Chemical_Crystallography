# **FWHM in XRD — From First Principles**

Let's start from zero. Before understanding FWHM, you need to understand what a diffraction peak actually represents.

**FWHM stands for Full Width at Half Maximum.**

It measures the width of a diffraction peak at half of its maximum height.

But why do we measure the width? What does it tell us about a crystal? And why is it important in FC Cubic?

Let's build the understanding step by step.

## **1. First, understand what an XRD peak represents**

When X-rays interact with a crystalline material, they are diffracted by regularly arranged atomic planes.

At certain diffraction angles, constructive interference occurs, producing stronger signals.

Your detector records these signals as intensity against diffraction angle (2θ).

[Oxidation of Hafnium Diboride—Silicon Carbide at 1500 °C in Air; Effect of Compressive Stress | Journal of Materials Engineering and Performance | Springer Nature Link](https://images.openai.com/static-rsc-4/OusozrrFIKiSRcEKgDpotVsi3krose0XnJ7NwmuJ1lD15dC-AQubFXRbMQe8PRewl_3OQ5LUWjiJk0c7yRoHSLj1z8i3kNhy3MJF9CbSYYyi0qE3IX6RD3H8BLg0V3b1CLlsZhGZKowH2Su7Zy3Swcvi3E8I9_rQcE8Ax0AxLOM?purpose=inline)

[link.springer.com](https://link.springer.com/article/10.1007/s11665-022-07610-w?utm_source=chatgpt.com)

Each peak represents a diffraction reflection associated with a particular set of crystal lattice planes.

Now, look at an individual peak.

## **2. Every peak has two important characteristics**

[PPT - X-ray Diffraction (XRD) PowerPoint Presentation, free download - ID:9356923](https://images.openai.com/static-rsc-4/zisoZ-cgJGUJo7zs-GKbVg1hfuQPhzYrcBxcvVjdBCW-z3qYUCvcQcx_WfRbEKeRxJQsSegH6Mxz9eV0FNxyy7MCLd9gPKCJtzNEWfd66ZHbzmHbtaNUjadjdOLLD1o8d7mbGr-VPqxOwrap09apIC-5yWzh52DBeGhXqePMFBo?purpose=inline)

[slideserve.com](https://www.slideserve.com/mjobe/x-ray-diffraction-xrd-powerpoint-ppt-presentation?utm_source=chatgpt.com)

There are two things to observe:

1. **Peak height:** How strong is the diffraction signal?
2. **Peak width:** How broad is the diffraction signal across the diffraction angles?

Imagine two peaks:

[X ray diffraction or braggs diffraction or | PDF](https://images.openai.com/static-rsc-4/E7H2-xyoPb5eBME1t2e6r9ZMQ2pFQXr8rFjZhLbYhE2rq24lnT6cn3j5EAQLlMQ3V0m_uI8B-ATyp5iwfsiFJyCD9wKNk1aJXPJBYptmbTxxD2YJvVnEh1HTjgr-KUodMDvK9YlhPAc1ra36oeqewOSDohNo51e1cPhxd1DWntw?purpose=inline)

**Narrow peak**

Intensity concentrated over a small angular range.

[如何计算晶粒尺寸？- 大数跨境](https://images.openai.com/static-rsc-4/YmEAUWlWzZkRcDiGxKdJuJ6Sq7kWQxAewG3_8JWjEN61JNjlW0IVh1BKxZu3HwWzvLuaCJAp5piOHH0eP8gDB4n4BW8rFf68NgwTYQlhjraKXePmw6HONR243a_tAgXqDATWnfo6O8YHTRnYQddG-i6AdLZAdpsN54v_E8H2das?purpose=inline)

**Broad peak**

Intensity distributed over a larger angular range.

Both peaks could have the same maximum intensity, but their widths are different.

This is where FWHM becomes useful.

## **3. What does Full Width at Half Maximum mean?**

Let's break the terminology into three parts.

- **Full:** The entire width between two measurement points.
- **Width:** The horizontal distance, measured along the 2θ axis.
- **Half Maximum:** Half of the peak's maximum height above its background.

Suppose you have a diffraction peak with:

- Maximum intensity = 100 counts.
- Background intensity = 10 counts.

First, calculate the peak height above background:

$$ 100-10=90 $$

Now calculate half of that height:

$$ \frac{90}{2}=45 $$

Add the background back:

$$ 45+10=55 $$

So, we need to find the two positions where the intensity is 55 counts.

[Study of Gamma Spectrum of Cesium Isotope at 662Kev | UKEssays.com](https://images.openai.com/static-rsc-4/vRD8j1YKYkJL5oAGGERJY0Rrrwi65-Pm84mtwBpDEB1g0jJjvOX17sgzGEWiuMxEdCvHGlRI-jjSq10O_Nbqeahbk6wHJjwTvmK5QYdBZGGMCe85MpfWttNkclyPLyZZpnkTHRnODUYcU0iGWr30309msy4jVXf14EX4ay2-5GU?purpose=inline)

[ukessays.com](https://www.ukessays.com/essays/sciences/study-of-gamma-spectrum-of-cesium-isotope-at-662kev.php?utm_source=chatgpt.com)

Suppose those positions are:

- Left intersection = 38.60°
- Right intersection = 38.80°

Then:

$$ FWHM=38.80-38.60 $$

$$ \boxed{FWHM=0.20^\circ} $$

That's it!

**FWHM is the angular width of the peak measured at half its height above background.**

## **4. Why do we measure FWHM?**

This is where FWHM becomes scientifically interesting.

Peak width can provide information about the physical properties of a crystalline material.

Two particularly important factors are:

### **A. Crystallite size**

A crystallite is a small region within a material where the crystal lattice is continuously ordered.

Generally:

- Larger crystallites tend to produce narrower diffraction peaks.
- Smaller crystallites tend to produce broader diffraction peaks.

[How does crystallite size vary with peak intensity of XRD pattern? | ResearchGate](https://images.openai.com/static-rsc-4/t8-eTiDzYSFCuIaDk4jyUo4JbjmZzni7jpYlOvUc40CRrsdIx2Qq9DH5FqNwRTXZakPG2Hyi1RmwsWoXierEOc2n2Cz3NFWCSEj4VrSvZ7cMUlYLQH7tq9A2wbVj9lcQaUgLAY4-zYsi9HkuMGV3HkHBzNATVC1P-A3kKBs09vM?purpose=inline)

[researchgate.net](https://www.researchgate.net/post/How-does-crystallite-size-vary-with-peak-intensity-of-XRD-pattern?utm_source=chatgpt.com)

Why?

When the coherently diffracting crystal domain becomes smaller, the diffraction peak becomes broader in angular space.

This is one of the foundations of the Scherrer equation.

$$ D=\frac{K\lambda}{\beta\cos\theta} $$

Where:

| Symbol | Meaning                                                 |
| ------ | ------------------------------------------------------- |
| D      | Crystallite size                                        |
| K      | Shape factor (often approximately 0.9)                  |
| λ      | X-ray wavelength                                        |
| β      | FWHM, corrected for instrumental broadening, in radians |
| θ      | Bragg angle (half of 2θ)                                |

Notice something important:

**FWHM and crystallite size are inversely related in this simplified model.**

A broader peak can indicate smaller crystallites.

### **B. Microstrain**

Microstrain refers to small variations in lattice spacing within a crystalline material.

For example, imagine that the spacing between atomic planes is not perfectly uniform throughout a crystal.

These variations can cause diffraction peak broadening.

[PPT - Applications of X-Ray Diffraction PowerPoint Presentation, free download - ID:3629543](https://images.openai.com/static-rsc-4/DPuHOo7Eklh_DagbjHX90H5dE8jzz2_cVvdqXY7gsXi1u98GJJ4Nt1ds-FpS0mOmQptkmCaMM4PoxXEFlyf237cg85DZ2kpIpPzlv3mdcFAeJTvDH_PEkKQhOVTsaGTuybCNs8OmBbFTwfpJZ2HVPQ-clgw9wC4TaXIybI59XrM?purpose=inline)

[slideserve.com](https://www.slideserve.com/kerri/applications-of-x-ray-diffraction?utm_source=chatgpt.com)

Therefore, peak broadening can arise from:

1. Small crystallite size.
2. Microstrain.
3. Instrumental broadening.

This is why you cannot directly conclude that a material has small crystallites simply because its measured FWHM is large.

You need to account for instrumental effects and other contributions.

## **5. How does FWHM relate to your FC Cubic project?**

Remember the Peak Listing stage in your FC Cubic workflow?

You mentioned that the application displays:

- 2θ
- Intensity
- FWHM

Let's understand what these three values tell you.

| Parameter | What you learn                    |
| --------- | --------------------------------- |
| 2θ        | Where the diffraction peak occurs |
| Intensity | How strong the peak is            |
| FWHM      | How broad the peak is             |

For example:

| Peak   | 2θ     | Intensity | FWHM  |
| ------ | ------ | --------- | ----- |
| Peak 1 | 38.67° | 1000      | 0.08° |
| Peak 2 | 45.37° | 800       | 0.12° |
| Peak 3 | 65.98° | 500       | 0.25° |

These are illustrative values.

Peak 3 is broader than Peak 1.

However, you should not immediately conclude that Peak 3 represents smaller crystallites. Different reflections can also have different broadening contributions.

## **6. Why is FWHM important for QA?**

This is particularly relevant when testing Peak Detection and Peak Listing.

Consider these scenarios:

| Scenario                        | Expected behaviour                               |
| ------------------------------- | ------------------------------------------------ |
| Very narrow peak                | FWHM should be small and positive.               |
| Broad peak                      | FWHM should be larger.                           |
| No identifiable peak            | FWHM should not be fabricated.                   |
| Overlapping peaks               | Individual FWHM estimates may become unreliable. |
| Noisy pattern                   | Peak-width estimation may become unstable.       |
| Incorrect background estimation | FWHM may be distorted.                           |

One more important concept:

### **Points per FWHM**

Your FC Cubic project also has a Quality Check metric called Points per FWHM.

It tells you how many experimental data points fall within the width of a diffraction peak at half maximum.

The calculation is:

$$ \text{Points per FWHM}= \frac{\text{FWHM}}{\text{2θ step size}} $$

Suppose:

- FWHM = 0.20°
- 2θ step size = 0.02°

Then:

$$ \frac{0.20}{0.02}=10 $$

That means approximately 10 data intervals span the FWHM.

More sampling points across a peak generally help characterize its shape and width more reliably.

## **7. Test your understanding**

**Quick knowledge check**

3 questions

**1. A diffraction peak has a maximum intensity of 200 counts and a background of 20 counts. At what intensity should you measure FWHM?**

100 counts

110 counts

90 counts

20 counts

Incorrect

Correct answer: 110 counts. Peak height above background = 200 − 20 = 180. Half = 90. Add background back = 110? Correction: 90 + 20 = 110 counts.

**2. Two otherwise comparable samples have different peak widths. Which one generally has larger crystallites?**

The sample with broader peaks

The sample with narrower peaks

Both must have the same crystallite size

Correct

In the simplified size-broadening model, larger crystallites produce narrower peaks.

**3. What happens to FWHM if the peak becomes broader?**

FWHM increases

FWHM decreases

FWHM becomes zero

Correct

FWHM measures horizontal peak width at half maximum. A broader peak has a larger FWHM.

Check answers

**Score: 2/3**

### **The five things I want you to remember**

1. FWHM = Full Width at Half Maximum.
2. It measures the horizontal width of a diffraction peak at half its height above background.
3. Its unit is generally degrees (2θ).
4. Peak broadening can provide information about crystallite size and microstrain.
5. FWHM is important for evaluating peak quality and the reliability of subsequent XRD analysis.

**My recommended next topic:** Gaussian, Lorentzian and pseudo-Voigt peak profiles. Once you understand these three, you'll understand how software such as FullProf and GSAS-II mathematically fits diffraction peaks and calculates their FWHM.