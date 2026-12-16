# Paper summary: Centenarians maintain cognition by resisting amyloid-β or decoupling it from tau propagation

**Authors:** Susan K. Rohde, Maruelle C. Luimes, Annemieke J.M. Rozemuller, Marc Hulsman, Sven J. van der Lee, Sietske A.M. Sikkes, Timothy E. Richardson, Jeroen J.M. Hoozemans, Jamie M. Walker, Henne Holstege (corresponding author)
**Source:** medRxiv preprint, posted 21 September 2026 (not yet peer reviewed). doi: 10.64898/2026.09.18.26363376
**Groups:** Amsterdam UMC / VU (100-plus Study, Netherlands Brain Bank), Icahn School of Medicine at Mount Sinai (New York), Roche, VIB / KU Leuven

> Terms marked with an asterisk (*) are explained in the glossary at the end.

---

## 1. One-paragraph summary

The authors looked at 112 brains donated by Dutch centenarians who were cognitively healthy when they joined the 100-plus Study. They measured how much amyloid-β (Aβ*) and phosphorylated tau (p-tau*) there was in nine small regions of the medial temporal lobe (MTL*), the memory area of the brain around the hippocampus*, and linked this to cognitive test scores from roughly nine months before death. Aβ was linked to more p-tau in the regions just outside the hippocampus (the parahippocampal* regions), and that p-tau, not the Aβ itself, was what went with worse cognition. Most centenarians stayed cognitively sharp, and they seem to be protected in one of two ways: 44% simply did not build up much Aβ (resistance*), and 28% did have lots of Aβ but did not get the tau spreading that normally follows (resilience*, or "decoupling" Aβ from tau). The authors suggest both routes could be drug targets: stop Aβ from building up, or stop Aβ from pushing tau to spread.

---

## 2. Background: why this study

- Alzheimer's disease (AD*) affects about 50 million people worldwide. Under the microscope it is defined by two things: Aβ plaques* and neurofibrillary tangles (NFT*) made of p-tau.
- The **amyloid cascade hypothesis***: Aβ builds up first, which triggers tau pathology, then neuron loss, then cognitive decline.
- Some people reach over 100 years old without cognitive decline, even though their brains contain varying amounts of Aβ and p-tau. These people are a natural experiment for finding protective mechanisms.
- The same group previously showed (JAMA Neurology, 2025) that in 95 centenarians, two-thirds had little Aβ in the neocortex* and kept high cognition, while one-third had AD-level Aβ and lower executive function*. Some with high Aβ still did well, and they had less tau spreading (lower Braak stage*).
- Earlier work showed Aβ changes *where* tau goes inside the MTL:
  - In AD (lots of Aβ), tau mainly hits the subiculum* and CA1* of the hippocampus.
  - In PART* (tau in the MTL without much Aβ), tau is relatively concentrated in CA2*, giving a high **CA2/CA1 p-tau ratio**.
  - PART is found in about 20–30% of people over 80 and about 40% of people over 90, and is usually milder for cognition than AD.
- **Question of this paper:** do some centenarians have a different relationship between Aβ and tau, and does that explain why they stay cognitively healthy?

---

## 3. Who and what was studied

- **Centenarians:** 112 brain donors from the 100-plus Study. 71% female. Median age at death 103.3 (range 100.4 to 111.8).
- **Reference groups (younger, with dementia), from the Netherlands Brain Bank (NBB*):**
  - 11 AD cases (median age 84)
  - 7 PART cases with dementia (median age 88). These were hard to find, so cases with Lewy body* or TDP-43* co-pathology were allowed; cases with severe hippocampal sclerosis* were excluded.
- **Cognition:** test battery of 18 (sub)tests; 13 used after removing tests with too much missing data. Missing scores filled in with multiple imputation (MICE*). Scores were z-scored* and averaged into four domains (memory, fluency, executive functioning, attention) plus a global score. MMSE* was also recorded. Last test visit was a median of 9 months before death.
- **Neuropathology:** standard staging with Thal phase* (Aβ spread), Braak stage* (tangle spread) and CERAD* score (neuritic plaques), combined into the ABC score* that gives the ADNC* level, or a PART diagnosis.
  - **Aβ-low** = Thal phase 0–2 (this is the PART group)
  - **Aβ-high** = Thal phase 3 or higher (this is the ADNC group)

