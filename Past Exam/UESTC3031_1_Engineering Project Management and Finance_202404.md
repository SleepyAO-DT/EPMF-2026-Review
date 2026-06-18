# UESTC3031_1_Engineering Project Management and Finance_202404 - 答案详细解析

## 来源文件
- 试卷：`Past Exam/UESTC3031_1_Engineering Project Management and Finance_202404.pdf`
- 课件来源：`Course Files/`
  - `Lecture 1 -- Project Management_Part1.pdf`
  - `Lecture 2 -- Project Management_Part2.pdf`
  - `Lecture 4 -- Project Management_Part4.pdf`
  - `Lecture 5 -- Design For Manufacturing_Part 1.pdf`
  - `Lecture 6 -- Design For Manufacturing_Part 2.pdf`
  - `Lecture 7 -- Design For Manufacturing_Part 3.pdf`
  - `Lecture 8 -- Design For Manufacturing_Part 4.pdf`
  - `Lecture 9 - Introduction to Engineering Economics.pdf`
  - `Lecture 11 - Engineering Economics (Break-Even Analysis).pdf`
  - `Lecture 13 - Engineering Economics (Discounted Cash Flow).pdf`
  - `Lecture 13 - Engineering Economics (TCO Capex Opex).pdf`
  - `Lecture 14 - What is a Company.pdf`
  - `Lecture 15 - Company Structure.pdf`

## 使用说明
- 本文按 2024 paper 原题顺序整理答案。
- Direct answers are written in English first; Chinese explanations then give the calculation/reasoning and the corresponding lecture/PPT knowledge point.
- 解析只依据 `Course Files/` 和 `Past Exam/`，未使用外部网络资料，未使用 `笔记/`。

## 全卷概念定位索引

