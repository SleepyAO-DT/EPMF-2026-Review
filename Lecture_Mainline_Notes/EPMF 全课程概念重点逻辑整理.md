# EPMF 全课程概念重点逻辑整理

## 来源与使用范围
- 主知识来源：`Course Files/` 中 Lecture 01-16 的课程文件。
- 整理基础：`Lecture_Mainline_Notes/` 中已生成的 lecture 主线笔记。
- 考点校准：`Past Exam/` 中 2023、2024、2025 解析文档的题型与高频概念。
- 未使用来源：未读取或引用 `笔记/` 目录内容。

## 全课程总主线
EPMF 的逻辑不是 16 节课各背各的，而是一条从工程项目到公司决策的链：

1. **Project Management**：把工程目标拆成可管理的 scope、schedule、cost、resources、communication 和 risk。
2. **Design for Manufacturing**：把设计选择转化为制造成本、质量、可持续性、variation 和 process capability。
3. **Engineering Economics**：把工程方案转化为可比较的 cost、cash flow、break-even、make-or-buy、outsourcing、TCO 和 NPV。
4. **Company and Strategy**：把项目与技术放回公司实体、组织结构、估值、战略和工程职业环境中理解。

考试做题时先判断题目属于哪条链：项目怎么管、产品怎么造、钱怎么算、公司怎么运作。不要先套公式；先确定口径，再选工具。

## 一、Project Management 模块：把不确定工程目标变成可控交付

### Lecture 01 - Project Management Part 1
**主线一句话：**Project Management 是在有限资源和不确定性下，把工程目标组织成可计划、可执行、可监控、可交付的工作。

**思维逻辑：**
- 先识别什么是 `Project`：临时性、独特目标、明确 deliverable、受资源和时间限制。
- 再识别为什么需要管理：工程项目天然存在 scope、time、cost、quality、risk 和 stakeholder 冲突。
- 最后落到项目经理角色：不是单纯懂技术，而是整合沟通、计划、商业判断和领导能力。

**重点概念：**`Project`、`Project Management`、`Stakeholder`、`Deliverable`、`Scope`、`Time`、`Cost`、`Quality`、`Risk`、`Portfolio / Program / Project`。

**考试抓手：**
- 定义题：写清 project 的 temporary、unique、deliverable、constraints。
- 解释题：说明 PM 如何平衡 scope/time/cost/quality/risk。
- 项目选择题：`NPV`、`BCR`、`IRR` 指标口径不同，不能随便直接横向比较。

**常见错误：**
- 把 project management 写成“排进度表”。Schedule 只是其中一个知识域。
- 把 stakeholder 写成 shareholder。Stakeholder 范围更大。

### Lecture 02 - Project Management Part 2
**主线一句话：**先定义和控制项目范围，再把范围拆成活动、依赖和进度计划。

**思维逻辑：**
- `Scope Management` 先回答“项目包括什么、不包括什么”：collect requirements、define scope、create WBS。
- `WBS` 把交付物和项目工作拆成 work packages，是后续估算、排程和责任分配的基础。
- `Schedule Management` 在 scope 清楚后进行：define activities、sequence activities、estimate durations、develop schedule、control schedule。
- `Critical Path Method` 用 forward pass 和 backward pass 找出最短项目工期和 zero-float activities。

**重点概念：**`Product Scope`、`Project Scope`、`Requirements`、`WBS`、`Validate Scope`、`Control Scope`、`Critical Path`、`Float`、`Gantt Chart`。

**重点公式 / 方法：**
- Three-point estimating:
  - `Triangular E = (O + M + P) / 3`
  - `PERT Beta E = (O + 4M + P) / 6`
  - `Standard deviation = (P - O) / 6`
- CPM:
  - forward pass 算 `ES / EF`
  - backward pass 算 `LS / LF`
  - `Total float = LF - EF = LS - ES`

**考试抓手：**
- WBS 题看 `100% rule`：WBS 包含 100% project work；不在 WBS 中就是 out of scope。
- CPM 题按图逐步算，不凭直觉找最长路径。
- Gantt 题要说 dependency、slack/float、critical path change，不要只说“直观”。

**常见错误：**
- 把 WBS 当组织结构图或时间表。
- 没有区分 `Validate Scope` 的正式验收和 `Control Scope` 的变更控制。

### Lecture 03 - Project Management Part 3
**主线一句话：**项目成本管理决定钱如何计划、估算、预算和控制；资源管理决定人、设备、材料如何获得和使用。