---

## 4. Methods in brief (the part closest to digital pathology)

- Right hemisphere fixed in formalin; MTL tissue (including hippocampus) cut into 6 µm sections (FFPE*).
- Immunohistochemistry (IHC*) with two antibodies: **6F/3D** for Aβ and **AT8** for p-tau.
- Slides scanned at 20x (Olympus VS200) and analysed in **QuPath**, an open-source digital pathology program.
- MTL hand-segmented into **nine subregions**:
  - Hippocampal: dentate gyrus (DG*), CA4, CA3, CA2, CA1/subiculum
  - Parahippocampal: presubiculum A and B, entorhinal cortex (EC*), fusiform gyrus (FG*)
- A **pixel classifier** was trained to detect stained Aβ and p-tau. **Burden** = percentage of a subregion's area that is positive.
- **CA2/CA1 ratio** = p-tau burden in CA2 divided by p-tau burden in CA1/subiculum.
- **Statistics (in R):**
  - Wilcoxon rank-sum tests for two groups; Kruskal–Wallis with Dunn's post hoc test for several groups
  - Benjamini–Hochberg FDR* correction
  - Spearman correlations between Aβ and p-tau
  - Robust linear regression (less sensitive to outliers) for pathology vs cognition, adjusted for sex, age at death, years of education, TDP-43 stage and hippocampal sclerosis. Aβ models were adjusted for p-tau in the same region and vice versa, to separate their effects.
  - Because cognitive scores and pathologies are correlated with each other, they estimated the effective number of independent tests (Li & Ji method) before FDR correction.

---

## 5. Results

### 5.1 How the centenarians were classified

- Every centenarian had at least some p-tau (Braak stage I to V, median III). Nobody reached Braak VI.
- 56% Aβ-high (n=63), 44% Aβ-low (n=49).
- Breakdown:

| Group | Share | n |
|---|---|---|
| Aβ-low, definite PART | 9% | 10 |
| Aβ-low, possible PART | 35% | 39 |
| Aβ-high, low ADNC | 10% | 11 |
| Aβ-high, intermediate ADNC | 40% | 45 |
| Aβ-high, high ADNC | 6% | 7 |

- No differences between these groups in age, sex, hippocampal sclerosis or Lewy body stage. TDP-43 tended to be higher in Aβ-high (borderline, p=0.06).

### 5.2 The CA2/CA1 ratio does not separate Aβ-low from Aβ-high in centenarians

- In the reference groups it works well: PART median ratio 3.04 vs AD median 1.15.
- In centenarians it does not: Aβ-low 1.33 vs Aβ-high 1.26 (no significant difference). Still true after removing the 23 people with hippocampal sclerosis.
- Only 43% of Aβ-low centenarians had a "PART-like" high ratio (>1.6), while 33% of Aβ-high centenarians did.
- **Take-home:** in very old brains, a PART-like tau pattern is not limited to people with low Aβ, and not everyone with low Aβ has a PART-like pattern.

### 5.3 Aβ goes with more p-tau outside the hippocampus, not inside it

- Restricted to the 82 centenarians at Braak III–IV (to compare like with like).
- Aβ-high had more p-tau than Aβ-low in the **parahippocampal** regions (presubiculum A and B, EC, FG), but **not** in the hippocampal subregions.
- A similar trend at Braak I–II suggests Aβ acts early on parahippocampal tau.
- Aβ (burden and Thal phase) correlated strongly with parahippocampal p-tau, only weakly with hippocampal p-tau.

### 5.4 Four tau patterns, and half of the Aβ-high group resists AD-type tau

Using two cut-offs that perfectly split the reference PART and AD cases (CA2/CA1 ratio 1.6 and FG p-tau burden 4%), they sorted 107 centenarians into four groups:

| Pattern | Rule | Share |
|---|---|---|
| **Resistant** (neither PART nor AD pattern) | ratio <1.6 and FG <4% | 39% (42) |
| **PART-like** | ratio >1.6 and FG <4% | 29% (31) |
| **AD-like** | ratio <1.6 and FG >4% | 23% (25) |
| **Mixed** | ratio >1.6 and FG >4% | 8% (9) |

