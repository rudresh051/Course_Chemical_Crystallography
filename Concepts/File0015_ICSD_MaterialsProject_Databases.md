# **XRD Reference Databases**

**Topic:** Crystal Structure Databases and Their Role in XRD Analysis

## **1. Why do we need databases in XRD?**

When we perform an XRD experiment on an unknown material, we obtain a diffraction pattern containing peaks at different \\(2\theta\\) positions.

However, identifying which crystalline material produced those peaks requires reference information.

This is where crystallographic databases become useful.

They provide known crystal structures and/or reference diffraction patterns that can be compared against experimental XRD data to identify crystalline phases.

**Basic concept:**

- Experimental XRD pattern = What we observe.
- Reference crystal structure = Known structural information.
- Calculated XRD pattern = Theoretical diffraction pattern generated from a crystal structure.
- Pattern comparison = Helps identify the material or crystalline phase.

## **2. Important XRD and crystallography databases**

### **A. Crystal structure databases**

These databases primarily provide crystallographic information, often through CIF files.

| Database               | Full name                                        | Primary purpose                                                           | Access       |
| ---------------------- | ------------------------------------------------ | ------------------------------------------------------------------------- | ------------ |
| ICSD                   | Inorganic Crystal Structure Database             | Experimentally determined inorganic crystal structures                    | Paid         |
| COD                    | Crystallography Open Database                    | Open repository of experimental and literature-derived crystal structures | Open         |
| Materials Project      | Materials Project                                | Computational and experimental material structures and properties         | Open         |
| CSD                    | Cambridge Structural Database                    | Organic and metal-organic crystal structures                              | Paid         |
| AMCSD                  | American Mineralogist Crystal Structure Database | Mineral crystal structures                                                | Open         |
| Pearson's Crystal Data | Pearson's Crystal Data                           | Crystal structures and structure types                                    | Paid         |
| Pauling File           | Pauling File                                     | Inorganic structures, phase diagrams and properties                       | Paid         |
| AtomWork-Adv           | NIMS materials database                          | Materials structures, properties and related data                         | Subscription |

### **B. Computational materials databases**

These databases are particularly useful for computationally predicted crystal structures and material properties.

| Database        | Primary purpose                                                           |
| --------------- | ------------------------------------------------------------------------- |
| AFLOW           | High-throughput computational materials data                              |
| OQMD            | Open Quantum Materials Database; DFT-calculated structures and properties |
| JARVIS          | Computational, experimental and machine-learning materials data           |
| NOMAD           | Repository for computational materials science data                       |
| Materials Cloud | Materials simulation data and research workflows                          |

### **C. XRD reference diffraction database**

| Database | Primary purpose                                                | Access |
| -------- | -------------------------------------------------------------- | ------ |
| ICDD PDF | Reference powder diffraction patterns for phase identification | Paid   |

**Important distinction:** ICDD PDF is different from ICSD and COD. It primarily provides reference diffraction data rather than just crystal structure records.

## **3. Understanding the three important databases**

### **3.1 ICSD – Inorganic Crystal Structure Database**

- Specialized database for inorganic crystal structures.
- Contains experimentally determined crystal structures.
- Provides chemical composition, crystal system, space group and lattice parameters.
- Provides crystallographic information that can be retrieved in CIF format.
- Commercial/licensed access.