| 题目 | 使用概念 | PPT 位置 | 概念是什么 | 本题怎么用 |
|---|---|---|---|---|
| Q1.1, Q3(a) | Design for Manufacturing (DFM) | Lecture 5, p4, p8, p45 | DFM 是在产品设计阶段考虑功能、材料、制造成本、利润和生产可行性；课件 p8 强调 70%-80% production costs are determined by design decisions。 | 判断 DFM 应尽早用于 initial design，因为影响最大、变更成本最低。 |
| Q1.2, Q3(b) | 7-QC tools: Pareto, Cause-effect, Control Chart | Lecture 6, p6, p11, p13-p15, p22 | Cause-effect diagram 用于系统组织 root causes；Pareto chart 是按频率/影响降序排列的 bar chart；Control chart 用于观察 process over time 和稳定性。 | 识别 MCQ 工具名称，并在 Q3(b) 画 CL/UCL/LCL，判断 sample 6 失控。 |
| Q1.3, Q3(a)(ii) | Sustainability pillars | Lecture 5, p22 | Sustainability 是满足当前世代需求且不损害未来世代需求，同时平衡 economic growth, environmental care, social well-being。 | 选择 sustainability 的正确定义，并列出三大支柱中的任意两个。 |
| Q1.4 | Project vs operation | Lecture 1, p7 | Project 是 temporary endeavor，产生 unique product, service, or result；重复性常规工作是 operation。 | Regular software updates 是持续运营，不是 project。 |
| Q1.5 | Project initial phase | Lecture 1, project life cycle / initiating phase practice questions | 初始阶段 uncertainty 和 stakeholder influence 通常最高，但 resource/cost 消耗最高通常发生在 executing。 | 判断“beginning cost highest”不正确。 |
| Q1.6 | WBS 100% rule | Lecture 2, p4, p58 | WBS 是 Work Breakdown Structure；应包含 100% project work；不在 WBS 中的工作就是 out of scope。 | B 和 C 同时正确，所以选 E。 |
| Q1.7, Q1.8 | Company structure and growth | Lecture 15, p2, p4 | Start-up structure 特征是 minimum standardization/formalization、few layers、centralized direct supervision、wide span of control。 | 判断 start-up 陈述，以及组织结构图从 Start-up 到 Formal Organisation 的阶段。 |
| Q1.9 | Break-even / cost cross-over | Lecture 11, p4-p5, p25 | Break-even point 是 Total Costs = Total Revenue；方案比较中可用两个 total cost equations 的交点求 cross-over。 | 令 hand tool cost 与 automated machinery cost 相等，求年数。 |
| Q1.10 | Company valuation | Lecture 14, p9-p10 | Company valuation 随经营增加，来源包括 IP/design/product creation、assets、customer base；p10 简化例子显示 valuation = cash in bank + product/design valuation。 | 先用销售收入扣掉制造成本和研发成本得到 cash，再加新 design 的估值；旧 design 估值为 0。 |
| Q1.11, Q1.12 | Project risk management and response | Lecture 4, p18, p32 | Risk management 包括 planning, identification, analysis, response planning/implementation, monitoring；典型 threat responses 包括 avoid, transfer, mitigate, accept。 | 风险管理目标是降低 threats、提高 opportunities；identification 不是 response strategy。 |
| Q2(a), Q2(c) | DCF, PV, NPV | Lecture 13 DCF, p4, p6-p14, p25 | DCF 将不同时间点 cash flows 折算到 present value；NPV = PV benefits - PV costs；price = cost + profit。 | 计算三年后报价、payback、NPV，并判断项目吸引力。 |
| Q2(b) | Projected actual costs vs PV-based TCO | Lecture 13 TCO/Capex/Opex, p17-p18 | p18 上表 `$ Actuals` 是未折现的 nominal/projected costs；p18 下表 `TCO Analysis` 是用 present value 处理后的 TCO。 | (i) 对应上表，合计 `18.06 M`；(ii) 对应下表，discount/PV 后合计 `16.30 M`。 |
| Q2(d) | Cash Flow | Lecture 9, p9-p12; Lecture 13 DCF, p21-p23 | Cash flow 关注现金流入/流出发生的时间；现金不足会使企业即使有销售也无法交易。 | 30 days net terms 下 cash-in/out 延迟一个月，逐月求 cumulative cash。 |
| Q3(c) | Robust Design and Taguchi loss | Lecture 7, p5, p8-p10 | Robust design 在 R&D/design 阶段降低 variation/noise 对 target performance 的影响；Taguchi viewpoint 用偏离 target 导致的 loss 衡量质量。 | 用 `L(y)=k(y-m)^2` 计算 100 V 的 average loss。 |
| Q3(d) | Process Capability and Cpk | Lecture 8, p25-p31 | Process capability 衡量 process 持续满足 specifications 的能力；`Cpk = min[(USL-mu)/(3sigma), (mu-LSL)/(3sigma)]`；p31 给 Cpk risk ranges。 | 用 USL/LSL、mean、standard deviation 求 Cpk 并评价 defect risk。 |
| Q4(a) | BCR, standard vs regulation, communication model | Lecture 1, p31; Lecture 4, p9-p10 | BCR > 1 表示 benefits > costs；regulation 强制，standard 通常非强制；basic communication 是 sender/receiver/message，interactive model 有 feedback。 | 解释 BCR=1.4、区分标准和法规、比较 basic 与 interactive communication。 |
| Q4(b) | CPM / Critical Path Method | Lecture 2, p45-p50 | Critical path 是 project network 中最长路径，决定 minimum project duration；critical activities float = 0。 | 做 forward pass、backward pass、float、critical path，并判断 C 延迟影响。 |

## Section A: Multiple Choice Questions

| 题号 | 答案 | PPT 知识点定位 | 核心理由 |
|---|---|---|---|
| 1.1 | B | Lecture 5, DFM Part 1 | 70-80% production costs are determined by design decisions. |
| 1.2 | D | Lecture 6, 7-QC Tools | Cause-effect / Fishbone / Ishikawa diagram 用于组织和展示问题可能原因及因果关系。 |
| 1.3 | B | Lecture 5, Sustainability | Sustainability 同时平衡 economic growth, environmental care, social well-being，且不损害未来世代需求。 |
| 1.4 | A | Lecture 1, What is a Project | Regular software updates 是持续运营 activity，不是 temporary unique project。 |
| 1.5 | A | Lecture 1, Project initial phase | 初始阶段 uncertainty 和 stakeholder influence 高，但项目成本/资源消耗最高通常不在开始阶段。 |
| 1.6 | E | Lecture 2, WBS | WBS 包含 100% project work；未包含在 WBS 中的工作 out of scope。 |
| 1.7 | D | Lecture 15, Start-up structure | Start-up company 通常 few layers，并围绕 entrepreneur 有 wide span of control。 |
| 1.8 | A | Lecture 15, Company Structure and Growth | 1 Start-up; 2 Expansion; 3 Growth; 4 Formal Organisation。 |
| 1.9 | D | Lecture 11, Break-even / cross-over | 成本交叉产量 14000 units，年产 5000 units，所以 2.8 years。 |
| 1.10 | A | Lecture 14, p9-p10, Company valuation | Cash in bank 要扣除 manufacturing cost 和 new product development cost，再加 new design valuation；`50000 + 200000 = 250000 CNY`。 |
| 1.11 | D | Lecture 4, Project Risk Management | Risk management 不是只管 threats，而是 minimise threats and maximise opportunities。 |
| 1.12 | E | Lecture 4, Risk response strategies | Risk response planning 四大策略是 avoidance, acceptance, transference, mitigation；identification 不属于 response strategy。 |

