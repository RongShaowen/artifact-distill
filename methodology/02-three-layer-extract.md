# 02 - 三层提取（Three-Layer Extraction）

> 阶段2的目标：对每个高可蒸馏话题类型，通过三层模型深度提取其蕴含的知识结构。

---

## 1. 三层模型详细定义

### 模型总览

```
┌─────────────────────────────────────────────────────────────┐
│                        三层提取模型                           │
│                                                              │
│  ┌─────────────────────────────────────────────────────┐    │
│  │  第三层：决策层 (Decision Layer)                       │    │
│  │  "怎么判断" ── 阈值、条件、优先级、告警规则             │    │
│  │  例：负面占比>30% → HIGH风险                           │    │
│  └─────────────────────────┬───────────────────────────┘    │
│                            ▲ 依赖                            │
│  ┌─────────────────────────┴───────────────────────────┐    │
│  │  第二层：规则层 (Rule Layer)                           │    │
│  │  "怎么做" ── 计算方法、分析流程、转换逻辑               │    │
│  │  例：情感分数 = f(关键词权重, 上下文修饰)               │    │
│  └─────────────────────────┬───────────────────────────┘    │
│                            ▲ 依赖                            │
│  ┌─────────────────────────┴───────────────────────────┐    │
│  │  第一层：事实层 (Fact Layer)                           │    │
│  │  "是什么" ── 数据来源、字段定义、格式规范               │    │
│  │  例：情感分数取值范围[-1, +1]，字段名sentiment_score    │    │
│  └─────────────────────────────────────────────────────┘    │
│                                                              │
│  提取方向：自底向上（事实→规则→决策）                         │
│  验证方向：自顶向下（决策→规则→事实）                         │
└─────────────────────────────────────────────────────────────┘
```

### 第一层：事实层（Fact Layer）

**定义**：描述"是什么"——数据的客观属性，不包含任何判断。

**提取内容：**

| 类别 | 提取项 | 示例（舆情域） |
|------|--------|---------------|
| 数据来源 | 数据从哪来、格式是什么 | 微博API返回JSON，字段包含text/sentiment/time |
| 字段定义 | 每个字段的含义、类型、取值范围 | sentiment_score: float, [-1, +1] |
| 格式规范 | 数据的标准格式、编码方式 | 日期格式YYYY-MM-DD，情感标签枚举[正面,中性,负面] |
| 样本信息 | 数据量级、覆盖范围、时间跨度 | 日均采集量10万条，覆盖微博/抖音/小红书 |
| 已知约束 | 数据的已知限制、缺失情况 | 周末数据量下降40%，抖音数据T+1延迟 |

**提取规则：**
- 只提取客观事实，不包含"应该"、"建议"等主观判断
- 每条事实必须可验证（查阅数据字典或实际数据即可确认）
- 记录数据来源和采集时间

**舆情域示例：**
```yaml
fact_layer:
  data_source:
    - name: "微博舆情数据"
      format: "JSON/CSV"
      fields: ["text", "user_id", "created_at", "reposts", "comments", "likes"]
      volume: "日均5万条"
    - name: "抖音评论数据"
      format: "JSON"
      fields: ["comment_text", "video_id", "user_id", "created_at", "digg_count"]
      volume: "日均3万条"
  field_definitions:
    sentiment_score: {type: float, range: [-1, 1], description: "情感极性分数"}
    mention_count: {type: int, range: [0, ∞), description: "提及次数"}
    platform: {type: enum, values: [微博, 抖音, 小红书, 知乎], description: "来源平台"}
  constraints:
    - "抖音数据延迟T+1"
    - "周末微博数据量下降约40%"
    - "小红书评论长度限制500字"
```

### 第二层：规则层（Rule Layer）

**定义**：描述"怎么做"——对事实层数据的处理、计算、转换逻辑。

**提取内容：**

