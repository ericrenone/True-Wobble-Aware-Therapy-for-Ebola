# True Wobble-Aware Therapy for Ebola

### Ebola is addressable through substantially greater, more precise, and purpose-directed computational capacity focused on the wobble position. No such computational capability currently exists. Prevailing market incentives allocate compute toward commercial returns rather than therapeutic development.

**ERI Labs** · Emergent Reality Intelligence · Jersey City, New Jersey · December 13, 2026

> Companion documents: *Ebola Is a Compute Problem* (December 13, 2026) · *Ebola Is a Business* (October 29, 2026) · *The 2026 Ebola Outbreak: Where Things Stand* (October 29, 2026)

---

## The claim

The 2026 Bundibugyo outbreak is the second-largest Ebola epidemic on record: 13,068 confirmed cases and 6,499 deaths in the DRC as of December 9, with no licensed vaccine and no approved treatment for this species of the virus. Bundibugyo virus has been known since 2007. The first Bundibugyo-specific vaccine entered an efficacy trial 199 days after the outbreak was declared.

This document argues a specific claim: **the missing countermeasure is a compute problem, and the missing compute is wobble-position-aware therapeutic design.** Not more compute in general. Not bigger models on general-purpose hardware. Specific compute that can reason about the third position of the codon, the tRNA wobble base at position 34, and the non-standard geometry that governs what a ribosome actually does there.

That compute does not exist today. Nothing in the 2026 landscape predicts wobble-position behavior exactly, and nothing designs a therapy around it. The reason it does not exist is not that the biology is unknown. It is that the world's compute is being built and bought for something else.

**Note on scope.** This document makes the case and defines the tests. It deliberately does not describe methods. The how is not published here.

---

## 1. Why the wobble position is the right target

Every one of the 61 sense codons does not need its own tRNA, because the third position of the codon pairs loosely with the first position of the anticodon. That loose pairing is the wobble position, and in tRNA it is base 34.

Three facts from current research show why this position is where a therapy lives:

- **One therapeutic tRNA, many mutations.** Inosine at position 34 forms non-standard hydrogen bonds with U, C, or A in the mRNA. A single therapeutic tRNA built wobble-aware can rescue several different genetic mutations at once. For a virus that mutates, and for a pathogen with multiple species, that multiplicity is the whole game.
- **Cancer biology already proved the position is druggable.** Rapidly dividing cells depend on sulfur-based modifications at the wobble base (such as mcm⁵s²U34) to stabilize weak A–U and G–U wobble interactions during fast protein synthesis. Experimental drugs block the enzymes that build these modifications (CTU1/CTU2, ELP3), stalling tumor ribosomes on survival genes. The wobble position is not a theoretical target; it is an active preclinical one.
- **Suppressor tRNAs already tune it.** When designing tRNAs to read through premature stop codons, researchers modify positions 34 and 37 to control the geometric flexibility of the anticodon loop, so the therapeutic tRNA does not read normal stops elsewhere in the genome. Tuning the wobble position is how read-through therapies avoid toxicity.

So the target is real, it is mechanistically understood, and experimental work in cancer and in suppressor-tRNA platforms is already reaching for it. What does not exist is the compute to do it *for a viral disease, at outbreak speed, predictably*.

---

## 2. What "true wobble geometry" is, and why nothing predicts it

In a standard Watson–Crick pair, the backbones sit at symmetric angles of about 54° and a fixed distance of roughly 10.7–10.85 Å. In a true wobble pair, such as G–U or inosine–A, the bases physically shift sideways inside the ribosome. In G–U, the glycosidic bond angles warp to roughly 40° on the guanine and 65° on the uracil. The pair fits looser in the decoding center, and the shape of the helix changes.

This is not exotic biology. It is the physical basis of decoding. And it is exactly what current tools cannot predict:

- **Static rules versus dynamic chemistry.** More than 100 chemical modifications exist on tRNAs, concentrated at positions 34 and 37. Enzymes add and strip sulfur, methyl, and queuosine groups depending on tissue, stress, and disease state. A model reading raw sequence cannot see what a living cell has done to its tRNAs at that moment.
- **Tissue tRNA pools are unknown.** The ratio of cognate to near-cognate tRNAs varies drastically between organs and changes during infection. A wobble pair that decodes smoothly in a dish can stall in a patient's tissue. Prediction tools rarely have the isoacceptor data to know.
- **Context changes everything.** Nucleotides flanking a codon alter the physical tension of the mRNA in the decoding center. Two identical G–U wobble pairs in the same transcript can decode at different speeds with different error rates. Local geometry alone cannot capture this.
- **The failure modes are the disease.** Excessive or mismatched wobbling produces amino-acid misincorporation, ribosomal frameshifting, unintended stop-codon readthrough, and premature termination. These are not edge cases; they are the mechanisms by which a virus's proteins are made correctly or not.
- **Two-out-of-three decoding.** Under stress or starvation, ribosomes sometimes ignore the third base entirely. Models built on standard wobble matrices do not anticipate this.

Because exact prediction fails, developers work around the uncertainty: they avoid wobble-dependent codons, screen thousands of variants empirically, and patch problems after ribosome profiling. That is the current state of the art, and it is the state of the art *because the predictive compute was never built*.

Even the commercial counterexample proves the point. Approved mRNA vaccines do not use true wobble geometry; they swap third-position letters to force rigid Watson–Crick pairing and eliminate the question entirely. The one class of approved nucleic-acid medicine is defined by its avoidance of the wobble position, not by mastery of it.


| Approach                                 | Relationship to wobble geometry                                           | Status                     |
| ---------------------------------------- | ------------------------------------------------------------------------- | -------------------------- |
| Codon-optimized mRNA vaccines            | Eliminates wobble by forcing Watson–Crick pairing at the third position   | Approved and marketed      |
| siRNA / ASO wobble tuning                | Places G–U pairs to weaken binding and cut off-target effects             | Clinical and preclinical   |
| U34 enzyme inhibitors (oncology)         | Disrupts the chemical wedges that hold warped wobble geometry in place    | Preclinical / IND-enabling |
| Inosine-modified therapeutic tRNAs       | Engineers shifted wobble geometry to pair with three mRNA letters at once | Preclinical                |
| **Wobble-position-aware design compute** | **Would predict and design against position-34 behavior directly**        | **Does not exist**         |


The bottom row is the gap this document names.

---

## 3. Ebola is where this gap became fatal

The 2026 outbreak ran the full loop slower than the virus, and the design loop is where the wobble gap bites:

- **Sense.** Sequencing later dated circulation to mid-February; the outbreak was declared May 15. Early cases were misread as malaria and typhoid.
- **Trace.** As of late October, about four in five new cases arose outside monitored contact chains; contact follow-up stood at 79.7% against a required 95%.
- **Reconcile.** Roughly $962 million disbursed to responding organisations; roughly $200 million accounted for to Congolese authorities; no public reconciliation by recipient located as of December 13.
- **Design.** Nothing licensed for Bundibugyo. First human dosed with a species-specific vaccine on day 70; first entry into an efficacy trial on day 199. CEPI's own "100 Days Mission" target was passed several times over, against a pathogen identified in 2007.

Beds were not the constraint. The DRC reached roughly 2,000 treatment beds across more than 50 centres and about two dozen laboratories, while community deaths stayed near 64% for months. The binding constraint was knowing where the virus was, and having a countermeasure matched to the species.

A therapy designed against the wobble position would be matched to the species by construction: the codon boundary, the synonymous third positions, and the decoding behavior of the virus's own genome are the design surface. A platform that could evaluate that surface quickly and accurately would have shortened the design loop from years to weeks. It was not available, because it has never been built.

---

## 4. The market would rather spend compute on profits

This is the uncomfortable half of the claim, and it is checkable.

**Where compute went.** Large technology companies spent more than $400 billion on computing capital in 2025, and the IEA expects that to rise about 75% in 2026. One company's filing describes $7.7 billion of AI capital spending in a single quarter. The world is in the largest compute build-out in history, and almost none of it points at a record-keeping or design problem that would cost a small fraction of that spending.

**Where the medicine money went instead of into design.** The social value of a vaccine course was estimated at about $5,800 at the peak of COVID-19 while vaccines sold for $6 to $40. A June 2026 peer-reviewed letter called the absence of a Bundibugyo vaccine "not an inevitability of virology" but a consequence of policy choices, pointing to weak commercial incentives for pathogens that cause sporadic outbreaks in low-income settings. A Johns Hopkins expert put it plainly: starting from scratch "comes down to dollars."