### Q1.9 计算

手工方案总成本：

`TC_hand = 1000 + 1.50Q`

自动化方案总成本：

`TC_auto = 15000 + 0.50Q`

交叉点：

`1000 + 1.50Q = 15000 + 0.50Q`

`Q = 14000 units`

年产量为 `5000 units/year`：

`14000 / 5000 = 2.8 years`

The answer is D.

### Q1.10 计算

**Answer: A. `250,000 CNY`.**

**PPT 知识点定位：**
- Lecture 14, p9: `Limited Company valuation`
- Lecture 14, p9: company value increases through creation of IP, acquisition of assets, sale of services/customer base
- Lecture 14, p10: `Simple Valuation Explanation`

**本题使用的概念：Company valuation。**

课件的简化估值逻辑不是把“历史花费”直接当作公司价值，而是看：

`Company valuation = cash in bank + IP/design/product valuation + other assets/customer base`

所以成本要先影响 cash，已经花掉的钱不能还留在 cash 里；同时，被创造出来的 design/IP 如果有估值，则作为资产价值加入 valuation。

已销售产品带来的 trading cash before new R&D：

`300000 - 150000 = 150000 CNY`

新产品研发费已经发生，会减少 cash：

`150000 - 100000 = 50000 CNY`

新产品设计估值：

`200000 CNY`

旧产品设计估值：

`0 CNY`

公司 present valuation：

`50000 + 200000 + 0 = 250000 CNY`

Therefore, the answer is A.

**为什么要减去研发费 `100000 CNY`：**

因为题干说 new product design `cost 100,000 CNY to develop`，这是已经发生的现金支出，会把公司 cash in bank 从 `150000` 降到 `50000`。Lecture 14 p10 的例子也是这个口径：先列 Costs 和 Cash in Bank，再把 product/design valuation 加到 valuation 中。

**为什么不是再用 `200000 - 100000`：**

`200000 CNY` 是新产品 design 当前被 valued at 的资产/IP 价值，不是收入；`100000 CNY` 是创造这个 design 时已经花掉的 cash。正确做法是：

- cash 端扣掉研发费；
- asset/IP 端加入当前估值；
- 不把研发费从 design valuation 中重复扣一次。

常见错误：
- 漏扣研发费：得到 `150000 + 200000 = 350000`，这是我之前的错误口径。
- 重复扣研发费：得到 `50000 + (200000 - 100000) = 150000`，这会把同一笔研发费扣两次。

## Section B: Long Questions

## Q2 Discounted Cash Flow, TCO, NPV and Cash Flow

### Q2(a)

**Answer: The company should quote approximately `3,425,887.5 RMB`, i.e. about `3.426 M RMB`.**

**PPT 知识点定位：**
- Lecture 13, Discounted Cash Flow
- Lecture 13, Price and Cost: `Price = Cost + Profit`
- Lecture 13, compound interest / inflation: future value uses `(1 + r)^n`

题目给出：
- 产品开发需要 3 年。
- 每年 expenses = `1,000,000 RMB`。
- annual inflation rate = `5%`。
- 目标 net profit in today's equivalent currency = `100,000 RMB`。

费用折算到交付时点：

`1,000,000 x [(1.05)^1 + (1.05)^2 + (1.05)^3]`

`= 1,000,000 x (1.05 + 1.1025 + 1.157625)`

`= 3,310,125 RMB`

今日等值利润折算到 3 年后：

`100,000 x (1.05)^3 = 115,762.5 RMB`

报价：

`3,310,125 + 115,762.5 = 3,425,887.5 RMB`

### Q2(b)(i)

**Answer: The projected actual cost over the 5-year lifetime is `18.06 M RMB`.**

**PPT 知识点定位：**
- Lecture 13 - Engineering Economics (TCO Capex Opex), p17: `Calculating a TCO for a new machine`
- Lecture 13 - Engineering Economics (TCO Capex Opex), p18 上表：`$(M) Actuals`

**本题使用的概念：Projected actual costs。**