**思维逻辑：**
- Cost management 先定规则，再估算活动成本，再形成 budget/cost baseline，最后用实际表现监控偏差。
- Resource management 不只管人，也管设备、材料、设施和团队协作方式。
- `Earned Value Management` 把进度和成本放到同一套数值体系中判断项目健康。

**重点概念：**`Cost Management Plan`、`Cost Estimates`、`Cost Baseline`、`Budget`、`Management Reserve`、`PV`、`EV`、`AC`、`CPI`、`SPI`、`RAM`。

**重点公式 / 方法：**
- `SV = EV - PV`：进度偏差。
- `CV = EV - AC`：成本偏差。
- `SPI = EV / PV`：进度效率。
- `CPI = EV / AC`：成本效率。
- `CPI > 1` 表示 under budget；`CPI < 1` 表示 over budget。
- `SPI > 1` 表示 ahead of schedule；`SPI < 1` 表示 behind schedule。

**考试抓手：**
- “实际花了多少钱”是 `AC`；“完成工作原本应值多少钱”是 `EV`；“计划到现在应完成多少价值”是 `PV`。
- `Cost baseline` 是 Determine Budget 的输出，受正式 change control，不含 management reserves。
- 责任归属题优先找 `Responsibility Assignment Matrix`。

**常见错误：**
- 把 `Estimate Costs` 和 `Determine Budget` 混在一起。
- 看到花费少就说项目好，忽略是否完成了对应工作量。

### Lecture 04 - Project Management Part 4
**主线一句话：**计划不能消除不确定性，项目经理必须通过沟通、风险分析、响应策略和监控形成闭环。

**思维逻辑：**
- Communication management 确保正确的信息在正确时间给到正确对象。
- Risk management 先识别不确定事件，再评估 probability 和 impact，最后制定 response 并持续 monitor。
- 项目收尾不是“做完就结束”，而是正式验收、移交、总结和关闭资源。

**重点概念：**`Sender`、`Receiver`、`Message`、`Medium`、`Feedback`、`Pull Communication`、`Risk`、`Probability`、`Impact`、`Risk Matrix`、`Mitigate / Avoid / Transfer / Accept`、`EMV`。

**重点公式 / 方法：**
- Communication channels: `n(n - 1) / 2`，其中 `n` 要包括 project manager。
- `EMV = Σ(probability x outcome)`。
- Qualitative risk analysis 用 probability-impact matrix 排优先级。

**考试抓手：**
- 题干出现 formal acceptance，优先想到 `Validate Scope`；出现 timely collection/distribution/storage/retrieval of information，想到 `Manage Communications`。
- 风险 response strategy 题：降低概率/影响是 `mitigate`，转移责任/损失是 `transfer`，不做额外行动但接受后果是 `accept`。
- SWOT 是 risk identification 的工具。

**常见错误：**
- 把 risk 写成已经发生的问题。Risk 是未来不确定事件。
- communication channel 计算漏掉 PM。

## 二、DFM 模块：设计选择如何决定制造成本、质量和变异风险

### Lecture 05 - Design For Manufacturing Part 1
**主线一句话：**DFM 的本质是在设计阶段降低制造复杂度、成本和质量风险，因为多数生产成本由早期设计决策决定。

**思维逻辑：**
- 产品能不能稳定、低成本制造，往往不是生产线最后才决定，而是设计阶段已经决定。
- DFM 通过 simplification、standardisation、合理 tolerance、material selection、automation 和 process integration 降低制造难度。
- Sustainability 把设计影响扩展到经济、环境和社会三支柱，并引入 circular economy 的 `4Rs`。

**重点概念：**`DFM`、`Manufacturability`、`Part Count`、`Assembly`、`Standardisation`、`Tolerance`、`Sustainability`、`Circular Economy`。

**考试抓手：**
- DFM 最有效阶段是 `initial design`：影响最大、变更成本最低。
- `4Rs = Reduce, Reuse, Repair, Recycle`。
- Sustainability 三支柱：economic、environmental、social。
- 比较两个 design 时，不要只说 part count 少的一定更好；要加上维修、复用、低批量、材料和可持续性条件。

**常见错误：**
- 写成 DFM 只是“降低成本”。它也影响质量、可靠性、生产效率、供应链和 time to market。
- 把 `Replace` 写进 4Rs。

### Lecture 06 - Design For Manufacturing Part 2
**主线一句话：**Quality management 要区分预防缺陷的 QA、识别缺陷的 QC，并用 7-QC tools 与 Cost of Quality 做决策。

