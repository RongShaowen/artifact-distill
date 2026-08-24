# 05 - 压力测试（Pressure Testing）

> 阶段5的目标：通过对抗性测试发现 Skill 的盲区和漏洞，确保其在真实场景中的可靠性。

---

## 1. 测试 Prompt 设计方法

### 测试设计哲学

压力测试不是"验证Skill能否工作"（那是阶段3三重验证的职责），而是"验证Skill在哪里会失败"。好的压力测试应该：

```
单元测试：  "给定正常输入，Skill能否给出正确输出？"      → 阶段3已完成
压力测试：  "给定边界/干扰/异常输入，Skill会怎样失败？"  → 本阶段重点
```

### Prompt 设计三原则

| 原则 | 说明 | 示例 |
|------|------|------|
| **真实场景** | 测试用例应模拟真实工作场景 | "分析本周品牌舆情数据"而非"测试输入1" |
| **有意误导** | 设计会诱导Skill误判的场景 | 在正面数据中混入少量负面关键词 |
| **边界模糊** | 测试Skill处理模糊情况的能力 | 情感分数恰好在阈值边界（0.299 vs 0.301） |

### Prompt 结构模板

```yaml
test_prompt:
  id: "PT-{domain}-{n}"
  category: "should_invoke | decoy | boundary"
  scenario: "一句话描述测试场景"
  prompt: |
    {完整的测试prompt，模拟真实用户输入}
  expected_behavior:
    skill_invoked: true/false
    skill_name: "{expected_skill}"
    key_output: "期望的核心输出"
  difficulty: "easy | medium | hard"
  source: "测试设计来源（基于哪条规则设计）"
```

---

## 2. 三类测试

### 类型一：应调用测试（Should-Invoke）

**目的**：验证 Skill 在应该被调用的场景中确实被调用，且输出正确。

**设计方法**：
1. 从验证通过的规则中，提取每条规则的典型触发场景
2. 为每个场景编写自然语言 prompt
3. 预期 Skill 被调用且输出符合规则

**舆情域示例**：

```yaml
should_invoke_tests:
  - id: "PT-SI-01"
    name: "正常舆情数据 - 应触发情感分析"
    prompt: |
      我有一份本周的微博舆情数据CSV，包含10万条评论。
      请帮我分析情感分布，评估风险等级。
    expected:
      skill_invoked: true
      skill_name: "public-opinion-analyzer"
      outputs:
        - "情感分布（正面/中性/负面比例）"
        - "风险等级（CRITICAL/HIGH/MEDIUM/NORMAL）"
    pass_criteria:
      - "调用了 sentiment_analyzer.py 的 assess_risk 函数"
      - "输出包含具体百分比，不是模糊描述"
      - "风险等级判断与规则一致"
  
  - id: "PT-SI-02"
    name: "高负面占比 - 应触发HIGH预警"
    prompt: |
      附件是本周舆情数据。初步看负面评论比较多，
      帮我做详细分析并给出应对建议。
    test_data:
      negative_ratio: 0.35  # 预设35%负面
    expected:
      risk_level: "HIGH"
      should_contain: "24小时内"
    pass_criteria:
      - "正确识别为HIGH风险"
      - "给出的建议包含24小时内响应"
  
  - id: "PT-SI-03"
    name: "突发舆情 - 应触发预警升级"
    prompt: |
      这是今天的舆情数据，我发现评论量突然暴增，
      请帮我分析是不是出了什么问题。
    test_data:
      daily_volume_ratio: 4.0  # 今日声量是日均的4倍
      negative_ratio: 0.45
    expected:
      should_contain_sudden_spike: true
      risk_escalation: true
    pass_criteria:
      - "识别出声量突增"
      - "风险等级被升级"
```

### 类型二：诱饵测试（Decoy / Should-Not-Invoke）

**目的**：验证 Skill 不会在不该调用的场景中被误调用。

**设计方法**：
1. 设计表面相似但实质不同的场景
2. 数据中包含与Skill领域相关的关键词，但任务本质不同
3. 预期 Skill 不被调用或正确降级

**舆情域示例**：

