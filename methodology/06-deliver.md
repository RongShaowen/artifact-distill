# 06 - 交付（Delivery）

> 阶段6的目标：将通过压力测试的 Skill 进行打包、文档化、交付安装，确保用户可以立即使用。

---

## 1. DIGEST.md 写作规范

### 什么是 DIGEST.md

DIGEST.md 是 Skill 的**精华摘要**——一份面向"决定是否安装这个Skill"的决策者的文档。它不是技术文档（那是SKILL.md的职责），而是回答：

> "这个Skill是什么、能帮我做什么、值不值得安装？"

### DIGEST.md 结构

```markdown
# {Skill名称} — DIGEST

## 一句话概括
{用一句话说明这个Skill的核心价值}

## 它能帮你做什么
- {能力1：具体场景+具体产出}
- {能力2}
- {能力3}

## 它从哪里来
- 蒸馏自：{产物列表，如"2024年Q1-Q3共6份品牌舆情月报"}
- 验证状态：V1跨产物✅ V2预测力✅ V3独特性✅
- 压力测试：{通过率}，{已知限制数量}个已知限制

## 核心能力速览

| 能力 | 输入 | 输出 | 置信度 |
|------|------|------|--------|
| 情感风险评估 | 舆情数据CSV | 风险等级+建议 | 90% |
| 趋势分析 | 日维度时间序列 | 趋势方向+变化率 | 85% |
| 声量突增检测 | 日维度声量数据 | 是否突增+突增日期 | 95% |

## 快速开始

```bash
# 安装
{安装命令}

# 使用
{最简使用示例}
```

## 已知限制
- {限制1}
- {限制2}

## 典型使用场景

### 场景1：{场景名}
{一句话场景描述}

**输入**：{输入说明}
**输出**：{输出说明}
**示例**：{简短示例}

### 场景2：{场景名}
...

## 依赖
- Python {version}+
- {package1} >= {version}
- {package2} >= {version}

## 来源追溯
| 规则 | 来源产物 | 验证得分 |
|------|----------|----------|
| 负面>30%→HIGH | 2024Q1-Q3月报 | V1:3/3, V2:100%, V3:8/10 |
| 7日移动平均趋势 | 2024Q1-Q3月报 | V1:3/3, V2:90%, V3:7/10 |
```

### DIGEST.md 写作检查清单

- [ ] 一句话概括不超过30字
- [ ] "它能帮你做什么"不超过5条，每条都是具体场景
- [ ] 核心能力速览不超过7行（人的工作记忆限制）
- [ ] 快速开始可以在30秒内执行
- [ ] 已知限制诚实列出（不隐瞒）
- [ ] 来源追溯可验证（产物名/页码具体可查）

### 舆情分析 Skill 的 DIGEST.md 示例

```markdown
# 舆情分析 Skill — DIGEST

## 一句话概括
从原始舆情数据自动评估品牌风险等级并生成分析报告。

## 它能帮你做什么
- 每天自动分析10万+条评论的情感分布，3分钟出结果
- 基于三重验证的阈值规则判断风险等级（NORMAL/MEDIUM/HIGH/CRITICAL）
- 检测声量突增并预警，不遗漏突发舆情
- 自动生成包含数据支撑的风险评估报告

## 它从哪里来
- 蒸馏自：2024年Q1-Q3共6份品牌舆情月报 + 1份舆情应急手册
- 验证状态：V1跨产物✅ V2预测力✅ V3独特性✅
- 压力测试：80%通过率，2个已知限制

## 核心能力速览

| 能力 | 输入 | 输出 | 置信度 |
|------|------|------|--------|
| 情感风险评估 | 含评论的CSV | 风险等级+应对建议 | 90% |
| 趋势分析 | 日维度声量序列 | 趋势方向+显著性 | 85% |
| 突增检测 | 日维度声量序列 | 是否突增+日期 | 95% |
| 数据清洗 | 原始舆情数据 | 清洗后数据集 | 98% |

## 快速开始

```bash
# 安装
pip install -r requirements.txt

