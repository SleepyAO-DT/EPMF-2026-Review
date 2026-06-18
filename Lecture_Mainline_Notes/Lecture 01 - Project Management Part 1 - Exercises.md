# Lecture 01 - Project Management Part 1 课后习题整理

## 来源
- `Course Files/Lecture 1 -- Project Management_Part1.pdf`
- 题目来源页：p32, p44-p60
- 说明：源 PDF 未提供独立答案页；以下答案与解析依据 Lecture 1 课程内容推导。

## 速记规则
- Project 是 temporary endeavor，产生 unique product/service/result；持续运营不是 project。
- Scope, Schedule, Budget/Cost, Quality, Resources, Risks 是 competing project constraints。
- Initiating process group authorizes the project。
- 按 p19-p23 判断 process group：Initiating 定义新项目/阶段并授权；Planning 建立 total scope、细化目标并制定行动方案；Executing 完成计划中的工作且消耗最多资源；Monitoring and Controlling 跟踪绩效并控制变更；Closing 正式结束项目/阶段。
- 初始阶段会定义 initial scope、提交 initial financial resources、选择 PM、创建 project charter 并授权项目；但资源/成本消耗最多发生在 Executing。
- BCR = Total Benefits / Total Costs；BCR > 1 才表示 benefits greater than costs。
- NPV、BCR、IRR 是不同指标，不能在缺少规模/基准时随便横向比较。

## Practice: Cost Benefit Example

### 题目
根据 p32 表格：

| Item | Year | Future Value | Interest Rate | Present Value |
|---|---:|---:|---:|---:|
| Project Cost | 1 | $500,000 | 10% | $454,545 |
| Operation Cost | 2 | $280,000 | 5% | $253,968 |
| Operation Cost | 3 | $175,000 | 8% | $138,921 |
| Project Benefit | 3 | $900,000 | 9% | $694,965 |

计算：
- Total Project Cost after 3 years
- Total Project Benefit after 3 years
- Benefit Cost Ratio
- Net Benefit
- 判断项目是否值得 pursuing

### 答案
```text
Total Project Cost = 454,545 + 253,968 + 138,921 = 847,434
Total Project Benefit = 694,965
BCR = 694,965 / 847,434 = 0.82
Net Benefit = 694,965 - 847,434 = -152,469
```

结论：项目不值得 pursuing，因为 `BCR < 1` 且 `Net Benefit < 0`，即成本现值大于收益现值。

### 解析
表格已经把不同年份的 Future Value 折现为同一时间点的 Present Value，因此可以直接加总 PV。不要直接相加 future value，因为不同年份的钱不在同一时间基准上。

判断标准来自 p31：
- `BCR > 1`：benefits greater than costs，项目值得考虑。
- `BCR < 1`：benefits lesser than costs，项目通常不值得 pursuing，除非有 intangible benefit。
- `BCR = 1`：benefits equal costs，项目也不值得 pursuing。

## Multiple Choice Questions

### Q1
Which of the following is not a project?

A. A bridge on a Panama Canal  
B. Developing content for a new course  
C. Environmental awareness campaign  
D. Running a cab

**答案：D**

**解析：** Project 是 temporary endeavor，具有明确开始/结束和 unique output。Running a cab 是持续运营 activity，不是临时项目。A/B/C 都可形成具体交付物或结果。

### Q2
Scope, Schedule, Budget, Quality, Resources, Risks are called:

A. Important knowledge areas  
B. Process groups  
C. Competing project constraints  
D. Business objectives

**答案：C**

**解析：** 这些是项目经理需要平衡的 competing constraints。它们互相影响，例如压缩 schedule 可能增加 budget 或 risk。

### Q3
The collection of generally sequential and sometimes overlapping project phases is known as:

A. Project Management Office  
B. Project Management Information systems  
C. Project Life Cycle  
D. Project Management methodology

**答案：C**

**解析：** Project Life Cycle 指项目从开始到结束的一系列 phases，这些阶段通常 sequential，也可能 overlap。

