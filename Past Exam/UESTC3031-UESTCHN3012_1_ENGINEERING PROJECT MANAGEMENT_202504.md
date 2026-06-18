# UESTC3031-UESTCHN3012_1_ENGINEERING PROJECT MANAGEMENT_202504 - 答案详细解析

## 来源文件

- 题目来源：`Past Exam/UESTC3031-UESTCHN3012_1_ENGINEERING PROJECT MANAGEMENT_202504.pdf`
- 图表核对：
  - `tmp/page_images/exam2025-04.png`：Q1.9 organizational structure 图
  - `tmp/page_images/exam2025-08.png`：Q3(a) Table Q3(a)
  - `tmp/page_images/exam2025-09.png`：Q3(b) CPM network 图
- 知识来源：`Course Files/`
  - `Lecture 1 -- Project Management_Part1.pdf`
  - `Lecture 2 -- Project Management_Part2.pdf`
  - `Lecture 3 -- Project Management_Part3.pdf`
  - `Lecture 4 -- Project Management_Part4.pdf`
  - `Lecture 5 -- Design For Manufacturing_Part 1.pdf`
  - `Lecture 6 -- Design For Manufacturing_Part 2.pdf`
  - `Lecture 7 -- Design For Manufacturing_Part 3.pdf`
  - `Lecture 8 -- Design For Manufacturing_Part 4.pdf`
  - `Lecture 9 - Introduction to Engineering Economics.pdf`
  - `Lecture 10 - Engineering Economics (Make or Buy).pdf`
  - `Lecture 11 - Engineering Economics (Break-Even Analysis).pdf`
  - `Lecture 15 - Company Structure.pdf`

## 使用说明

- Direct answers are written in English first; Chinese explanations then give the concepts used, PPT location, calculation, or reasoning.
- 页码按课程 PDF/PPT 页面主题定位；如果 PDF 提取页码与幻灯片页脚略有差异，以页标题和内容为准。
- 本解析只使用 `Course Files/` 和 `Past Exam/`，不使用 `笔记/` 或外部资料。

## 全卷概念定位索引

