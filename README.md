# Nrf2–Keap1 氧化应激与亲电物感应应答轴：ARE II 相解毒程序的胞质降解—半胱氨酸密码—铰链锁闩调控

> **日期（Asia/Shanghai）**：2026-12-15 11:07
> **学科（Field）**：生理学或医学（Physiology or Medicine）
> **状态（Status）**：Open — formal statement, NOT proved
> **课题仓库（Repository）**：`doubao-nobel-nrf2-keap1-oxidative-stress-skill`

## 一、研究背景（Background）

有氧细胞持续面对内源性活性氧（ROS）与外源性亲电毒物（如多环芳烃、黄曲霉毒素、脂质过氧化产物、烯醛类 Michael 受体）。早在 1980 年代末，约翰霍普金斯的 Paul Talalay 团队在筛选能诱导 II 相解毒酶（NAD(P)H 醌氧化还原酶 NQO1、谷胱甘肽 S-转移酶 GST、血红素加氧酶 HO-1 等）的小分子时发现：结构千差万别的诱导物共享一条简单化学签名——它们几乎都是亲电体，能通过烷基化、氧化或还原修饰蛋白质的巯基（磺酰基/硫醇）。据此推断细胞内存在一类装备高反应性半胱氨酸残基的「初级传感器」，被诱导物化学修饰后启动 II 相基因转录。

1990 年代，日本东北大学的山本雅之（Masayuki Yamamoto）团队沿 NF-E2 红系调控元件的线索展开：Moi 等 1994 年从 cDNA 文库鉴定出 CNC（Cap'n'Collar）家族 bZip 转录因子 **Nrf2（NF-E2-related factor 2，核因子红系 2 相关因子 2）**；Itoh 等 1997 年证明 Nrf2 与小 Maf（sMaf）蛋白异二聚体，结合靶基因 5′ 上游的**抗氧化反应元件 ARE（antioxidant response element，亦称亲电物反应元件 EpRE）**，驱动 II 相解毒酶与细胞保护基因诱导。1999 年，Itoh、Wakabayashi、Katoh、Ishii、Igarashi、Engel 与 Yamamoto 在《Genes & Development》13:76–86（DOI 10.1101/gad.13.1.76）鉴定出负调控因子 **Keap1（Kelch-like ECH-associated protein 1）**：静息时 Keap1 二聚体在胞质锚定 Nrf2、把它送入 Cul3-based E3 泛素连接酶—蛋白酶体通路持续降解，使 Nrf2 保持低水平；一旦亲电物/氧化剂修饰 Keap1 的反应性半胱氨酸，Nrf2 即被稳定、入核结合 ARE。

2004 年，Kobayashi 等《Molecular and Cellular Biology》24:7130–7139 与另外三组独立工作确立 Keap1 是 Cul3-E3 连接酶的底物接头（adaptor）；同期 Talalay 团队的 Dinkova-Kostova 等（PNAS 2002, 99:11908–11913；PNAS 2004, 101:3371–3376）用质谱与半胱氨酸定点突变锁定 Keap1 富含的反应性半胱氨酸（如 C151、C273、C288）为传感器，即**半胱氨酸密码（cysteine code）**。其后山本团队提出**铰链—锁闩（hinge-and-latch）双位点识别模型**：两个 Keap1 分子以高亲和 ETGE 基序（铰链）与低亲和 DLG 基序（锁闩）夹住一个 Nrf2；亲电修饰使低亲和 DLG 解离、Nrf2 逃脱泛素化而累积。这一「胞质持续降解—化学修饰释放—核内 ARE 转录」逻辑构成真核细胞应对氧化/亲电应激的核心可诱导保护程序，长期被生理学或医学奖观察名单讨论；提出 Keap1-Nrf2 系统并阐明其分子机制的山本雅之迄今未获诺贝尔生理学或医学奖。

- **核心提出者**：山本雅之（Masayuki Yamamoto，医学博士东北大学 1983；1995 年筑波大学教授，2007 年起东北大学医学系研究科，后任东北医疗 Megabank 机构长；GATA 因子群与 Keap1-Nrf2 环境应激应答系统的发现者）。
- **Keap1 一作与合作者**：Ken Itoh（伊藤健）、Nobunao Wakabayashi、Yoshiaki Katoh、Tetsuro Ishii、Kiyoshi Igarashi、J. D. Engel、Masayuki Yamamoto（1999 Genes Dev）。
- **传感器化学鉴定合作者**：Albena Dinkova-Kostova、Wendy Holtzclaw、Robert Talalay 一脉的 Paul Talalay（约翰霍普金斯，II 相诱导物 Michael 受体假说 1988、萝卜硫素化学预防），以及 Thomas Kensler（黄曲霉毒素/oltipraz 化学预防）。

## 二、待解命题（Open Question，细胞生物学档案，非可证明定理）

