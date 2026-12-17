# Frontiers 论文返修与投稿｜聊天记录

- 归档日期：2026-12-16
- 稿件：Heat-stress initiation stage differentiates reproductive responses and soybean yield in relay strip cropping
- 稿件编号：2021720
- 归档范围：当前对话中可读取的本轮消息，从大豆玉米产量联合汇总核对至回复编辑。更早的对话原文未能完整恢复。
- 记录说明：这是根据可见对话整理的 Markdown 文本记录，不是 ChatGPT 官方完整数据导出。保留实质性问答、表格和英文稿件；个别重复说明、界面组件、空白表格行及内部文件链接已简化。附件以文件名标记，不嵌入附件内容；早期回答中的核查结论是历史记录，并不代表本次归档重新验证。
- 建议：涉及未发表论文和研究数据，宜保存于私有 Git 仓库。

## 01｜核对大豆与玉米产量

**用户**

确定大豆玉米产量与word的一致性，玉米产量可能有变化，更新一下

附件：`2023-2024_大豆玉米产量联合汇总最终.xlsx`

**助手**

已完成新上传的《2023-2024_大豆玉米产量联合汇总最终.xlsx》与最新版Word的逐项核对，并更新玉米产量及统计结果。

输出文件：`manuscript_返修12.16_大豆玉米产量核对更新.docx`

### 一、大豆数据一致性检查

根据Excel中36条小区数据重新计算，以下内容与Word全部一致，无须修改。

| 核查内容 | 结果 |
|---|---|
| 有效株密度 | 一致 |
| 单株荚数 | 一致 |
| 单株粒数 | 一致 |
| 百粒重 | 一致 |
| 产量 | 一致 |
| Mean、SD、SE | 一致 |
| 30项t检验P值 | 一致 |
| 35项三因素ANOVA的F值及P值 | 一致 |
| 摘要、结果、讨论中的变化百分比 | 一致 |

**Table S1及大豆Figure 6绘图数据不需要再次修改。**

### 二、玉米产量新旧对比

根据最新Excel中的18条玉米记录重新计算，Mean ± SD。

| 年份 | 处理 | 原Word | 最新数据 |
|---|---|---:|---:|
| 2023 | CK | 10743 ± 900ᵃ | 10743 ± 332ᵃ |
| 2023 | HT1 | 6483 ± 784ᶜ | 6478 ± 194ᶜ |
| 2023 | HT2 | 8819 ± 717ᵇ | 8824 ± 189ᵇ |
| 2024 | CK | 10770 ± 217ᵃ | 10771 ± 68ᵃ |
| 2024 | HT1 | 7384 ± 399ᶜ | 7384 ± 34ᶜ |
| 2024 | HT2 | 8208 ± 241ᵇ | 8204 ± 91ᵇ |

玉米产量均值变化不足0.1%，显著性字母不变，主要变化在标准差及统计结果。

### 三、玉米最新统计结果

**双因素ANOVA**

| Effect | F | P-value |
|---|---:|---:|
| Year (Y) | 1.493 | 0.245279 |
| Temperature (T) | 672.370 | 4.78747E−13 |
| Y × T | 26.686 | 3.82582E−05 |

**Tukey's HSD多重比较**

| Comparison | 2023 P-value | 2024 P-value |
|---|---:|---:|
| CK vs HT1 | 1.82861E−06 | 3.47211E−09 |
| CK vs HT2 | 0.000191133 | 1.82695E−08 |
| HT1 vs HT2 | 6.06071E−05 | 1.59982E−05 |

上述结果均已写入Table S2。

### 四、正文一致性

重新计算后，2024年玉米产量相对于CK的降幅仍为HT1：31.4%，HT2：23.8%。因此，正文关于玉米产量的数值及主要结论不需要调整。

### 五、提交前需要确认

新上传的Excel明确标注玉米数据的计量单位及小区对应关系尚未核实。因此，当前Word暂时保留了相应说明，玉米P值作为探索性统计结果报告。

**需要确认这18条玉米数据是否确实为三个对应小区的产量，以及单位是否为kg ha⁻¹。**

其余方面，作者顺序、黄色高亮、连续行号、三线表格式均已保留，全文15页，已完成排版检查。

## 02｜玉米最终产量

**用户**

| 2024产量 | | | 2023产量 | | |
|---:|---|---|---:|---|---|
| 10703.60657 | RI | CK | 10989.43546 | RI | CK |
| 10840.38808 | RI | CK | 10364.75705 | RI | CK |
| 10767.55511 | RI | CK | 10873.48971 | RI | ck |
| 7353.854362 | RI | HT1 | 6701.381548 | RI | HT1 |
| 7420.277551 | RI | HT1 | 6379.342274 | RI | HT1 |
| 7377.451196 | RI | HT1 | 6353.080652 | RI | HT1 |
| 8224.911816 | RI | HT2 | 8990.548573 | RI | HT2 |
| 8103.943093 | RI | HT2 | 8862.966932 | RI | HT2 |
| 8283.299155 | RI | HT2 | 8619.078564 | RI | HT2 |

这是玉米最终产量 更新玉米三线表以及相关显著性分析

原表末尾无处理标签数值：47205.12821、45856.41026、46530.76923（空白行省略）。

**助手**

已按照你最终提供的18条玉米产量数据，重新计算均值、SD、双因素ANOVA及Tukey多重比较，并更新Word中的Table S2及相关统计方法。

输出文件：`manuscript_返修12.16_玉米最终产量.docx`

### 1. 玉米最终产量

Mean ± SD，n = 3，单位为kg ha⁻¹。

| Treatment | 2023 | 2024 |
|---|---:|---:|
| CK | 10743 ± 332ᵃ | 10771 ± 68ᵃ |
| HT1 | 6478 ± 194ᶜ | 7384 ± 34ᶜ |
| HT2 | 8824 ± 189ᵇ | 8204 ± 91ᵇ |

### 2. 双因素ANOVA

| Effect | df | F-value | P-value | 显著性 |
|---|---:|---:|---:|---|
| Year (Y) | 1 | 1.493 | 0.245279 | ns |
| Temperature (T) | 2 | 672.370 | 4.78747E−13 | *** |
| Y × T | 2 | 26.686 | 3.82582E−05 | *** |

残差自由度为12。

### 3. Tukey多重比较确切P值

| Comparison | 2023 P-value | 2024 P-value |
|---|---:|---:|
| CK vs HT1 | 1.82861E−06 | 3.47211E−09 |
| CK vs HT2 | 0.00019133 | 1.82695E−08 |
| HT1 vs HT2 | 6.06071E−05 | 1.59982E−05 |

两个年份均表现为CK > HT2 > HT1，显著性字母与P值一致。

### 4. 玉米减产幅度

| 年份 | HT1相对于CK | HT2相对于CK |
|---|---:|---:|
| 2023 | −39.7% | −17.9% |
| 2024 | −31.4% | −23.8% |

正文中2024年的玉米减产百分比无需修改。

### 5. Word最终核查

- Table S1大豆数据及统计结果保持不变。
- Table S2玉米数据及全部P值已核算更新。
- 作者顺序保持最新版。
- 保留黄色高亮、连续行号和三线表格式。
- 全文15页，已完成排版检查。

本次按原稿的kg ha⁻¹单位处理玉米产量，每组采用三个观测值，未将其表述为三个独立加温棚重复。表格末尾没有处理标签的三个数值未纳入分析。

**本版本可作为后续返修的统一Word底稿。**

## 03｜两份独立附表

**用户**

现在是否可以上传了，，给我更新后的s1、2两个表格两个word

**助手**

**两张附表已经完成，可以分别上传至Frontiers的Supplementary files栏目。** 已重新复算大豆和玉米的统计结果，确认与最新版Word一致。

输出文件：`Supplementary_Table_S1_updated.docx`、`Supplementary_Table_S2_updated.docx`。

