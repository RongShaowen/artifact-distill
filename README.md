# artifact-distill · 产物蒸馏

从工作产物（报告、文档、PPT）中逆向蒸馏可复用的AI Skill。

## 定位

**核心洞察**：不提取"产物说了什么"，而是提取"产物是怎么做出来的"。

工作产物是方法论的执行结果——它们蕴含着丰富的分析视角、技术能力和判断规则，但这些知识是隐性的。artifact-distill 通过"产物考古"方法，逆向工程提取这些隐性知识，组装成可调用的AI Skill。

## 在蒸馏生态中的位置

| Skill | 蒸馏对象 | 特点 |
|-------|---------|------|
| cangjie-skill | 书（显性方法论） | RIA-TV++流水线 |
| nuwa-skill | 人（认知操作系统） | 三重验证法 |
| colleague.skill | 同事（工作能力+人格） | 双轨架构 |
| yupi-skill | 自己（思维操作系统） | 心智模型提取 |
| **artifact-distill** | **工作产物（执行结果）** | **产物考古 + RIA-TV++验证** |

artifact-distill 覆盖了蒸馏生态中"工作产物"这一维度，与其他Skill互补而非竞争。

## 快速使用

### 触发方式

```
/artifact-distill                    # Skill名称直接触发
"蒸馏这些文件"                       # 自然语言触发
"把这个报告/文档/PPT蒸馏成skill"
"从这个报告里提取分析方法"
"distill this report into skills"
```

### 输入

- 产物文件（Word/PDF），支持多文件批量
- 分析域（默认舆情分析）
- 半成品数据格式（默认Excel）

### 输出

- 可调用的Skill（SKILL.md + Python脚本）
- DIGEST.md 精华长文
- 完整的提取和验证记录

## 方法论

采用**混合架构**：产物考古提取 + RIA-TV++三重验证。

### 三层提取模型

| 层次 | 提取什么 |
|------|---------|
| Layer 1：分析视角 | 分析维度选择和切入角度 |
| Layer 2：技术能力 | 数据处理和计算方法（Python脚本执行） |
| Layer 3：判断规则 | 决策标准和阈值逻辑（LLM执行） |

### 6阶段流水线

1. **产物诊断** → 理解产物全貌，识别话题类型
2. **三层考古提取** → 并行3个sub-agent提取
3. **三重验证** → 跨产物/预测力/独特性
4. **Skill构造** → 架构分离（Python + SKILL.md）
5. **压力测试** → 5-10条测试prompt
6. **交付** → DIGEST.md + 安装 + darwin进化

### 架构分离原则

数据处理不允许LLM直接执行，必须由Python脚本完成。三层分离：数据处理层（Python）→ 分析计算层（Python）→ 判断决策层（SKILL.md规则）。

## 当前适用域

Phase 1：舆情分析报告（Word/PDF）

后续扩展：竞品分析 → 技术方案 → 项目复盘 → PPT演示

## 文件结构

```
artifact-distill/
├── SKILL.md                # 主Skill定义（触发条件+完整执行流程）
├── README.md               # 本文件
├── methodology/            # 方法论文档（6阶段详细方法）
├── extractors/             # 三层提取器prompt
└── templates/              # 输出模板文件
```

## 参考资源

- `clean_pipeline_v6.py`：数据清洗管道架构参考（pandas向量化、7步清洗、错误处理）
- `cangjie-skill`：RIA-TV++流水线、三重验证
- `nuwa-skill`：三重验证法、五层提取
- AgentSkills开放标准（agentskills.io）