本档案关注一个细胞生物学层面的开放问题（非数学定理、非可证明命题）：能否把静息期 Keap1-Cul3-E3 对 Nrf2 的泛素化—蛋白酶体降解、半胱氨酸密码对亲电物/氧化剂的化学感应、铰链—锁闩双位点释放与 Nrf2-sMaf 结合 ARE/EpRE 的级联，形式化为一个自洽、双稳态、可诱导的细胞保护程序，并在不同半胱氨酸修饰谱、靶基因 repertoire 与疾病情境（化学预防、神经/肾氧化损伤保护、肿瘤组成型活化所致放化疗耐药）下完整刻画其定量与系统行为？`Topic.lean` 中的 `candidateStatement` 为占位 `True`，`sorry` 标记开放目标，不构成任何已完成证明。

## 三、里程碑事件（Milestones，据论文原文与日本学士院/机构公开档案）

1. **1988 年**：Paul Talalay 等提出 II 相诱导物的共同化学签名——Michael 反应受体/亲电性与巯基反应性，推断存在反应性半胱氨酸传感器（化学预防与 NQO1/GST 诱导筛选）。
2. **1994 年**：Moi、Chan、Asami、Yamamoto、Kwiatkowski 从 cDNA 文库分离 Nrf2（NF-E2 相关 bZip 因子，CNC 家族）。
3. **1997 年**：Itoh 等（BBRC）阐明 Nrf2/small Maf 异二聚体经 ARE 介导 II 相解毒酶基因诱导；同期 Nrf2 基因敲除鼠建立，显示对多种亲电毒物与 ROS 敏感。
4. **1999 年**：Itoh、Wakabayashi、Katoh、Ishii、Igarashi、Engel、Yamamoto 在《Genes & Development》13:76–86（DOI 10.1101/gad.13.1.76）发表《Keap1 represses nuclear activation of antioxidant responsive elements by Nrf2 through binding to the amino-terminal Neh2 domain》，发现 Keap1 结合 Nrf2 Neh2 结构域并负调控。
5. **2002–2004 年**：Dinkova-Kostova 等 PNAS 2002（99:11908–11913，DOI 10.1073/pnas.172398899）直证 Keap1 巯基为诱导传感器；PNAS 2004（101:3371–3376，DOI 10.1073/pnas.0307301101）用 Dex-mes 修饰与质谱锁定 C257/C273/C288/C297 等反应性半胱氨酸。
6. **2004 年**：Kobayashi、Kang、Okawa、Ohtsuji、Zenke、Chiba、Igarashi、Yamamoto 在《Molecular and Cellular Biology》24:7130–7139 确立 Keap1 为 Cul3-based E3 连接酶底物接头，介导 Nrf2 蛋白酶体降解（四组独立）。
7. **2006 年**：Yamamoto 团队首次报道人类多种器官肿瘤中 KEAP1/NRF2 体细胞错义突变，破坏 Keap1-Nrf2 复合体致 Nrf2 组成型活化与化疗/放疗耐药。
8. **2010 年**：Komatsu 等《Nature Cell Biology》12:213–223 发现选择性自噬底物 p62/SQSTM1 可灭活 Keap1 而激活 Nrf2，打通自噬—应激转录交叉；同年 Itoh、Mimura、Yamamoto 发表 Keap1-Nrf2 发现史综述。

## 四、认可与荣誉（非诺贝尔奖，诚实划界）

- 山本雅之：2010/2011 年东丽科学技术奖（Toray Science and Technology Prize）；2011 年美国毒理学会 SOT Leading Edge in Basic Science Award；2012 年 Uehara 奖（上原奖）与日本紫绶褒章（Medal of Honor with Purple Ribbon）；2014 年日本学士院奖（Japan Academy Prize，获奖理由「环境应激应答的分子基础破译」）；2017 年日本生物化学会 Kakiuchi Samuro 奖；2018、2019 年 Clarivate 高被引学者。
- Paul Talalay：约翰霍普金斯医学基础科学教授，II 相诱导物化学签名假说与萝卜硫素（sulforaphane）化学预防开拓者；Thomas Kensler：黄曲霉毒素 oltipraz 化学预防现场试验与 Nrf2 化学预防先驱。
- **划界说明**：上述均为学术与专业荣誉，**不等于诺贝尔奖**；山本雅之迄今未获诺贝尔生理学或医学奖。本仓不重复记录已获奖的 2023 mRNA 疫苗、2018 免疫检查点、2017 冷冻电镜、2016 自噬、2002 细胞凋亡、2025 Treg、2026 光遗传学等主体。

## 五、预期贡献（Expected Contribution）

- 建立一份可追溯到 Genes Dev 1999、MCB 2004、PNAS 2002/2004 原文与日本学士院/FAOBMB 公开档案的 Nrf2-Keap1 氧化/亲电应激轴档案，供细胞生物学、毒理学与化学预防教学研究参照；
- 记录「Talalay 巯基传感器假说—Nrf2 鉴定—Keap1 负调控发现—Cul3-E3 接头—半胱氨酸密码—铰链锁闩—肿瘤组成型活化—化学预防与疾病应用」这一概念链条；
- 为后续生理医学轨道候选课题的去重与对照提供公开基线，并与已登记的铁死亡 GPX4、炎症小体、cGAS-STING、RIG-I-MAVS、AMPK 等氧化/免疫条目形成不同应激模块的对照。