| 题号 | 使用概念 | PPT 知识点定位 | 概念定义或课件原意 | 本题如何使用 |
|---|---|---|---|---|
| Q1.1 | DFM definition and benefits | Lecture 5, DFM Introduction, advantages; DFM principles | DFM 用于降低制造复杂度和生产成本，提高质量并缩短 time to market。 | D 是正确描述；B/C/E 与课件优势相反。 |
| Q1.2 | Sustainable design principles | Lecture 5, Design for Sustainability Principles | 包括 dematerialization、product-service systems、long-distance outsourcing reduction、simulation、longevity 等。 | `Design for a shorter period of usage` 与 longevity 相反。 |
| Q1.3 | Cause-effect diagram | Lecture 6, Cause-Effect Diagram | 用图形方式组织 possible causes，并显示 causal relationships。 | 题干几乎是 cause-effect diagram 定义。 |
| Q1.4 | DMAIC | Lecture 8, DMAIC | Six Sigma roadmap: Define, Measure, Analyze, Improve, Control。 | 直接选 DMAIC。 |
| Q1.5 | NPV, BCR, IRR comparability | Lecture 1, Benefit Cost Ratio / IRR / self-test Q | BCR>1 表示值得考虑；IRR 越大越好；不同指标不能直接比较项目 A/B 的优劣。 | C 最差，但 A 与 B 不能凭不同指标直接比较，所以选 uncertain。 |
| Q1.6 | Conscious competence matrix | Lecture 1, competence matrix and self-test | Unconsciously incompetent = 缺能力但不知道自己缺能力。 | 队员缺知识却自称 expert，属于 unconsciously incompetent。 |
| Q1.7 | EBITDA / Income Statement | Lecture 9, Elements of the Income Statement | `Gross Profit - Other Expenses = EBITDA`。 | 选 Gross Profit minus operating expenses。 |
| Q1.8 | Risk response / precautionary approach | Lecture 4, Plan/Implement/Monitor Risk Responses | 项目风险管理要求对 threats 采取 response、monitoring 和 mitigation。 | 数据不可靠但有健康风险时，应采取 precautionary mitigation and monitoring。 |
| Q1.9 | Divisional structure | Lecture 15, Classic Large Organisation Structure | Divisions 按产品、客户或地域组织，每个 division 是较独立实体。 | 图中 Top Management 下分 Division 1-5，故为 Divisional Structure。 |
| Q1.10 | Meeting management | Lecture 4, Project Communications Management, Meeting management | Meeting management 包括 preparing an agenda、邀请必要参与者、处理冲突。 | 无 agenda 导致 side conversations，下一次应发布 agenda。 |
| Q1.11-Q1.12 | Cash flow with 30-day net terms; overtrading | Lecture 9 / Lecture 13 cash flow logic | 30-day terms 下现金流滞后；sales growth 可导致短期 cash deficit。 | 算累计现金为 `0,-5,-1,7,5,-25`；快速扩张导致现金紧张，属于 over trading。 |
| Q2(a) | DFM; design for sustainability; 4Rs | Lecture 5, DFM Principles; Circular Economy; Sustainability Principles | DFM 关注零件数、装配、成本、质量；4Rs = Reduce, Reuse, Repair, Recycle。 | 比较 5-part design 与 single molded component。 |
| Q2(b) | Control chart | Lecture 6, Control Charts, pages 15-20 | `CL=mean`, `UCL=mean + Aσ`, `LCL=mean - Aσ`; A=2 覆盖约 95.44%。 | 用 20 个 current samples 计算 `2σ` 控制限并判断稳定性。 |
| Q2(c) | Cp and Cpk | Lecture 8, Process Capability Indices | `Cp=(USL-LSL)/(6σ)`, `Cpk=min((USL-μ)/(3σ),(μ-LSL)/(3σ))`。 | 用 target 500±5 mA 和样本均值/σ 算 process capability。 |
| Q3(a)(i) | Three-point estimating | Lecture 2, Three-point estimating, pages 42-43 | `E_tri=(O+M+P)/3`; `E_beta=(O+4M+P)/6`; course SD formula `σ=(P-O)/6`。 | O=8, M=10, P=13。 |
| Q3(a)(ii) | Communication channels | Lecture 4, communication channels | Potential channels = `n(n-1)/2`；题干说你在 lead/manage team 时，PM 自己也要算作 communication node。 | 11 team members + PM = 12 人；变化后 12 team members + PM = 13 人，channels 从 66 到 78，新增 12。 |
| Q3(a)(iii) | Taguchi loss | Lecture 7, Quadratic Loss Function | Nominal-the-best: `L(y)=k(y-m)^2`。 | target=8.5, k=1，逐个 observation 算 loss。 |
| Q3(a)(iv) | WBS | Lecture 2, Create WBS; Lecture 3 WBS / hierarchical charts | WBS 将项目分解为 phase / deliverable / work package。 | 画 embedded system 三层 WBS。 |
| Q3(b) | CPM | Lecture 2, Critical Path Method, pages 45-50 | Forward pass 算 ES/EF；backward pass 算 LS/LF；float=LS-ES。 | 根据 Figure Q3(b) 算关键路径和工期。 |
| Q4 | Make-or-buy; break-even; margin of safety | Lecture 10, Make or Buy; Lecture 11, Break-even and Margin of Safety | Make/buy 要一致处理 fixed overhead 和 rental income；break-even `Q=F/(SP-VC)`。 | 比较外购 lens 与自制 lens，并计算 headset break-even。 |

## Section A: Multiple Choice Questions

### Q1.1

**Answer: D - DFM is a design method to reduce manufacturing complexity and the overall cost of production.**

**PPT 知识点定位**：Lecture 5，`Design For Manufacturing (DFM) - Introduction`；`Principles of DFM`。

**解析**：DFM 的核心是从设计阶段降低制造复杂度、生产成本和质量风险。B 错在说 DFM may increase time to market；课件写的是 shorter time to market。C/E 错在说 higher/increasing manufacturing cost。A 错在 DFM 应从 initial design 开始。

**常见错误**：只看到 “higher product quality” 就选 B 或 C，但这两项后半句与课件相反。

### Q1.2

**Answer: D - Design for a shorter period of usage.**

**PPT 知识点定位**：Lecture 5，`Design for Sustainability Principles`。

**解析**：课件列出 `Design for longevity`，所以 “shorter period of usage” 与可持续设计方向相反。

### Q1.3

**Answer: A - Cause-Effect Diagram.**

**PPT 知识点定位**：Lecture 6，`Cause-Effect Diagram`。

**解析**：题干关键词是 “logically organize possible factors”、 “specific problem”、 “causal relationships”，这正是 cause-effect / fishbone / Ishikawa diagram 的定义。

