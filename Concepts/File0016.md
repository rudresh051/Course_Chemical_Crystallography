## DICVOL and TREOR90

**DICVOL14 and TREOR90 even when we already have GSAS-II and FullProf is that they provide specialized algorithms for indexing powder diffraction patterns.**

Although all four tools are used in X-ray diffraction (XRD) analysis, they do not perform exactly the same job.

Think of them as different tools in an XRD workflow rather than four competing software packages.

## **1. What problem does each tool solve?**

[Protein refinement with GSAS-II | Advances in X-Ray Analysis | Cambridge Core](https://images.openai.com/static-rsc-4/i0epYdw90fvqiJvccZUq69OfAjxfBmpDiKfibI9CHmVvbGYfCgOgmovziiGToI7VgBaddH9BaW8NTtleKsiicAJ-2Ac0zVtMp6WdkkScJ0zgqHDs3nnUvAWR3uxjNFD5B-snKk86NOewHMuyG4-7ujnx9d9DrdfuGCA3zbtI3gU?purpose=inline)

**GSAS-II**

A comprehensive crystallographic analysis package. It supports peak analysis, indexing, structure solution and Rietveld refinement.

Includes indexing

[Refinement - FullProf](https://images.openai.com/static-rsc-4/PzwwmUMTP-ACMowH6rgR-5BVun3oiTRA_J5IgX-PHlYEwIOcdjPJbbLfQQH9VllD4ezKSc7solfvFtf_5Z3CvLgpCHOr3fdN5OyIOfVAlQNYMqB-HeCXyjcAeR6RzU4M1xtR2qfocp-RKtTBa8tWYC6uWcu3GYIQr5XjLZwt4MI?purpose=inline)

**FullProf**

Primarily used for profile matching and structural refinement, including Rietveld refinement, Le Bail and Pawley methods.

Primarily refinement

[PreDICT: a graphical user interface to the DICVOL14 indexing software program for powder diffraction data | Powder Diffraction | Cambridge Core](https://images.openai.com/static-rsc-4/zs_OAgDzebX3yIIxCWCupnkDMmaNeoEOM0MSN_wSUibBODNH2r9mibGteSPIUmDLZ_miah7vmjhwLrZirqgM-HcQHYa6j1SNBq6xK6j42u0Su1MM52-e3_c1oqHh7gWlysFPh8zRnqwqeBoXcVjR_orbTavs8gs1BhRcKGnJrmc?purpose=inline)

**DICVOL14**

A dedicated powder diffraction indexing program. It searches for possible unit-cell parameters that explain observed diffraction peaks.

Dedicated indexing

[indexing lattice parameters space group determination Indexing powder](https://images.openai.com/static-rsc-4/TfLLz2yFh5C9HTheFhzxqgPfpmWBBQr7svxH5k6HPNyG4cxLpRaco9bOppgcd_8i_e3domkK7kVrDmwkO1nEcYg65h1WzTA3XgpsvKTiUo1Nvsgb-JYudEmIxmClvW9eO36_9zD9-CzkO6zWgio3yZ2QWZTlJdy8zpU6EfB7xTc?purpose=inline)

**TREOR90**

Another dedicated indexing program that searches for possible unit cells using its own indexing approach.

Dedicated indexing

## **2. Why do we need multiple indexing engines?**

This is the most important point.

**DICVOL14 and TREOR90 use different mathematical search strategies.** Therefore, the same diffraction peak data can produce a solution in one engine but fail in another.

| Parameter             | DICVOL14                                                     | TREOR90                                     |
| --------------------- | ------------------------------------------------------------ | ------------------------------------------- |
| Indexing approach     | Dichotomy/search algorithm                                   | Trial-and-error / index heuristics          |
| Main search strategy  | Searches possible unit-cell parameter ranges                 | Tests possible Miller-index assignments     |
| Peak positions        | Uses measured diffraction data and uncertainties             | Uses experimental d-spacing values          |
| Crystal systems       | Triclinic to cubic                                           | Triclinic to cubic                          |
| Special consideration | Zero-point correction, unindexed peaks, cell-centering tests | Basis-line selection and index permutations |

For example:

- TREOR90 may find a plausible unit cell for your LiF dataset.
- DICVOL14 may fail to find a solution with the same input peaks and settings.
- GSAS-II may independently find another possible solution.

This does not automatically mean one engine is defective. Indexing is a difficult mathematical problem, and different algorithms have different search strategies and sensitivities. The IUCr crystallography reference discusses the reasons for using multiple indexing programs.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://onlinelibrary.wiley.com\&sz=32)

Wiley Online Library+2



## **3. Where does FullProf fit into this workflow?**

Think about the overall XRD analysis process:

**1. XRD experimental data**

Observed 2θ peaks and intensities

**2. Peak detection and extraction**

Identify peak positions and calculate d-spacing

**3. Peak Indexing**

**DICVOL14**

**TREOR90**

**GSAS-II**

Find possible unit-cell parameters, crystal system and hkl assignments.

**4. Candidate phase / structure analysis**

Evaluate possible crystal structures and phases

**5. FullProf / GSAS-II refinement**

Le Bail, Pawley and Rietveld refinement; evaluate calculated versus observed patterns.

Note: This is a conceptual workflow, not a mandatory sequence. GSAS-II itself supports both autoindexing and refinement. FullProf also has indexing-related capabilities in its broader suite, but its major role is refinement.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://advancedphotonsource.github.io\&sz=32)

advancedphotonsource.github.io+1



## **4. Why is this important for your FC Cubic application?**

Your application integrates three indexing engines, so you should validate them independently.

For QA, consider these scenarios:

| Scenario                               | Expected validation                                                     |
| -------------------------------------- | ----------------------------------------------------------------------- |
| Same dataset with all three engines    | Compare whether they find valid indexing solutions                      |
| TREOR90 succeeds, DICVOL14 fails       | Verify failure is handled correctly without affecting other engines     |
| GSAS-II produces a solution            | Verify unit-cell parameters and hkl assignments are displayed correctly |
| Two engines produce different cells    | Verify both results are retained and presented accurately               |
| Multiple candidate cells are generated | Verify ranking, figures of merit and candidate selection                |
| No engine finds a solution             | Verify meaningful failure messages and recovery options                 |

**One important scientific distinction:** An indexing solution is not necessarily a confirmed phase identification. A candidate unit cell still needs scientific evaluation and potentially refinement.

## **5. My recommendation: Why keep all three?**

I would retain all three engines in FC Cubic because:

1. **Algorithm diversity:** Different search strategies can solve different datasets.
2. **Cross-validation:** Results from independent indexing approaches can be compared.
3. **Difficult datasets:** One algorithm may struggle with overlapping peaks, impurities, measurement errors or lower-symmetry cells while another may find a candidate.
4. **Scientific confidence:** Agreement between independent methods provides supporting evidence, although it does not prove the solution is correct.

The IUCr reference specifically discusses the practical value of using multiple indexing programs.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://academic.oup.com\&sz=32)

Oxford Academic+1



**One thing I want you to remember as a QA engineer:**

Do not test DICVOL14 and TREOR90 merely to verify that the execution completes.

Test whether they produce scientifically plausible indexing results, whether the application handles unsuccessful indexing correctly, and whether the results are passed correctly into the Create Phase workflow.

For reference:

- [IUCr – Powder diffraction indexing methods](https://onlinelibrary.wiley.com/iucr/itc/Ha/ch3o4v0001/sec3o4o4/?utm_source=chatgpt.com)
- [GSAS-II autoindexing documentation](https://advancedphotonsource.github.io/GSAS-II-tutorials/docs/GSASII-help.pdf?utm_source=chatgpt.com#page=92)
- [DICVOL14 technical description](https://onlinelibrary.wiley.com/iucr/itc/Ha/ch3o4v0001/sec3o4o4o2o2/?utm_source=chatgpt.com)

This distinction will help you separate **functional validation from scientific validation** in your FC Cubic test cases.