## 六、局限与风险（Limitations and Risks）

- 「有望获奖」是基于公开热度与影响力的选题判断，**不构成获奖预测，不代表原创科研成果**；诺贝尔生理学或医学奖由瑞典卡罗琳斯卡医学院保密评选，无可公开核实的正式提名记录。
- Nrf2 通路存在双面性：组成型活化保护正常组织的同时赋予肿瘤细胞代谢重编程与放化疗耐药，长期 Nrf2 激活的潜在致瘤与组织负担仍有争议；半胱氨酸密码的体内特异性、不同诱导物谱与细胞类型差异尚未完全归一。
- 化学预防（萝卜硫素、oltipraz、CDDO-Me/bardoxolone）临床获益与安全窗、富马酸二甲酯（dimethyl fumarate，复发型多发性硬化）的 Nrf2 依赖性仍在细分；本档案只做选题记录，不判定其最终获奖或临床地位。
- 本课题属生理学或医学轨道，`candidateStatement` 占位 `True`、`sorry` 未证，**云端无 Lean 工具链与 Mathlib 缓存，不保证 lake build 通过，`sorry` 不代表已完成证明**。

## 七、关键资料 References（可追溯来源）

1. Itoh, Wakabayashi, Katoh, Ishii, Igarashi, Engel, Yamamoto (1999)，《Keap1 represses nuclear activation of antioxidant responsive elements by Nrf2 through binding to the amino-terminal Neh2 domain》，Genes & Development 13:76–86（Keap1 发现、Neh2 负调控）；发现史综述 Itoh/Mimura/Yamamoto 2010（Antioxidants & Redox Signaling）：https://journals.sagepub.com/doi/abs/10.1089/ars.2010.3222
2. Kobayashi, Kang, Okawa, Ohtsuji, Zenke, Chiba, Igarashi, Yamamoto (2004)，《Oxidative stress sensor Keap1 functions as an adaptor for Cul3-based E3 ligase to regulate proteasomal degradation of Nrf2》，Molecular and Cellular Biology 24:7130–7139：著录见同上 2010 综述。
3. Dinkova-Kostova, Holtzclaw, Cole, Itoh, Wakabayashi, Yamamoto, Talalay, Zhang (2002)，《Direct evidence that sulfhydryl groups of Keap1 are the sensors regulating induction of phase 2 enzymes》，PNAS 99:11908–11913（DOI 10.1073/pnas.172398899）：https://www.pnas.org/doi/10.1073/pnas.172398899
4. Dinkova-Kostova et al. (2004)，《Protection against electrophile and oxidant stress by induction of the phase 2 response: Fate of cysteines of the Keap1 sensor modified by inducers》，PNAS 101:3371–3376（DOI 10.1073/pnas.0307301101，反应性半胱氨酸 C257/C273/C288/C297）：https://www.pnas.org/doi/full/10.1073/pnas.0307301101
5. Komatsu et al. (2010)，《The selective autophagy substrate p62 activates the stress responsive transcription factor Nrf2 through inactivation of Keap1》，Nature Cell Biology 12:213–223（p62 灭活 Keap1）。
6. 日本学士院奖（2014），Masayuki Yamamoto，《Deciphering Molecular Basis of Environmental Stress Response》（Keap1-Nrf2、半胱氨酸密码、铰链锁闩、肿瘤突变）：https://www.japan-acad.go.jp/pdf/youshi/104en/yamamoto.pdf
7. FAOBMB Award for Research Excellence 2020，Yamamoto 生平与获奖清单（Nrf2 敲除鼠、Keap1 传感器、肿瘤突变、Clarivate 高被引）：https://faobmb.com/2020/02/25/winner-of-faobmb-award-for-research-excellence-2020/
8. Paul Talalay 一脉 II 相诱导物 Michael 受体/亲电物化学签名与萝卜硫素化学预防综述（PNAS 2004 前言与 PNAS 2002 讨论）：https://www.pnas.org/doi/full/10.1073/pnas.0307301101
9. 诺贝尔基金会生理学或医学奖名录（核查已获奖名单，避免与 2023 mRNA、2018 免疫检查点等重复）：https://www.nobelprize.org/prizes/medicine/

## 八、仓库结构（Repository Structure）

```
doubao-nobel-nrf2-keap1-oxidative-stress-skill/
├── README.md          # 中文摘要（本文件）
├── README.en.md      # 英文摘要，与中文章节逐条对齐
├── Topic.lean        # Lean 4 开放命题占位 stub（sorry 未证）
├── lakefile.toml     # Lake 构建配置（lean_lib 名 NobelDaily）
├── lean-toolchain    # 工具链固定 leanprover/lean4:v4.37.0-rc1
├── .gitignore        # 忽略 /.lake、*.olean、*.ilean、lake-manifest.json
└── CHANGELOG.md      # 0.1.0 初始条目（中英双语）
```

## 九、许可（License）

本仓库以 Apache-2.0 许可发布，仅作选题档案与形式化占位用途，不代表原创科研成果，不构成任何获奖预测。