### Q1.4

**Answer: A - Define, Measure, Analyze, Improve and Control (DMAIC).**

**PPT 知识点定位**：Lecture 8，`DMAIC`。

**解析**：DMAIC 是 Six Sigma 的 roadmap，用于提升 company processes 的 output quality。

### Q1.5

**Answer: E - It is uncertain which project is the most attractive based on the provided information.**

**PPT 知识点定位**：Lecture 1，`BCR / IRR`；Lecture 1 self-test 中有同款题。

**解析**：Project C 的 IRR 为负，可以判断它最不吸引人；但 Project A 给的是 absolute NPV，Project B 给的是 ratio BCR，两者缺少共同成本规模、投资规模和同一评价口径，不能直接比较哪一个最 attractive。课件同款题的逻辑是 “C is least attractive, but we cannot be sure whether A or B is most attractive”。本卷对应选项为 E。

**常见错误**：看到 `NPV = $1.2 million` 就选 A。NPV 为正说明 A 值得考虑，但不能与 BCR=1.035 直接横向比较。

### Q1.6

**Answer: D - The team member is unconsciously incompetent.**

**PPT 知识点定位**：Lecture 1，competence matrix。

**解析**：他实际缺少 electronic component design knowledge，但认为自己是 expert；这是 “不知道自己不会”，即 unconsciously incompetent。

### Q1.7

**Answer: D - Gross Profit minus all company operating expenses.**

**PPT 知识点定位**：Lecture 9，`Elements of the Income Statement`。

**解析**：课件收入表结构为：`Sales - Cost of Sales = Gross Profit`；`Gross Profit - Other Expenses = EBITDA`。因此 EBITDA 不是 gross profit，也不是 sales 减 salaries/rent。

### Q1.8

**Answer: B - Adopt a precautionary approach and add protection plus leak monitoring.**

**PPT 知识点定位**：Lecture 4，`Plan Risk Responses`、`Implement Risk Responses`、`Monitor Risks`。

**解析**：存在潜在健康风险且数据尚不可靠时，不应忽视风险，也不应直接取消或采取不道德行为。B 是合理的 risk mitigation + monitoring：增加防护并建立监测系统。

### Q1.9

**Answer: C - A Divisional Structure.**

**PPT 知识点定位**：Lecture 15，`Classic Large Organisation Structure - A Divisional Structure`。

**解析**：题图为 Top Management 下分 Division 1-5，每个 division 下再有 logistics、production、sales、finance、HR 等职能。这是 divisional structure，不是 matrix。

### Q1.10

**Answer: B - Publish a meeting agenda.**

**PPT 知识点定位**：Lecture 4，`Meeting management`。

**解析**：课件 meeting management 包括 preparing an agenda、邀请必要参与者、处理冲突。题目问题是无预告会议导致 side conversations and arguments，最直接的改进是提前发布 agenda。

### Q1.11

**Answer: A - M0 = 0; M1 = -5; M2 = -1; M3 = +7; M4 = +5; M5 = -25 RMB.**

**PPT 知识点定位**：Lecture 9 / Lecture 13，cash flow；30-day net terms。

**计算 / 推理步骤**：30-day net payment terms 表示 cash-in 来自上月 shipments，cash-out 来自上月 components order。

| Month | Cash in | Cash out | Net cash | Cumulative cash |
|---|---:|---:|---:|---:|
| M0 | 0 | 0 | 0 | 0 |
| M1 | 0 | 5 | -5 | -5 |
| M2 | 10 | 6 | 4 | -1 |
| M3 | 12 | 4 | 8 | 7 |
| M4 | 8 | 10 | -2 | 5 |
| M5 | 20 | 50 | -30 | -25 |

### Q1.12

**Answer: C - Over trading.**

**PPT 知识点定位**：Lecture 9 / Lecture 13，cash flow interpretation。

**解析**：M4 出现大额 bookings/order，cash-in 滞后而 cash-out 先发生，M5 cumulative cash 变成 `-25 RMB`。这说明 sales/order 扩张速度超过现金周转能力，是 over trading 的典型现金流表现。

## Section B: Long Questions

## Q2 DFM, Control Chart and Process Capability

### Q2(a)(i) DFM Comparison of Design A and Design B

**Answer: Design B is generally better for high-volume DFM because it reduces part count and assembly effort, while Design A is better for reuse, repair, and design flexibility.**
  