- AD-like and Mixed were (almost) only found in Aβ-high centenarians.
- But only **half** of the Aβ-high group had the AD-type high FG tau. The other half were PART-like (n=19) or Resistant (n=12).
- Aβ-high people with AD-like or Mixed patterns tended to have somewhat more Aβ, so the amount of Aβ matters, not only whether it is present.

### 5.5 Tau, not Aβ, tracks with worse cognition

- Aβ-low vs Aβ-high: no significant difference in global cognition (0.06 vs −0.11).
- By tau pattern: PART-like (0.60) and Resistant (0.04) did best; AD-like (−0.48) and Mixed (−0.59) did worse.
- Within Aβ-high only: those with low FG tau beat those with high FG tau on memory, fluency, executive function and global cognition (global 0.37 vs −0.51).
- In the adjusted regression:
  - Aβ (corrected for tau) mostly did **not** predict cognition, apart from weak links for Aβ in CA2.
  - p-tau in the parahippocampal regions (presubiculum A/B, EC, FG) **did** independently predict worse memory, executive function and global cognition.
  - Hippocampal tau (CA2, CA3, CA4, DG) and the CA2/CA1 ratio did not predict cognition.
- **Interpretation:** Aβ is needed for tau to build up in the parahippocampal regions, but it is that tau that harms cognition.

### 5.6 Separating Aβ *spread* from Aβ *amount* shows stages of resilience

Thal phase measures how far Aβ has spread, not how much is there locally. Using FG Aβ burden (cut-off 1.2%) and FG p-tau burden (4%) on 106 centenarians:

| Group | Description | Share | Median global cognition |
|---|---|---|---|
| 1 | Low spread, low Aβ, low tau (PART-like) | 36% | 0.17 |
| 2 | High spread, but low Aβ and low tau | 12% | 0.50 |
| 3 | High spread, high Aβ, but low tau | 16% | 0.22 |
| 4 | High spread, high Aβ, high tau (AD-like) | 29% | −0.54 |

The authors read this as three successive steps of protection along the amyloid cascade: (1) resist Aβ spreading at all; (2) Aβ spreads but does not build up locally; (3) Aβ builds up but tau does not follow. Group 4 is where protection fails and cognition drops.

---

## 6. Discussion points from the authors

- **Possible genetic basis:**
  - The APOE ε2* variant is enriched in centenarians and linked to resisting Aβ.
  - A TMEM106B* haplotype* enriched in centenarians seems to protect specifically against tau build-up (Salazar et al., submitted).
  - Similar pattern in rare protected carriers of PSEN1* mutations who also have APOE3 Christchurch* or RELN-COLBOS* variants: lots of Aβ but unusually little tau.
- **Molecular clues (relevant to proteomics):** proteomics of the middle temporal gyrus in some of these centenarians (Hulsman et al., submitted) found low MTBR-tau* in all of them, even with lots of Aβ, plus preserved proteostasis*, metabolic adaptation, lower ApoE protein and maintained lipid β-oxidation*. Other work points to changes in microglia* state and to the balance between excitatory and inhibitory neurons.
- **Aβ vs tau and cognition:** their earlier finding that neocortical Aβ predicts lower cognition may partly run through tau spreading from the MTL into the neocortex via the FG. Few centenarians had neocortical tau (only 8 of 112 at Braak V), so this cannot be fully tested here.
- **Aβ spread before Aβ amount:** the 12% with wide spread but low local Aβ suggests spreading comes first. If they had lived longer, Aβ might have crossed a threshold that triggers tau.
- **Tau may be partly benign at extreme age:** everyone had some tau, but the biggest group (39%) had a "Resistant" pattern unlike either PART or AD, similar to a famous 115-year-old Dutch woman with sharp cognition. Some age-related tau may be harmless.
- **PART and AD can coexist:** one-third of Aβ-high centenarians had a PART-like ratio. This challenges diagnostic frameworks that treat PART and ADNC as mutually exclusive, and supports proposed revisions to the PART criteria.
- **Amyloid cascade needs refining:** Aβ alone is not enough to drive tau; it depends on individual susceptibility.

### Limitations the authors mention

- Small reference cohorts (11 AD, 7 PART); larger studies needed.
- Only total Aβ and p-tau measured (6F/3D and AT8 antibodies); future work should look at specific forms (Aβ40, Aβ42, pyroglutamate Aβ, 3R/4R tau*), aggregation states and tangle maturity.
- Co-pathologies (TDP-43, Lewy bodies) need more study.
- Cross-sectional (one time point at death), so cause and effect cannot be proven.