**思维逻辑：**
- `QA` 是 proactive prevention，通过流程、制度、培训和设计减少缺陷发生。
- `QC` 是 reactive identification，通过检查、测试和统计工具发现缺陷。
- 7-QC tools 用于不同问题场景；Cost of Quality 把质量投入和失败损失放到同一张成本图里。

**重点概念：**`Quality Assurance`、`Quality Control`、`Flowchart`、`Check Sheet`、`Pareto Chart`、`Cause-and-effect Diagram`、`Control Chart`、`Histogram`、`Scatter Diagram`、`Cost of Quality`。

**重点方法：**
- `Pareto Chart`：按 frequency/impact 降序排列，找少数关键问题。
- `Cause-and-effect / Fishbone Diagram`：识别和分类 root causes。
- `Control Chart`：按时间序列判断 process 是否 stable / under control。
- `Histogram`：看分布。
- `Scatter Diagram`：看两个变量关系。
- Cost of Quality：`prevention`、`appraisal`、`internal failure`、`external failure`。

**考试抓手：**
- 题干有 over time、stable、under control，优先 `Control Chart`。
- product recall、warranty repair 属于 `External Failure Cost`。
- training、equipment upgrade 更接近 `Prevention Cost`。

**常见错误：**
- QA/QC 混写。
- 把 Pareto chart 说成普通 pie chart 或只说 cumulative line。

### Lecture 07 - Design For Manufacturing Part 3
**主线一句话：**Robust Design 不是靠更多检查保证质量，而是在设计阶段降低 variation/noise 对 target performance 的影响。

**思维逻辑：**
- 制造和使用环境中总有 variation，完全消除往往不现实或成本过高。
- Robust Design 通过 control factors 的选择，让输出对 noise factors 不敏感。
- Taguchi viewpoint 把质量理解为偏离 target 带来的 loss，而不是只看是否超出 tolerance。

**重点概念：**`Robust Design`、`Taguchi Method`、`Target Performance`、`Control Factor`、`Noise Factor`、`Signal Factor`、`Quality Loss`。

**重点公式 / 方法：**
- Nominal-the-best: `L(y) = k(y - m)^2`
- 平均损失可按逐点 loss 求平均，或在课程选择题语境中使用 `Q = k[(μ - m)^2 + σ²]`。
- 常见 Taguchi loss types：`nominal-the-best`、`smaller-the-better`、`larger-the-better`。

**考试抓手：**
- 问 robust design 的作用：降低 variation 对功能的影响，而不是增加 inspection。
- 问参数分类：可控的是 `control factors`；不可控或控制成本高的是 `noise factors`。
- 算 Taguchi loss 时先确认 target `m`、系数 `k` 和数据口径。

**常见错误：**
- 只看产品是否在 tolerance 内，忽略偏离 target 也有 loss。
- 把 `Target-the-zero` 当作课程中的标准 loss type。

### Lecture 08 - Design For Manufacturing Part 4
**主线一句话：**Six Sigma 用缺陷、变异和 process capability 衡量过程质量，并通过 DMAIC 做系统改进。

**思维逻辑：**
- `Sigma` 是 standard deviation，表示过程波动。
- Six Sigma 把质量问题转成 defects per million opportunities，并用 DMAIC 形成改善闭环。
- Process capability 把 process variation 与 specification limits 比较，判断过程是否能稳定产出合格品。

**重点概念：**`Six Sigma`、`Sigma`、`DPMO`、`CTQ`、`DMAIC`、`Process Capability`、`Cp`、`Cpk`、`Cost of Poor Quality`。

**重点公式 / 方法：**
- `DMAIC = Define, Measure, Analyze, Improve, Control`
- `Cp = (USL - LSL) / (6σ)`
- `Cpk = min[(USL - μ)/(3σ), (μ - LSL)/(3σ)]`
- `Cpk < 1.00`：high defect risk；`1.00 <= Cpk < 1.33`：moderate risk；`Cpk >= 1.67`：highly capable / minimal risk。

**考试抓手：**
- CTQ 是显著影响 output quality 的过程要素。
- Cpk 既看 spread，也看 process mean 是否偏离中心；只看均值在规格内不够。
- 如果 control chart 显示 process unstable，严格说应先稳定过程，再解释 capability。

**常见错误：**
- 把 `Calibrate` 写成 DMAIC 阶段。
- 用 `Cp` 代替 `Cpk`，忽略均值偏移。

