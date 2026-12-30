## **SH/L – Asymmetry Parameter (GSAS-II Instrument Settings)**

**Full form:** SH/L – Axial divergence asymmetry parameter.

### **1. What is SH/L?**

SH/L is an instrument profile parameter used to model **asymmetry in X-ray diffraction (XRD) peaks** caused by axial divergence in the diffractometer.

Ideally, diffraction peaks would have symmetrical shapes. However, in real instruments, factors such as beam divergence and instrument geometry can cause peaks to become asymmetrical.

SH/L helps the refinement engine account for this asymmetry when calculating the diffraction peak profile.

### **2. Why is SH/L required?**

- Models asymmetrical diffraction peak shapes.
- Helps the calculated diffraction pattern match the observed experimental pattern.
- Improves the accuracy of profile fitting during refinement.
- Accounts for instrumental effects rather than changes in the crystal structure itself.

### **3. Understanding the value in FC Cubic**

**SH/L parameter**

# **0.0020**

Value currently loaded from the instrument file

This is the starting value supplied by your instrument profile file. It should not be arbitrarily changed without a reason or calibration reference.

### **4. Where is it used?**

SH/L is used in the instrument profile during:

- GSAS-II refinement.
- Diffraction peak profile calculation.
- Rietveld refinement.

### **5. Practical example**

Suppose an experimental XRD pattern contains a diffraction peak that is slightly asymmetric.

If the refinement engine assumes a perfectly symmetrical peak, the calculated profile may not match the experimental peak properly.

The SH/L parameter helps the engine model the asymmetry arising from axial divergence.

### **6. QA testing perspective (FC Cubic)**

| Test scenario            | Expected result                     |
| ------------------------ | ----------------------------------- |
| Load instrument file     | SH/L loads correctly                |
| Edit SH/L value          | Updated value is accepted if valid  |
| Save configuration       | Updated value is persisted          |
| Navigate away and return | Saved value remains available       |
| Enter invalid input      | Appropriate validation is displayed |

### **Key takeaway**

**SH/L controls the modelling of diffraction peak asymmetry associated with axial divergence.** It is an instrument profile parameter, not a crystallographic parameter such as lattice constant or atomic position.

* Its precise mathematical role depends on the selected GSAS-II profile function.