---

## 7. My notes and questions

*(Space for us to fill in together.)*

- Two framings appear in the paper: **two** mechanisms in the abstract (44% resist Aβ, 28% resist tau) and **three** stages in Figure 8 (36% / 12% / 16%). The 28% in the abstract equals the 12% + 16% of Figure 8. Worth keeping straight.
- Small inconsistencies to check in the preprint: Figure 6C says 61 Aβ-high centenarians but the groups add to 62 (31 + 31); the AD row of Table 1 lists seven Braak values for six stages.
- Link to my PhD (plasma proteomics over time): could plasma proteins tell apart the "resist Aβ" and "resist tau" groups while people are still alive?
- Link to the digital neuropathology project: the pipeline here is QuPath plus a pixel classifier on manually segmented subregions. What could ML improve (automatic segmentation, tangle vs neurite distinction, tangle maturity)?
-

---

## 8. Glossary

**Anatomy**

- **Brain regions in general**
  - **MTL (medial temporal lobe):** the inner part of the temporal lobe, important for memory. Contains the hippocampus and surrounding cortex. One of the first areas hit by tau.
  - **Hippocampus:** seahorse-shaped structure in the MTL, essential for forming new memories. Divided into subfields (DG, CA4, CA3, CA2, CA1, subiculum).
  - **Parahippocampal regions:** the cortex next to the hippocampus. In this paper: presubiculum A and B, entorhinal cortex and fusiform gyrus.
  - **Neocortex:** the outer, evolutionarily newest layer of the brain, responsible for higher thinking. Tau reaching here (Braak V–VI) usually means dementia.
- **Hippocampal subfields**
  - **DG (dentate gyrus):** input part of the hippocampus.
  - **CA (cornu ammonis), CA1–CA4:** "Ammon's horn", the main hippocampal subfields, numbered along the structure. CA1 is the classic AD-vulnerable area; CA2 is preferentially hit in PART.
  - **Subiculum:** output region of the hippocampus, next to CA1 (measured together with CA1 here).
  - **Presubiculum:** region just beyond the subiculum; split into parts A and B in this paper.
- **Parahippocampal areas**
  - **EC (entorhinal cortex):** gateway between hippocampus and neocortex; the first place tangles appear (Braak I–II).
  - **FG (fusiform gyrus):** cortex next to the MTL; tau here marks the step from the MTL toward the neocortex. FG tau above 4% was used as the "AD-like" marker.

**Proteins and pathology**

- **Aβ (amyloid-beta):** a protein fragment that clumps together outside neurons to form plaques. Aβ40 and Aβ42 are versions of different lengths; Aβ42 is more prone to clump. AβN3pE (pyroglutamate Aβ) and AβpSer8 are chemically modified forms.
- **Plaques / neuritic plaques (NP):** clumps of Aβ in brain tissue. Neuritic plaques are surrounded by damaged nerve fibres and are more closely linked to AD.
- **Tau:** a protein that normally stabilises the internal scaffolding (microtubules) of neurons.
- **p-tau (hyperphosphorylated tau):** tau with too many phosphate groups attached; it detaches from microtubules and clumps inside neurons.
- **NFT (neurofibrillary tangles):** clumps of p-tau inside neurons; a hallmark of AD and PART.
- **3R / 4R tau:** two families of tau versions (isoforms) with three or four "repeat" segments; different diseases accumulate different mixes.
- **MTBR-tau (microtubule-binding region tau):** the part of tau that forms the core of tangles; measured by mass spectrometry as a tangle marker.
- **TDP-43 (transactive response DNA binding protein 43):** a different protein that can also clump in old brains (the condition is called LATE). A common co-pathology.
- **Lewy bodies (LB):** clumps of the protein alpha-synuclein, seen in Parkinson's disease and Lewy body dementia.
- **Hippocampal sclerosis (HS):** severe loss of neurons and scarring in the hippocampus, especially CA1. Can make CA1 tau look lower because neurons are gone.
- **Co-pathology:** having more than one type of brain pathology at once, very common in old age.
- **Microglia:** the brain's immune cells; they react to plaques and may influence whether tau spreads.
- **Proteostasis:** the cell's system for keeping proteins correctly made, folded and cleared.
- **Lipid β-oxidation:** the process cells use to burn fats for energy.

