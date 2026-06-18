# Lecture 08 - Design For Manufacturing Part 4

## 来源文件
- `Course Files/Lecture 8 -- Design For Manufacturing_Part 4.pdf`

## 本章主线
- 本讲按 `Course Files/Lecture 8 -- Design For Manufacturing_Part 4.pdf` 展开 Six-Sigma 与 Process Capability。
- 主线是用统计过程思想理解 variation、defects、CTQ、DMAIC 和 process capability。

## 知识点逻辑梳理
- 先定义 sigma：统计中表示 standard deviation，用于描述过程变异程度。
- 再定义 Six Sigma：以 defects 衡量过程，在 six-sigma level 约为 3.4 defects per million opportunities。
- 随后理解 CTQ、Cost of Poor Quality、DMAIC 以及 process capability 如何支持质量改进。

源文件中可作为复习索引的标题/关键词：
- # Lecture 8 -- Design For Manufacturing_Part 4.pdf
- Page 1
- Engineering Project Management & Finance
- (UESTC 3031 & UESTCHN 3012)
- Design For Manufacturing
- (Part 4)
- Dr. Amir Parnianifard
- Page 2
- Design For Manufacturing (DFM) -Part 4: Six-Sigma & Process Capability
- ▪ Part 1: Introduction to DFM & Design for Sustainability
- ▪ Part 2: Quality Control & Cost of Quality
- ▪ Part 3: Robust Manufacturing Design
- ▪ Part 4: 6-Sigma & Process Capability
- Page 3
- Page 4
- Six-Sigma: Contents:
- ➢ Six Sigma : An Overview
- ➢ Why Six Sigma?
- ➢ Six Sigma Phases : Define, Measure, Analyze, Improve
- Page 5
- Page 6
- Sigma
- Page 7
- Sigma Levels

## 核心概念汇总
- **Six Sigma**：以缺陷和过程变异为核心的质量改进方法，six-sigma level 约为 3.4 defects per million opportunities。
- **Sigma**：统计中的标准差符号，用于表示过程变异程度。
- **Standard Deviation**：衡量数据围绕平均值离散程度的统计量。
- **Defects per Million Opportunities**：每百万次机会中的缺陷数，用于量化过程质量。
- **CTQ**：Critical-to-Quality，显著影响过程输出质量的关键要素。
- **DMAIC**：Six Sigma 改进流程：Define、Measure、Analyze、Improve、Control。
- **Process Capability**：过程在给定规格限内稳定生产合格输出的能力。
- **Cost of Poor Quality**：低质量造成的报废、返工、延误、客户不满和机会损失等成本。

## 公式 / 方法 / 流程
- 源文件出现的公式/计算线索：`𝐶 =`。复习时需要核对变量含义、单位和适用条件。
- 源文件出现的公式/计算线索：`𝐶 = min ,`。复习时需要核对变量含义、单位和适用条件。
- 源文件出现的公式/计算线索：`following statements correctly describes a process with Cpk = 1.20?`。复习时需要核对变量含义、单位和适用条件。
- Six Sigma 定义：用 defects 衡量过程质量，six-sigma level 约为 3.4 defects per million opportunities。
- DMAIC：Define 明确问题和 CTQ；Measure 测量当前过程；Analyze 找原因；Improve 改进；Control 保持改进效果。
- Process capability：把过程变异与规格限比较，判断过程是否有能力稳定产出合格产品。
- Cost of Poor Quality 包括 scrap、rework、cycle time delay、customer dissatisfaction 和 lost opportunities。
- Six Sigma 题按 sigma/defects、CTQ、DMAIC、process capability 来答。

## 易考点与常见陷阱
- Six Sigma 既是统计概念，也是质量改进方法；不要只写“高质量”。
- CTQ 是显著影响输出质量的过程要素，不能泛泛写成“重要因素”。
- Process capability 要联系规格限、变异和缺陷概率理解。

## 与往年题的关联
- 往年题中出现相关关键词：DFM, Design For Manufacturing。
- 使用方式：先把本讲概念整理成 definition/explain/discuss 三类答案模板，再用往年题检查表达方式。

## 课后习题 / 练习题解答
### L8P32 例题：Cp 和 Cpk 计算

题目给定：
- 目标阻值：`10 ohms`
- 公差：`±1 ohm`
- `USL = 11`
- `LSL = 9`
- 样本均值：`μ = 10.1`
- 标准差：`σ = 0.3`