## 三、Engineering Economics 模块：把工程选择转化为统一财务口径

### Lecture 09 - Introduction to Engineering Economics
**主线一句话：**工程经济学把技术方案转化为成本、收入、现金流和可比替代方案的经济判断。

**思维逻辑：**
- 工程方案不能只看技术可行，还要看资金、收益、时间价值和风险。
- 财务报表各自回答不同问题：Balance Sheet 看某一时点，Income Statement 看一段期间盈利，Cash Flow Statement 看现金是否足够继续交易。
- 后续 make-or-buy、break-even、DCF 都依赖“统一口径比较”。

**重点概念：**`Engineering Economics`、`Cost`、`Revenue`、`Cash Flow`、`Alternative`、`Time Value of Money`、`Gross Profit`、`EBITDA`、`Net Income`。

**考试抓手：**
- Cash 和 profit 不是一回事。公司可以账面盈利但现金流紧张。
- Income Statement 关注收入和费用；Cash Flow Statement 关注现金进出；Balance Sheet 关注资产、负债和权益。
- 比较方案前先明确时间范围、成本边界和单位。

**常见错误：**
- 把销售收入当现金立刻到账，忽略 net terms / receivables。
- 只比较购买价格，不比较总成本。

### Lecture 10 - Engineering Economics Make or Buy
**主线一句话：**Make-or-Buy 不是比较单价，而是比较 relevant future costs、opportunity cost、capacity、quality、risk 和 strategic control。

**思维逻辑：**
- 先列 make 方案和 buy 方案的成本结构。
- 再只保留不同方案之间会改变的未来成本，即 relevant costs。
- 最后加入非财务因素：core competence、供应风险、质量、保密、产能和灵活性。

**重点概念：**`Make or Buy`、`Fixed Cost`、`Variable Cost`、`Purchase Cost`、`Relevant Cost`、`Sunk Cost`、`Opportunity Cost`、`Capacity`、`Supplier Risk`。

**重点方法：**
- Lease-or-buy：令两方案总成本相等求 break-even duration。
- 不可避免 fixed overhead 不应作为节省项。
- 若外购释放资源可出租或另作他用，租金/收益是 opportunity benefit，应纳入比较。

**考试抓手：**
- 看到 already spent / sunk cost，不纳入当前决策。
- 看到厂房可出租，要把 rental income 从 buy 方案成本中扣除或作为 buy 的 benefit。
- 最后要用一句话评价非财务风险，不能只给计算结论。

**常见错误：**
- 把所有 fixed overhead 都当作可避免成本。
- 只看 supplier price 小于 internal full cost 就判断 buy。

### Lecture 11 - Engineering Economics Break-Even Analysis
**主线一句话：**Break-even analysis 用固定成本、单位变动成本和售价判断多少产量或收入能覆盖成本。

**思维逻辑：**
- 先区分 fixed cost 和 variable cost。
- 再写 total cost 与 total revenue。
- 最后令两者相等求 break-even quantity，并可进一步算 profit、margin of safety 和图形交点。

**重点概念：**`Break-Even Point`、`Fixed Cost`、`Variable Cost`、`Total Cost`、`Revenue`、`Contribution Margin`、`Margin of Safety`。

**重点公式 / 方法：**
- `TC = F + VC x Q`
- `R = SP x Q`
- `Break-even: F + VCQ = SPQ`
- `Q = F / (SP - VC)`
- `Profit = SPQ - (F + VCQ)`

**考试抓手：**
- Break-even 是 profit = 0，不是最大利润。
- 若问 revenue break-even，要把 quantity 与 selling price 对应起来。
- Table method 和 graph method 本质一样：找 total cost 与 revenue 相交点。

**常见错误：**
- 固定成本随产量变化写错。
- 忘记 contribution margin 必须 `SP > VC` 才能覆盖 fixed cost。

### Lecture 12 - Engineering Economics Outsourcing
**主线一句话：**Outsourcing 不是“外部更便宜”，而是成本、核心能力、供应商管理、知识控制和战略风险的综合判断。

**思维逻辑：**
- 先界定要外包的活动是什么。
- 再判断它是否属于 `core competence` 或核心知识产权。
- 然后比较内部成本、外包报价、transaction cost 和 supplier management cost。
- 最后评价 quality risk、delivery dependence、knowledge loss、lock-in 和 contract change risk。

**重点概念：**`Outsourcing`、`Insourcing`、`Rightsourcing`、`Core Competence`、`Transaction Cost`、`Supplier Management`、`Quality Risk`、`Strategic Control`。