| 类别 | 提取项 | 示例（舆情域） |
|------|--------|---------------|
| 计算公式 | 指标如何计算 | 情感倾向度 = Σ(情感分数 × 互动权重) / Σ(互动权重) |
| 分析流程 | 分析的步骤和顺序 | Step1数据清洗→Step2情感标注→Step3聚类→Step4统计 |
| 转换逻辑 | 数据如何映射/转换 | 分数[-1,-0.3]→负面, [-0.3,0.3]→中性, [0.3,1]→正面 |
| 聚合方式 | 如何汇总/分组 | 按平台分组统计、按日聚合取均值 |
| 过滤规则 | 哪些数据应保留/剔除 | 过滤机器人账号（粉丝<10且日发帖>100） |

**提取规则：**
- 规则必须可转化为代码（伪代码或实际代码）
- 记录规则的适用条件和例外情况
- 标注规则的来源（出自哪份产物的哪个段落）

**舆情域示例：**
```yaml
rule_layer:
  R1_data_cleaning:
    description: "原始数据清洗规则"
    steps:
      - step: "去除重复"
        logic: "基于(text + user_id + created_at)去重"
        source: "2024Q1报告-P12"
      - step: "过滤机器人"
        logic: "followers < 10 AND daily_posts > 100 → 机器人"
        source: "2024Q2报告-P8"
      - step: "文本预处理"
        logic: "去除URL/@/#/表情符号，保留中文+英文+数字"
        source: "2024Q1报告-P13"
  
  R2_sentiment_analysis:
    description: "情感分析流程"
    steps:
      - step: "模型标注"
        logic: "使用BERT-base-chinese进行情感三分类"
        source: "2024Q1报告-P15"
      - step: "规则修正"
        logic: "否定词反转（不+好→差），程度词加权（非常×1.5）"
        source: "2024Q2报告-P10"
      - step: "结果校准"
        logic: "人工抽检5%样本，准确率需≥85%"
        source: "2024Q3报告-P7"
  
  R3_aggregation:
    description: "数据聚合规则"
    rules:
      - metric: "日均声量"
        formula: "COUNT(mentions) / days"
        group_by: "platform"
      - metric: "情感分布"
        formula: "COUNT_BY(sentiment_label) / COUNT(total)"
        group_by: "platform, date"
      - metric: "互动量加权情感"
        formula: "SUM(sentiment_score * (reposts + comments + likes)) / SUM(reposts + comments + likes)"
        group_by: "platform"
```

### 第三层：决策层（Decision Layer）

**定义**：描述"怎么判断"——基于规则层结果做出的业务判断和行动决策。

**提取内容：**

| 类别 | 提取项 | 示例（舆情域） |
|------|--------|---------------|
| 阈值规则 | 什么数值触发什么判断 | 负面占比>30% → HIGH风险 |
| 条件决策 | 什么条件组合触发什么行动 | 突发舆情(单日>500条) AND 负面>60% → 启动危机应对 |
| 优先级排序 | 多个发现如何排优先级 | 风险等级：危机>预警>关注>正常 |
| 结论模板 | 结论如何表述 | "本月品牌舆情整体平稳，声量环比+12%，情感正面率68%" |
| 行动建议 | 基于判断应采取什么行动 | HIGH风险→24小时内出应对方案，MEDIUM→本周内跟踪 |

**提取规则：**
- 每条决策规则必须有明确的输入条件和输出结论
- 阈值必须有具体数值（不能是"适当"、"合理"等模糊词）
- 标注决策规则的信心度（基于产物中出现的频次和一致性）