**Diseases, diagnoses and staging**

- **AD (Alzheimer's disease):** the most common cause of dementia; defined by Aβ plaques plus tau tangles.
- **ADNC (Alzheimer's disease neuropathologic change):** the formal pathology rating (not / low / intermediate / high) of how much AD-type change is in the brain, regardless of symptoms.
- **PART (primary age-related tauopathy):** tau tangles mostly in the MTL with little or no Aβ. "Definite" = no Aβ (Thal 0); "possible" = a little Aβ (Thal 1–2). Common in very old people.
- **Thal phase (0–5):** how far Aβ plaques have spread through the brain. 0 = none, 5 = reaches the cerebellum. Here, Thal 3 or higher = Aβ-high.
- **Braak NFT stage (0–VI):** how far tau tangles have spread. I–II = entorhinal region; III–IV = limbic areas including the hippocampus; V–VI = neocortex.
- **CERAD score (0–3):** density of neuritic plaques in the neocortex (absent, sparse, moderate, frequent). CERAD = Consortium to Establish a Registry for Alzheimer's Disease.
- **ABC score:** combines Thal (A), Braak (B) and CERAD (C) into the ADNC level.
- **Tangle-only dementia:** dementia where tangles are present but plaques are absent; closely related to PART.
- **Amyloid cascade hypothesis:** the idea that Aβ build-up is the starting trigger that leads to tau tangles, neuron loss and dementia.
- **Resistance vs resilience:** *resistance* = not developing the pathology in the first place (here, not accumulating Aβ). *Resilience* = having the pathology but avoiding its harmful consequences (here, having Aβ but not the tau spread or cognitive decline).

**Genes**

- **APOE (apolipoprotein E):** gene for a fat-transport protein; the biggest common genetic factor in AD. ε4 raises risk, ε2 lowers it, ε3 is the common neutral version.
- **APOE3 Christchurch:** a rare mutation in the ε3 version, found in a woman who carried an early-onset AD mutation but was protected from tau and dementia for decades.
- **PSEN1 (presenilin 1):** gene where certain mutations cause early-onset, inherited (autosomal dominant) AD.
- **RELN-COLBOS:** a rare protective variant in the reelin gene, found in a man protected from inherited early-onset AD.
- **TMEM106B:** a gene linked to brain ageing and several neurodegenerative diseases.
- **Haplotype:** a set of genetic variants that are inherited together on one chromosome.
- **Autosomal dominant:** inherited such that one copy of the mutated gene is enough to cause the disease.

**Methods and tissue**

- **NBB (Netherlands Brain Bank):** the Amsterdam institute that collects and stores donated brains for research.
- **FFPE (formalin-fixed paraffin-embedded):** standard way to preserve tissue: fix in formalin, embed in wax, then cut thin slices.
- **IHC (immunohistochemistry):** staining tissue with antibodies that stick to a specific protein, so it becomes visible under the microscope.
- **6F/3D and AT8:** the antibodies used. 6F/3D binds Aβ; AT8 binds tau phosphorylated at specific sites (the standard for p-tau staining).
- **QuPath:** free, open-source software for analysing scanned pathology slides.
- **Pixel classifier:** a model that labels each pixel of an image (here, stained vs not stained).
- **Burden (%):** the percentage of a region's area that is positive for the stain.
- **Ante-mortem / post-mortem:** before death / after death.

**Cognition and statistics**

- **MMSE (Mini-Mental State Examination):** a short, widely used 30-point screening test of overall cognition.
- **Executive functioning:** planning, switching between tasks, problem solving and self-control.
- **Fluency:** how many words you can produce in a category within a time limit.
- **z-score:** a score expressed as standard deviations from the group average (0 = average, positive = better, negative = worse).
- **MICE (multiple imputation by chained equations):** a statistical method for filling in missing data several times to account for uncertainty.
- **IQR (interquartile range):** the range of the middle 50% of values.
- **FDR (false discovery rate):** correction for doing many statistical tests at once (here, the Benjamini–Hochberg method).
- **Effective number of tests (Mₑff, Li & Ji method):** an estimate of how many truly independent tests were done when outcomes are correlated, used to make the multiple-testing correction less harsh.