两份文件均采用三线表格式，去除黄色高亮，保留均值、SD、显著性字母、F值、自由度、确切P值及完整表注，已经完成排版检查。

| 核查项目 | 状态 |
|---|---|
| 大豆36条小区数据 | 已核对 |
| 玉米18条产量数据 | 已核对 |
| Table S1全部统计结果 | 复算一致 |
| Table S2全部统计结果 | 复算一致 |
| 2023年HT2百粒重显著性 | P = 0.019459，显著 |
| 2023年HT2大豆产量显著性 | P = 0.052753，不显著 |
| 正文产量数值及百分比 | 已更新 |
| 作者顺序 | 已按要求调整 |
| 编辑回复 | 已拟定 |

正式提交前最后确认：Figure 6使用最新版产量数据，尤其注意2023年HT2的显著性字母为a/a；投稿系统与Word中的作者姓名、顺序及单位完全一致；核实Figure 2–5标注的样本量与实际统计记录数一致；更新投稿系统中的摘要，并提交给编辑的回复。

就编辑此次针对产量及附表P值提出的意见而言，已经完成相应的统计修订。两张附表可以上传，但整篇稿件仍建议完成上述最后核查后再正式提交。

## 04｜精简统计方法

**用户**

2.8 Statistical analysis

Two-way analysis of variance (ANOVA) was used to assess planting pattern, temperature treatment, and their interaction. Differences between planting patterns within each temperature treatment were assessed using two-sided Student’s t-tests without multiplicity adjustment. Three-way ANOVA assessed year, planting pattern, temperature treatment, and their interactions; separate two-way ANOVAs assessed the effects of planting pattern and temperature within each year. Two-sided Student’s t-tests compared RI and SS within each year and temperature treatment. Each heated treatment had one shelter per year; plot-level comparisons and ANOVA P-values are nominal, conditional on the observed shelter environments, rather than tests based on independently replicated shelters. For maize yield, three observations per year × temperature combination were used for two-way ANOVA and within-year Tukey’s HSD comparisons. These comparisons are conditional on the observed shelter environments. Tables S1 and S2 report the individual comparison P-values and ANOVA F- and P-values. Significance was denoted as ns, P ≥ 0.05; *, P < 0.05; **, P < 0.01; and ***, P < 0.001.优化表达只写方法多余的描述都删掉‘

**助手**

> 2.8 Statistical analysis
>
> Two-way analysis of variance (ANOVA) was performed to evaluate the effects of planting pattern, temperature treatment, and their interaction. Soybean yield and yield components were analyzed using three-way ANOVA with year, planting pattern, and temperature treatment as factors, followed by two-way ANOVA within each year. Differences between RI and SS within each temperature treatment and year were assessed using two-sided Student’s t-tests with nominal P-values. Maize yield was analyzed using two-way ANOVA with year and temperature treatment as factors, followed by Tukey’s HSD test within each year. Yield analyses were based on three plot-level observations per treatment combination (n = 3), with statistical inference conditional on the observed shelter environments. Exact P-values for pairwise comparisons and ANOVA results are presented in Tables S1 and S2. Statistical significance was denoted as ns, P ≥ 0.05; *, P < 0.05; **, P < 0.01; and ***, P < 0.001.

已删除重复说明及冗余的解释性表达，按照统计模型、组间比较、统计单位和显著性标准的顺序组织内容。保留一句关于统计推断范围的说明，避免与实际加温试验设计不一致。

**用户**

这个也很多余吧属于legend的不要写进来

**助手**

可以。显著性符号、P值的表格位置及样本量可以在图注和表注中说明，统计分析部分主要交代模型及检验方法即可。

> 2.8 Statistical analysis
>
> Two-way analysis of variance (ANOVA) was used to assess the effects of planting pattern, temperature treatment, and their interaction. Soybean yield and yield components were analyzed using three-way ANOVA to evaluate the effects of year, planting pattern, temperature treatment, and their interactions. Separate two-way ANOVAs were performed within each year. Differences between RI and SS within each temperature treatment were assessed using two-sided Student’s t-tests with nominal P-values. Maize yield was analyzed using two-way ANOVA for year, temperature treatment, and their interaction, followed by Tukey’s HSD test within each year.

这一版仅保留统计分析方法。关于小区重复、单棚加温及统计推断范围的说明，应保留在试验设计和相应表注中，无须在此重复。

**用户**

写全文用过的分析方法就行了不要再写产量的分析方法 了

**助手**

> 2.8 Statistical analysis
>
> Two-way analysis of variance (ANOVA) was used to evaluate the effects of planting pattern, temperature treatment, and their interaction. Three-way ANOVA was performed to assess the effects of year, planting pattern, temperature treatment, and their interactions. Differences between planting patterns within each temperature treatment were assessed using two-sided Student’s t-tests without multiplicity adjustment. Differences among temperature treatments within each year were evaluated using Tukey’s HSD test.

仅保留全文采用的统计分析方法，不再单独描述产量分析。各方法对应的指标、重复数及统计推断范围在相应图注、表注和试验设计中说明。

## 05｜优化产量结果

**用户**

Soybean yield showed a significant planting pattern × temperature interaction in the plot-level ANOVA (nominal P = 1.1093e-11), whereas the year × planting pattern × temperature interaction was not significant (P = 0.0542133; Table S1). In 2024, soybean yield in RI reached 2,687 kg ha⁻¹ under HT1, exceeding that in SS by 30.8% (P = 0.00101293). Under CK, yield in RI was 10.2% lower than in SS (P = 0.00864607), whereas the 3.0% difference under HT2 was not significant (P = 0.489924). In 2023, RI yielded 16.2% more than SS under HT1 (P = 0.00171451) and 9.2% less under CK (P = 0.00190159); the 2.4% lower yield under HT2 was not significant (P = 0.0527532; Figure 6; Table S1).

Effective plant density was significantly lower in RI than in SS under all temperature treatments in both years. In 2024, RI had significantly more seeds per plant than SS across temperature treatments. Under CK, seed number per plant was 18.9% higher in RI, whereas effective plant density and 100-seed weight were 19.7% and 5.9% lower, respectively. Under HT1, seed number per plant and 100-seed weight were 48.0% and 4.5% higher in RI, despite a 15.3% lower effective plant density. Under HT2, RI had 25.4% more seeds per plant but 19.0% lower effective plant density and 4.5% lower 100-seed weight. Based on the plot-level estimates, mean seed number per unit area in RI relative to SS was 4.5% lower under CK, 25.2% higher under HT1, and 1.7% higher under HT2.

Relative to CK in 2024, soybean yield under HT1 increased by 9.4% in RI but decreased by 24.9% in SS. Under HT2, the corresponding yield reductions were 2.8% and 10.0%. In RI, mean maize yield was lower under both heat treatments than under CK, with reductions of 31.4% under HT1 and 23.8% under HT2 in 2024 (Table S2).结果分析不用写p写清楚显著性就行了，加强结果部分逻辑性

**助手**

建议按照“总体产量响应—产量构成差异—单位面积粒数变化—相对于CK的产量响应”的逻辑组织结果，突出不同高温时期RI的产量表现及其构成特征。删除具体P值，但保留显著性描述及定量结果。