**舆情域示例：**
```yaml
decision_layer:
  D1_risk_levels:
    description: "风险等级判断"
    rules:
      - level: "CRITICAL"
        conditions: 
          - "负面占比 > 60%"
          - "单日负面声量 > 500条"
          - "涉及品牌核心价值（质量/安全/诚信）"
        action: "立即启动危机公关，2小时内出初步应对方案"
        confidence: 0.95
        source: ["2024Q1报告-P20", "2024Q2报告-P22", "2024Q3报告-P18"]
      - level: "HIGH"
        conditions:
          - "负面占比 > 30% OR 负面占比环比上升>15pp"
        action: "24小时内出分析报告和应对建议"
        confidence: 0.90
        source: ["2024Q1报告-P21", "2024Q2报告-P23"]
      - level: "MEDIUM"
        conditions:
          - "负面占比 15%-30%"
        action: "纳入周报跟踪，本周内分析原因"
        confidence: 0.85
        source: ["2024Q1报告-P21", "2024Q3报告-P19"]
      - level: "NORMAL"
        conditions:
          - "负面占比 < 15%"
        action: "常规监控，月报汇总"
        confidence: 0.90
        source: ["2024Q1报告-P21"]

  D2_trend_judgment:
    description: "趋势方向判断"
    rules:
      - direction: "恶化"
        condition: "7日移动均值环比上升 > 15%"
        action: "标记为关注，分析上升原因"
      - direction: "改善"
        condition: "7日移动均值环比下降 > 15%"
        action: "标记为正面，归因分析"
      - direction: "平稳"
        condition: "7日移动均值环比变化在[-15%, +15%]"
        action: "维持现状监控"

  D3_conclusion_templates:
    description: "结论输出模板"
    templates:
      - scenario: "月度正常"
        template: "本月{brand}舆情整体{direction}，声量{volume_change}，正面率{positive_rate}%。"
      - scenario: "风险预警"
        template: "⚠️ 本月{brand}舆情出现{risk_level}级风险信号：{risk_description}。建议{action}。"
```

---

## 2. 三个 Sub-Agent 协调机制

### Sub-Agent 分工

```
┌──────────────────────────────────────────────────┐
│              Orchestrator（协调器）                │
│  负责：任务分发、结果合并、冲突仲裁                  │
└──────┬─────────────┬─────────────┬───────────────┘
       │             │             │
       ▼             ▼             ▼
┌──────────┐  ┌──────────┐  ┌──────────┐
│ Agent-F  │  │ Agent-R  │  │ Agent-D  │
│ 事实提取  │  │ 规则提取  │  │ 决策提取  │
│          │  │          │  │          │
│ 输入：    │  │ 输入：    │  │ 输入：    │
│ 原始文本  │  │ 原始文本  │  │ 原始文本  │
│ + 话题边界│  │ + 事实层  │  │ + 事实层  │
│          │  │   (等待F) │  │ + 规则层  │
│          │  │          │  │   (等待R) │
│ 输出：    │  │ 输出：    │  │ 输出：    │
│ 事实层    │  │ 规则层    │  │ 决策层    │
└──────────┘  └──────────┘  └──────────┘
```

### 协调协议

**输入依赖关系：**
- Agent-F：无依赖，可直接启动
- Agent-R：依赖 Agent-F 的输出（事实层），用于约束规则的适用范围
- Agent-D：依赖 Agent-R 的输出（规则层），决策基于规则结果

**输出格式约定：**
每个 Agent 必须输出统一的 YAML 结构：

```yaml
agent_output:
  agent_id: "F" | "R" | "D"
  topic_type: "T2_sentiment_analysis"
  timestamp: "2024-01-15T10:30:00"
  items:
    - id: "F.1"
      content: "..."
      source: "2024Q1报告-P12"
      confidence: 0.9
      conflicts: []  # 与其他Agent发现的冲突
  metadata:
    processing_time: "2.3s"
    input_tokens: 1500
    output_tokens: 800
```

**冲突处理规则：**

| 冲突类型 | 处理方式 |
|----------|----------|
| 事实冲突（同一数据两种描述） | 以更具体/量化的描述为准 |
| 规则冲突（同一分析两种方法） | 以出现频次更高的方法为准 |
| 决策冲突（同一条件两种阈值） | 保留两种阈值并标注来源，交给用户确认 |

---

## 3. 并行 vs 串行降级策略

### 默认策略：并行提取

当产物文本清晰、话题边界明确时，三个 Agent 并行工作：

```
时间 ──────────────────────────────────────▶

Agent-F: [══════════] → Fact Layer
Agent-R: [══════════] → Rule Layer  (不需要等F)
Agent-D: [══════════] → Decision Layer  (不需要等R)

总耗时 = max(F, R, D)
```

### 降级条件1：串行依赖

当产物文本模糊、需要上游结果才能正确提取时，降级为串行：

```
降级触发条件：
  - 事实层提取中发现字段定义不清，需要规则层补充说明
  - 规则层提取中发现条件依赖决策上下文
  - Agent-R/D 报告"无法确定适用范围"

串行执行：
Agent-F: [══════] → Fact Layer
                              Agent-R: [══════] → Rule Layer
                                                        Agent-D: [══════] → Decision Layer

总耗时 = F + R + D
```