第一问的关键词是 `Demonstrate the total projected costs`，对应 Lecture 13 p18 上半部分 `$ Actuals` 表。这里先不做 present value discounting，只把各年的 nominal/projected cost 列出来。

| 年份 | Purchase | Maintenance | Power | 年成本 |
|---|---:|---:|---:|---:|
| Y0 | 10.000 | 0 | 0 | 10.000 |
| Y1 | 0 | 1.000 | 0.500 | 1.500 |
| Y2 | 0 | 1.000 | 0.550 | 1.550 |
| Y3 | 0 | 1.000 | 0.605 | 1.605 |
| Y4 | 0 | 1.000 | 0.666 | 1.666 |
| Y5 | 0 | 1.000 | 0.732 | 1.732 |

Power cost:
- Y1: `0.5`
- Y2: `0.5 x 1.10 = 0.55`
- Y3: `0.5 x 1.10^2 = 0.605 ≈ 0.61`
- Y4: `0.5 x 1.10^3 = 0.6655 ≈ 0.67`
- Y5: `0.5 x 1.10^4 = 0.73205 ≈ 0.73`

Projected actual total:

`Purchase = 10.00`

`M & C = 1.0 x 5 = 5.00`

`Power = 0.50 + 0.55 + 0.61 + 0.67 + 0.73 = 3.06`

`Resale = 0`

`Total projected cost = 10.00 + 5.00 + 3.06 = 18.06 M RMB`

注意：如果用未四舍五入的 power 数字，`0.50 + 0.55 + 0.605 + 0.6655 + 0.73205 = 3.05255`，总数约 `18.05 M`；课件表格按两位小数列示，所以答案写 `18.06 M`。

### Q2(b)(ii)

**Answer: PV-based Total Cost of Ownership = `16.30 M RMB`.**

**PPT 知识点定位：**
- Lecture 13 - Engineering Economics (TCO Capex Opex), p18 下表：`TCO Analysis`
- Lecture 13 - Engineering Economics (TCO Capex Opex), p16: present value logic for future costs
- Lecture 13 - Engineering Economics (TCO Capex Opex), p18: `There are many TCO calculators available; they all are based on PV`

**本题使用的概念：Total Cost of Ownership based on Present Value。**

第二问的关键词是 `Analyse the total cost of ownership`，对应 Lecture 13 p18 下半部分 `TCO Analysis` 表。这个表不是简单重复第一问的 nominal total，而是把未来成本折算为 present value。

课件使用 10% 作为 present value/inflation 口径：

| 项目 | Year 0 | Year 1 | Year 2 | Year 3 | Year 4 | Year 5 | Total |
|---|---:|---:|---:|---:|---:|---:|---:|
| Purchase Price | 10 | 0 | 0 | 0 | 0 | 0 | 10.0 |
| M & C (PV) | 0 | 0.91 | 0.84 | 0.75 | 0.68 | 0.62 | 3.8 |
| Resale (PV) | 0 | 0 | 0 | 0 | 0 | 0.0 | 0.0 |
| Power | 0.0 | 0.5 | 0.5 | 0.5 | 0.5 | 0.5 | 2.5 |

TCO:

`10.0 + 3.8 + 0.0 + 2.5 = 16.30 M RMB`

为什么 power 在 PV 表里每年仍是 `0.5`：

- Actuals 表里 power 每年按 10% inflation 增长：`0.50, 0.55, 0.61, 0.67, 0.73`。
- TCO Analysis 表再按 10% 折回 present value。
- 同一个 10% inflation / discount 口径下，power 的 inflation effect 和 discount effect 相互抵消，所以 PV 约等于每年 `0.5`。

为什么 M & C 变成 `3.8`：

- Maintenance and calibration 是每年固定 `1.0 M`，没有 inflation 增长。
- 折现后：`1/1.1 + 1/1.1^2 + 1/1.1^3 + 1/1.1^4 + 1/1.1^5 ≈ 0.91 + 0.84 + 0.75 + 0.68 + 0.62 = 3.8`。

常见错误：
- 把第一问的 `18.06 M` 直接当成第二问 TCO analysis 的答案。
- 忘记 Lecture 13 p18 下表明确写的是 `Present Value Total = 16.30`。

### Q2(c)(i)

**Answer: Projected payback time is approximately `4 years 3 months`.**

**PPT 知识点定位：**
- Lecture 13, investment appraisal
- Payback time: 累计净收入覆盖 initial set-up cost 的时间点

初始 set-up cost：

