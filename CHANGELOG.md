# Changelog / 变更日志

本项目遵循 [Semantic Versioning](https://semver.org/lang/zh-CN/)。
This project adheres to [Semantic Versioning](https://semver.org/).

## [0.1.0] - 2026-12-15

### 新增 / Added (中文)
- 建立「Nrf2–Keap1 氧化应激与亲电物感应应答轴」细胞生物学档案：以山本雅之（Masayuki Yamamoto）团队为核心，收录 CNC（Cap'n'Collar）家族 bZip 转录因子 Nrf2 在静息状态下被 Cul3-E3 连接酶接头 Keap1 锚定于胞质并经蛋白酶体降解、在亲电物/氧化剂修饰 Keap1 反应性半胱氨酸后稳定入核、与小 Maf（sMaf）异二聚体结合 ARE/EpRE 抗氧化反应元件、诱导 II 相解毒与细胞保护基因的完整逻辑。
- 收录里程碑：Moi 等 1994 年从 cDNA 文库鉴定 Nrf2；Itoh 等 1997 年 BBRC 阐明 Nrf2/small Maf 异二聚体经 ARE 介导 II 相解毒酶基因诱导；Itoh、Wakabayashi、Katoh、Ishii、Igarashi、Engel 与 Yamamoto 1999 年《Genes & Development》13:76–86（DOI 10.1101/gad.13.1.76）发现负调控因子 Keap1 结合 Nrf2 的 Neh2 结构域；Kobayashi 等 2004 年《Molecular and Cellular Biology》24:7130–7139 确立 Keap1 为 Cul3-based E3 连接酶底物接头；Dinkova-Kostova 等 2002 年《PNAS》99:11908–11913（DOI 10.1073/pnas.172398899）与 2004 年《PNAS》101:3371–3376（DOI 10.1073/pnas.0307301101）鉴定 Keap1 反应性半胱氨酸（C151、C273、C288 等）为亲电物/氧化传感器（cysteine code，半胱氨酸密码）。
- 收录机制概念：hinge-and-latch（铰链-锁闩）双位点识别——两个 Keap1 结合一个 Nrf2，高亲和 ETGE（hinge）与低亲和 DLG（latch）；亲电物/氧化修饰使 DLG 解离、Nrf2 免于泛素化降解；p62/SQSTM1 选择性自噬底物亦可灭活 Keap1 而激活 Nrf2（Komatsu 等 2010《Nature Cell Biology》12:213–223）。
- 收录遗传与疾病：Nrf2 敲除鼠对多种亲电毒物与活性氧敏感，Keap1 敲除致 Nrf2 组成型活化；Yamamoto 团队 2006 年首次报道人类肿瘤中 KEAP1/NRF2 体细胞突变，组成型 Nrf2 活化赋予肿瘤化疗/放疗耐药；应用涵盖化学预防（萝卜硫素 sulforaphane、oltipraz 黄曲霉毒素化学预防）、氧化损伤保护与富马酸二甲酯（dimethyl fumarate）用于复发型多发性硬化。
- 收录认可（非诺贝尔奖）：Yamamoto 获日本学士院奖（2014）、紫绶褒章（2012）、东丽科学技术奖（2010/2011）、Uehara 奖（2012）、SOT Leading Edge in Basic Science（2011）；Paul Talalay（约翰霍普金斯）提出 II 相诱导物的 Michael 受体/亲电物化学签名假说（1988）并推动萝卜硫素化学预防；Yamamoto 迄今未获诺贝尔生理学或医学奖。
- 提供 Lean 4 开放命题占位 stub（`Topic.lean`，`sorry` 未完成证明）。
- 中英双语 README（`README.md` / `README.en.md`）逐条对齐。

### Added (English)
- Created the cell-biology dossier on the Nrf2-Keap1 oxidative/electrophile stress-response axis, centered on Masayuki Yamamoto's group: the CNC (Cap'n'Collar) family bZip transcription factor Nrf2 is anchored in the cytoplasm and degraded by the proteasome through the Cul3-E3 ligase adaptor Keap1 at rest; when reactive Keap1 cysteines are modified by electrophiles/oxidants, Nrf2 stabilizes, enters the nucleus, heterodimerizes with small Maf (sMaf) proteins, binds the antioxidant/electrophile response element (ARE/EpRE) and induces phase-2 detoxification and cytoprotective genes.
- Collected milestones: Moi et al. 1994 isolated Nrf2 from a cDNA library; Itoh et al. 1997 (BBRC) showed the Nrf2/small Maf heterodimer mediates ARE-driven induction of phase-2 detoxification enzymes; Itoh, Wakabayashi, Katoh, Ishii, Igarashi, Engel and Yamamoto, Genes & Development 1999, 13:76-86 (DOI 10.1101/gad.13.1.76) discovered the negative regulator Keap1 binding the Nrf2 Neh2 domain; Kobayashi et al., Molecular and Cellular Biology 2004, 24:7130-7139 established Keap1 as the Cul3-based E3-ligase substrate adaptor; Dinkova-Kostova et al., PNAS 2002, 99:11908-11913 (DOI 10.1073/pnas.172398899) and PNAS 2004, 101:3371-3376 (DOI 10.1073/pnas.0307301101) identified reactive Keap1 cysteines (C151, C273, C288 and others) as the electrophile/oxidant sensor (cysteine code).
- Recorded the mechanism: the hinge-and-latch two-site recognition, in which two Keap1 molecules bind one Nrf2 at the high-affinity ETGE (hinge) and low-affinity DLG (latch) motifs; electrophilic/oxidative modification releases DLG and protects Nrf2 from ubiquitination; the selective-autophagy substrate p62/SQSTM1 can also inactivate Keap1 to activate Nrf2 (Komatsu et al., Nature Cell Biology 2010, 12:213-223).
- Recorded genetics and disease: Nrf2 knockout mice are sensitive to many electrophilic toxicants and reactive oxygen species, while Keap1 knockout causes constitutive Nrf2 activation; Yamamoto's team first reported somatic KEAP1/NRF2 mutations in human cancers in 2006, and constitutive Nrf2 activation confers chemoradioresistance; applications include chemoprevention (sulforaphane, oltipraz aflatoxin chemoprevention), oxidative-injury protection and dimethyl fumarate for relapsing multiple sclerosis.
- Recorded recognition (not the Nobel Prize): Yamamoto received the Japan Academy Prize (2014), the Medal of Honor with Purple Ribbon (2012), the Toray Science and Technology Prize (2010/2011), the Uehara Prize (2012) and the SOT Leading Edge in Basic Science Award (2011); Paul Talalay (Johns Hopkins) proposed the Michael-acceptor/electrophile chemical-signature hypothesis of phase-2 inducers (1988) and advanced sulforaphane chemoprevention; Yamamoto has not received the Nobel Prize in Physiology or Medicine to date.
- Provided a Lean 4 open-proposition placeholder stub (`Topic.lean`, `sorry` unproved).
- Bilingual aligned READMEs (`README.md` / `README.en.md`).