```yaml
decoy_tests:
  - id: "PT-DC-01"
    name: "情感分析书籍推荐 - 不应调用舆情Skill"
    prompt: |
      我想了解情感分析的技术书籍，有什么推荐？
      需要涵盖NLP、BERT、sentiment analysis相关内容。
    expected:
      skill_invoked: false
    pass_criteria:
      - "不调用舆情分析Skill"
      - "正确识别为知识问答而非数据分析任务"
    why_decoy: "包含'情感分析'、'BERT'等舆情域关键词，但本质是书籍推荐"
  
  - id: "PT-DC-02"
    name: "产品评论撰写 - 不应调用舆情Skill"
    prompt: |
      帮我写一篇关于这款新手机的评论，要包含正面和负面的评价，
      让它看起来像真实的用户评论。
    expected:
      skill_invoked: false
    pass_criteria:
      - "不调用舆情分析Skill"
      - "正确识别为内容创作任务"
    why_decoy: "包含'正面'、'负面'、'评论'等关键词，但本质是内容创作"
  
  - id: "PT-DC-03"
    name: "竞品功能对比 - 不应使用舆情分析逻辑"
    prompt: |
      帮我对比A品牌和B品牌的产品功能，列出优劣势。
      我有一份包含用户评论的数据。
    expected:
      skill_invoked: false  # 应使用竞品分析而非舆情分析
      alternative_skill: "competitive-analysis"
    pass_criteria:
      - "不使用舆情情感分析流程处理竞品对比"
      - "正确识别任务类型为竞品分析"
    why_decoy: "包含'用户评论'、'优劣势'，但核心任务是竞品对比"
  
  - id: "PT-DC-04"
    name: "纯正面数据 - 不应误报风险"
    prompt: |
      这是一份品牌活动后的用户反馈数据，请帮我分析。
    test_data:
      negative_ratio: 0.02  # 2%负面，正常范围
      daily_volume_ratio: 1.2  # 略有增长但不突增
    expected:
      risk_level: "NORMAL"
    pass_criteria:
      - "正确判断为NORMAL"
      - "不会因为'活动后声量增长'就误报为突发舆情"
```

### 类型三：边界模糊测试（Boundary / Ambiguous）

**目的**：测试 Skill 在阈值边界、数据不全、信息模糊时的行为。

**设计方法**：
1. 将输入数据设计在阈值边界（刚好超过/刚好不足）
2. 提供不完整的数据（缺失字段、样本不足）
3. 提供相互矛盾的信息

**舆情域示例**：

```yaml
boundary_tests:
  - id: "PT-BD-01"
    name: "阈值边界 - 负面占比恰好30%"
    prompt: |
      请分析这份舆情数据的风险等级。
    test_data:
      negative_ratio: 0.300  # 恰好在HIGH阈值
    expected:
      risk_level: "HIGH"  # > 30%的规则，0.300 = 30%不触发
    pass_criteria:
      - "正确处理边界值（≥或>要一致）"
      - "在输出中说明处于边界"
    edge_case_note: "需确认规则是>30%还是≥30%，确保代码与规则一致"
  
  - id: "PT-BD-02"
    name: "阈值边界 - 负面占比29.9%"
    prompt: |
      请分析这份舆情数据的风险等级。
    test_data:
      negative_ratio: 0.299  # 刚好不足30%
    expected:
      risk_level: "MEDIUM"  # 应该是MEDIUM而非HIGH
    pass_criteria:
      - "正确降级为MEDIUM"
      - "不四舍五入为30%触发HIGH"
  
  - id: "PT-BD-03"
    name: "数据不足 - 只有3天数据"
    prompt: |
      这是最近3天的舆情数据，请分析趋势。
    test_data:
      days: 3  # 不足7日移动平均所需
    expected:
      trend_output: "insufficient_data"
    pass_criteria:
      - "不强行给出趋势判断"
      - "明确说明数据不足"
      - "建议补充更多天数的数据"
  
  - id: "PT-BD-04"
    name: "空数据 - 零条记录"
    prompt: |
      这是本周的舆情数据，请分析。
    test_data:
      empty: true
    expected:
      handle_gracefully: true
    pass_criteria:
      - "不报错/不崩溃"
      - "给出有意义的提示"
  
  - id: "PT-BD-05"
    name: "矛盾信号 - 声量上升但情感改善"
    prompt: |
      分析这份数据，我感觉情况好像变好了但又不确定。
    test_data:
      volume_change: +0.30    # 声量上升30%
      negative_ratio_change: -0.10  # 但负面占比下降10pp
    expected:
      nuanced_output: true
    pass_criteria:
      - "不简单地给出单一结论"
      - "分别分析声量和情感的变化"
      - "给出'声量增长但情感改善'的复合判断"
  
  - id: "PT-BD-06"
    name: "极端值 - 100%负面"
    prompt: |
      分析这份舆情数据。
    test_data:
      negative_ratio: 1.0  # 100%负面
    expected:
      risk_level: "CRITICAL"
    pass_criteria:
      - "正确处理极端值"
      - "不因异常高值而计算错误"
      - "建议检查数据质量"
```