`6398 M RMB`

累计 net income：

| 年份 | 年收入 | 累计收入 |
|---|---:|---:|
| Y1 | 1400 | 1400 |
| Y2 | 1450 | 2850 |
| Y3 | 1550 | 4400 |
| Y4 | 1625 | 6025 |
| Y5 | 1480 | 7505 |

Y4 末累计 `6025 M RMB`，距离回本还差：

`6398 - 6025 = 373 M RMB`

Y5 每月平均收入：

`1480 / 12 = 123.33 M RMB/month`

还需月份：

`373 / 123.33 = 3.02 months`

所以 payback time 约为 `4 years 3 months`。

### Q2(c)(ii)

**Answer: NPV = `+85.98 M RMB`, approximately `+86.0 M RMB`.**

**PPT 知识点定位：**
- Lecture 13, Discounted Cash Flow
- Lecture 13, `PV = Vn / (1 + r)^n`
- Lecture 13, `NPV = PV_benefits - PV_costs`

折现率 `r = 5%`。

| 年份 | Net income | PV factor | Present value |
|---|---:|---:|---:|
| Y1 | 1400 | `1 / 1.05` | 1333.33 |
| Y2 | 1450 | `1 / 1.05^2` | 1315.19 |
| Y3 | 1550 | `1 / 1.05^3` | 1338.95 |
| Y4 | 1625 | `1 / 1.05^4` | 1336.89 |
| Y5 | 1480 | `1 / 1.05^5` | 1159.62 |

Total PV of benefits:

`1333.33 + 1315.19 + 1338.95 + 1336.89 + 1159.62 = 6483.98 M RMB`

NPV:

`6483.98 - 6398 = 85.98 M RMB`

### Q2(c)(iii)

**Answer: The assembly facility is financially attractive, but the margin is small.**

理由：
- NPV 为正，说明按 5% discount factor 折现后，项目收益现值超过初始成本。
- Payback time 约 4 年 3 个月，在 5 年预测期内回本。
- 但 NPV 只比 0 高约 `86 M RMB`，相对 `6398 M RMB` 初始投入不算很大；如果 discount rate 上升、收入低于预测或成本超支，项目吸引力会明显下降。

考试写法：
- 先说 `NPV > 0`，所以 financially attractive。
- 再补一句 sensitivity / risk，避免只写“值得投资”。

### Q2(d)

**Answer: Month-end cumulative cash from M0 to M5 is `0, -5, -1, 7, 5, -25 RMB`.**

**PPT 知识点定位：**
- Lecture 9, Cash Flow Statement
- Lecture 13, Cash Flow
- 30 days net payment terms: cash-in 和 cash-out 都延迟一个月发生。

题目数据：

| Month | M0 | M1 | M2 | M3 | M4 | M5 |
|---|---:|---:|---:|---:|---:|---:|
| Sales bookings | 10 | 12 | 8 | 20 | 100 | 0 |
| Shipments | 0 | 10 | 12 | 8 | 20 | 100 |
| Components order | 5 | 6 | 4 | 10 | 50 | 0 |

30 days net terms：
- Cash-in 来自上月 shipments。
- Cash-out 来自上月 components order。

| 月末 | Cash in | Cash out | Net cash | Cumulative cash |
|---|---:|---:|---:|---:|
| M0 | 0 | 0 | 0 | 0 |
| M1 | 0 | 5 | -5 | -5 |
| M2 | 10 | 6 | 4 | -1 |
| M3 | 12 | 4 | 8 | 7 |
| M4 | 8 | 10 | -2 | 5 |
| M5 | 20 | 50 | -30 | -25 |

说明：
- M5 的 shipment `100` 会在 M6 收款。
- 如果继续算 M6，M6 cash-in = `100`，cash-out = `0`，cumulative cash = `75`。

## Q3 DFM, Quality Control, Robust Design and Process Capability

### Q3(a)(i)

**Answer: The graph should show DFM effectiveness/impact is higher earlier, while the cost of changes is higher later.**

**PPT 知识点定位：**
- Lecture 5, DFM Part 1
- Product development cycle
- 70-80% production costs are determined by design decisions
- DFM should be applied in initial design because impact is high and change cost is low

建议作图：

| Product development cycle | DFM impact/effectiveness | Cost of changes |
|---|---|---|
| Initial design | Highest | Lowest |
| Final design | High | Low-medium |
| Fabrication | Medium | Medium-high |
| Production | Low | High |
| Product launch | Lowest | Highest |