**PPT 知识点定位**：Lecture 5，`Principles of DFM`，Simplicity, Standardization, Tolerance, Material Selection, Automation, Process Integration。

**本题使用的概念**：DFM 关注零件数量、装配复杂度、制造成本、质量稳定性和后期改动成本。

**按 DFM principles 分析**：

| DFM principle | Design A: five separate parts | Design B: single molded component | 考试判断 |
|---|---|---|---|
| Simplicity | 结构由 5 个 parts 组成，整体 product architecture 更复杂；每个 individual part 可能形状较简单。 | 把 5 个 parts 合成 1 个 molded component，part count 更少，装配关系更简单。 | 从整体 DFM 看，B 更符合 simplicity，因为 fewer parts usually means easier manufacturing and assembly。 |
| Standardization | 如果其中 parts 是标准件，或一个 part 可复用于其他 devices，则 A 可能更容易 standardize and reuse components。 | B 是专用 molded component，通常 standard component 的机会较少，但 manufacturing process 可标准化为单一 molding process。 | A 在 component standardization 上可能更好；B 在 process standardization 上可能更好。 |
| Tolerance | 多个零件装配会产生 tolerance stack-up；每个接口都可能造成 fit/function 风险。 | 单件成型减少装配接口，通常减少 tolerance accumulation，但 mold precision 要求更高。 | B 通常更有利于减少 assembly tolerance risk；A 需要更严格的 tolerance control。 |
| Material Selection | 不同 parts 可以按功能选择不同材料，更灵活。 | 单件 molded component 往往需要一种主要材料同时满足多个功能，材料选择受限。 | A 在材料功能优化上更灵活；B 要重点检查材料是否同时满足 strength, durability, manufacturability。 |
| Automation | A 需要自动化装配、定位、紧固和检验，设备和流程更复杂。 | B 可用 molding/成型工艺一次制造，适合 high-volume automated production。 | B 更适合自动化批量生产；A 的 automation cost 和 assembly complexity 更高。 |
| Process Integration | A 需要协调多个 part 的制造、供应、库存、装配和质量控制。 | B 把多个功能整合进一个制造流程，供应链和装配流程更短。 | B 在 process integration 上通常更强；A 的优势是维修和替换更容易。 |

| Design | DFM advantages | DFM disadvantages |
|---|---|---|
| Design A: five separate parts | 单个零件可能更简单；其中一个零件可复用；更容易替换/维修；设计变更可以只改一个 part。 | 需要 assembly，增加人工、时间、夹具和检验；更多接口导致 tolerance stack-up；更多 inventory 和供应链管理；装配错误风险更高。 |
| Design B: single molded component | 零件数少，符合 simplicity；减少装配工序、人工和潜在 failure points；高批量时 unit cost 可能更低；尺寸更小。 | 模具/初始 tooling cost 可能高；设计变更成本高；若局部损坏可能整件报废；材料和制造工艺选择受限。 |

**常见错误**：只说 B 一定更好。DFM 下 B 在大批量制造通常更优，但 A 在维修、复用、低批量或不确定需求下可能更合适。

### Q2(a)(ii) Sustainability Comparison

**Answer: Design A mainly supports modularity, reuse, and repair; Design B mainly supports dematerialization and reduced packaging/transport impact.**

**PPT 知识点定位**：Lecture 5，`Design for Sustainability Principles`，Dematerialization, Modular design, Design for longevity。

**解析**：

- Design A：一个 part 可在其他设备中 reuse，符合 modular design / reuse；单独零件也更容易 repair/replace，有利于延长寿命。但五个零件可能带来更多材料、包装和装配资源。
- Design B：single molded component 且 smaller in size，符合 dematerialization；更小意味着更少材料、更少包装、更低 storage/transport burden。但集成化可能降低维修和复用能力。

### Q2(a)(iii) 4Rs Applied by Design A and Design B

**Answer: Design A primarily applies Reuse and Repair; Design B primarily applies Reduce.**

**PPT 知识点定位**：Lecture 5，`Circular Economy`。

**完整 4Rs**：

```text
Reduce, Reuse, Repair, Recycle
```

**解析**：

- Design A：可复用的 part 对应 `Reuse`；多零件结构便于单独替换，对应 `Repair`。
- Design B：把五个 parts 整合为一个更小 molded component，主要对应 `Reduce`，即减少材料、体积、包装和物流负担。

### Q2(b) Control Chart for Current Samples

