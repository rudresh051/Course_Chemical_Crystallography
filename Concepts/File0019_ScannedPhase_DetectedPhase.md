## **Scanned Phases (S1) vs Detected Phases (S2)**

**XRD concept:** Phase Identification / Phase Search (Fingerprint Matching).

**Where it fits:** Qualitative Phase Analysis – identifying possible crystalline phases present in an experimental XRD sample.

### **1. Understanding S1 and S2**

| Section              | Meaning                                                            | Purpose                                                   |
| -------------------- | ------------------------------------------------------------------ | --------------------------------------------------------- |
| Scanned Phases (S1)  | Reference phases scanned/evaluated during FP (Fingerprint) search. | Shows the candidate phases considered by the search.      |
| Detected Phases (S2) | Phases identified as potential matches by the search algorithm.    | Helps identify possible crystalline phases in the sample. |


### **2. Workflow**

1. Import experimental XRD data.
2. Perform peak listing.
3. Perform indexing and space group determination.
4. Navigate to Candidates & Selection.
5. Configure search criteria (FoM threshold, Space Groups, Elements).
6. Click **Auto Search Phase**.
7. Review the results in Scanned Phases (S1) and Detected Phases (S2).
8. Select an appropriate candidate for subsequent phase creation.

### **3. Underlying XRD concept**

**Fingerprint Matching (FP Search)**

The basic principle is to compare the experimental diffraction pattern against reference diffraction patterns in a database.

The comparison can consider:

- Peak positions (2θ).
- Relative peak intensities.
- Overall diffraction pattern similarity.

The objective is to identify candidate crystalline phases that could explain the experimental XRD pattern.

### **4. Where to place this in your XRD learning roadmap**

**XRD – Phase Analysis**

1. Peak Detection / Peak Listing
2. Indexing and Unit Cell Determination
3. Space Group Determination
4. **Phase Identification**

   FP Search / Fingerprint Matching
5. Candidate Phase Selection
6. Phase Creation and Further Analysis

**Remember:** Indexing attempts to determine the unit cell from diffraction peaks, whereas fingerprint matching attempts to identify a known crystalline phase by comparing its diffraction pattern with reference data.