### Q4
Which process group authorizes the project?

A. Initiating  
B. Planning  
C. Executing  
D. Monitoring and Controlling

**答案：A**

**解析：** Initiating process group 的核心作用是正式启动/授权项目或阶段。Planning 是制定计划，Executing 是执行，Monitoring and Controlling 是监控和控制。

### Q5
Which of the following is not true about the initial phase of a project?

A. The cost associated at the beginning of the project is highest.  
B. Stakeholders have maximum influence during this phase.  
C. The highest uncertainty is at this stage of the project.  
D. All the above statements are correct.

**答案：A**

**解析：** 按 p19，Initiating 阶段会定义 initial scope、提交 initial financial resources、选择 Project Manager、创建 Project Charter 并授权项目；这说明初期会有初始资源投入，但不代表成本最高。按 p21，Executing 是完成 project management plan 中工作的阶段，并且 “most of the project resources will be consumed”。因此“项目开始时成本最高”不正确，A 是答案。

### Q6
Which of the following would be the MOST appropriate thing to do during the planning process group?

A. Work with stakeholders to determine their communication preferences  
B. Determine the initial project organization  
C. Refine control limits  
D. Verify Scope

**答案：A**

**解析：** 按 p20，Planning Process Group 的核心是 establish the total scope of the effort、define/refine objectives，并制定达到目标的 course of action；它还会通过 feedback loops 逐步细化计划。A 是在规划阶段与 stakeholders 确定沟通偏好，属于制定后续执行方式的一部分，最符合 planning。

为什么 D 不选：p20 说 Planning 是建立 total scope，不是验证 scope。`Verify Scope` 是对已经完成/形成的范围或交付内容进行确认，不是 p20 所说的规划动作；p22 的 Monitoring and Controlling 才是 track/review progress、识别需要变更的区域并控制变更。因此不能因为选项里有 Scope 就判为 Planning。

### Q7
Project A has a BCR of 1.4. What can we infer from this?

A. That Breaking distance is 140 percent of the cornering radius in a standardized performance test  
B. That benefits are forty percent above costs  
C. The costs exceed benefits by 40%  
D. That Project A should be cancelled immediately, and all investments should be viewed as sunk costs

**答案：B**

**解析：** `BCR = Benefits / Costs = 1.4`，说明 benefits 是 costs 的 1.4 倍，也就是 benefits 比 costs 高 40%。BCR > 1 代表项目有经济吸引力。

### Q8
Project D has an IRR of 13%. What can we infer from this?

A. Project D is a money loser  
B. Project D is rather profitable  
C. Thirteen percent of the implemented risk response plans in Project D have resulted in the manifestation of secondary risks.  
D. With an Integrated Risk Register of 13 percent, Project D is experiencing thirteen percent of the risks identified in the Risk management plan.

**答案：B**

**解析：** IRR 是 Internal Rate of Return，即项目回报率。Lecture 1 说明 larger IRRs are better than smaller IRRs。13% 是正回报，选项中 B 最符合。

### Q9
Project A has an NPV of $1.2 million; Project B has a BCR of 1.035; Project C has an IRR of -0.03 percent. Which of these project appears to be most attractive?

A. Project A  
B. Project B  
C. Project C  
D. Project C is least attractive, but we can't be sure whether A or B is most attractive

**答案：D**

**解析：** Project C 的 IRR 为负，明显最不吸引人。但 A 用 NPV 表示，B 用 BCR 表示，两者指标口径不同；没有投资规模、成本基数或统一指标时，不能直接断定 A 或 B 谁更优。

### Q10
Which of the following skills are not core competencies of a project manager?

A. Project management skills  
B. Business management skills  
C. Leadership skills  
D. Expert Technical skills

**答案：D**

**解析：** Lecture 1 中 project manager competencies 重点包括 project management、business/strategic management、leadership 等。专家级技术能力有帮助，但不是项目经理核心胜任力本身。

