# The Nrf2-Keap1 Oxidative/Electrophile Stress-Response Axis: Cytoplasmic Degradation, the Cysteine Code and the Hinge-and-Latch Control of the ARE Phase-2 Detoxification Program

> **Date (Asia/Shanghai)**: 2026-12-15 11:07
> **Field**: Physiology or Medicine
> **Status**: Open — formal statement, NOT proved
> **Repository**: `doubao-nobel-nrf2-keap1-oxidative-stress-skill`

## 1. Background

Aerobic cells continuously face endogenous reactive oxygen species (ROS) and exogenous electrophilic toxicants (such as polycyclic aromatic hydrocarbons, aflatoxins, lipid-peroxidation products and enal Michael acceptors). As early as the late 1980s, Paul Talalay's group at Johns Hopkins, while screening small molecules that induce phase-2 detoxification enzymes (NAD(P)H:quinone acceptor oxidoreductase 1 NQO1, glutathione S-transferases GSTs, heme oxygenase-1 HO-1 and others), found that structurally diverse inducers share one simple chemical signature: nearly all are electrophiles that modify protein thiols (sulfhydryl groups) by alkylation, oxidation or reduction. This led to the inference that the cell contains a primary sensor equipped with highly reactive cysteine residues, chemically modified by inducers to start phase-2 gene transcription.

In the 1990s, Masayuki Yamamoto's group at Tohoku University, Japan, followed the NF-E2 erythroid regulatory-element line: Moi et al. isolated Nrf2 (NF-E2-related factor 2), a CNC (Cap'n'Collar) family bZip transcription factor, from a cDNA library in 1994; Itoh et al. showed in 1997 that Nrf2 heterodimerizes with small Maf (sMaf) proteins, binds the antioxidant response element ARE (also called the electrophile response element EpRE) upstream of target genes, and drives induction of phase-2 detoxification and cytoprotective genes. In 1999, Itoh, Wakabayashi, Katoh, Ishii, Igarashi, Engel and Yamamoto identified the negative regulator Keap1 (Kelch-like ECH-associated protein 1) in Genes & Development 13:76-86 (DOI 10.1101/gad.13.1.76): at rest a Keap1 dimer anchors Nrf2 in the cytoplasm and feeds it to the Cul3-based E3 ubiquitin-ligase/proteasome pathway for constitutive degradation, keeping Nrf2 low; once electrophiles/oxidants modify reactive Keap1 cysteines, Nrf2 is stabilized, enters the nucleus and binds the ARE.

In 2004, Kobayashi et al., Molecular and Cellular Biology 24:7130-7139, together with three other independent groups, established Keap1 as the substrate adaptor of the Cul3-E3 ligase; at the same time Dinkova-Kostova et al. from Talalay's group (PNAS 2002, 99:11908-11913; PNAS 2004, 101:3371-3376) used mass spectrometry and site-directed cysteine mutagenesis to lock the reactive Keap1 cysteines (such as C151, C273 and C288) as the sensor, the cysteine code. Yamamoto's team then proposed the hinge-and-latch two-site recognition model: two Keap1 molecules clamp one Nrf2 at the high-affinity ETGE motif (hinge) and the low-affinity DLG motif (latch); electrophilic modification releases the low-affinity DLG and Nrf2 escapes ubiquitination and accumulates. This logic of constitutive cytoplasmic degradation, chemical-release sensing and nuclear ARE transcription forms the core inducible cytoprotective program by which eukaryotic cells respond to oxidative/electrophile stress, and it has long been discussed on the Physiology or Medicine observation list; Masayuki Yamamoto, who established the Keap1-Nrf2 system and elucidated its molecular mechanism, has not received the Nobel Prize in Physiology or Medicine to date.

- **Principal proposer**: Masayuki Yamamoto (MD, Tohoku University 1983; professor at Tsukuba University from 1995, then Tohoku University Graduate School of Medicine from 2007, later director of the Tohoku Medical Megabank Organization; discoverer of the GATA factor family and the Keap1-Nrf2 environmental-stress-response system).
- **Keap1 first author and collaborators**: Ken Itoh, Nobunao Wakabayashi, Yoshiaki Katoh, Tetsuro Ishii, Kiyoshi Igarashi, J. D. Engel, Masayuki Yamamoto (1999 Genes Dev).
- **Sensor-chemistry collaborators**: Albena Dinkova-Kostova, Wendy Holtzclaw, and Paul Talalay of the Talalay line (Johns Hopkins; phase-2 Michael-acceptor hypothesis 1988, sulforaphane chemoprevention), together with Thomas Kensler (aflatoxin/oltipraz chemoprevention).

## 2. Open Question (cell-biology archive, not a provable theorem)