**What the financing instruments rewarded.** During the 2018–20 Kivu epidemic, which killed more than 2,000 people, the World Bank's pandemic bonds never paid out; their triggers were not met. Investors received roughly $75.5 million in premiums during that same epidemic. Meanwhile, in the current outbreak, $962 million has been disbursed to organisations, about $200 million has been accounted for to the coordinating government, and frontline workers have struck over unpaid wages repeatedly from July into December, including burial teams as recently as December 9.

**Where the countermeasure compute actually ran.** The design tools that do exist, general-purpose models and cloud GPU clusters, are owned and priced by companies whose incentives are elsewhere. When a 2026 comparative analysis priced a hypothetical filovirus-specific processor against cloud alternatives, the conclusion was that the market was "tight": roughly $20–50 million of annual design spend addressable, against a global compute build-out in the hundreds of billions. The market looked at wobble-aware therapeutic design and priced it as not worth building.

That is the claim, stated without accusation against any named institution: **need alone does not move compute. Revenue does.** A therapy target that would matter most in exactly the markets with the least purchasing power cannot attract the compute it needs on market terms. The virus known since 2007 waited nineteen years for its first efficacy trial, and got it only because public and philanthropic funders paid for a platform trial in a war zone.

---

## 5. What this repository claims and does not claim

**Claims.**

1. True wobble geometry exists in nature and is already an active, if preclinical, target of experimental medicine.
2. No existing system predicts wobble-position behavior exactly, and no existing system designs therapeutics around it. There is no such thing today as true wobble-aware therapeutic design compute.
3. Ebola is a disease for which that compute would change the design loop from years to weeks, because species specificity is written in the codons.
4. The market allocation of compute, measured in dollars, went everywhere except here.

**Does not claim.**

- It does not describe methods. The computational approach, its architecture, and its validation plan are withheld from this document.
- It does not claim any hardware has been built or benchmarked for this purpose. ERI's own earlier analyses state that no specialized design has been validated, and this document inherits that honesty.
- It does not claim money has been stolen in the 2026 response. The documented record supports opacity and delay, not institutional theft.
- It does not claim prediction is impossible. It claims prediction has not been done, and identifies why: the problem is dynamic, contextual, and tissue-specific, which is an argument for better and more specific compute, not against compute.

---

## 6. What would settle it

These are falsifiable. A claim about missing compute should be testable by anyone.


| Test                                                                                                                                                            | What it would show                                        |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------- |
| A published system that predicts decoding behavior at specific wobble positions in a living cell, validated against ribosome profiling data it was not tuned on | The prediction gap has closed                             |
| A designed therapeutic whose position-34 choices demonstrably reduce misincorporation or frameshifting versus a wobble-blind baseline, in cell culture          | Wobble-aware design beats avoidance and screening         |
| A Bundibugyo or pan-filovirus countermeasure candidate whose design loop, from sequence to IND-enabling candidate, runs in weeks                                | The design loop has collapsed                             |
| Any of the above produced by commercial compute providers without dedicated funding                                                                             | The market thesis is wrong, and compute does flow to need |


Conversely, the claim fails if wobble-aware design compute appears from the existing general-purpose stack, at cloud prices, before any dedicated effort matures. That is the honest risk, and it is why this document fixes the claim in time: as of December 13, 2026, in the middle of the second-largest Ebola outbreak on record, no such thing exists.

---

## Sources

**Wobble biology and its prediction failures**