**考试抓手：**
- 适合外包：非核心、外部供应商能力强、需求波动大、内部产能不足、需要快速获得规模或技术。
- 不适合外包：核心 IP、质量直接影响品牌、供应链不可靠、长期控制权损失高。
- 答 evaluate 题时至少覆盖 cost、quality、risk、control、strategic fit。

**常见错误：**
- 只写 cheaper。
- 忽略外包增加了沟通、监督、合同和供应商锁定风险。

### Lecture 13 - Engineering Economics DCF / TCO / Capex / Opex
**主线一句话：**Lecture 13 的核心是统一口径：不同时间点的钱要折现，不同类型的成本要放入 TCO 边界后比较。

**思维逻辑：**
- 先区分 `cost`、`price`、`profit`，以及 `cash flow` 的时间点。
- 再区分 `Capex`、`Opex` 和 `TCO`，明确哪些成本属于生命周期总成本。
- 最后用 DCF 把未来 cash flows 折成 present value，再用 NPV/BCR/IRR 判断项目吸引力。

**重点概念：**`Discounted Cash Flow`、`Present Value`、`Net Present Value`、`Discount Rate`、`IRR`、`BCR`、`TCO`、`Capex`、`Opex`、`Cash Flow`。

**重点公式 / 方法：**
- `FV = PV(1 + r)^n`
- `PV = Vn / (1 + r)^n`
- 多期现值：`PV = Σ[Vi / (1 + r)^i]`
- `NPV = PV_benefits - PV_costs`
- `B/C > 1` 或 `NPV > 0` 通常表示经济性可考虑。
- `IRR` 是使 `NPV = 0` 的折现率。

**考试抓手：**
- 先画 cash flow timeline，再折现。
- `Capex` 是资本性支出，`Opex` 是运行维护支出，`TCO` 是全生命周期总成本。
- NPV 为正不等于无风险；还要看 margin 是否足够抵抗 discount rate 上升、收入下降和成本超支。

**常见错误：**
- 把未来现金流直接和今天成本相加。
- 把 price、cost、profit、cash 混成一个口径。

## 四、Company / Strategy 模块：工程活动所在的商业组织环境

### Lecture 14 - What is a Company
**主线一句话：**Company 是具有法律身份、资产、责任、所有权和治理结构的商业实体，不只是一群人在一起工作。

**思维逻辑：**
- 先理解公司为何存在：聚集资源、承担风险、创造产品或服务价值。
- 再区分 ownership、directors、liability、profit 和 stakeholder。
- 最后把公司估值理解为资产、现金、IP/design/product valuation、customer base 等的组合。

**重点概念：**`Company`、`Limited Company`、`Business`、`Shareholder`、`Stakeholder`、`Profit`、`Liability`、`Value Creation`、`Market Capitalisation`。

**重点方法：**
- 课程中的简化 company valuation 口径：
  - `valuation = cash in bank + IP/design/product valuation + other assets/customer base`
- 已经发生的研发费或制造费先减少 cash。
- design/IP 的当前估值作为资产加入 valuation。
- 股权稀释题：新投资额 ÷ share price = new shares；ownership = shares owned / total shares。

**考试抓手：**
- Company valuation 题一定先区分 cash、cost、profit、asset/IP valuation。
- 研发费不要漏扣 cash，也不要从 IP valuation 里重复扣。
- Shareholder 是所有者；stakeholder 包括客户、员工、供应商、政府、社区等更广群体。

**常见错误：**
- 把已花掉的钱仍留在 cash in bank。
- 把 shareholder 和 stakeholder 混用。

### Lecture 15 - Company Structure
**主线一句话：**Company Structure 决定谁决策、谁执行、资源如何分配、信息如何流动。

**思维逻辑：**
- 组织结构不是只画层级图，而是解释权力、责任、沟通和控制。
- 初创到正式组织通常经历更高 formalisation、standardisation、hierarchy 和控制机制。
- `Structure follows strategy`：组织结构要服务公司战略、产品、市场和技术路线。

**重点概念：**`Organisational Structure`、`Functional Structure`、`Divisional Structure`、`Matrix Structure`、`Hierarchy`、`Department`、`Reporting Line`、`Strategy-Structure Fit`。

**结构分析模板：**
- `Functional structure`：专业能力集中、效率高；跨部门协调可能慢。
- `Project/product structure`：围绕目标响应快；可能重复配置资源。
- `Matrix structure`：兼顾职能专业和项目协作；风险是双重汇报和优先级冲突。
- `Divisional structure`：按产品/地区/业务单元分组，适合大型组织，但可能资源重复。