> Soybean yield was significantly affected by the interaction between planting pattern and temperature treatment, whereas the interaction among year, planting pattern, and temperature treatment was not significant (Table S1). Consistent yield response patterns were observed in both years (Figure 6). Under HT1, soybean yield in RI was significantly higher than that in SS by 16.2% in 2023 and 30.8% in 2024, reaching 2,687 kg ha⁻¹ in 2024. Under CK, RI yielded significantly less than SS by 9.2% and 10.2% in 2023 and 2024, respectively. Under HT2, soybean yield did not differ significantly between planting patterns in either year.
>
> Effective plant density was significantly lower in RI than in SS across all temperature treatments in both years, whereas seed number per plant was significantly higher in RI across all temperature treatments in 2024. Under CK, RI produced 18.9% more seeds per plant than SS but had 19.7% lower effective plant density and 5.9% lower 100-seed weight. Under HT1, despite a 15.3% reduction in effective plant density, RI exhibited significantly higher seed number per plant and 100-seed weight, exceeding those in SS by 48.0% and 4.5%, respectively. Under HT2, seed number per plant was 25.4% higher in RI, whereas effective plant density and 100-seed weight were 19.0% and 4.5% lower, respectively. Consequently, the calculated seed number per unit area in RI was 4.5% lower under CK, 25.2% higher under HT1, and 1.7% higher under HT2 than in SS (Table S1).
>
> Relative to the corresponding CK in 2024, soybean yield under HT1 increased by 9.4% in RI but decreased by 24.9% in SS. Under HT2, soybean yield decreased by 2.8% in RI and 10.0% in SS. In contrast to the soybean yield response in RI under HT1, maize yield was significantly reduced by both heat treatments, with reductions of 31.4% and 23.8% under HT1 and HT2, respectively, in 2024 (Table S2).

此次优化主要加强了三个层次的衔接：第一段突出两年产量响应的一致性；第二段围绕有效株密度、单株粒数和百粒重展开；第三段转向各高温处理与对应CK的比较，并补充玉米产量响应。相对于CK的变化仅报告变化幅度，不额外赋予未经检验的显著性，也不在结果部分提前展开生理机制解释。

**用户**

Soybean yield showed significant planting pattern × temperature and year × planting pattern × temperature interactions in the three-way ANOVA (Table S1). In 2024, soybean yield in RI reached 2,702 kg ha⁻¹ under HT1, significantly exceeding that in SS by 30.6%. Under CK, yield in RI was significantly lower than in SS by 10.5%, whereas the 3.1% difference under HT2 was not significant. The corresponding yield differences in 2023 followed the same pattern in direction: RI yielded 16.5% more than SS under HT1 and 9.4% and 3.2% less under CK and HT2, respectively, with significant differences in all three comparisons (Figure 6; Table S1).

Effective plant density was significantly lower in RI than in SS under all temperature treatments in both years. In 2024, RI had significantly more seeds per plant than SS across temperature treatments. Under CK, seed number per plant was 18.6% higher in RI, whereas effective plant density and 100-seed weight were 19.7% and 5.9% lower, respectively. Under HT1, seed number per plant and 100-seed weight were 47.7% and 4.5% higher in RI, despite a 15.3% lower effective plant density. Under HT2, RI had 25.4% more seeds per plant but 19.0% lower effective plant density and 4.5% lower 100-seed weight. Based on treatment means, the estimated seed number per unit area in RI relative to SS was 4.7% lower under CK, 25.1% higher under HT1, and 1.6% higher under HT2.

Relative to CK in 2024, soybean yield under HT1 increased by 10.0% in RI but decreased by 24.6% in SS. Under HT2, the corresponding yield reductions were 2.8% and 10.2%. In RI, maize yield was significantly lower under both heat treatments than under CK, with reductions of 31.4% under HT1 and 23.8% under HT2 in 2024 (Table S2).这是上个版本的，除了数据以外表达差别不要太大

**助手**

保留原版本的段落结构、叙述顺序及用词，仅更新数据和显著性结论，不进行大幅度改写。

> Soybean yield showed a significant planting pattern × temperature interaction in the three-way ANOVA, whereas the year × planting pattern × temperature interaction was not significant (Table S1). In 2024, soybean yield in RI reached 2,687 kg ha⁻¹ under HT1, significantly exceeding that in SS by 30.8%. Under CK, yield in RI was significantly lower than in SS by 10.2%, whereas the 3.0% difference under HT2 was not significant. The corresponding yield differences in 2023 followed the same pattern: RI yielded significantly more than SS by 16.2% under HT1 and significantly less by 9.2% under CK, whereas the 2.4% difference under HT2 was not significant (Figure 6; Table S1).
>
> Effective plant density was significantly lower in RI than in SS under all temperature treatments in both years. In 2024, RI had significantly more seeds per plant than SS across temperature treatments. Under CK, seed number per plant was 18.9% higher in RI, whereas effective plant density and 100-seed weight were 19.7% and 5.9% lower, respectively. Under HT1, seed number per plant and 100-seed weight were 48.0% and 4.5% higher in RI, despite a 15.3% lower effective plant density. Under HT2, RI had 25.4% more seeds per plant but 19.0% lower effective plant density and 4.5% lower 100-seed weight. Based on plot-level estimates, the mean seed number per unit area in RI relative to SS was 4.5% lower under CK, 25.2% higher under HT1, and 1.7% higher under HT2.
>
> Relative to CK in 2024, soybean yield under HT1 increased by 9.4% in RI but decreased by 24.9% in SS. Under HT2, the corresponding yield reductions were 2.8% and 10.0%. In RI, maize yield was significantly lower under both heat treatments than under CK, with reductions of 31.4% under HT1 and 23.8% under HT2 in 2024 (Table S2).

除数值更新外，仅有三处必要的实质性调整：年份×种植模式×温度的交互效应改为不显著；2023年HT2产量差异改为不显著；将单位面积粒数的计算依据由处理均值（treatment means）改为小区层级计算值（plot-level estimates）。其余表达基本与上一版保持一致，具体P值统一在附表中呈现。

**用户**

[选中前一版以温度处理组织的三段英文结果，见本节首次助手回复。]

翻译

**助手**

种植模式与温度处理的交互效应对大豆产量具有显著影响，而年份、种植模式与温度处理的三因素交互效应不显著（Table S1）。两个年份的大豆产量表现出一致的响应趋势（Figure 6）。HT1处理下，2023年和2024年RI的大豆产量分别较SS显著提高16.2%和30.8%，其中2024年RI产量达到2,687 kg ha⁻¹。CK条件下，2023年和2024年RI产量分别较SS显著降低9.2%和10.2%。HT2处理下，两个年份不同种植模式间的大豆产量均无显著差异。

两个年份各温度处理下RI的有效株密度均显著低于SS，而2024年各温度处理下RI的单株粒数均显著高于SS。CK条件下，RI的单株粒数较SS增加18.9%，但有效株密度和百粒重分别降低19.7%和5.9%。HT1处理下，尽管RI的有效株密度降低了15.3%，但其单株粒数和百粒重分别较SS显著提高48.0%和4.5%。HT2处理下，RI的单株粒数较SS增加25.4%，而有效株密度和百粒重分别降低19.0%和4.5%。据此计算，CK条件下RI的单位面积粒数较SS降低4.5%，而HT1和HT2处理下分别增加25.2%和1.7%（Table S1）。

与2024年各自的CK相比，HT1处理下RI的大豆产量增加9.4%，而SS降低24.9%；HT2处理下，RI和SS的大豆产量分别降低2.8%和10.0%。与HT1处理下RI的大豆产量响应不同，两种高温处理均显著降低了玉米产量，2024年HT1和HT2处理下玉米产量分别降低31.4%和23.8%（Table S2）。

**用户**

这两个版本哪个好

**助手**

**我更推荐第一版，即按照HT1、CK、HT2依次整合两个年份产量结果的版本。** 从学术论文Results部分的逻辑性来看，第一版更成熟。

| 比较维度 | 第一版（重新组织逻辑） | 第二版（保留原稿表达） |
|---|---|---|
| 结果组织 | 以温度处理为主线 | 以年份为主线 |
| 两年结果的一致性 | 更突出 | 相对分散 |
| HT1产量优势 | 直接突出两年增产幅度 | 先描述2024年，再补充2023年 |
| HT2产量差异 | 一句话概括两年均不显著 | 分年份重复描述 |
| 产量构成与产量的衔接 | 更自然 | 相对独立 |
| 与上一轮返修稿的一致性 | 较高 | 最高 |
| 学术表达与可读性 | 更好 | 较好 |