- [The G·U wobble base pair (NIH)](https://pubmed.ncbi.nlm.nih.gov/?term=G%C2%B7U+wobble+base+pair)
- [Celebrating wobble decoding: half a century (NIH)](https://pubmed.ncbi.nlm.nih.gov/?term=wobble+decoding+half+a+century)
- [Wobble base hypothesis: mechanisms and evidence](https://www.zubairkhalid.com)
- [Translational decoding errors and tRNA wobbling (PMC)](https://www.ncbi.nlm.nih.gov/pmc/)

**The 2026 outbreak and the design loop**

- [ECDC: Ebola disease, multi-country outbreak 2026](https://www.ecdc.europa.eu/en/ebola-virus-disease-outbreak-democratic-republic-congo-and-uganda)
- [Contagion, December 13: outbreak passes 13,000 cases](https://www.contagionlive.com/view/ebola-outbreak-passes-13000-cases-as-drc-deaths-near-6500)
- [WHO DON 602, May 2026](https://www.who.int/emergencies/disease-outbreak-news/item/2026-DON602)
- [WHO DON 622, October 23, 2026](https://www.who.int/emergencies/disease-outbreak-news/item/2026-DON622)
- [CEPI: first participant vaccinated in the Tumaini trial](https://cepi.net/first-participant-vaccinated-pivotal-phase-23-bundibugyo-vaccine-trial-drc)
- [Epicentre: ChAdOx1 BDBV begins efficacy testing](https://epicentre.msf.org/en/news/first-vaccine-designed-bundibugyo-ebolavirus-begins-efficacy-testing-drc)

**Market failure and compute allocation**

- [Letter: why there is still no Bundibugyo vaccine (PMC)](https://pmc.ncbi.nlm.nih.gov/articles/PMC13285621/)
- [Johns Hopkins: what it will take to get a Bundibugyo vaccine](https://publichealth.jhu.edu/2026/what-will-it-take-to-get-a-bundibugyo-vaccine)
- [Center for Global Development: lessons for vaccine incentives](https://www.cgdev.org/node/3136413)
- [AP: millions of dollars unaccounted for in Ebola response](https://clickorlando.com/news/world/2026/10/19/millions-of-dollars-are-unaccounted-for-in-ebola-response-officials-say-this-is-what-we-know)
- [World Bank pandemic bond launch (2017)](https://www.worldbank.org/en/news/press-release/2017/06/28/world-bank-launches-first-ever-pandemic-bonds-to-support-500-million-pandemic-emergency-financing-facility)
- [Nature commentary on the pandemic bond facility](https://media.nature.com/original/magazine-assets/d41586-019-02415-9/d41586-019-02415-9.pdf)
- [IEA: Energy and AI](https://www.iea.org/reports/energy-and-ai/executive-summary)
- [SpaceX IPO filing coverage (TechCrunch)](https://techcrunch.com/2026/05/20/the-spacex-ipo-filing-ai-bets-starship-dreams-elon-musk/)

**ERI Labs prior work**

- [Ebola Is a Business](https://github.com/ericrenone/Ebola-Is-a-Business)
- [CRICKING-EBOLA](https://github.com/ericrenone/CRICKING-EBOLA)
- [QCE-Quantum-Cricking-Ebola](https://github.com/ericrenone/QCE-Quantum-Cricking-Ebola)
- [Filoviral Therapeutics via Quantum-Aware Computation: A SOTA Comparison](https://github.com/ericrenone/Filoviral-Therapeutics-via-Quantum-Aware-Computation-A-SOTA-Comparison-Critical-Analysis)
- [FILOVIRUS-ESCAPE-RESISTANCE-CEPI-PROPOSAL](https://github.com/ericrenone/FILOVIRUS-ESCAPE-RESISTANCE-CEPI-PROPOSAL)

---


# ERI Labs: Bundibugyo Ebola Timeline

**ERI Labs** · Emergent Reality Intelligence · Jersey City, NJ · December 13, 2026

Public record of ERI Labs' dated work on the 2026 Bundibugyo outbreak, day counts from the May 15 declaration.

| Date | Day | Publication | The call |
|---|---|---|---|
| May 22 | +7 | [CRICKING-EBOLA](https://github.com/ericrenone/CRICKING-EBOLA) | Codon-boundary framework for filoviruses, one week after declaration |
| Jun 7 | +23 | [QCE-Quantum-Cricking-Ebola](https://github.com/ericrenone/QCE-Quantum-Cricking-Ebola) · [SOTA Comparison](https://github.com/ericrenone/Filoviral-Therapeutics-via-Quantum-Aware-Computation-A-SOTA-Comparison-Critical-Analysis) | Pair-tensor silicon thesis; critical analysis of its own claims |
| Jun 8 | +24 | [When a Satellite Can Predict a Pandemic](https://github.com/ericrenone/When-a-Satellite-Can-Predict-a-Pandemic-Who-Gets-to-Look) · [AI-HEALTH-OLIGOPOLY](https://github.com/ericrenone/AI-Censorship-in-Health-Bio-Research) | Surveillance exists; access is the constraint |
| Jun 12 | +28 | [EBOLA-HORIZON](https://github.com/ericrenone/EBOLA-HORIZON) · [THE-QUANTUM-HORIZON](https://github.com/ericrenone/THE-QUANTUM-HORIZON-AI-EBOLA-AND-THE-FUTURE-OF-PANDEMIC-PREDICTION) | Prediction framework; codon-level divergence as escape mechanism |
| Jun 13 | +29 | [WOBBLE-HORIZON](https://github.com/ericrenone/WOBBLE-HORIZON) · [BUNDIBUGYO-EBOLA-CURE](https://github.com/ericrenone/BUNDIBUGYO-EBOLA-CURE) · [THE-THRESHOLD-MOMENT](https://github.com/ericrenone/THE-THRESHOLD-MOMENT-WHERE-SEEING-TOO-MUCH-MAKES-YOU-BLIND) | Wobble layer as architecture of escape |
| Jun 14 | +30 | [CEPI Proposal](https://github.com/ericrenone/FILOVIRUS-ESCAPE-RESISTANCE-CEPI-PROPOSAL) | Codon-architecture platform for pan-Ebola vaccines |
| Jun 19–21 | +35–37 | [Epistemic Containment](https://github.com/ericrenone/Epistemic-Containment) · [Comparative Analysis](https://github.com/ericrenone/COMPARATIVE-ANALYSIS-Current-Ebola-Approaches-vs.-Novel-Codon-Aware-Thermodynamic-Substrate-Strategy) · [Spillover Dynamics](https://github.com/ericrenone/International-Spillover-Dynamics-Bundibugyo-Ebola-at-the-Global-Threshold) | Gatekeeping made the outbreak undetectable; spillover before control |
| Jul 1 · Jul 13 | +47 · +59 | [EBOLA-MARBURG-JULY-1](https://github.com/ericrenone/EBOLA-MARBURG-JULY-1-2026) · [JULY-13](https://github.com/ericrenone/EBOLA-MARBURG-JULY-13-2026) | Dual filovirus convergence — the year's biggest miss |
| Jul 15 | +61 | [THE WOBBLE LAYER](https://github.com/ericrenone/BUNDIBUGYO-EBOLA-JULY-15-2026) | Mutation story secondary to the institutional one |
| Jul 21 | +67 | [Institutional Status Report](https://github.com/ericrenone/BUNDIBUGYO-EBOLA-OUTBREAK-INSTITUTIONAL-STATUS-REPORT-July-21-2026) | 2,344 cases, 930 deaths; within ~4% of official tally |
| Aug 1 | +78 | [The Breaking Point](https://github.com/ericrenone/The-Breaking-Point-August-2026) · [False Belief Ecosystem](https://github.com/ericrenone/The-Ebola-False-Belief-Ecosystem-August-2026) | Institutional collapse dynamics; belief saturation 60–80% |
| Aug 7 | +84 | [Analysis Update](https://github.com/ericrenone/BUNDIBUGYO-EBOLA-OUTBREAK-AUGUST-7-2026-ANALYSIS-UPDATE) | Scenario B; hazard pay is a trust investment |
| Aug 10 | +87 | [Timeline Collapse](https://github.com/ericrenone/Ebola-August-2026-Predictions) | February start confirmed; detection gap quantified |
| Aug 24 | +101 | [THE TRUST MATH](https://github.com/ericrenone/THE-TRUST-MATH-Why-Some-Places-Stop-Diseases-and-Others-Can-t) · [RITM PCR Analysis](https://github.com/ericrenone/RITM-Practical-Laboratory-Implementation-August-2026) | Trust, not the virus, explains Uganda vs DRC |
| Sep 25 | +133 | [SPLIT-TRAJECTORY](https://github.com/ericrenone/SPLIT-TRAJECTORY-Why-Ituri-Is-Bending-and-North-Kivu-Is-Breaking) | Two curves, one virus; provincial resolution required |
| Oct 7 | +145 | [Where Things Stand](https://github.com/ericrenone/The-2026-Ebola-Outbreak-Where-Things-Stand) | Comprehensive guide; three indicators to watch |
| Oct 29 | +167 | [Ebola Is a Business](https://github.com/ericrenone/Ebola-Is-a-Business) · [October Guide](https://github.com/ericrenone/The-October-2026-Ebola-Outbreak) | The money map, best practices, scorecard; Containment Chain |
| Dec 13 | +212 | [Ebola Is a Compute Problem](https://github.com/ericrenone) · True Wobble-Aware Therapy | Compute thesis unified: sensing, counting, tracing, reconciling, designing |

**Arc:** institutional analysis outperformed virological analysis. Every call on trust, payment, access and community behaviour broadly held; every call on viral mechanism failed or remains unverified. The framework works best when it predicts institutions, not the virus.