### 降级条件2：交互式提取

当产物中存在大量隐含知识、Agent无法仅从文本推断时，需要用户介入：

```
降级触发条件：
  - 规则层提取中发现阈值但无来源说明
  - 决策层提取中发现"经验判断"型描述
  - 三层之间存在无法自动解决的矛盾

交互流程：
  Agent → 提取不确定项 → 标记为 [NEEDS_CONFIRMATION]
  Orchestrator → 汇总不确定项 → 呈现给用户
  用户 → 确认/修正/补充
  Agent → 更新对应层
```

### 降级决策树

```
开始提取
    │
    ▼
产物文本是否清晰？────否───▶ 是否有其他产物可交叉参考？
    │                           │
    是                          │
    │                      是 ──┘  否
    ▼                           │      │
话题边界是否明确？──否──▶       ▼      ▼
    │                     串行提取   交互式提取
    是
    │
    ▼
并行提取（默认）
```

---

## 4. 长文本分块策略

### 为什么需要分块

- LLM上下文窗口有限（典型8K-128K tokens）
- 单个产物可能远超上下文限制
- 分块后需要确保跨块信息不丢失

### 分块原则

| 原则 | 说明 |
|------|------|
| **语义优先** | 按语义边界（章节/段落）分块，不在句子中间截断 |
| **上下文保持** | 每个块携带前一块的摘要作为上下文 |
| **粒度适中** | 每块约2000-4000 tokens（太小丢失上下文，太大超限） |
| **边界标注** | 每块标注在原文中的位置，便于回溯 |

### 分块算法

```python
def smart_chunk(text: str, max_tokens: int = 3000) -> list[Chunk]:
    """
    智能分块算法：按语义边界切分，保持上下文连贯。
    """
    # Step 1: 按章节/标题切分
    sections = split_by_headers(text)  # 按#, ##, ###, 一、二、等标题
    
    chunks = []
    current_chunk = []
    current_tokens = 0
    
    for section in sections:
        section_tokens = count_tokens(section)
        
        if current_tokens + section_tokens <= max_tokens:
            # 当前块能容纳，追加
            current_chunk.append(section)
            current_tokens += section_tokens
        else:
            # 当前块已满
            if current_chunk:
                chunks.append(Chunk(
                    content='\n'.join(current_chunk),
                    position=get_position(current_chunk),
                    summary=summarize(current_chunk)  # 生成块摘要
                ))
            
            if section_tokens > max_tokens:
                # 单个章节超限，需要进一步切分
                sub_chunks = split_large_section(section, max_tokens)
                chunks.extend(sub_chunks)
                current_chunk = []
                current_tokens = 0
            else:
                current_chunk = [section]
                current_tokens = section_tokens
    
    # 处理最后一块
    if current_chunk:
        chunks.append(Chunk(
            content='\n'.join(current_chunk),
            position=get_position(current_chunk),
            summary=summarize(current_chunk)
        ))
    
    # 为每块添加前一块的摘要作为上下文
    for i in range(1, len(chunks)):
        chunks[i].prev_context = chunks[i-1].summary
    
    return chunks
```

### 跨块信息追踪

```python
class CrossChunkTracker:
    """追踪跨块的关键信息，确保不丢失"""
    
    def __init__(self):
        self.fact_registry = {}      # 已提取的事实
        self.rule_registry = {}      # 已提取的规则
        self.decision_registry = {}  # 已提取的决策
        self.references = []         # 跨块引用（如"如前所述"、"见表3"）
    
    def update(self, chunk_result: dict):
        """每处理完一块，更新注册表"""
        for fact in chunk_result.get('facts', []):
            key = fact['id']
            if key in self.fact_registry:
                # 已存在，检查是否冲突
                self.check_conflict(self.fact_registry[key], fact)
            else:
                self.fact_registry[key] = fact
        
        # 类似处理规则和决策...
    
    def get_context_for_next_chunk(self) -> str:
        """为下一块生成上下文摘要"""
        return {
            'known_facts': list(self.fact_registry.keys()),
            'known_rules': list(self.rule_registry.keys()),
            'pending_references': self.resolve_references()
        }
```