第一版最大的优势在于，你的核心科学问题是高温发生时期如何影响套作大豆的生殖补偿与产量形成，而不是年份之间的差异。因此，以温度处理为叙述主线更符合全文研究目标。

不过，第一版有两处措辞建议微调：将 *despite a 15.3% reduction in effective plant density* 改为 *despite a 15.3% lower effective plant density*；将 *Consistent yield response patterns* 改为 *Similar yield response patterns*，更加严谨，不将三因素交互效应不显著直接等同于两年响应完全一致。

最终建议采用第一版，并进行上述两处微调。

**用户**

给我优化以后的结果，防御性表达减弱一点

**助手**

> Soybean yield showed a significant planting pattern × temperature interaction, whereas the year × planting pattern × temperature interaction was not significant (Table S1). Similar yield response patterns were observed in both years (Figure 6). Under HT1, soybean yield in RI was significantly higher than that in SS by 16.2% in 2023 and 30.8% in 2024, reaching 2,687 kg ha⁻¹ in 2024. Under CK, soybean yield in RI was significantly lower than that in SS by 9.2% and 10.2% in 2023 and 2024, respectively. Under HT2, soybean yield did not differ significantly between planting patterns in either year.
>
> Effective plant density was significantly lower in RI than in SS across all temperature treatments in both years, whereas seed number per plant was significantly higher in RI across all temperature treatments in 2024. Under CK, RI had 18.9% more seeds per plant than SS, with 19.7% lower effective plant density and 5.9% lower 100-seed weight. Under HT1, seed number per plant and 100-seed weight were significantly higher in RI than in SS by 48.0% and 4.5%, respectively, while effective plant density was 15.3% lower. Under HT2, RI had 25.4% more seeds per plant than SS, with 19.0% lower effective plant density and 4.5% lower 100-seed weight. The resulting seed number per unit area in RI was 4.5% lower under CK and 25.2% and 1.7% higher under HT1 and HT2, respectively, than in SS (Table S1).
>
> Relative to the corresponding CK in 2024, soybean yield under HT1 increased by 9.4% in RI but decreased by 24.9% in SS. Under HT2, soybean yield decreased by 2.8% in RI and 10.0% in SS. Maize yield in RI was significantly lower under both heat treatments than under CK, with reductions of 31.4% and 23.8% under HT1 and HT2, respectively, in 2024 (Table S2).

这一版进一步减少了转折性和防御性表达，删除了 *despite*、*in contrast to* 等带有解释倾向的措辞，直接呈现产量及其构成指标的变化。全文保持客观的结果描述，不提前引入机制解释，也未改变任何数据和显著性结论。

## 06｜附表版式恢复与A/B拆分

**用户**

并且s1、2是在原基础上额外提供p值，原来三线表的格式不要改，重新写两个附表即可

**助手**

已按照原始S1、S2的三线表格式重新制作，两张附表各占一页，不再拆分为A、B两个子表。

输出：`Supplementary_Table_S1_original_format.docx`、`Supplementary_Table_S2_original_format.docx`。

本次修改遵循以下原则：保留原表列数、指标顺序、合并单元格及显著性上标字母；使用最新版产量数据及统计结果；在组间比较结果下方补充确切P值；保留ANOVA的F值及显著性星号，在括号内补充对应P值；保留Times New Roman字体，无竖线、无底色、无黄色高亮。

S1按照最初版本保留有效株密度、单株粒数、百粒重及产量四项指标，不额外增加单株荚数列。为容纳新增P值，略微缩小了S1的字号。两份文件均已完成排版检查，可作为此次返修的独立附表上传。

**用户**

这样好保持原有三线表不变为a单独都加个b说明p

**助手**

已按要求重新制作，**A保留原有三线表格式，B单独提供确切P值**，不改变原表的数据排列及阅读习惯。

输出：`Supplementary_Table_S1_AB.docx`、`Supplementary_Table_S2_AB.docx`。

| 附表 | 内容 |
|---|---|
| Table S1A | 大豆产量及产量构成、Mean ± SD、显著性字母及三因素ANOVA的F值 |
| Table S1B | t检验及三因素ANOVA的确切P值 |
| Table S2A | 玉米产量、Mean ± SD、显著性字母及双因素ANOVA的F值 |
| Table S2B | Tukey多重比较及双因素ANOVA的确切P值 |

所有数据沿用上一版最终统计结果，本次仅调整呈现形式，不改变统计方法。保留原表字体、列宽、合并单元格及横线格式。

考虑到可读性，S1分为两页，S2保留在一页，均已完成排版检查。建议使用这一版本提交，既保留原稿附表的结构，又满足编辑补充确切P值的要求。

## 07｜投稿系统文件分类

**用户**

[附件：Frontiers上传界面截图。]

需要把table放进manuscript里面吗

**助手**

**不需要将Table S1和Table S2放入Manuscript正文文件中。** 这两张表属于补充材料（Supplementary Tables），应分别上传至左下角的 Supplementary files 栏目。正文中保留对Table S1和Table S2的引用即可。