**考试抓手：**
- 判断 startup structure：少层级、低 formalisation、直接监督、wide span of control。
- 判断 defenders strategic posture：重 efficiency/stability、well-defined market、formal/centralized/controlled。
- 解释 matrix 时必须同时写优点和冲突。

**常见错误：**
- 只写组织图，不解释 communication、decision speed、resource sharing、innovation 和 control。
- 认为某一种结构永远最好。结构要和 strategy 匹配。

### Lecture 16 - Company Strategy and Engineering Careers
**主线一句话：**Strategy 是长期方向、竞争选择和资源配置；工程职业发展要把技术能力放进商业、项目和组织环境里。

**思维逻辑：**
- Strategy 不是 vague plan，而是对目标市场、价值主张、竞争优势和资源配置做选择。
- Competitive advantage 可来自 cost leadership、differentiation、innovation、quality、brand、process efficiency 等。
- 工程师职业不只靠 technical skills，还需要 project skills、communication、commercial awareness、ethics 和 lifelong learning。

**重点概念：**`Strategy`、`Competitive Advantage`、`Differentiation`、`Cost Leadership`、`Innovation`、`Product Strategy`、`Technology Strategy`、`Engineering Career`。

**答题模板：**
- Strategy 题：先写 long-term direction，再写 target customer / value proposition / competitive advantage，最后写 resource alignment 和 trade-offs。
- Career 题：technical skills + project management + communication + commercial awareness + ethics + lifelong learning。

**考试抓手：**
- `Strategy = long-term advantage + resource alignment`。
- Cost leadership 题要写规模、流程效率、供应链；风险是质量下降或被更低成本竞争者追赶。
- Differentiation 题要写功能、品牌、服务、创新；风险是成本高或客户不愿支付溢价。

**常见错误：**
- 把 strategy 写成“计划未来做什么”，缺少竞争优势和取舍。
- 工程职业题只写技术，不写商业和沟通。

## 高频题型总索引

| 题型 | 对应 Lecture | 做题核心 |
|---|---:|---|
| Project definition / process groups | L1 | project temporary + unique + deliverable + constraints |
| WBS / scope | L2 | 100% rule；不在 WBS 中就是 out of scope |
| CPM / Gantt / float | L2 | forward pass、backward pass、float、critical path |
| EVM: CPI / SPI | L3 | `CPI=EV/AC`，`SPI=EV/PV` |
| Communication channels | L4 | `n(n-1)/2`，记得算 PM |
| Risk response / EMV | L4 | avoid / transfer / mitigate / accept；`EMV=Σp x value` |
| DFM timing / principles / 4Rs | L5 | initial design；six principles；Reduce/Reuse/Repair/Recycle |
| 7-QC tools / Control Chart | L6 | Pareto 找关键问题；Control Chart 看 over time stability |
| Taguchi loss / robust design | L7 | `L(y)=k(y-m)^2`；noise vs control factors |
| Six Sigma / Cpk | L8 | DMAIC；`Cp` 看 spread，`Cpk` 看 spread + centering |
| Financial statements / cash flow | L9 | Balance Sheet 时间点；P&L 和 Cash Flow 是期间 |
| Make-or-buy | L10 | relevant future cost + opportunity cost + strategic risk |
| Break-even | L11 | `Q = F/(SP-VC)`；profit = revenue - total cost |
| Outsourcing | L12 | cost + core competence + supplier risk + control |
| DCF / NPV / TCO | L13 | timeline -> PV -> NPV；Capex/Opex/TCO 口径清楚 |
| Company valuation | L14 | cash 先扣成本；IP/design valuation 作为资产加回 |
| Company structure | L15 | structure affects decision, communication, efficiency, control |
| Strategy / career | L16 | long-term advantage + resource alignment + trade-offs |

## 最后一轮复习顺序

1. 先背概念骨架：Project Management、DFM、Engineering Economics、Company Strategy 四条主线。
2. 再练公式题：CPM、EVM、communication channels、EMV、Taguchi loss、Cp/Cpk、break-even、DCF/NPV、company valuation。
3. 最后练解释题模板：DFM comparison、outsourcing evaluation、strategy/structure fit、risk response、financial statement interpretation。

最重要的答题原则：**先定口径，再套工具；先解释概念，再计算；先写结论，再给理由。**