### Q11
In a project, Project Manager is trying to balance competing constraints. Which among the following is not true?

A. The project manager is trying to balance Scope and Budget  
B. The project manager is trying to balance Resources and Quality  
C. The project manager is trying to balance Schedule and Risks  
D. The project manager is trying to balance Scope and Procurements

**答案：D**

**解析：** Lecture 1 明确列出的 competing constraints 是 Scope, Schedule, Budget, Quality, Resources, Risks。Procurements 是知识领域/管理活动，不在这组 competing constraints 中。

### Q12
Which of the following is not true about Project Manager?

A. The role of a Project Manager is distinct from that of a functional manager or operations manager  
B. Project manager is the person assigned by the performing organization  
C. Project manager leads the team to achieve project objectives  
D. Project manager has to authorize business case along with business analyst

**答案：D**

**解析：** PM 的职责是领导团队实现 project objectives。Business case 通常用于项目选择/授权，不是 PM 与 business analyst 一起必须授权的事项。A/B/C 符合 PM 定义与角色。

### Q13
You are a project manager for an electrical manufacturing company involved in developing innovative components for renewable energy solutions. You have noticed that one of your team members is lacking knowledge in electronic component design. The same was intimated to him, and you tried sending him for training. However, the team member started arguing that he is an expert in electronic component design. Which of the following best describes this situation?

A. The team member is consciously incompetent  
B. The team member is unconsciously incompetent  
C. The team member is consciously competent  
D. The team member is unconsciously competent

**答案：B**

**解析：** 该成员缺乏能力但自己不知道，还认为自己是专家，属于 unconsciously incompetent，即“不知道自己不知道”。

### Q14
During one of the standup meetings, a team member asked you the difference between standard and regulation. How would you respond?

A. No difference. We can adopt them based on project requirements  
B. Both have to be compulsorily followed based on project requirements  
C. Standards are mandatory and regulations are optional  
D. Regulations are mandatory and standards are optional

**答案：D**

**解析：** Regulation 是法规/强制要求，必须遵守。Standard 通常是标准/建议性规范，可根据项目、合同或组织要求采用；除非被法规或合同引用，否则一般不是 mandatory。

### Q15
How much time will project managers spend their time on a project in communicating?

A. 90 percent  
B. 45 percent  
C. 70 percent  
D. 20 percent

**答案：A**

**解析：** 项目经理大量时间用于 communication，这是项目管理常见考点。题目选项中课程语境对应 90%。

### Q16
You are assigned to an electronic product development project. You have earlier worked as a project manager for a few electronic devices and have successfully overseen their development. You have a complete understanding and knowledge of designing such electronic products. When the team is preparing detailed electronic schematics and plans, you are directing the team and correcting their mistakes. The team is modifying circuit designs as per your suggestions. Which type of power are you using here?

A. Reward Power  
B. Coercive Power  
C. Expert Power  
D. Positional Power

**答案：C**

**解析：** 题干强调你具备相关电子产品设计知识，并用专业经验指导团队。这是 expert power，而不是奖励、惩罚或职位权力。

### Q17
Which of the following is true about Leadership?

A. The process of influencing a group toward the achievement of goals  
B. A group that achieves goals  
C. The function of influencing a group towards the achievement of goals  
D. Directing a group towards the achievement of goals

**答案：A**

**解析：** Leadership 的经典定义是 influencing a group toward the achievement of goals。关键词是 process of influencing，而不是单纯 directing。

## 答案速查

| Question | Answer |
|---:|:---:|
| Practice p32 | BCR = 0.82; Net Benefit = -$152,469; not worth pursuing |
| 1 | D |
| 2 | C |
| 3 | C |
| 4 | A |
| 5 | A |
| 6 | A |
| 7 | B |
| 8 | B |
| 9 | D |
| 10 | D |
| 11 | D |
| 12 | D |
| 13 | B |
| 14 | D |
| 15 | A |
| 16 | C |
| 17 | A |