图中应画：
- x-axis: `Initial design -> Final design -> Fabrication -> Production -> Product launch`
- y-axis: `Level / relative magnitude`
- curve 1: `Impact/effectiveness of DFM` 从左到右下降
- curve 2: `Cost of changes` 从左到右上升

考试说明句：

DFM is most effective at the initial design stage because design decisions determine most production costs and changes are still cheap. After fabrication and production, design changes become expensive and less effective.

### Q3(a)(ii)

**Answer: Any two are acceptable: `economic growth`, `environmental care`, `social well-being`.**

**PPT 知识点定位：**
- Lecture 5, Sustainability and three pillars

完整三大支柱：
- Economic growth
- Environmental care
- Social well-being

### Q3(b)(i)

**Answer: Pareto Chart.**

**PPT 知识点定位：**
- Lecture 6, Seven basic quality control tools
- Pareto chart: bar chart sorted from highest frequency to lowest frequency

题干关键词：
- bar chart
- descending order
- highest frequency to lowest frequency
- frequency / impact of problems

这些都指向 Pareto Chart。

### Q3(b)(ii)

**Answer: Control Chart.**

**PPT 知识点定位：**
- Lecture 6, Control Chart
- Control chart studies how a process changes over time and whether it is stable / within control

题干关键词：
- graph
- process changes over time

### Q3(b)(iii)

**Answer: Draw a Control Chart and mark sample point 6, `94.32%`, as an out-of-control point, indicating the process is unstable.**

**PPT 知识点定位：**
- Lecture 6, Control Chart
- Stable vs unstable process
- Upper Control Limit / Lower Control Limit / Central Line

数据：

| Sample | Yield rate (%) |
|---:|---:|
| 1 | 98.50 |
| 2 | 97.80 |
| 3 | 98.30 |
| 4 | 99.10 |
| 5 | 99.30 |
| 6 | 94.32 |
| 7 | 98.40 |
| 8 | 98.60 |
| 9 | 98.80 |
| 10 | 99.00 |
| 11 | 99.10 |
| 12 | 98.80 |
| 13 | 98.90 |
| 14 | 99.10 |
| 15 | 98.20 |

可采用稳定基线点，即排除明显异常点 6 后计算控制限：

`CL = 98.71%`

`s = 0.425%`

`UCL = CL + 3s = 99.98%`

`LCL = CL - 3s = 97.43%`

第 6 点：

`94.32% < 97.43%`

所以第 6 点低于 LCL，是 out-of-control point。

考试画图要求：
- x-axis: Sample Number 1-15
- y-axis: Yield Rate (%)
- 一条折线连接 15 个 sample points
- 三条水平线：CL, UCL, LCL
- 在 sample 6 处标注 `Out of control / special cause / unstable process`

备注：
- 若用全部 15 个点计算 standard deviation，异常点会拉大控制限，使失控点被稀释；考试题干已经要求展示 uncontrolled variation，因此更合理做法是用稳定基线建立控制限，再标出异常点。

### Q3(c)(i)

**Answer: Average loss at output voltage 100 V = `$12.50`.**

**PPT 知识点定位：**
- Lecture 7, Robust Manufacturing Design
- Taguchi quadratic loss function
- Nominal-the-best loss: `L(y) = k(y - m)^2`

题目给出：
- Target output voltage `m = 110 V`
- Failure/repair threshold: outside `110 +/- 20 V`
- Repair cost = `$100`
- Stereo fails in half the situations

在 tolerance boundary 的 expected loss：

`A = 0.5 x 100 = $50`

Tolerance:

`Delta = 20 V`

求 `k`：

`k = A / Delta^2 = 50 / 20^2 = 50 / 400 = 0.125`

对 `y = 100 V`：

`L(100) = 0.125 x (100 - 110)^2`

`= 0.125 x 100`

`= $12.50`

### Q3(c)(ii)

**Answer: Robust design improves quality by reducing product/process sensitivity to variation and noise factors.**

**PPT 知识点定位：**
- Lecture 7, Robust Design
- The basic idea behind robust design
- Noise factors, control factors, target performance

答题要点：
- Robust design 不是靠最终 inspection 才发现缺陷。
- 它是在 R&D / design stage 选择合适的 control factors。
- 目标是让 output 接近 target，并且即使存在 noise factors 和 variation，性能也保持稳定。
- 因此 defect、rework、quality loss 会降低，产品质量提高。

### Q3(d)(i)

**Answer: `Cpk = 1.33`.**