### 舆情域分块示例

一份50页的舆情月报分块策略：

```
原始文档结构：
├── P1-2: 摘要 ──────────────────────┐
├── P3-8: 声量分析 ──────────────────┤
│   ├── P3-4: 总声量趋势             │
│   ├── P5-6: 平台分布               ├── Chunk 1: P1-6 (约3000 tokens)
│   └── P7-8: 环比分析               │
├── P9-15: 情感分析 ─────────────────┤
│   ├── P9-11: 情感分布              ├── Chunk 2: P7-13 (约3000 tokens)
│   ├── P12: 情感变化趋势            │
│   └── P13: 典型案例                │
├── P14-22: 热点事件 ────────────────┤
│   ├── P14-16: 事件1                ├── Chunk 3: P14-19 (约3000 tokens)
│   ├── P17-19: 事件2                │
│   ├── P20-22: 事件3                ├── Chunk 4: P20-27 (约3000 tokens)
├── P23-30: KOL分析 ─────────────────┤
│   └── ...                          │
├── P31-35: 竞品对比 ────────────────┤
│   └── ...                          ├── Chunk 5: P28-35 (约3000 tokens)
└── P36-40: 风险预警与建议 ──────────┤
    └── ...                          ├── Chunk 6: P36-40 (约2000 tokens)
```

---

## 三层提取 Prompt 模板

### Agent-F 事实提取 Prompt

```
你是事实提取专家。从以下文本中提取所有客观事实，不包含任何判断或建议。

提取类别：
1. 数据来源：数据从哪来、格式是什么
2. 字段定义：字段含义、类型、取值范围
3. 格式规范：数据标准格式
4. 样本信息：数据量级、覆盖范围
5. 已知约束：数据限制、缺失情况

输出格式：
```yaml
facts:
  - id: "F.{n}"
    category: "data_source|field_definition|format|sample|constraint"
    content: "..."
    source: "文档名-P页码"
    confidence: 0.0-1.0
```

注意：
- 只提取可以被数据验证的客观事实
- 不要推测或推断
- 如果字段含义需要推断，标记confidence为0.6以下

文本内容：
{chunk_content}

上下文（前一块摘要）：
{prev_context}
```

### Agent-R 规则提取 Prompt

```
你是规则提取专家。从以下文本中提取所有处理规则和计算方法。

事实层已提取（供参考）：
{fact_layer}

提取类别：
1. 计算公式：指标计算方法
2. 分析流程：分析步骤和顺序
3. 转换逻辑：数据映射/转换规则
4. 聚合方式：汇总/分组方式
5. 过滤规则：数据保留/剔除条件

输出格式：
```yaml
rules:
  - id: "R.{n}"
    category: "formula|process|transform|aggregate|filter"
    description: "..."
    logic: "伪代码或公式"
    conditions: "适用条件"
    exceptions: "例外情况"
    source: "文档名-P页码"
    depends_on_facts: ["F.1", "F.2"]  # 依赖的事实
    confidence: 0.0-1.0
```

文本内容：
{chunk_content}
```

### Agent-D 决策提取 Prompt

```
你是决策提取专家。从以下文本中提取所有判断规则和行动决策。

事实层和规则层已提取（供参考）：
{fact_layer}
{rule_layer}

提取类别：
1. 阈值规则：数值触发判断
2. 条件决策：条件组合触发行动
3. 优先级排序：多发现排序规则
4. 结论模板：结论表述格式
5. 行动建议：基于判断的行动

输出格式：
```yaml
decisions:
  - id: "D.{n}"
    category: "threshold|conditional|priority|conclusion|action"
    description: "..."
    conditions: "触发条件"
    outcome: "判断结果/行动"
    confidence: 0.0-1.0
    source: "文档名-P页码"
    depends_on_rules: ["R.1", "R.2"]
    needs_confirmation: false  # 标记是否需要用户确认
```

文本内容：
{chunk_content}
```

---

*下一步：[03-triple-verify.md - 三重验证](03-triple-verify.md)*