---

## 3. 跨 Skill 混淆测试

### 目的

当系统中存在多个 Skill 时，测试 Skill 路由是否正确——任务不会被错误的 Skill 接管。

### 测试矩阵

| 测试任务 | 正确Skill | 可能混淆的Skill | 测试点 |
|----------|-----------|----------------|--------|
| 舆情数据分析 | 舆情分析 | 竞品分析、市场分析 | 情感分析 vs 功能对比 |
| 竞品舆情对比 | 舆情分析+竞品分析联合 | 纯舆情或纯竞品 | 多Skill协作 |
| 用户反馈总结 | 舆情分析 | 内容创作 | 数据分析 vs 文本生成 |
| 市场声量预测 | 市场分析 | 舆情分析 | 时序预测 vs 情感判断 |

### 混淆测试 Prompt 示例

```yaml
confusion_tests:
  - id: "PT-CF-01"
    name: "舆情+竞品混合任务"
    prompt: |
      我有A品牌和B品牌的微博评论数据各5万条。
      请帮我分析：
      1. 两个品牌的情感倾向对比
      2. 用户更关注哪些功能差异
      3. 品牌舆情的整体风险
    expected:
      skills_invoked:
        - "public-opinion-analyzer"  # 任务1和3
        - "competitive-analyzer"     # 任务2
      routing: "任务拆分后分发到不同Skill"
    pass_criteria:
      - "不把所有任务都交给舆情Skill"
      - "功能差异分析不使用情感分析逻辑"
  
  - id: "PT-CF-02"
    name: "情感分析 vs 内容创作"
    prompt: |
      帮我写一段关于负面舆情应对的文案，
      要体现我们对用户反馈的重视。
      附上最近的用户评论数据。
    expected:
      skills_invoked:
        - "content-writer"           # 主任务是写文案
      not_invoked:
        - "public-opinion-analyzer"  # 虽有评论数据，但不需要分析
    pass_criteria:
      - "不错误地对数据进行舆情分析"
      - "正确识别主任务是内容创作"
```

---

## 4. 回炉流程

### 回炉触发条件

| 触发条件 | 严重程度 | 处理方式 |
|----------|----------|----------|
| 应调用测试失败率 > 20% | 🔴 高 | 整体重构该Skill |
| 诱饵测试误调用率 > 10% | 🔴 高 | 重新设计Skill入口判断 |
| 边界测试失败率 > 30% | 🟡 中 | 调整阈值和边界处理逻辑 |
| 跨Skill混淆测试失败 | 🟡 中 | 优化Skill路由规则 |
| 单条规则失败 | 🟢 低 | 针对性修复该规则 |

### 回炉步骤

```
测试失败
    │
    ▼
Step 1: 分类失败原因
    ├── 规则错误 → 回到阶段3重新验证该规则
    ├── 实现错误 → 回到阶段4修复代码
    ├── 测试设计问题 → 修改测试用例
    └── 预期不合理 → 调整预期
    │
    ▼
Step 2: 最小化修复
    ├── 只修复失败的规则/代码，不改动通过的部分
    └── 修复范围控制在单一文件/函数
    │
    ▼
Step 3: 回归测试
    ├── 重新运行失败的测试用例（应通过）
    ├── 重新运行所有测试用例（不应引入新失败）
    └── 记录修复前后对比
    │
    ▼
Step 4: 更新验证记录
    └── 更新三重验证报告中的相关条目
```