**Answer: The process is not stable; sample 2 and sample 17 are outside the 2-sigma control limits.**

**PPT 知识点定位**：Lecture 6，`Control Charts`，pages 15-20。

**本题使用的概念**：Control chart 用时间序列数据判断过程是否 stable。题目指定 `2 * Sigma`，所以：

```text
CL = mean
UCL = mean + 2σ
LCL = mean - 2σ
```

样本数据：

```text
510, 516, 500, 495, 505, 500, 510, 505, 500, 499,
505, 511, 500, 498, 501, 500, 490, 505, 507, 500
```

计算：

```text
Mean CL = 502.85 mA
σ = 5.893 mA
UCL = 502.85 + 2(5.893) = 514.64 mA
LCL = 502.85 - 2(5.893) = 491.06 mA
```

| Sample | Current | Status |
|---:|---:|---|
| 2 | 516 | Above UCL, out of control |
| 17 | 490 | Below LCL, out of control |

**图应如何画**：

- x-axis: Sample number 1-20
- y-axis: Current (mA)
- 折线连接 20 个 sample points
- 三条水平线：`CL = 502.85`, `UCL = 514.64`, `LCL = 491.06`
- 标出 sample 2 和 sample 17 为 out-of-control points

**Conclusion**: The process is unstable / not under control because some points exceed the control limits. 需要调查 special causes，例如设备漂移、材料问题、夜班操作差异或测试环境波动。

### Q2(c) Process Capability Indices

**Answer: Cp ≈ 0.28 and Cpk ≈ 0.12; the process is not capable.**

**PPT 知识点定位**：Lecture 8，`Process Capability Indices`，Cp/Cpk formulas and Cpk risk assessment。

题目给出 target 500 mA, tolerance ±5 mA：

```text
USL = 505 mA
LSL = 495 mA
μ = 502.85 mA
σ = 5.893 mA
```

计算：

```text
Cp = (USL - LSL) / (6σ)
   = (505 - 495) / (6 * 5.893)
   = 10 / 35.358
   = 0.28

CPU = (USL - μ) / (3σ)
    = (505 - 502.85) / (3 * 5.893)
    = 2.15 / 17.679
    = 0.12

CPL = (μ - LSL) / (3σ)
    = (502.85 - 495) / 17.679
    = 0.44

Cpk = min(CPU, CPL) = 0.12
```

**解析**：`Cpk < 1.00` 代表 high risk of defects，process is not capable。并且 Q2(b) 已显示 process 不稳定；严格来说，应先找出特殊原因并稳定过程，再用 capability indices 做可靠判断。

**常见错误**：只看均值 `502.85` 在规格范围内就说 capable。Capability 还要看 variation，当前 σ 太大，导致 Cp/Cpk 很低。

## Q3 Project Estimating, WBS, Taguchi and CPM

### Q3(a)(i) Three-point Estimating

**Answer: Triangular expected duration = 10.33 months; Beta expected duration = 10.17 months; course PERT standard deviation = 0.83 months.**

**PPT 知识点定位**：Lecture 2，`Three-point estimating`，pages 42-43。

题目数据：

```text
Most likely M = 10 months
Optimistic O = 10 - 2 = 8 months
Pessimistic P = 10 + 3 = 13 months
```

Triangular Distribution：

```text
E = (O + M + P) / 3
  = (8 + 10 + 13) / 3
  = 10.33 months
```

Beta Distribution / traditional PERT：

```text
E = (O + 4M + P) / 6
  = (8 + 4*10 + 13) / 6
  = 61 / 6
  = 10.17 months
```

Standard deviation 按课件公式：

```text
σ = (P - O) / 6
  = (13 - 8) / 6
  = 0.83 months
```

**补充说明**：如果严格使用完整统计学的 triangular distribution 标准差公式，会得到约 `1.03 months`；但本课程 Lecture 2 给出的考试公式是 `(P-O)/6`，因此主答案按课件写 `0.83 months`。

### Q3(a)(ii) Additional Communication Channels

**Answer: 12 additional communication channels will be created.**

**PPT 知识点定位**：Lecture 4，`Number of potential communication channels = n(n-1)/2`。

原团队：

```text
Team members = 11
Include the project manager ("you") = 1
n = 11 + 1 = 12
Channels = 12 * 11 / 2 = 66
```

人员变化：

```text
New team members = 11 + 3 - 2 = 12
Include the project manager ("you") = 1
New n = 12 + 1 = 13
New channels = 13 * 12 / 2 = 78
Additional channels = 78 - 66 = 12
```