Official website: [https://icsd.products.fiz-karlsruhe.de/](https://icsd.products.fiz-karlsruhe.de/?utm_source=chatgpt.com)

### **3.2 COD – Crystallography Open Database**

- Open-access crystallographic database.
- Contains experimental and literature-derived crystal structures.
- Supports inorganic, organic and other crystalline materials.
- Provides CIF files.
- Useful for retrieving reference structures without a commercial database subscription.

Official website: [https://www.crystallography.net/cod/](https://www.crystallography.net/cod/?utm_source=chatgpt.com)

### **3.3 Materials Project**

- Open-access materials science database.
- Combines computationally predicted and experimental material structures.
- Uses Density Functional Theory (DFT) for computational materials research.
- Provides crystal structures, CIF files, formation energy, electronic properties and other material properties.
- Can provide calculated XRD patterns.

Official website: [https://materialsproject.org/](https://materialsproject.org/?utm_source=chatgpt.com)

## **4. How are these databases used in XRD analysis?**

Example: Suppose we receive an unknown Platinum (Pt) powder sample.

The workflow could be:

**Step 1: Experimental XRD Data**

Collect diffraction pattern from the unknown sample.

**Step 2: Search Crystal Structure Database**

Search ICSD, COD or Materials Project for Platinum structures.

**Step 3: Retrieve CIF File**

Obtain lattice parameters, space group and atomic coordinates.

**Step 4: Generate Theoretical XRD Pattern**

Calculate diffraction pattern using crystallographic software.

**Step 5: Compare Experimental and Theoretical Patterns**

Compare peak positions, intensities and overall agreement to identify possible phases.

Note: These databases do not all provide the same type of data. For example, ICSD and COD primarily provide crystal structures, while ICDD PDF provides reference diffraction patterns.

## **5. Important crystallographic terminology**

| Term                 | Meaning                                                                                                   |
| -------------------- | --------------------------------------------------------------------------------------------------------- |
| CIF                  | Crystallographic Information File; format for storing crystal structure information                       |
| Crystal structure    | Arrangement of atoms in a crystalline material                                                            |
| Crystal system       | Classification based on unit-cell geometry                                                                |
| Space group          | Mathematical description of crystal symmetry                                                              |
| Lattice parameters   | Unit-cell dimensions and angles                                                                           |
| Atomic coordinates   | Positions of atoms within the unit cell                                                                   |
| DFT                  | Density Functional Theory; computational method for studying electronic structure and material properties |
| Phase identification | Determining which crystalline phases are present in a sample                                              |
| Rietveld refinement  | Refinement of a calculated diffraction profile against experimental diffraction data                      |

## **6. OPTIMADE – Common API standard**

**OPTIMADE = Open Databases Integration for Materials Design.**

It provides a common API specification that allows applications to query different materials databases using a standardized interface.

Examples of databases participating in the OPTIMADE ecosystem:

- COD
- Materials Project
- AFLOW
- OQMD

Official website: [https://www.optimade.org/](https://www.optimade.org/?utm_source=chatgpt.com)

This is particularly interesting for FC Cubic because integrating multiple databases can become easier when they support a common API standard.

## **7. Relevance to FC Cubic – QA perspective**

If FC Cubic integrates ICSD, COD and Materials Project, the following scenarios should be considered.

| Area                | What to validate                                              |
| ------------------- | ------------------------------------------------------------- |
| Search              | Search using chemical formula, elements and supported filters |
| Search results      | Correct structure metadata and unique identifiers             |
| Multiple structures | Different structures for the same chemical formula            |
| CIF download        | Valid file format and complete crystallographic information   |
| CIF compatibility   | Downloaded CIF can be imported into GSAS-II                   |
| Metadata            | Crystal system, space group and lattice parameters            |
| API authentication  | Valid credentials, invalid credentials and expired sessions   |
| Error handling      | API timeout, unavailable database and invalid requests        |
| Data consistency    | Downloaded CIF corresponds to the selected database record    |
| Source tracking     | Database name and original structure ID are preserved         |

### **Important questions to investigate**

1. Can FC Cubic search multiple databases simultaneously?
2. How does it handle duplicate structures returned by different databases?
3. Are all downloaded CIF files compatible with GSAS-II?
4. Does the application distinguish experimental structures from computationally predicted structures?
5. How does it handle unavailable external database services?
6. Does it retain the original database ID and source information?

## **8. Learning priority**

My suggested learning sequence:

## **Priority 1 – Understand deeply**

1. **COD:** Open crystal structure database and CIF retrieval.
2. **ICSD:** Experimentally determined inorganic structures.
3. **Materials Project:** Computational materials and predicted properties.
4. **ICDD PDF:** Reference diffraction patterns and phase identification.

## **Priority 2 – Explore later**

1. AMCSD – Mineral crystal structures.
2. Pauling File – Inorganic materials and phase diagrams.
3. AFLOW, OQMD and JARVIS – Computational materials databases.
4. OPTIMADE – Standardized materials database APIs.

## **9. Key takeaways**

1. ICSD, COD and Materials Project are important crystal structure resources.
2. CIF is a file format, not a database.
3. A crystal structure and an XRD diffraction pattern are two different things.
4. Crystal structures can be used to calculate theoretical XRD patterns.
5. ICDD PDF specializes in reference powder diffraction patterns.
6. Materials Project is particularly useful for computational materials research.
7. OPTIMADE provides a common API standard for accessing participating materials databases.

**My final understanding:**

The purpose of these databases in an XRD analysis pipeline is to provide reference crystallographic information that helps researchers identify, understand and analyse unknown crystalline materials.