根据 [Frontiers官方投稿指南](https://www.frontiersin.org/guidelines/author-guidelines)，补充材料可以独立上传，支持Word、Excel、CSV及PDF格式，且应包含完整表题和表注，不保留黄色高亮、修订痕迹及行号。

| 上传栏目 | 文件 | 数量 |
|---|---|---:|
| Manuscript | 最新修订稿Word及对应PDF | 2 |
| Figures | Figure 1–7，300 dpi TIFF | 7 |
| Supplementary files | 最新版Table S1（A+B）、Table S2（A+B） | 2 |
| Review only files | 审稿回复、编辑要求的其他审核材料（如需要） | 按需 |

### 注意：你的Figure 6和Figure 7上传顺序反了

| 系统编号 | 实际上传文件 | 状态 |
|---|---|---|
| Figure 6 | Figure7_flower_pod_300dpi.TIFF | 错误 |
| Figure 7 | Figure6_yield_2023_2024_300dpi.TIFF | 错误 |

需要重新调整为Figure 6：大豆产量图；Figure 7：花荚动态及温室试验图。同时确认Figure 6使用的是此次重新统计后的最终产量数据。

建议删除目前Word末尾的S1和S2实体表格，保留正文中的引用以及主图图注，再将修改后的Word转换为PDF，保证两个文件内容完全一致。这样可以避免补充材料重复出现，也避免不同版本附表之间产生数据不一致的问题。

## 08｜第一次提交前全文核查

**用户**

还有说明需要修改的吗

附件：`manuscript_返修12.16.docx`

**助手**

我重新检查了你刚上传的13页《manuscript_返修12.16.docx》，并与最新版Table S1、S2及产量数据进行了对照。

**目前正文的主要产量数据和结论已经统一，但还不建议立即提交。** 剩余问题主要集中在Figure 6、统计方法的完整性及少量文字细节，不需要大幅度重写全文。

### 一、必须修改的内容

1. Figure 6仍存在旧版显著性结果。重新使用36条大豆小区产量记录计算了分年份双因素ANOVA：

| 因素 | 2023 | 2024 |
|---|---|---|
| P（种植模式） | ns | ns |
| T（温度处理） | *** | ** |
| P × T | *** | *** |

最新的组间显著性字母应为：

| 年份 | 处理 | SS | RI |
|---|---|---|---|
| 2023 | CK | a | b |
| 2023 | HT1 | b | a |
| 2023 | HT2 | a | a |
| 2024 | CK | a | b |
| 2024 | HT1 | b | a |
| 2024 | HT2 | a | a |

目前可查阅的三个Figure 6 TIFF版本中，2023年HT2仍标注为a、b，2024年的ANOVA标注也尚未更新。必须确认你最终上传的Figure 6已经重新绘制，否则编辑此次指出的统计问题仍会出现。

2. 第223–224行：遗漏单位面积。原文：

> The seed number in RI was 4.5% lower under CK and 25.2% and 1.7% higher under HT1 and HT2, respectively, than in SS.

这里必须明确是单位面积粒数，而不是单株粒数，否则会与前一句的结果产生矛盾。建议修改为：

> Seed number per unit area in RI was 4.5% lower under CK and 25.2% and 1.7% higher under HT1 and HT2, respectively, than in SS (Table S1).

3. 第228行：重复句号。原文结尾为 `(Table S2)..`，删除一个句号即可。

### 二、统计方法和试验设计需要补充的内容

4. 2.8 Statistical analysis。目前统计方法遗漏了Figure S2中采用的Welch’s t-test，以及年份与温度处理的双因素ANOVA。建议仍然保持简洁，只交代全文使用过的分析方法。

> 2.8 Statistical analysis
>
> Two-way analysis of variance (ANOVA) was used to evaluate the effects of planting pattern and temperature treatment or year and temperature treatment, and their interactions. Three-way ANOVA was performed to assess the effects of year, planting pattern, temperature treatment, and their interactions. Differences between planting patterns within each temperature treatment were assessed using two-sided Student’s t-tests without multiplicity adjustment. Multiple comparisons were performed using Tukey’s HSD test. Welch’s t-tests were used to compare light conditions inside and outside the shelter.

不需要再单独展开产量分析方法，也不需要重复图注中的显著性符号。

5. 2.7 Yield and yield components。目前这一节只介绍了大豆测产方法，没有介绍玉米测产方法。建议补充玉米的实际收获面积、取样方式、产量计算方法及籽粒含水率标准。具体内容需要依据你的实际测产记录，不能直接套用大豆的测产方法。

6. Figure 2–5的重复数需要核实。此前统计分析Excel中的实际统计记录数与现有图注存在以下差异：

| 指标 | 当前Word图注 | Excel中的实际统计记录数 |
|---|---:|---:|
| 叶片数 | 3 | 6–17 |
| LAI | 3 | 6–9 |
| 光合指标 | 3 | 3–5 |
| 抗氧化指标 | 3 | 2 |
| 干物质 | 3 | 3 |
| 蔗糖 | 3 | 2 |
| 可溶性糖 | 3 | 2 |
| 花荚最终统计 | 5 | 5 |

需要区分小区重复、单株子样本和实际参与统计检验的观测值。尤其是抗氧化指标和糖类指标，原始统计文件明确显示每组只有两个观测值。如果此次绘图仍使用这份数据，Figure 4和Figure 5不能统一标注n = 3。另外，单个温度处理仅对应一个加温棚的统计推断限制，建议在2.2试验设计或讨论部分统一说明一次，避免在各章节重复。

### 三、其他细节优化

| 位置 | 当前问题 | 修改建议 |
|---|---|---|
| Abstract，第11行 | Soybean yield was estimated | 改为 Soybean yield was determined |
| 2.8，第162行 | Student’ s t-tests | 删除多余空格 |
| 4.3，第322、324行 | estimated seed number per unit area | 改为 seed number per unit area，与方法统一 |
| Figure 5图注 | P同时表示pod和planting pattern | 将器官缩写改为L、S、Pd，并同步修改图件 |
| Figure 6图注 | Exact pairwise P-values are provided in Table S1. | 可具体写为Table S1B |
| Figure S2 | 现有TIFF仍使用RC缩写 | 检查最终上传图是否已改为RI |
| Figure S2 | 正文报告日最高、最低温度，现有图展示日均温度 | 核对最新图件与3.1及图注是否一致 |
| 第13页 | 空白页 | 删除文末多余空段落 |

### 四、目前不需要再修改的部分

摘要中的产量变化百分比、3.5产量结果及主要显著性结论、4.3产量补偿相关讨论、大豆和玉米产量的主要科学结论、S1和S2的正文引用、S1和S2独立上传的文件组织方式、作者顺序已与最新版产量附表保持一致。

### 五、是否可以提交

从文章整体逻辑、结果表达和产量统计修订来看，已经基本完成此次返修，不建议继续大规模润色。但正式提交前，最需要解决的是Figure 6统计结果、Figure 2–5实际样本量、玉米测产方法及Figure S2与正文的一致性。当前检查基于上传的Word及现有可读取的数据和图件，尚未核实是否另有更新后的Figure 6和其他最终绘图文件。

## 09｜Figure 6图注

**用户**

Figure 6. Soybean yield in 2023 (A) and 2024 (B). Values are means ± SE (n = 3). SS, sole soybean; RI, relay intercropping; CK, control; HT1 and HT2, heat treatments at V5 and R1, respectively. Different letters indicate differences between SS and RI within each year and temperature treatment (two-sided Student’s t-test, nominal P < 0.05). P, planting pattern; T, temperature; P × T, interaction in within-year two-way ANOVA. ns, not significant; *P < 0.05; **P < 0.01; ***P < 0.001. Exact pairwise P-values are provided in Table S1.给我修改以后的版本

**助手**

> Figure 6. Soybean yield in 2023 (A) and 2024 (B). Values are means ± SE (n = 3 plots). SS, sole soybean; RI, relay intercropping; CK, control; HT1 and HT2, 14-day heat treatments initiated at V5 and R1, respectively. Different letters indicate significant differences between SS and RI within each year and temperature treatment (two-sided Student’s t-test, nominal P < 0.05). P, planting pattern; T, temperature treatment; P × T, their interaction in the two-way ANOVA for each year. ns, not significant; *P < 0.05; **P < 0.01; ***P < 0.001. Exact P-values for pairwise comparisons are provided in Table S1B.

明确了三个小区重复、14天加温处理及显著性字母的比较范围，并将确切P值的引用更新为Table S1B。保留原有图注结构及统计方法。

## 10｜删除空白页

**用户**

删除最后一个空白页，现在这个版本能不能提交了

附件：`manuscript_返修12.16(2).docx`

**助手**

已删除最后一个空白页，全文由13页调整为12页，保留原有正文、黄色高亮、连续行号及排版。已重新渲染并检查全部12页，确认没有内容丢失。

输出文件：`manuscript_返修12.16_去空白页.docx`

### 现在是否可以提交？

已经接近最终提交状态，但还有几处需要确认。

| 检查项目 | 当前状态 |
|---|---|
| 作者姓名及顺序 | 已修改 |
| 摘要产量数据 | 已统一 |
| 大豆产量结果与讨论 | 已统一 |
| 单位面积粒数表达 | 已修正 |
| Figure 6图注 | 已更新 |
| S1、S2附表及P值 | 已完成 |
| 黄色高亮及连续行号 | 已保留 |
| 最后一页空白页 | 已删除 |

1. 玉米结果被删除了。最新版3.5节不再报告玉米产量，也没有引用Table S2，但讨论中仍提及玉米减产。建议在3.5节末尾恢复一句：

> Maize yield in RI was lower under HT1 and HT2 than under CK by 31.4% and 23.8%, respectively, in 2024 (Table S2).

同时核实玉米收获日期与HT2处理时间的关系，避免将处理间差异直接归因于高温。

2. Figure 6图注末尾有重复句号。将 `Table S1B..` 改为 `Table S1B.`。
3. 统计方法仍有遗漏。2.8节尚未列出年份与温度处理的双因素ANOVA以及Welch’s t-test。
4. 确认最终图件和实际重复数。尤其是Figure 6的最新显著性标注，以及Figure 4、5的实际样本量是否支持图注中的n = 3。此次没有收到更新后的图件及相应原始统计记录，因此还不能确认这两项已经解决。

此外，玉米测产方法仍需依据实际测产记录补充。单棚加温的统计推断限制已在新版S1B、S2B表注中说明，正文宜保持相同的解释口径。

总体判断：不需要再大规模修改语言和文章结构。完成上述核查后，即可进入正式返修提交。本次Word仅删除空白页，没有擅自修改你已经确定的正文内容。

**用户**

> 2.8节尚未列出年份与温度处理的双因素ANOVA以及Welch’s t-test。

如何更改

**助手**

建议直接替换为以下版本，保留原来的简洁表达，仅补充遗漏的统计分析方法，不再针对各指标单独展开。

> 2.8 Statistical analysis
>
> Two-way analysis of variance (ANOVA) was used to evaluate the effects of planting pattern and temperature treatment, or year and temperature treatment, and their interactions. Three-way ANOVA was performed to assess the effects of year, planting pattern, temperature treatment, and their interactions. Differences between planting patterns within each temperature treatment were assessed using two-sided Student’s t-tests without multiplicity adjustment. Differences among temperature treatments within each year were evaluated using Tukey’s HSD test. Welch’s t-tests were used to compare light conditions inside and outside the shelter.

相比原版本，仅增加两项内容：年份×温度处理的双因素ANOVA（对应Table S2）；Welch’s t-test（对应Figure S2B）。其余统计方法保持不变，显著性标准、重复数及误差棒类型仍在相应图注和表注中说明。

## 11｜27条参考文献核查

**用户**

确认每一条参考文献是否引用正确是否真实可查

**助手**

我以你最后上传的《manuscript_返修12.16(2).docx》为准，逐条检索了参考文献，并对照正文中的引用位置进行核查。

**总体结论：27条参考文献均真实可查，其中26篇为期刊论文，1篇为研究报告。未发现虚构文献、错误DOI指向其他论文或明显的文献引用错配。**

不过，个别作者姓名缩写需要修正，少数正文引用的论述范围可以进一步精确化。核查主要依据期刊出版商官网、PubMed及权威文献数据库，而非仅依赖其他论文中的二次引用。

### 一、逐条核查参考文献

| 序号 | 参考文献 | 期刊及出版信息 | 真实性 | 引用适切性 |
|---:|---|---|---|---|
| 1 | Ali et al., 2022 | Plant Reproduction, 35: 179–188 | [已核实](https://doi.org/10.1007/s00497-022-00439-2) | 正确：同化物竞争与荚粒发育 |
| 2 | Alsajri et al., 2020 | Agronomy Journal, 112: 194–204 | [已核实](https://doi.org/10.1002/agj2.20034) | 正确，作者缩写需修改 |
| 3 | Burroughs et al., 2023 | Journal of Experimental Botany, 74: 1629–1641 | [已核实](https://doi.org/10.1093/jxb/erac503) | 正确：高温下产量构成 |
| 4 | Chen et al., 2024 | Agriculture, Ecosystems & Environment, 369: 109030 | [已核实](https://doi.org/10.1016/j.agee.2024.109030) | 正确：套作恢复生长及产量 |
| 5 | Djanaguiraman et al., 2013 | Journal of Agronomy and Crop Science, 199: 171–177 | [已核实](https://doi.org/10.1111/jac.12005) | 正确：高温、花粉活性与结荚 |
| 6 | Djanaguiraman et al., 2019 | Plant, Cell & Environment, 42: 321–336 | [已核实](https://doi.org/10.1111/pce.13421) | 正确：高温与生殖成功 |
| 7 | Egli, 2005 | Journal of Agronomy and Crop Science, 191: 283–291 | [已核实](https://doi.org/10.1111/j.1439-037X.2005.00171.x) | 正确：开花时间与结荚 |
| 8 | Fan et al., 2018 | PLOS ONE, 13: e0198159 | [已核实](https://doi.org/10.1371/journal.pone.0198159) | 正确：荫蔽与复光恢复 |
| 9 | Fehr and Caviness, 1977 | Iowa State University, Special Report 80 | [已核实](https://agris.fao.org/search/en/providers/122535/records/65dde470b766d82b18fae14c) | 正确：大豆生育时期划分 |
| 10 | Hansen and Shibles, 1978 | Agronomy Journal, 70: 47–50 | [已核实](https://doi.org/10.2134/agronj1978.00021962007000010012x) | 正确：花荚形成及脱落 |
| 11 | Kim et al., 2020 | Agronomy, 10: 414 | [已核实](https://doi.org/10.3390/agronomy10030414) | 高度吻合：高温后期开花及结荚贡献 |
| 12 | Li et al., 2024 | Journal of Plant Physiology, 293: 154167 | [已核实](https://doi.org/10.1016/j.jplph.2023.154167) | 高度吻合：短期高温与空间产量补偿 |
| 13 | Li et al., 2023 | The Crop Journal, 11: 1921–1930 | [已核实](https://doi.org/10.1016/j.cj.2023.05.011) | 正确：套作、叶片持绿及灌浆 |
| 14 | Lima et al., 2026 | Journal of Agronomy and Crop Science, 212: e70151 | [已核实](https://doi.org/10.1111/jac.70151) | 高度吻合：花数量与脱落的可塑性 |
| 15 | Liu et al., 2017 | Field Crops Research, 200: 38–46 | [已核实](https://doi.org/10.1016/j.fcr.2016.10.003) | 正确：套作光环境与形态建成 |
| 16 | Liu et al., 2019 | Frontiers in Plant Science, 10: 938 | [已核实](https://doi.org/10.3389/fpls.2019.00938) | 正确：豆科作物高温生殖障碍 |
| 17 | Luo et al., 2024 | The Plant Journal, 118: 2188–2201 | [已核实](https://doi.org/10.1111/tpj.16738) | 高度吻合：玉米收获后复光促进大豆开花 |
| 18 | Luo et al., 2026a | Plant, Cell & Environment, 49: 246–260 | [已核实](https://doi.org/10.1111/pce.70214) | 正确：冠层结构、复光恢复与产量形成 |
| 19 | Luo et al., 2026b | Journal of Integrative Agriculture, 在线发表 | [已核实](https://doi.org/10.1016/j.jia.2026.05.033) | 高度吻合：套作品种与花荚空间分布 |
| 20 | Nico et al., 2016 | Journal of Experimental Botany, 67: 365–377 | [已核实](https://doi.org/10.1093/jxb/erv475) | 正确：光周期、辐射与节位结荚 |
| 21 | Oh-e et al., 2007 | Japanese Journal of Crop Science, 76: 433–444 | [已核实](https://doi.org/10.1626/jcs.76.433) | 正确：增温、花荚及干物质生产 |
| 22 | Raza et al., 2020 | Scientific Reports, 10: 21910 | [已核实](https://doi.org/10.1038/s41598-020-78719-y) | 正确：种植带宽与种间竞争 |
| 23 | Siebers et al., 2015 | Global Change Biology, 21: 3114–3125 | [已核实](https://doi.org/10.1111/gcb.12935) | 高度吻合：氧化胁迫恢复与持续减产 |
| 24 | Sita et al., 2017 | Frontiers in Plant Science, 8: 1658 | [已核实](https://doi.org/10.3389/fpls.2017.01658) | 正确：豆科作物高温适应机制 |
| 25 | Thomey et al., 2019 | Global Change Biology, 25: 4352–4368 | [已核实](https://doi.org/10.1111/gcb.14796) | 正确，个别引用位置可优化 |
| 26 | Wu et al., 2022 | Food and Energy Security, 11: e350 | [已核实](https://doi.org/10.1002/fes3.350) | 高度吻合：玉米收获后恢复生长 |
| 27 | Yashima et al., 2005 | Plant Production Science, 8: 139–144 | [已核实](https://doi.org/10.1626/pps.8.139) | 正确：源库比与大豆结荚 |

全部参考文献都可以保留，无须因为真实性问题删除或替换任何一篇。

### 二、参考文献著录信息需要修改的地方

1. Alsajri et al. (2020)：两位作者姓名缩写错误。[注：原回复如此表述，随后已更正为仅一处错误，见下方问答。]

| 作者全名 | 当前稿件 | 正确写法 |
|---|---|---|
| J. Trenton Irby | Irby, J. T. | Irby, J. T. |
| L. Jason Krutz | Krutz, J. L. | Krutz, L. J. |

以Wiley出版商提供的作者姓名及引用信息为准，Irby原有缩写正确，Krutz的缩写顺序需要调整。建议将该条参考文献统一修改为：

> Alsajri, F. A., Wijewardana, C., Irby, J. T., Bellaloui, N., Krutz, L. J., Golden, B., et al. (2020). Developing functional relationships between temperature and soybean yield and seed quality. Agron. J. 112, 194–204. doi: 10.1002/agj2.20034

2. 几篇跨年度出版的文献：原稿年份正确。

| 文献 | 首次在线发表年份 | 正式卷期年份 | 当前引用 |
|---|---:|---:|---|
| Djanaguiraman et al. | 2018 | 2019 | 正确 |
| Burroughs et al. | 2022 | 2023 | 正确 |
| Li et al. | 2023 | 2024 | 正确 |
| Luo et al.（PCE） | 2025 | 2026 | 正确 |
| Wu et al. | 2021 | 2022 | 正确 |
| Lima et al. | 2025 | 2026 | 正确 |

尤其是Luo et al. (2026a)，该论文于2025年9月28日在线发表，正式编入2026年第49卷第1期，页码246–260。当前引用完全正确。

3. Luo et al. (2026b)：在线发表信息正确。这篇Journal of Integrative Agriculture论文于2026年5月25日在线发表，DOI及前六位作者的顺序均与当前参考文献一致。可以继续保留在线发表的著录方式。
4. Djanaguiraman et al. (2019)：题名中的Merril不必修改。原始出版商的论文题名确实使用了 *Glycine max L. Merril*。参考文献应忠实保留原始论文题名，不建议自行修改。

### 三、正文引用与原始文献结论的匹配性

这是比参考文献是否真实存在更重要的部分。

| 正文论述 | 对应文献 | 核查评价 |
|---|---|---|
| 开花期高温损害花粉功能及结荚 | Djanaguiraman et al., 2013, 2019 | 直接支持 |
| 氧化胁迫恢复后仍可能减产 | Siebers et al., 2015 | 直接支持 |
| 高温影响取决于生育时期及强度 | Thomey et al., 2019 | 直接支持 |
| 花荚形成和保留是不同的生殖过程 | Hansen and Shibles, 1978；Egli, 2005；Lima et al., 2026 | 支持 |
| 高温延长开花，但后期开花未必增加最终荚数 | Kim et al., 2020 | 直接支持 |
| 不同植株区域的产量补偿 | Li et al., 2024 | 直接支持 |
| 玉米收获后的复光与大豆恢复 | Fan et al., 2018；Wu et al., 2022 | 直接支持 |
| 复光促进套作大豆开花 | Luo et al., 2024 | 直接支持 |
| 不同品种的花荚分布与生殖表现 | Luo et al., 2026b | 支持 |

其中，Kim et al. (2020)特别适合你的研究。原文明确表明高温增加了后期开花数量，但多数晚期开花未能形成有效豆荚，对最终荚数贡献有限。这与你区分开花恢复、生殖补偿及最终产量的研究逻辑高度契合。引言部分暂未发现需要实质性调整的参考文献引用。

Discussion 4.1：目前引用的Hansen and Shibles、Egli、Lima、Kim、Li以及Djanaguiraman等文献均具有较好的对应关系。关于套作种植几何结构、光质及种间竞争的论述，Liu et al. (2017)、Fan et al. (2018)和Raza et al. (2020)能够共同支持。无需调整。

Discussion 4.2：目前引用的Fan、Wu、Luo、Yashima、Nico和Ali等论文基本准确。

| 文献 | 主要证据 |
|---|---|
| Yashima et al., 2005 | 调节源库比及细胞分裂素，研究结荚响应 |
| Nico et al., 2016 | 调节光周期和辐射条件，研究节位尺度的果实发育与结荚 |
| Ali et al., 2022 | 研究早期种子发育阶段的同化物竞争及荚粒生长 |

它们能够支持同化物供应与生殖库发育之间的联系，但不能直接证明你试验中蔗糖运输通量增加。当前稿件已经区分糖浓度与同化物运输，处理得当。

不过，有一处引用建议进一步精确化。当前原文：

> Field studies have shown that recovery from oxidative stress does not necessarily prevent soybean yield loss following reproductive-stage heat exposure (Siebers et al., 2015; Thomey et al., 2019).

Siebers et al. (2015)直接研究了氧化胁迫恢复与减产之间的关系，而Thomey et al. (2019)主要研究热浪强度、生育时期、碳同化与产量响应，并不是这句话最直接的证据。建议简化为：

> Field studies have shown that recovery from oxidative stress does not necessarily prevent soybean yield loss following reproductive-stage heat exposure (Siebers et al., 2015).

Thomey et al. (2019)在引言中已有恰当引用，因此这里删除不会产生未引用文献。

Discussion 4.3：Oh-e et al. (2007)、Alsajri et al. (2020)、Burroughs et al. (2023)、Li et al. (2023)及Chen et al. (2024)均与相关论述匹配。特别是Burroughs et al. (2023)，直接分析了叶面积指数、荚形成、种子大小及收获指数对高温减产的贡献，能够很好地支撑你从单株生殖生产力转向群体产量形成的讨论。不需要更换参考文献。

### 四、正文与参考文献列表的一致性

| 核查项目 | 结果 |
|---|---|
| 参考文献总数 | 27条 |
| 真实可检索文献 | 27条 |
| 虚构或无法找到对应记录的文献 | 0条 |
| DOI指向其他论文 | 未发现 |
| 重复参考文献 | 未发现 |
| 正文引用但未列入References | 未发现 |
| 列入References但正文未引用 | 未发现 |
| 2026a、2026b区分 | 正确 |
| 作者字母排序 | 正确 |
| 明确发现的作者缩写错误 | 1处 |
| 建议优化的正文引用 | 1处 |

### 五、最终修改建议

1. 将Alsajri et al. (2020)中的 `Krutz, J. L.` 改为 `Krutz, L. J.`。
2. 将4.2节关于氧化胁迫恢复的引用简化为 `(Siebers et al., 2015)`。
3. 统一参考文献中超过六位作者时使用et al.的格式。

参考文献真实性方面不存在阻碍投稿的问题。整体文献选择与文章的高温时期、生殖补偿、复光恢复和产量形成主线具有较高的匹配度，无须再大规模增加或替换文献。需要说明的是，本次所有27条文献均已核实出版或馆藏记录，但部分付费论文只能查阅出版信息、摘要及公开内容，因此不能将此次核查等同于27篇全文的逐句原文审计。

**用户**

> Irby, J. T. Irby, J. T.

有啥区别啊

**助手**

没有任何区别。`Irby, J. T.` 原本就是正确的，不需要修改。上一条回复中“两位作者姓名缩写错误”的表述有误，实际只有一处需要修改：原文：Krutz, J. L.；正确：Krutz, L. J.。其他作者姓名保持不变即可。

**用户**

> 统一参考文献中超过六位作者时使用et al.的格式。

frontiers是这样要求的吗

**助手**

是的。Frontiers官方投稿指南明确要求，参考文献作者超过6位时，列出前6位作者，其余以“et al.”代替。

官方原文：

> The names of the first six authors followed by et al. and the DOI (when available) should be provided.

来源：[Frontiers Author Guidelines — References](https://www.frontiersin.org/guidelines/author-guidelines)。

| 作者数量 | 正文引用 | References著录 |
|---|---|---|
| 1位 | Smith (2024) | 列出全部作者 |
| 2位 | Smith and Jones (2024) | 列出全部作者 |
| 3–6位 | Smith et al. (2024) | 列出全部作者 |
| 7位及以上 | Smith et al. (2024) | 前6位作者 + et al. |

根据当前参考文献列表，有以下3篇需要统一作者数量格式：Alsajri et al. (2020)：8位作者；Djanaguiraman et al. (2019)：原稿列出7位作者；Fan et al. (2018)：已经使用et al.，无须修改。此外，建议将所有参考文献中的期刊名称缩写、卷页格式和DOI格式保持统一。

因此，前六位作者加et al.并非我个人的排版建议，而是Frontiers官方规定的参考文献格式。

**用户**

> 将Alsajri et al. (2020)中的 Krutz, J. L. 改为 Krutz, L. J.。
>
> 将4.2节关于氧化胁迫恢复的引用简化为 (Siebers et al., 2015)。

针对这两处修改其他不变

附件：`manuscript_返修12.16_去空白页(2).docx`

**助手**

已完成指定的两处核查与修改。

- 参考文献：你最新上传的Word中已正确写为 `Krutz, L. J.`，因此保持不变。
- 4.2节：已将引用简化为 `(Siebers et al., 2015)`。

其余正文、数据、参考文献、黄色高亮及排版均保持不变。全文仍为12页，已完成文件差异核对及排版检查。

输出文件：`manuscript_返修12.16_参考文献修正.docx`

## 12｜最后一次全文核查

**用户**

还有什么需要修改的吗

**助手**

我再次核查了最新的《manuscript_返修12.16_参考文献修正.docx》、Table S1、S2及现有统计数据。

从文章语言、整体结构、参考文献和大豆产量数据来看，已经不需要再进行大规模修改。目前剩余问题主要是统计结果与图件的一致性，而不是论文写作质量。

| 检查项目 | 当前状态 | 修改建议 |
|---|---|---|
| 摘要 | 无明显问题 | 保持不变 |
| Introduction | 无明显问题 | 保持不变 |
| 2.8 统计分析 | 已补充完整 | 保持不变 |
| 3.5 大豆产量 | 与S1一致 | 保持不变 |
| 玉米产量 | 正文缺少S2引用 | 恢复相关结果 |
| Figure 6 | 现有TIFF仍为旧统计结果 | 必须更新 |
| Figure 2–5 | 部分实际记录数与图注不一致 | 核实重复数 |
| Discussion | 逻辑及数据基本一致 | 无须重写 |
| 参考文献真实性 | 已核查 | 无须更换 |
| 参考文献格式 | 个别作者数量格式未统一 | 建议修改 |
| 作者顺序 | 已统一 | 保持不变 |
| 文件排版 | 12页，无空白页 | 保持不变 |

### 建议完成的具体修改

1. 恢复玉米产量结果。在3.5节最后增加：

> Maize yield in RI was 31.4% and 23.8% lower under HT1 and HT2, respectively, than under CK in 2024 (Table S2).

否则Table S2在全文中没有明确引用。同时，2.7节需要补充实际玉米测产方法，并核实玉米收获时间与加温时期的关系。

2. 确认Figure 6。再次使用36条小区产量记录复算了双因素ANOVA：

| 因素 | 2023 P值 | 2024 P值 |
|---|---:|---:|
| P | 0.465865 | 0.059484 |
| T | 0.000003301 | 0.003948 |
| P × T | 0.000000182 | 0.000007 |

因此，最终图片应标注：2023：T: ***，P: ns，T × P: ***；2024：T: **，P: ns，T × P: ***；2023和2024的HT2组均为a、a。同时，柱状图误差棒必须采用最新版三个小区的SE，而不是原单株数据计算的SE。

3. 样本量与统计单位。我再次检查了原统计Excel中的“统计_输入记录”和“统计_说明”工作表，确认抗氧化及糖类指标每组只有两个实际统计记录，部分干物质数据还涉及均值填充。如果最终图件仍基于这些记录，Figure 4和Figure 5就不能统一标注n = 3。均值填充也不能作为独立实测重复参与显著性检验。这是目前尚未解决的实质性统计问题。

4. 单棚试验的统计说明。新版S1B和S2B已经说明了统计推断范围，建议正文2.8节也保留一句简短说明：

> Statistical inference for temperature effects was conditional on the observed shelter environments.

只需要这一句话，不必反复强调试验局限性。

其他可选优化：Alsajri et al. (2020)统一为前六位作者加et al.；Figure 2–5中的`n= 3`统一为`n = 3`；投稿系统中确认Author contributions已经完整填写；上传前确保Word和PDF为同一版本；确认Figure 6、7的上传顺序正确。

论文已经达到可以进行最终提交准备的阶段，但我还不能确认全部统计结果均已满足提交要求。当前最值得投入时间的是核对Figure 6最终图片、Figure 2–5真实重复数，以及玉米测产记录。至于摘要、引言、讨论和参考文献，建议停止反复润色，保持现有版本即可。

## 13｜最新版Figure 6核查

**用户**

这个f6是更新的

附件：`Figure6_yield_2023_2024_300dpi.tiff`

**助手**

已检查你刚上传的最新版Figure 6，这张图已经正确更新，与最新版正文及Table S1的统计结果一致。

| 年份 | 处理 | SS | RI | 核查结果 |
|---|---|---|---|---|
| 2023 | CK | a | b | 正确 |
| 2023 | HT1 | b | a | 正确 |
| 2023 | HT2 | a | a | 正确 |
| 2024 | CK | a | b | 正确 |
| 2024 | HT1 | b | a | 正确 |
| 2024 | HT2 | a | a | 正确 |

| 因素 | 2023 | 2024 | 核查结果 |
|---|---|---|---|
| T | *** | ** | 正确 |
| P | ns | ns | 正确 |
| T × P | *** | *** | 正确 |

数据及图片格式核查：柱高与最新版产量均值一致；误差棒长度与最新版SE在视觉上吻合；RI、SS配色及处理顺序正确；显著性字母与误差棒无重叠；TIFF格式，300 dpi；像素尺寸为2125 × 1185，实际宽度约18 cm，符合投稿页面要求；与最新版Figure 6图注一致。

Figure 6可以直接上传，无须再次修改。此前指出的Figure 6统计结果不一致的问题已经解决。目前剩余需要确认的主要是Figure 2–5的实际统计重复数、玉米测产方法及Table S2的正文引用。

## 14｜关键词核对

**用户**

关键词和12.3的比较有变化吗

**助手**

没有变化。已直接核对12月3日返修稿和12月16日最新参考文献修正稿，6个关键词的内容、拼写及排列顺序完全一致。

| Keywords | 中文含义 |
|---|---|
| soybean | 大豆 |
| heat stress | 高温胁迫 |
| relay strip cropping | 带状套作 |
| reproductive formation | 生殖器官形成 |
| reproductive retention | 生殖器官保留 |
| secondary flowering | 二次开花 |

**Keywords:** soybean, heat stress, relay strip cropping, reproductive formation, reproductive retention, secondary flowering

投稿系统中的关键词无须更新，保持12月3日版本即可。

## 15｜编辑询问附件上传状态及回复

**用户**

Dear Authors,

Thank you for your detailed response.

Could  you please confirm whether the revised manuscript and supplementary  files incorporating the changes described in your response have been  successfully uploaded? I cannot currently access the updated versions,  and according to the submission history, the latest files were uploaded  on 2 December 2026.立马回复编辑我已经更新附件

**助手**

> Dear Editor,
>
> Thank you very much for your kind reminder. We have now uploaded the revised manuscript and updated supplementary files incorporating all the changes described in our response.
>
> We sincerely apologize for the inconvenience caused. Could you kindly confirm whether the updated files are now accessible?
>
> Thank you again for your patience and assistance.
>
> Best regards,
> The Authors

**中文翻译：**

尊敬的编辑：

非常感谢您的提醒。我们现已上传修订后的稿件及更新后的补充材料，其中包含我们回复中所述的全部修改。

对于由此给您带来的不便，我们深表歉意。烦请您确认目前是否能够正常访问更新后的文件。

再次感谢您的耐心与帮助。

此致敬礼！
全体作者

## 16｜归档请求

**用户**

导出这个对话聊天记录我要上传到git

---

归档结束。以上为可见消息的整理记录；不包括未能恢复的早期原文、附件实体、工具运行日志或账户级完整聊天导出。未对历史统计核查结论进行新的计算或验证。