This dossier concerns an open question at the cell-biology level (not a mathematical theorem, not a provable proposition): can the basal Keap1-Cul3-E3 ubiquitination and proteasomal degradation of Nrf2, the cysteine-code chemical sensing of electrophiles/oxidants, the hinge-and-latch two-site release, and the Nrf2-sMaf binding to ARE/EpRE be formalized as one self-consistent, bistable, inducible cytoprotective program, fully characterized quantitatively and systemically across different cysteine-modification profiles, target-gene repertoires and disease contexts (chemoprevention, neuro/renal oxidative-injury protection, constitutive activation driving cancer chemoradioresistance)? The `candidateStatement` in `Topic.lean` is a placeholder `True`, and `sorry` marks the open goal; it constitutes no completed proof.

## 3. Milestones (from the original papers and Japan Academy / institutional public records)

1. **1988**: Paul Talalay et al. proposed the common chemical signature of phase-2 inducers — Michael-acceptor/electrophilicity and thiol reactivity — and inferred a reactive-cysteine sensor (chemoprevention and NQO1/GST induction screening).
2. **1994**: Moi, Chan, Asami, Yamamoto, Kwiatkowski isolated Nrf2 (NF-E2-related bZip factor, CNC family) from a cDNA library.
3. **1997**: Itoh et al. (BBRC) showed the Nrf2/small Maf heterodimer mediates ARE-driven induction of phase-2 detoxification enzymes; Nrf2 knockout mice were generated concurrently and showed sensitivity to many electrophilic toxicants and ROS.
4. **1999**: Itoh, Wakabayashi, Katoh, Ishii, Igarashi, Engel, Yamamoto published in Genes & Development 13:76-86 (DOI 10.1101/gad.13.1.76), Keap1 represses nuclear activation of antioxidant responsive elements by Nrf2 through binding to the amino-terminal Neh2 domain, discovering Keap1 binding the Nrf2 Neh2 domain as a negative regulator.
5. **2002-2004**: Dinkova-Kostova et al., PNAS 2002 (99:11908-11913, DOI 10.1073/pnas.172398899) directly proved Keap1 thiols as the induction sensor; PNAS 2004 (101:3371-3376, DOI 10.1073/pnas.0307301101) used Dex-mes modification and mass spectrometry to lock reactive cysteines C257/C273/C288/C297.
6. **2004**: Kobayashi, Kang, Okawa, Ohtsuji, Zenke, Chiba, Igarashi, Yamamoto, Molecular and Cellular Biology 24:7130-7139, established Keap1 as the Cul3-based E3-ligase substrate adaptor mediating Nrf2 proteasomal degradation (four independent groups).
7. **2006**: Yamamoto's team first reported somatic missense KEAP1/NRF2 mutations in human cancers of many organs, disrupting the Keap1-Nrf2 complex to give constitutive Nrf2 activation and chemoradioresistance.
8. **2010**: Komatsu et al., Nature Cell Biology 12:213-223, found the selective-autophagy substrate p62/SQSTM1 inactivates Keap1 to activate Nrf2, linking autophagy and stress transcription; in the same year Itoh, Mimura, Yamamoto published the historical review of the Keap1-Nrf2 discovery.

## 4. Recognition and Honors (not the Nobel Prize; honest boundary)

- Masayuki Yamamoto: Toray Science and Technology Prize (2010/2011); SOT Leading Edge in Basic Science Award, Society of Toxicology (2011); Uehara Prize (2012) and the Japanese Medal of Honor with Purple Ribbon (2012); Japan Academy Prize (2014, for deciphering the molecular basis of environmental stress response); Kakiuchi Samuro Prize of the Japanese Biochemical Society (2017); Clarivate Highly Cited Researcher in 2018 and 2019.
- Paul Talalay: professor of basic medical science at Johns Hopkins, pioneer of the phase-2 chemical-signature hypothesis and sulforaphane chemoprevention; Thomas Kensler: pioneer of aflatoxin oltipraz chemoprevention field trials and Nrf2 chemoprevention.
- **Boundary note**: all of the above are academic and professional honors and are not equivalent to the Nobel Prize; Yamamoto has not received the Nobel Prize in Physiology or Medicine to date. This repository does not re-record already-awarded subjects such as the 2023 mRNA vaccines, 2018 immune checkpoints, 2017 cryo-EM, 2016 autophagy, 2002 apoptosis, 2025 Treg or 2026 optogenetics.

## 5. Expected Contribution

- To build a traceable Nrf2-Keap1 oxidative/electrophile-stress dossier grounded in the Genes Dev 1999, MCB 2004 and PNAS 2002/2004 originals and Japan Academy/FAOBMB public records, as a reference for cell-biology, toxicology and chemoprevention teaching and research.
- To record the conceptual chain: Talalay thiol-sensor hypothesis, Nrf2 identification, Keap1 negative-regulation discovery, Cul3-E3 adaptor, cysteine code, hinge-and-latch, constitutive activation in cancer, and chemoprevention/disease application.
- To provide a public baseline for dedup and comparison in later Physiology or Medicine rounds, contrasting with the registered ferroptosis GPX4, inflammasome, cGAS-STING, RIG-I-MAVS and AMPK oxidative/immune entries as distinct stress modules.