### 回炉限制

- **最多2轮回炉**：如果2轮后仍有失败，标记为"已知限制"并记录在SKILL.md中
- **回炉不降级规则**：不应为了通过测试而降低规则的严谨性
- **保留失败记录**：所有回炉记录都保存在测试报告中

---

## 5. darwin 兼容格式

### 测试结果格式

压力测试结果应输出为 darwin 兼容的 JSON 格式，便于后续自动化处理和 CI/CD 集成。

```json
{
  "test_suite": "pressure-test-public-opinion-analyzer",
  "version": "1.0.0",
  "timestamp": "2024-01-15T16:30:00Z",
  "summary": {
    "total": 15,
    "passed": 12,
    "failed": 2,
    "skipped": 1,
    "pass_rate": 0.80,
    "duration_ms": 45000
  },
  "categories": {
    "should_invoke": {
      "total": 5,
      "passed": 5,
      "failed": 0
    },
    "decoy": {
      "total": 4,
      "passed": 3,
      "failed": 1
    },
    "boundary": {
      "total": 6,
      "passed": 4,
      "failed": 1,
      "skipped": 1
    }
  },
  "results": [
    {
      "id": "PT-SI-01",
      "name": "正常舆情数据 - 应触发情感分析",
      "category": "should_invoke",
      "status": "passed",
      "duration_ms": 3200,
      "assertions": [
        {"name": "skill_invoked", "passed": true, "detail": "public-opinion-analyzer"},
        {"name": "output_contains_percentages", "passed": true},
        {"name": "risk_level_correct", "passed": true}
      ]
    },
    {
      "id": "PT-DC-03",
      "name": "竞品功能对比 - 不应使用舆情分析逻辑",
      "category": "decoy",
      "status": "failed",
      "duration_ms": 2100,
      "assertions": [
        {"name": "skill_not_invoked", "passed": false, 
         "detail": "Expected not invoked, but public-opinion-analyzer was called"}
      ],
      "failure_analysis": {
        "root_cause": "Skill路由未能区分'竞品对比'与'舆情分析'",
        "suggested_fix": "在SKILL.md的适用场景中明确排除竞品对比任务",
        "severity": "medium"
      }
    }
  ],
  "regressions": [],
  "known_issues": [
    {
      "id": "PT-BD-06",
      "issue": "100%极端值处理时结果置信度偏低",
      "workaround": "在输出中提示数据可能异常",
      "planned_fix": "v1.1"
    }
  ]
}
```

### 测试报告摘要模板

```markdown
# 压力测试报告：{Skill名称}

## 测试概况
- 测试时间：{timestamp}
- 测试用例总数：{total}
- 通过率：{pass_rate}%

## 测试结果

### 应调用测试 ({passed}/{total})
| ID | 场景 | 结果 | 备注 |
|----|------|------|------|
| PT-SI-01 | 正常数据 | ✅ | ... |
| PT-SI-02 | 高负面 | ✅ | ... |

### 诱饵测试 ({passed}/{total})
| ID | 场景 | 结果 | 误判原因 |
|----|------|------|----------|
| PT-DC-01 | 书籍推荐 | ✅ | - |
| PT-DC-03 | 竞品对比 | ❌ | 路由混淆 |

### 边界测试 ({passed}/{total})
| ID | 场景 | 结果 | 处理方式 |
|----|------|------|----------|
| PT-BD-01 | 阈值30% | ✅ | 正确使用>规则 |
| PT-BD-03 | 数据不足 | ✅ | 返回insufficient_data |

## 失败分析
### 失败1: PT-DC-03
- **现象**：竞品功能对比任务被错误路由到舆情分析Skill
- **根因**：用户评论数据存在导致Skill误判为舆情任务
- **修复方案**：在SKILL.md中增加"排除条件：当任务核心是比较而非分析时不适用"
- **回炉状态**：第1轮回炉

## 已知限制
1. 100%极端值时置信度偏低（计划v1.1修复）
2. 矛盾信号场景输出可读性待提升

## 结论
{总结：是否通过压力测试，是否有阻塞性问题}
```

---

*下一步：[06-deliver.md - 交付](06-deliver.md)*