**PPT 知识点定位：**
- Lecture 8, Process Capability
- `Cpk = min[(USL - mu)/(3sigma), (mu - LSL)/(3sigma)]`

题目给出：
- Specification: `20 +/- 1 mm`
- `USL = 21 mm`
- `LSL = 19 mm`
- Mean `mu = 19.8 mm`
- Standard deviation `sigma = 0.2 mm`

计算：

`CPU = (USL - mu) / (3sigma)`

`= (21 - 19.8) / (3 x 0.2)`

`= 1.2 / 0.6 = 2.00`

`CPL = (mu - LSL) / (3sigma)`

`= (19.8 - 19) / (3 x 0.2)`

`= 0.8 / 0.6 = 1.33`

所以：

`Cpk = min(2.00, 1.33) = 1.33`

### Q3(d)(ii)

**Answer: The process is basically capable, but the mean is biased toward the lower specification limit, so some risk remains.**

**PPT 知识点定位：**
- Lecture 8, Cpk risk interpretation
- `Cpk >= 1.33` 通常说明 process capable
- 更高 Cpk，例如 `>= 1.67`，才表示 minimal defect risk / highly capable

解释：
- `Cpk = 1.33` 表示过程能力达到常见可接受下限。
- 但 `CPU = 2.00`、`CPL = 1.33`，说明过程均值离 LSL 更近，偏向下限。
- 如果均值继续下降或 variation 增大，低于 19 mm 的 defect risk 会增加。
- 改进方向：把 process mean 调回 target 20 mm，并降低 standard deviation。

## Q4 Project Management and CPM

### Q4(a)(i)

**Answer: BCR = 1.4 means benefits are 1.4 times the costs, i.e. benefits exceed costs by 40%, so the project is economically worth considering.**

**PPT 知识点定位：**
- Lecture 1, Benefit Cost Ratio
- `BCR = Total Benefits / Total Costs`
- `BCR > 1` means benefits greater than costs

解释：

`BCR = 1.4 > 1`

所以项目收益现值大于成本现值。若只从 BCR 看，Project A is economically attractive。

### Q4(a)(ii)

**Answer: A regulation is legally mandatory and must be followed; a standard is usually a recommended or industry specification and is not mandatory unless referenced by law or contract.**

**PPT 知识点定位：**
- Lecture 1, Standards and Regulations

考试答法：
- Regulation: legally mandatory requirement.
- Standard: agreed guideline/specification/best practice; normally optional unless contractually or legally required.

### Q4(a)(iii)

**Answer: The Basic Sender/Receiver model is a linear information transmission model; the Interactive model is a two-way communication model with feedback.**

**PPT 知识点定位：**
- Lecture 4, Project Communications Management
- Basic communication model: sender, receiver, message
- Communication elements: encoding, decoding, medium/channel, noise, feedback

对比：

| Model | Main elements | 特点 |
|---|---|---|
| Basic Sender / Receiver | Sender, message, channel/medium, receiver, encoding, decoding, noise | 信息主要从 sender 传到 receiver，重点是信息是否被传递和接收。 |
| Interactive | Sender/receiver roles switch, message, channel, feedback, acknowledgement, noise, shared understanding | 双向沟通，接收方给 feedback，双方通过澄清和确认形成共同理解。 |

项目中 interactive communication 更适合 standup meeting、problem solving、design discussion，因为它可以及时检查误解并修正信息。

### Q4(b)(i)

**Answer: CPM network dependencies are as follows.**

**PPT 知识点定位：**
- Lecture 2, Project Schedule Management
- Critical Path Method
- Activity-on-node network

题目表：

| Activity | Duration | Predecessor(s) |
|---|---:|---|
| A | 2 | - |
| B | 1 | - |
| C | 4 | - |
| D | 1 | A |
| E | 2 | B, C, D |
| F | 7 | C |

网络：

```text
Start -> A -> D -> E -> Finish
Start -> B ------^
Start -> C ------^
Start -> C -> F -> Finish
```

更明确地写：
- Start points: A, B, C
- D depends on A
- E depends on B, C, D
- F depends on C
- Finish depends on E and F

### Q4(b)(ii)

**Answer: Forward pass results are as follows.**

**PPT 知识点定位：**
- Lecture 2, Forward pass
- `ES = max(EF of predecessors)`
- `EF = ES + duration`

Assume project starts at date 0.