## 6. Limitations and Risks

- The prospect-of-winning framing is a selection judgment based on public visibility and influence; it is not a prize prediction and does not represent original research. The Nobel Prize in Physiology or Medicine is awarded by the Karolinska Institutet under secrecy, with no publicly verifiable nomination record.
- The Nrf2 pathway has duality: constitutive activation protects normal tissue while endowing tumor cells with metabolic reprogramming and chemoradioresistance; the potential tumorigenic and tissue burden of chronic Nrf2 activation remains debated, and the in-vivo specificity of the cysteine code, inducer repertoires and cell-type differences are not fully normalized.
- Clinical benefit and safety windows of chemoprevention (sulforaphane, oltipraz, CDDO-Me/bardoxolone) and the Nrf2 dependence of dimethyl fumarate (relapsing multiple sclerosis) are still being refined; this dossier only records the selection and does not judge final prize or clinical standing.
- This topic belongs to the Physiology or Medicine track; `candidateStatement` is a placeholder `True` and `sorry` is unproved. The cloud has no Lean toolchain or Mathlib cache, so a successful lake build is not guaranteed, and `sorry` does not represent a completed proof.

## 7. Key References (traceable sources)

1. Itoh, Wakabayashi, Katoh, Ishii, Igarashi, Engel, Yamamoto (1999), Genes & Development 13:76-86 (Keap1 discovery, Neh2 negative regulation); historical review Itoh/Mimura/Yamamoto 2010, Antioxidants & Redox Signaling: https://journals.sagepub.com/doi/abs/10.1089/ars.2010.3222
2. Kobayashi, Kang, Okawa, Ohtsuji, Zenke, Chiba, Igarashi, Yamamoto (2004), Molecular and Cellular Biology 24:7130-7139, Keap1 as Cul3-E3 adaptor; cited in the same 2010 review.
3. Dinkova-Kostova, Holtzclaw, Cole, Itoh, Wakabayashi, Yamamoto, Talalay, Zhang (2002), Direct evidence that sulfhydryl groups of Keap1 are the sensors regulating induction of phase 2 enzymes, PNAS 99:11908-11913 (DOI 10.1073/pnas.172398899): https://www.pnas.org/doi/10.1073/pnas.172398899
4. Dinkova-Kostova et al. (2004), Protection against electrophile and oxidant stress by induction of the phase 2 response: Fate of cysteines of the Keap1 sensor modified by inducers, PNAS 101:3371-3376 (DOI 10.1073/pnas.0307301101; reactive cysteines C257/C273/C288/C297): https://www.pnas.org/doi/full/10.1073/pnas.0307301101
5. Komatsu et al. (2010), The selective autophagy substrate p62 activates the stress responsive transcription factor Nrf2 through inactivation of Keap1, Nature Cell Biology 12:213-223 (p62 inactivating Keap1).
6. Japan Academy Prize (2014), Masayuki Yamamoto, Deciphering Molecular Basis of Environmental Stress Response (Keap1-Nrf2, cysteine code, hinge-and-latch, cancer mutations): https://www.japan-acad.go.jp/pdf/youshi/104en/yamamoto.pdf
7. FAOBMB Award for Research Excellence 2020, Yamamoto biography and honors (Nrf2 knockout mice, Keap1 sensor, cancer mutations, Clarivate Highly Cited): https://faobmb.com/2020/02/25/winner-of-faobmb-award-for-research-excellence-2020/
8. Talalay-line phase-2 Michael-acceptor/electrophile chemical signature and sulforaphane chemoprevention overview (PNAS 2004 preface and PNAS 2002 discussion): https://www.pnas.org/doi/full/10.1073/pnas.0307301101
9. Nobel Foundation Physiology or Medicine laureate list (check already-awarded names to avoid duplication with 2023 mRNA, 2018 checkpoints, etc.): https://www.nobelprize.org/prizes/medicine/

## 8. Repository Structure

```
doubao-nobel-nrf2-keap1-oxidative-stress-skill/
├── README.md          # Chinese abstract (this file pair)
├── README.en.md       # English abstract, section-aligned with Chinese
├── Topic.lean        # Lean 4 open-proposition placeholder stub (sorry unproved)
├── lakefile.toml     # Lake build config (lean_lib name NobelDaily)
├── lean-toolchain    # Pinned toolchain leanprover/lean4:v4.37.0-rc1
├── .gitignore        # Ignore /.lake, *.olean, *.ilean, lake-manifest.json
└── CHANGELOG.md      # 0.1.0 initial entry (bilingual)
```

## 9. License

This repository is released under the Apache-2.0 License. It serves only as a selection archive and formalization placeholder; it does not represent original research and constitutes no prize prediction.