**常见错误**：

- 漏算 project manager，只把 team members 当作 n。Lecture 4 的例题 `Six team members report to a project manager` 要按 7 个人算；`You are managing a team of 6 members...` 也要把 `you / project manager` 计入 communication nodes。
- 只算净增加 1 个人，就答 1 个 channel。communication channels 随人数按二次关系增长。

### Q3(a)(iii) Taguchi Loss for Each Observation

**Answer: The total Taguchi loss is 1.5945.**

**PPT 知识点定位**：Lecture 7，`Taguchi Viewpoint (Quadratic Loss Function)`。

题目给出：

```text
Target m = 8.5
k = 1
L(y) = k(y - m)^2 = (y - 8.5)^2
```

| Observation | y | Loss `L(y)` |
|---:|---:|---:|
| 1 | 8.10 | 0.1600 |
| 2 | 8.90 | 0.1600 |
| 3 | 8.45 | 0.0025 |
| 4 | 9.25 | 0.5625 |
| 5 | 8.86 | 0.1296 |
| 6 | 8.35 | 0.0225 |
| 7 | 8.25 | 0.0625 |
| 8 | 8.68 | 0.0324 |
| 9 | 8.90 | 0.1600 |
| 10 | 9.05 | 0.3025 |
| Total | - | **1.5945** |

**解析**：nominal-the-best 的损失在 target 处为 0，偏离 target 越多损失越大；Observation 4 的 `9.25` 偏离最大，因此单项 loss 最大。

### Q3(a)(iv) WBS for Embedded Temperature Sensor Control System

**Answer: A valid three-level WBS is Project -> Planning/Design/Testing -> two work packages under each phase.**

**PPT 知识点定位**：Lecture 2，`Create WBS`; Lecture 3，WBS / hierarchical charts。

可画成：

```text
Level 1: Embedded Temperature Sensor Control System Project

Level 2:
  1. Planning
  2. Design
  3. Testing

Level 3:
  1. Planning
     1.1 Requirements definition
     1.2 Project schedule and resource plan

  2. Design
     2.1 Hardware and sensor interface design
     2.2 Firmware / control logic design

  3. Testing
     3.1 Unit testing
     3.2 Integration and system testing
```

**解析**：WBS 不是组织结构图，也不是 schedule network；它表达 project scope decomposition。题目只要求每个 phase 再拆两个 activities，所以以上命名合理即可。

### Q3(b)(i) Forward Pass

**Answer: Project earliest finish is 63 time units.**

**PPT 知识点定位**：Lecture 2，`Critical Path Method`，forward pass。

根据 Figure Q3(b)：

| Activity | Duration | Predecessors | ES | EF |
|---|---:|---|---:|---:|
| A | 7 | - | 0 | 7 |
| B | 15 | A | 7 | 22 |
| C | 10 | A | 7 | 17 |
| D | 12 | C | 17 | 29 |
| F | 17 | B | 22 | 39 |
| G | 6 | D | 29 | 35 |
| H | 11 | D, F | max(29,39)=39 | 50 |
| I | 13 | G, H | max(35,50)=50 | 63 |

**计算规则**：`ES = max(EF of predecessors)`, `EF = ES + duration`，因为题目指定 date 0 start。

### Q3(b)(ii) Backward Pass

**Answer: Backward pass results are listed below.**

**PPT 知识点定位**：Lecture 2，`Critical Path Method`，backward pass。

Project duration = 63。

| Activity | Duration | Successors | LS | LF |
|---|---:|---|---:|---:|
| I | 13 | - | 50 | 63 |
| H | 11 | I | 39 | 50 |
| G | 6 | I | 44 | 50 |
| F | 17 | H | 22 | 39 |
| D | 12 | G, H | 27 | 39 |
| C | 10 | D | 17 | 27 |
| B | 15 | F | 7 | 22 |
| A | 7 | B, C | 0 | 7 |

**计算规则**：`LF = min(LS of successors)`, `LS = LF - duration`。

### Q3(b)(iii) Total Float

**Answer: Total float values are A=0, B=0, C=10, D=10, F=0, G=15, H=0, I=0.**