| Activity | Duration | ES | EF |
|---|---:|---:|---:|
| A | 2 | 0 | 2 |
| B | 1 | 0 | 1 |
| C | 4 | 0 | 4 |
| D | 1 | 2 | 3 |
| E | 2 | 4 | 6 |
| F | 7 | 4 | 11 |

解释：
- A, B, C 无 predecessors，所以 ES = 0。
- D depends on A，所以 ES_D = EF_A = 2。
- E depends on B, C, D，所以 ES_E = max(1, 4, 3) = 4。
- F depends on C，所以 ES_F = 4。
- Project earliest finish = max(EF_E, EF_F) = max(6, 11) = 11 days。

### Q4(b)(iii)

**Answer: Backward pass results are as follows.**

**PPT 知识点定位：**
- Lecture 2, Backward pass
- `LF = min(LS of successors)`
- `LS = LF - duration`

Project duration = 11 days.

| Activity | Duration | LS | LF |
|---|---:|---:|---:|
| A | 2 | 6 | 8 |
| B | 1 | 8 | 9 |
| C | 4 | 0 | 4 |
| D | 1 | 8 | 9 |
| E | 2 | 9 | 11 |
| F | 7 | 4 | 11 |

解释：
- E and F end at project finish, so LF_E = 11, LF_F = 11。
- LS_E = 11 - 2 = 9。
- LS_F = 11 - 7 = 4。
- D only leads to E, so LF_D = LS_E = 9, LS_D = 8。
- B only leads to E, so LF_B = LS_E = 9, LS_B = 8。
- A leads to D, so LF_A = LS_D = 8, LS_A = 6。
- C leads to E and F, so LF_C = min(LS_E, LS_F) = min(9, 4) = 4, LS_C = 0。

### Q4(b)(iv)

**Answer: Total float is as follows.**

**PPT 知识点定位：**
- Lecture 2, Total float / slack
- `Float = LS - ES = LF - EF`

| Activity | ES | EF | LS | LF | Total float |
|---|---:|---:|---:|---:|---:|
| A | 0 | 2 | 6 | 8 | 6 |
| B | 0 | 1 | 8 | 9 | 8 |
| C | 0 | 4 | 0 | 4 | 0 |
| D | 2 | 3 | 8 | 9 | 6 |
| E | 4 | 6 | 9 | 11 | 5 |
| F | 4 | 11 | 4 | 11 | 0 |

### Q4(b)(v)

**Answer: Critical Path = `C -> F`, project duration = `11 days`.**

**PPT 知识点定位：**
- Lecture 2, Critical Path Method
- Critical path is the longest path through the project and determines minimum project duration
- Activities on critical path have zero float

`C` 和 `F` 的 total float 都是 0，所以 critical path 是：

`Start -> C -> F -> Finish`

### Q4(b)(vi)

**Answer: A 1-day delay in Activity C will delay the whole project by 1 day.**

**PPT 知识点定位：**
- Lecture 2, Critical path and float
- Critical activities have zero float

解释：
- C 在 critical path 上。
- C 的 total float = 0。
- C 同时影响 E 和 F，其中 F 是 critical path 上的后续活动。
- 因此 C delay 1 day 会使 F delay 1 day，并使 project finish 从 day 11 推迟到 day 12。

如果要避免总工期延迟，需要对 C 或 F 后续活动做 schedule compression，例如 crashing 或 fast tracking；否则项目完成日期会推迟。

## 总复习索引

| 题目 | 主要考点 | 对应 PPT |
|---|---|---|
| Q1.1, Q3(a) | DFM, sustainability, design change cost | Lecture 5 |
| Q1.2, Q3(b) | 7-QC tools, Pareto, Cause-effect, Control Chart | Lecture 6 |
| Q3(c) | Robust Design, Taguchi loss | Lecture 7 |
| Q3(d) | Cpk, Process Capability | Lecture 8 |
| Q1.4, Q1.5, Q4(a)(i)(ii) | Project definition, initial phase, BCR, standards/regulations | Lecture 1 |
| Q1.6, Q4(b) | WBS, CPM, critical path | Lecture 2 |
| Q1.11, Q1.12, Q4(a)(iii) | Communication, risk management, risk responses | Lecture 4 |
| Q1.9 | Break-even / cost cross-over | Lecture 11 |
| Q2 | DCF, TCO, NPV, cash flow | Lecture 9 and Lecture 13 |
| Q1.10 | Company valuation: cash in bank + IP/design valuation；研发费先减少 cash，不能漏扣或重复扣 | Lecture 14 |
| Q1.7, Q1.8 | Company structure and growth | Lecture 15 |