计算 `Cp`：

`Cp = (USL - LSL) / (6σ)`

`Cp = (11 - 9) / (6 x 0.3) = 2 / 1.8 = 1.11`

计算 `Cpk`：

`Cpk = min[(USL - μ) / (3σ), (μ - LSL) / (3σ)]`

`CPU = (11 - 10.1) / (3 x 0.3) = 0.9 / 0.9 = 1.00`

`CPL = (10.1 - 9) / (3 x 0.3) = 1.1 / 0.9 = 1.22`

所以：

`Cpk = min(1.00, 1.22) = 1.00`

**结论：**`Cp = 1.11` 说明过程宽度相对规格宽度勉强可接受；`Cpk = 1.00` 说明过程均值偏向上限，离 `USL` 更近。按课件第 31 页风险表，`1.00 ≤ Cpk < 1.33` 属于 moderate risk，需要进一步改进过程中心和降低 variation。

本 lecture 源文件第 34-39 页包含 6 道明确课后选择题。以下答案按课件原题顺序整理。

### Q1 关于 process capability，哪个说法正确？

**答案：B. Process capability refers to the degree to which a process can consistently produce output that meets process specifications.**

**理由：**课件第 25 页定义 process capability：衡量一个 process 能否持续地产生符合 specifications 的输出。它不是单纯衡量时间/资源效率，也不是只由工人技能决定。

### Q2 Six Sigma 中 CTQ 指什么？

**答案：A. Elements of a process that significantly affect the quality of the output**

**理由：**课件第 10 页定义 `Critical-to-Quality (CTQ)`：显著影响 process output quality 的 process elements。识别 CTQ 是为了找到关键改进点，降低成本并提升质量。

### Q3 规格限为 20 ± 1 mm，均值 19.8 mm，标准差 0.2 mm，求 Cpk

**答案：C. 1.33**

已知：
- `USL = 21`
- `LSL = 19`
- `μ = 19.8`
- `σ = 0.2`

`Cpk = min[(USL - μ) / (3σ), (μ - LSL) / (3σ)]`

`CPU = (21 - 19.8) / (3 x 0.2) = 1.2 / 0.6 = 2.00`

`CPL = (19.8 - 19) / (3 x 0.2) = 0.8 / 0.6 = 1.33`

所以：

`Cpk = min(2.00, 1.33) = 1.33`

### Q4 Cpk = 1.20 表示什么？

**答案：B. The process has a moderate risk of defects and improvement is needed for better capability**

**理由：**课件第 31 页风险表：`1.00 ≤ Cpk < 1.33` 表示 moderate risk of defects，需要 improvement。

### Q5 哪个 Cpk 表示 highly capable process with minimal risk of defects？

**答案：D. 1.70**

**理由：**课件第 31 页：`Cpk ≥ 1.67` 表示 minimal risk of defects，process is highly capable。选项中只有 `1.70` 达到这个标准。

### Q6 哪个不是 DMAIC phase？

**答案：D. Calibrate**

**理由：**课件第 14-16 页给出的 DMAIC 五阶段是：
- `Define`
- `Measure`
- `Analyze`
- `Improve`
- `Control`

`Calibrate` 不属于 DMAIC 阶段。

### 答案速记表

| 题号 | 答案 | 核心依据 |
|---|---|---|
| L8P32 | - | `Cp = 1.11`, `Cpk = 1.00`，moderate risk，需改进 |
| Q1 | B | Process capability = 持续满足 specifications 的能力 |
| Q2 | A | CTQ = 显著影响 output quality 的过程要素 |
| Q3 | C | `Cpk = min(2.00, 1.33) = 1.33` |
| Q4 | B | `1.00 ≤ Cpk < 1.33` = moderate risk |
| Q5 | D | `Cpk ≥ 1.67` = highly capable |
| Q6 | D | DMAIC = Define, Measure, Analyze, Improve, Control |

## 复习自测问题
- 用 3-5 句话说明 `Design For Manufacturing Part 4` 的本章主线。
- 从本讲概念中任选 3 个，分别写出定义、用途和一个考试中可能出现的问法。
- 如果题目要求“discuss/evaluate”，你的答案会如何同时覆盖优点、局限和适用条件？
- 用 DMAIC 框架解释如何降低某一制造过程的 defects。

## 原始提取文本索引
- 已将本讲 PDF 提取文本保存到 `tmp/extracted_text/Lecture 08.txt`，用于后续逐页核对。