| Activity | ES | EF | LS | LF | Total float |
|---|---:|---:|---:|---:|---:|
| A | 0 | 7 | 0 | 7 | 0 |
| B | 7 | 22 | 7 | 22 | 0 |
| C | 7 | 17 | 17 | 27 | 10 |
| D | 17 | 29 | 27 | 39 | 10 |
| F | 22 | 39 | 22 | 39 | 0 |
| G | 29 | 35 | 44 | 50 | 15 |
| H | 39 | 50 | 39 | 50 | 0 |
| I | 50 | 63 | 50 | 63 | 0 |

### Q3(b)(iv) Critical Path

**Answer: Critical Path = A -> B -> F -> H -> I; project duration = 63 time units.**

**解析**：critical path 上的 activities 都有 zero float。该路径工期：

```text
A + B + F + H + I = 7 + 15 + 17 + 11 + 13 = 63
```

## Q4 Make-or-Buy and Break-even Analysis

### Q4(a) Equivalent Cost of Purchasing Lenses

**Answer: Purchasing while rented out costs 847 M RMB per year; purchasing after rental expiry costs 849 M RMB per year.**

**PPT 知识点定位**：Lecture 10，`Make or Buy Decisions`。

已知：

```text
Annual headset quantity = 0.6 M
Lenses per headset = 2
Annual lens quantity = 1.2 M
External lens price = 675 RMB/lens
Fixed overhead = 39 M RMB/year
Rental income = 2 M RMB/year
```

外购 lens cost：

```text
1.2 M * 675 RMB = 810 M RMB
```

| Item | Buy while rented out | Buy after rental not renewed |
|---|---:|---:|
| External lens purchase cost | 810 M | 810 M |
| Fixed overhead cost | 39 M | 39 M |
| Rental income | (2 M) | 0 |
| Equivalent annual impact | **847 M** | **849 M** |

**解析**：Lecture 10 的 make/buy table 将 fixed overhead 在 make/buy 中一致保留，rental income 单独作为 income 扣减。

### Q4(b) Annual Impact of Manufacturing Lenses

**Answer: Manufacturing costs 840 M RMB per year; VRtuoso should start manufacturing its own lenses.**

**PPT 知识点定位**：Lecture 10，`Make or Buy Decisions`。

单位 lens variable manufacturing cost：

```text
Direct materials = 325.00
Direct labor = 215.00
Variable overhead = 127.50
Variable cost per lens = 667.50 RMB
```

年度制造成本：

```text
1.2 M lenses * 667.50 RMB = 801 M RMB
Total manufacturing impact = 801 M + 39 M = 840 M RMB
```

| Item | Manufacturing annual impact |
|---|---:|
| Direct materials | 390 M |
| Direct labor | 258 M |
| Variable overhead | 153 M |
| Total variable manufacturing cost | 801 M |
| Fixed overhead | 39 M |
| Total manufacturing impact | **840 M** |

与外购比较：

| Option | Annual impact |
|---|---:|
| Buy after rental not renewed | 849 M |
| Manufacture internally | 840 M |
| Saving from manufacturing | **9 M** |

**Conclusion**: Manufacturing is cheaper, so VRtuoso should start manufacturing lenses internally. 即使与 buy while rented out 的 847 M 比，制造 840 M 也仍低 7 M。

### Q4(c) Production Cost and Sales Revenue Table

**Answer: The table below shows cost, revenue, and profit from 0 to 1.0 M headsets.**

**PPT 知识点定位**：Lecture 11，`Break-even Analysis`，table method。

每个 headset 需要 2 个 lenses：

```text
Variable cost per headset = 2 * 667.50 = 1,335 RMB
Selling price per headset = 1,413 RMB
Fixed cost = 39 M RMB
```

| Quantity of headsets (M) | Variable cost (M RMB) | Fixed cost (M RMB) | Total cost (M RMB) | Sales revenue (M RMB) | Profit/Loss (M RMB) |
|---:|---:|---:|---:|---:|---:|
| 0.0 | 0.0 | 39.0 | 39.0 | 0.0 | -39.0 |
| 0.2 | 267.0 | 39.0 | 306.0 | 282.6 | -23.4 |
| 0.4 | 534.0 | 39.0 | 573.0 | 565.2 | -7.8 |
| 0.6 | 801.0 | 39.0 | 840.0 | 847.8 | 7.8 |
| 0.8 | 1,068.0 | 39.0 | 1,107.0 | 1,130.4 | 23.4 |
| 1.0 | 1,335.0 | 39.0 | 1,374.0 | 1,413.0 | 39.0 |

### Q4(d) Profit and Safety Margin at Full Capacity