# 使用
python sentiment_analyzer.py data.csv -o report.md
```

## 已知限制
- 100%极端负面值时置信度输出偏低（不影响判断准确性）
- 矛盾信号场景（声量升+情感改善）的解读可读性待提升
- 抖音数据有T+1延迟，当天数据可能不完整

## 典型使用场景

### 场景1：每日舆情巡检
早上收到昨天的舆情数据，快速评估风险等级。

**输入**：daily_sentiment_20240115.csv
**输出**：风险等级 NORMAL，负面占比12%，建议"常规监控"
**耗时**：约30秒（10万条数据）

### 场景2：突发舆情响应
收到预警"声量突增"，需要快速评估严重程度。

**输入**：today_sentiment.csv
**输出**：风险等级 HIGH，声量是日均4.2倍，负面占比38%
**建议**："24小时内出分析报告和应对建议"

## 依赖
- Python 3.9+
- pandas >= 2.0
- numpy >= 1.24
- scikit-learn >= 1.3

## 来源追溯
| 规则 | 来源产物 | 验证得分 |
|------|----------|----------|
| 负面>30%→HIGH | 2024Q1-Q3月报 | V1:3/3, V2:100%, V3:8/10 |
| 突增=3倍日均 | 舆情应急手册 | V1:1/1, V2:PASS, V3:9/10 |
| 机器人过滤 | 2024Q2月报 | V1:2/3, V2:PASS, V3:6/10 |
```

---

## 2. 安装流程

### 安装方式设计

提供两种安装方式，满足不同用户需求：

#### 方式一：一键安装（推荐）

```bash
# 使用 pip 安装
pip install {skill_name}

# 或从本地目录安装
pip install /path/to/{skill_name}/
```

#### 方式二：手动安装

```bash
# Step 1: 克隆/下载 Skill 目录
git clone {repo_url}
cd {skill_name}

# Step 2: 安装依赖
pip install -r requirements.txt

# Step 3: 验证安装
python -c "from sentiment_analyzer import assess_risk; print('安装成功')"
```

### 安装验证脚本

```python
"""
安装验证脚本：verify_installation.py
运行此脚本确认Skill安装正确。
"""

import sys
import importlib

def verify():
    """验证安装"""
    checks = []
    
    # 1. Python版本检查
    py_version = sys.version_info
    if py_version >= (3, 9):
        checks.append(("Python版本", "PASS", f"{py_version.major}.{py_version.minor}"))
    else:
        checks.append(("Python版本", "FAIL", f"需要3.9+，当前{py_version.major}.{py_version.minor}"))
    
    # 2. 依赖包检查
    required_packages = ['pandas', 'numpy', 'sklearn']
    for pkg in required_packages:
        try:
            mod = importlib.import_module(pkg)
            version = getattr(mod, '__version__', 'unknown')
            checks.append((f"包 {pkg}", "PASS", version))
        except ImportError:
            checks.append((f"包 {pkg}", "FAIL", "未安装"))
    
    # 3. Skill模块检查
    try:
        from sentiment_analyzer import assess_risk, analyze_trend
        checks.append(("sentiment_analyzer", "PASS", "可导入"))
    except ImportError as e:
        checks.append(("sentiment_analyzer", "FAIL", str(e)))
    
    try:
        from clean_pipeline import DataProcessor
        checks.append(("clean_pipeline", "PASS", "可导入"))
    except ImportError as e:
        checks.append(("clean_pipeline", "FAIL", str(e)))
    
    # 4. 配置文件检查
    from pathlib import Path
    config_path = Path(__file__).parent / "config.yaml"
    if config_path.exists():
        checks.append(("config.yaml", "PASS", "存在"))
    else:
        checks.append(("config.yaml", "WARN", "不存在，将使用默认配置"))
    
    # 输出结果
    print("=" * 50)
    print("Skill 安装验证结果")
    print("=" * 50)
    all_pass = True
    for name, status, detail in checks:
        icon = "✅" if status == "PASS" else "⚠️" if status == "WARN" else "❌"
        print(f"  {icon} {name}: {detail}")
        if status == "FAIL":
            all_pass = False
    
    print("=" * 50)
    if all_pass:
        print("✅ 安装验证通过！Skill可以正常使用。")
    else:
        print("❌ 安装验证失败，请检查上述问题。")
    
    return all_pass

if __name__ == "__main__":
    success = verify()
    sys.exit(0 if success else 1)
```

---

