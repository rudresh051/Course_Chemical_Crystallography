## **1. What is Peak Prominence in XRD?**

**Peak prominence is the height of a diffraction peak relative to its surrounding local baseline (or background).**

In simple terms, it tells us how much a peak stands out from the surrounding intensity.

It helps distinguish significant diffraction peaks from:

- Small intensity fluctuations.
- Noise in the diffraction pattern.
- Minor variations in the background.
- Weak or insignificant peaks.

For example, consider an XRD pattern with two peaks:

[Checking your browser - reCAPTCHA](https://images.openai.com/static-rsc-4/AAMFY1UjEF1zuNlyoKdSRlQi06InXI7AFs1oGIa6b41fLdMkNjtyfAXjUMnLPZK_G-kZ4kVfP9svhMeR6kxBpM44kvMx5Jh2-C4olhyyL9XPlJEkIm15xpYN9dNvLnzWqa4H-jPy4znzkcn_M1xpzSC-nw2naWkp9j3rgJHduNs?purpose=inline)

[pmc.ncbi.nlm.nih.gov](https://pmc.ncbi.nlm.nih.gov/articles/PMC10558515/?utm_source=chatgpt.com)

- Peak A has an intensity of 1,000 counts, with a surrounding baseline of 200 counts.
- Peak B has an intensity of 500 counts, with a surrounding baseline of 450 counts.

Although Peak A and Peak B have different absolute intensities, Peak A stands out much more clearly.

## **2. How is Peak Prominence calculated?**

The basic formula is:

$$ \text{Prominence} = I\_{\text{peak}}-I\_{\text{baseline}} $$

Where:

- $$I\_{\text{peak}}$$ = Intensity at the peak maximum.
- \\(I\_{\text{baseline}}\\) = Local baseline intensity surrounding the peak.

**Example calculation:**

| Parameter      | Peak A  | Peak B |
| -------------- | ------- | ------ |
| Peak intensity | 1000    | 500    |
| Local baseline | 200     | 450    |
| Prominence     | **800** | **50** |

Peak A is more prominent

Peak A stands out significantly more than Peak B.

## **3. How is it calculated in practice?**

In a typical peak detection algorithm, the process is:

1. **Identify a local maximum**

   Find a point whose intensity is higher than its neighbouring data points.
2. **Identify surrounding minima**

   Search on both sides of the peak to identify the surrounding valleys.
3. **Determine the reference contour**

   Determine the higher of the two surrounding valley intensities, subject to the algorithm's search and contour rules.
4. **Calculate prominence**

   Subtract the reference contour intensity from the peak intensity.

For example:

[Examples of peak detection parameters in the Scipy python package (a)... | Download Scientific Diagram](https://images.openai.com/static-rsc-4/lIpeYPmXTdUkEBDJbcPN_Q4pPaBV0x3NK6MVld6VMU_HP_jyAzLKJQlp6N1NcZ0IAy3X2uzkrV3NDSa8y1QLArT05CA3Ux7X--sE4Kz5-cW4ovuPSw3Mfv48sZ566DWN78MTgnQOVmoJh4XQBXsWg9TNFJZ1AicxCutAZi6wBOE?purpose=inline)

[researchgate.net](https://www.researchgate.net/figure/Examples-of-peak-detection-parameters-in-the-Scipy-python-package-a-Schematic-diagram_fig2_344468507?utm_source=chatgpt.com)

One important distinction: peak prominence is not necessarily calculated by subtracting the globally estimated background. It is generally calculated relative to a local contour determined by the peak detection algorithm.

## **4. Why is Peak Prominence important in your XRD application?**

In your FC Cubic XRD Analysis Pipeline, peak prominence is particularly relevant to the Peak Listing module.

It can help with:

| Application     | Purpose                                                            |
| --------------- | ------------------------------------------------------------------ |
| Peak detection  | Identify meaningful peaks                                          |
| Noise rejection | Filter out insignificant fluctuations                              |
| Peak filtering  | Remove peaks below a selected prominence threshold                 |
| Peak indexing   | Provide a cleaner list of diffraction peaks to indexing algorithms |
| Data quality    | Assess how distinctly peaks emerge from their surroundings         |

For example, when sending detected peaks to DICVOL14, TREOR90 or GSAS-II, filtering out noise-related peaks may improve the quality of the input peak list.

However, be careful: **a low-prominence peak is not necessarily an invalid diffraction peak.** Weak reflections can be scientifically meaningful.

## **5. Important QA scenarios for Peak Prominence**

As a QA engineer, I would validate these scenarios:

| Test scenario                 | Expected behaviour                                                            |
| ----------------------------- | ----------------------------------------------------------------------------- |
| High prominence value         | Only sufficiently prominent peaks should be retained                          |
| Low prominence value          | More weak peaks should be detected                                            |
| Zero prominence threshold     | Peaks meeting the algorithm's minimum detection criteria should be considered |
| Increase prominence threshold | Number of detected peaks should generally decrease or remain unchanged        |
| Decrease prominence threshold | Number of detected peaks should generally increase or remain unchanged        |
| Noisy diffraction pattern     | Noise peaks should be filtered appropriately                                  |
| Overlapping peaks             | Verify prominence calculation for closely spaced peaks                        |
| Different background levels   | Verify that local prominence is calculated correctly                          |

**One important clarification for your developers:**

Ask them which algorithm is being used to calculate prominence. For example, Python's `scipy.signal.find_peaks()` calculates prominence using `peak_prominences()`. Its implementation has specific rules for identifying left and right bases.

Documentation: [SciPy – Peak Prominences](https://docs.scipy.org/doc/scipy/reference/generated/scipy.signal.peak_prominences.html?utm_source=chatgpt.com).

**My recommendation:** Before testing the Peak Prominence field in FC Cubic, clarify three things with the developer:

1. Is prominence calculated using SciPy or a custom algorithm?
2. Is prominence calculated on raw intensity data or background-corrected data?
3. Is the configured prominence value an absolute intensity threshold or a relative/normalized threshold?

These three answers will help you determine whether the implementation and its UI behaviour are scientifically and functionally correct.