**Answer: Profit = 7.8 M RMB; safety margin = 0.1 M headsets, or 16.67%.**

**PPT 知识点定位**：Lecture 11，`Margin of Safety`。

Full capacity = 0.6 M headsets：

```text
Revenue = 0.6 M * 1,413 = 847.8 M RMB
Total cost = 39 M + 0.6 M * 1,335 = 840.0 M RMB
Profit = 847.8 - 840.0 = 7.8 M RMB
```

Break-even output：

```text
Contribution per headset = 1,413 - 1,335 = 78 RMB
Q_BE = Fixed cost / Contribution per headset
     = 39 M / 78
     = 0.5 M headsets
```

Safety margin：

```text
Safety margin = Actual output - Break-even output
              = 0.6 M - 0.5 M
              = 0.1 M headsets = 100,000 headsets

Safety margin percentage = 0.1 / 0.6 = 16.67%
Safety margin revenue = 0.1 M * 1,413 = 141.3 M RMB
```

### Q4(e) Break-even Graph and Break-even Point

**Answer: Break-even Point = 0.5 M headsets; Break-even Revenue = 706.5 M RMB.**

**PPT 知识点定位**：Lecture 11，`Break-even Chart`。

Graph lines:

```text
VC = 1,335Q
TC = 39 + 1,335Q
REV = 1,413Q
```

其中 `Q` 以 million headsets 为单位，cost/revenue 以 M RMB 为单位。

计算：

```text
TC = REV
39 + 1,335Q = 1,413Q
39 = 78Q
Q = 0.5 M headsets

Break-even revenue = 1,413 * 0.5 = 706.5 M RMB
```

**文字版图示**：

```text
Cost / Revenue (M RMB)
1413 |                                      REV
1374 |                                    TC
1130 |                              REV /
1107 |                            TC  /
 848 |                      REV  /   /   Q=0.6M profit area
 840 |                    TC   /   /
 706 |------------------------X        Break-even: Q=0.5M, R=706.5M
 573 |              TC      /
 565 |            REV     /
 306 |      TC          /
 283 |    REV         /
  39 |----FC/TC start----------------
   0 +-------------------------------- Quantity (M headsets)
      0      0.2      0.4     0.5    0.6     0.8     1.0
```

**常见错误**：把 lens 数量当成 headset 数量。题目收入按 headset 卖，每台 headset 有 2 个 lenses，所以 variable cost per headset 必须是 `2 * lens variable cost`。

## 总复习索引

| 主题 | 重点公式 / 判断 | 对应题目 |
|---|---|---|
| DFM and sustainability | DFM 降低复杂度、成本、装配风险；4Rs = Reduce, Reuse, Repair, Recycle | Q1.1, Q1.2, Q2(a) |
| QC tools | Cause-effect diagram 组织原因；control chart 判断稳定性 | Q1.3, Q2(b) |
| Six Sigma | DMAIC = Define, Measure, Analyze, Improve, Control | Q1.4 |
| Project selection metrics | NPV、BCR、IRR 口径不同，不能随意直接比较 | Q1.5 |
| Competence matrix | Unconsciously incompetent = 不会且不知道自己不会 | Q1.6 |
| Income statement | EBITDA = Gross Profit - operating expenses | Q1.7 |
| Risk and communication | risk mitigation/monitoring；meeting agenda；communication channels `n(n-1)/2` | Q1.8, Q1.10, Q3(a)(ii) |
| Company structure | Divisional structure = Top management 下多个 divisions | Q1.9 |
| Cash flow | 30-day net terms 下 cash-in/out 滞后；overtrading 导致现金缺口 | Q1.11, Q1.12 |
| Process capability | `Cp=(USL-LSL)/(6σ)`, `Cpk=min((USL-μ)/(3σ),(μ-LSL)/(3σ))` | Q2(c) |
| Three-point estimating | Triangular `(O+M+P)/3`; Beta `(O+4M+P)/6`; `σ=(P-O)/6` | Q3(a)(i) |
| Taguchi loss | `L(y)=k(y-m)^2` | Q3(a)(iii) |
| WBS | Project scope decomposition, not schedule network | Q3(a)(iv) |
| CPM | ES/EF forward pass; LS/LF backward pass; float = LS-ES | Q3(b) |
| Make-or-buy and break-even | fixed overhead 一致处理；租金单独扣减；`Q_BE=F/(SP-VC)` | Q4 |