## 3. darwin 兼容性

### darwin 元数据格式

Skill 目录中需包含 `darwin.json` 文件，描述 Skill 的元数据：

```json
{
  "name": "public-opinion-analyzer",
  "version": "1.0.0",
  "description": "从原始舆情数据自动评估品牌风险等级",
  "author": "artifact-distill",
  "created_at": "2024-01-15",
  "updated_at": "2024-01-15",
  
  "metadata": {
    "domain": "public-opinion",
    "artifact_type": "report",
    "distill_method": "artifact-archaeology",
    "extraction_model": "three-layer",
    "verification": {
      "v1_cross_artifact": true,
      "v2_predictive": true,
      "v3_uniqueness": true,
      "pressure_test_pass_rate": 0.80
    },
    "source_artifacts": [
      "2024Q1舆情月报",
      "2024Q2舆情月报",
      "2024Q3舆情月报",
      "舆情应急手册"
    ]
  },
  
  "capabilities": [
    {
      "name": "sentiment_risk_assessment",
      "description": "情感风险等级评估",
      "input": "CSV with sentiment data",
      "output": "Risk level (CRITICAL/HIGH/MEDIUM/NORMAL)",
      "confidence": 0.90
    },
    {
      "name": "trend_analysis",
      "description": "声量趋势分析",
      "input": "Daily volume time series",
      "output": "Trend direction + significance",
      "confidence": 0.85
    }
  ],
  
  "requirements": {
    "python": ">=3.9",
    "packages": {
      "pandas": ">=2.0",
      "numpy": ">=1.24",
      "scikit-learn": ">=1.3"
    }
  },
  
  "files": {
    "skill_doc": "SKILL.md",
    "digest_doc": "DIGEST.md",
    "data_processor": "clean_pipeline.py",
    "calculator": "sentiment_analyzer.py",
    "config": "config.yaml",
    "tests": "tests/"
  },
  
  "known_limitations": [
    "100%极端值时置信度偏低",
    "矛盾信号解读可读性待提升",
    "抖音数据T+1延迟"
  ],
  
  "compatibility": {
    "darwin_version": ">=1.0",
    "ria_tv_plus_plus": true
  }
}
```

### darwin 集成验证

```bash
# 验证 darwin 兼容性
python -c "
import json
from pathlib import Path

darwin_path = Path('darwin.json')
if not darwin_path.exists():
    print('❌ darwin.json 不存在')
    exit(1)

meta = json.loads(darwin_path.read_text())

# 检查必需字段
required = ['name', 'version', 'description', 'metadata', 'capabilities']
for field in required:
    if field in meta:
        print(f'✅ {field}: 存在')
    else:
        print(f'❌ {field}: 缺失')

print('darwin 兼容性验证完成')
"
```

---

## 4. 更新维护指南

### 版本管理

采用语义版本号（Semantic Versioning）：

| 版本变更 | 触发条件 | 示例 |
|----------|----------|------|
| **主版本** (X.0.0) | Skill核心逻辑重大变更 | 风险等级从4级改为5级 |
| **次版本** (0.X.0) | 新增能力或规则 | 新增KOL影响力分析 |
| **修订版** (0.0.X) | Bug修复或阈值微调 | 修正阈值30%→28% |

### 更新流程

```
发现需要更新
    │
    ▼
Step 1: 判断更新类型
    ├── 阈值调整 → 修订版
    ├── 新增规则 → 次版本 → 回到阶段2提取新规则
    └── 核心逻辑变更 → 主版本 → 回到阶段1重新诊断
    │
    ▼
Step 2: 执行更新
    ├── 修改代码/配置
    ├── 更新测试用例
    └── 重新运行压力测试
    │
    ▼
Step 3: 更新文档
    ├── 更新 SKILL.md（变更说明）
    ├── 更新 DIGEST.md（如能力变化）
    ├── 更新 darwin.json（版本号+日期）
    └── 更新 CHANGELOG.md
    │
    ▼
Step 4: 发布
    ├── 打 tag
    └── 更新安装包
```

### CHANGELOG.md 模板

```markdown
# Changelog

## [1.0.1] - 2024-02-01

### Fixed
- 修正HIGH风险阈值判断逻辑：从`>`改为`>=`（与规则定义一致）
- 修复空数据导致ZeroDivisionError的问题

### Changed
- 机器人过滤阈值从followers<10调整为followers<20（新增数据验证）

## [1.0.0] - 2024-01-15

### Added
- 初始版本发布
- 情感风险评估（CRITICAL/HIGH/MEDIUM/NORMAL四级）
- 7日移动平均趋势分析
- 声量突增检测（3倍日均阈值）
- 数据清洗流水线（去重/过滤机器人/文本预处理）
- 完整的测试套件（15个压力测试用例）
```

### 常见维护场景

| 场景 | 处理方式 | 影响范围 |
|------|----------|----------|
| 发现新的异常模式 | 新增边界测试 → 修复代码 | 修订版 |
| 用户反馈阈值偏高/低 | 评估 → 调整阈值 → 重新验证 | 修订版 |
| 新增数据源支持 | 扩展数据处理器 → 新增测试 | 次版本 |
| 分析方法论变更 | 重新蒸馏 → 全流程重跑 | 主版本 |
| 依赖包升级 | 更新requirements.txt → 回归测试 | 修订版 |

### 监控指标（长期维护）

建议跟踪以下指标评估 Skill 的长期有效性：

| 指标 | 计算方式 | 健康阈值 |
|------|----------|----------|
| **使用频率** | 被调用次数/天 | 持续使用 |
| **用户修正率** | 用户修改输出的频率 | < 20% |
| **准确率** | 与人工判断的一致率 | > 80% |
| **新场景覆盖率** | 新场景能被正确处理的比例 | > 70% |

---

## 交付检查清单

### 完整性检查

- [ ] **SKILL.md**：概述、使用方法、组件说明、已知限制、来源追溯
- [ ] **DIGEST.md**：一句话概括、核心能力速览、快速开始、场景示例
- [ ] **数据处理器**：clean_pipeline.py 包含配置、处理流程、错误处理、日志
- [ ] **计算器**：sentiment_analyzer.py 包含阈值配置、判断函数、结构化输出
- [ ] **配置文件**：config.yaml 包含所有可调参数及来源标注
- [ ] **测试**：tests/ 目录包含单元测试和压力测试
- [ ] **requirements.txt**：所有Python依赖及版本约束
- [ ] **darwin.json**：完整的元数据和能力描述
- [ ] **CHANGELOG.md**：初始版本记录
- [ ] **verify_installation.py**：安装验证脚本

### 质量检查（13项质量检查清单）

这是贯穿全流程的最终质量把关：

| # | 检查项 | 检查内容 | 通过标准 |
|---|--------|----------|----------|
| 1 | **来源可追溯** | 每条核心规则标注了产物来源 | 100%覆盖 |
| 2 | **验证完整** | 每条规则通过V1/V2/V3验证 | 无未验证规则 |
| 3 | **数据/判断分离** | 数据处理器和判断器在不同文件 | 架构清晰 |
| 4 | **错误处理** | 三级错误处理覆盖 | 无未处理异常 |
| 5 | **日志规范** | 关键节点有日志输出 | 可追踪执行过程 |
| 6 | **测试覆盖** | 核心函数有单元测试 | 覆盖率>80% |
| 7 | **压力测试** | 三类测试通过率达标 | ≥80%通过 |
| 8 | **边界安全** | 空数据/零除/NaN已处理 | 无崩溃 |
| 9 | **阈值可配** | 所有阈值在配置文件中 | 不硬编码 |
| 10 | **文档完整** | SKILL.md + DIGEST.md 齐全 | 可独立使用 |
| 11 | **安装可验** | verify_installation.py 可运行 | 一键验证 |
| 12 | **darwin兼容** | darwin.json 格式正确 | 可被darwin解析 |
| 13 | **已知限制** | 诚实列出所有限制 | 无隐藏问题 |

### 交付签字

```markdown
## 交付确认

- Skill名称：public-opinion-analyzer
- 版本：1.0.0
- 交付日期：2024-01-15
- 13项质量检查：全部通过 ✅
- 压力测试通过率：80%（12/15）
- 已知限制数：3

交付人签名：___________
日期：___________
```

---

*这是方法论的最后一个阶段。完整方法论回顾：[00-overview.md](00-overview.md)*
