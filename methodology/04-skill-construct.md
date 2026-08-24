# 04 - Skill 构造（Skill Construction）

> 阶段4的目标：将验证通过的规则组装为可执行的 Skill，包含 SKILL.md 主文件、Python 脚本和配置。

---

## 1. SKILL.md 生成规则

### SKILL.md 结构规范

每个蒸馏产出的 Skill 必须包含一个 `SKILL.md` 文件，作为 Skill 的入口和使用说明。

```markdown
# {Skill名称}

## 概述
{一句话说明这个Skill做什么}

## 适用场景
- {场景1}
- {场景2}
- ...

## 使用方法
{具体的操作步骤，包含命令行或API调用示例}

## 核心组件
| 组件 | 文件 | 功能 |
|------|------|------|
| {组件名} | `{文件名}` | {功能描述} |

## 数据处理器
{详见 methodology/04-skill-construct.md - 数据处理器架构规范}

## 判断/决策规则
{核心规则摘要，不展开全部细节}

## 配置参数
| 参数 | 默认值 | 说明 |
|------|--------|------|
| `{param}` | `{default}` | {说明} |

## 已知限制
- {限制1}
- {限制2}

## 来源追溯
- 蒸馏自：{产物列表}
- 验证状态：{V1/V2/V3 通过情况}
- 最后更新：{日期}
```

### SKILL.md 写作原则

| 原则 | 说明 | 示例 |
|------|------|------|
| **可执行性** | 用户读完就知道怎么用 | 给出完整的命令行示例，而非"运行分析脚本" |
| **自包含** | 不依赖外部隐含知识 | 解释每个参数的含义和取值范围 |
| **可追溯** | 关键规则标注来源 | "阈值30%来源于2024Q1-Q3月报的一致性结论" |
| **可迭代** | 明确标注可配置项 | "threshold参数可按业务需要调整" |

---

## 2. Python 脚本生成规则

### 脚本分类

Skill 中的 Python 脚本分为两类，对应"数据处理与判断分离"原则：

| 类别 | 命名规范 | 职责 | 示例 |
|------|----------|------|------|
| **数据处理器** | `clean_pipeline*.py` | 数据清洗、格式转换、特征提取 | `clean_pipeline_v6.py` |
| **计算器/判断器** | `*_calculator.py`, `*_analyzer.py` | 指标计算、阈值判断、结论生成 | `sentiment_analyzer.py` |

### 脚本模板（数据处理器）

```python
"""
{脚本功能描述}

蒸馏来源：{产物列表}
验证状态：V1/V2/V3 PASS
最后更新：{日期}
"""

import logging
import pandas as pd
import numpy as np
from pathlib import Path
from typing import Optional, Union
from dataclasses import dataclass, field

# ─── 日志配置 ─────────────────────────────────────────────
logger = logging.getLogger(__name__)
logger.setLevel(logging.INFO)

if not logger.handlers:
    handler = logging.StreamHandler()
    handler.setFormatter(logging.Formatter(
        '%(asctime)s [%(levelname)s] %(name)s: %(message)s'
    ))
    logger.addHandler(handler)

# ─── 数据结构定义 ─────────────────────────────────────────
@dataclass
class ProcessingConfig:
    """数据处理配置"""
    input_path: Optional[str] = None
    output_path: Optional[str] = None
    encoding: str = "utf-8"
    date_format: str = "%Y-%m-%d"
    # 业务配置（来自验证通过的规则）
    sentiment_model: str = "bert-base-chinese"
    min_text_length: int = 5
    # 可调参数（标注来源）
    bot_follower_threshold: int = 10       # 来源: 2024Q2报告-P8
    bot_daily_post_threshold: int = 100    # 来源: 2024Q2报告-P8

@dataclass
class ProcessingResult:
    """处理结果"""
    data: pd.DataFrame
    stats: dict = field(default_factory=dict)
    warnings: list = field(default_factory=list)
    errors: list = field(default_factory=list)

# ─── 核心处理函数 ─────────────────────────────────────────
class DataProcessor:
    """
    数据处理器基类。
    
    设计原则：
    1. 纯函数：给定相同输入，输出完全确定
    2. 可测试：每个方法可独立单元测试
    3. 可追溯：关键逻辑标注来源
    """
    
    def __init__(self, config: ProcessingConfig):
        self.config = config
        self.stats = {}
    
    def process(self, df: pd.DataFrame) -> ProcessingResult:
        """主处理流程"""
        logger.info(f"开始处理，输入数据量: {len(df)}")
        
        result = ProcessingResult(data=df.copy())
        
        try:
            # Step 1: 基础清洗
            result.data = self._basic_cleaning(result.data)
            logger.info(f"基础清洗后: {len(result.data)} 条")
            
            # Step 2: 格式标准化
            result.data = self._normalize_format(result.data)
            
            # Step 3: 过滤
            result.data, filtered_count = self._apply_filters(result.data)
            logger.info(f"过滤后: {len(result.data)} 条 (过滤 {filtered_count} 条)")
            
            # Step 4: 特征提取
            result.data = self._extract_features(result.data)
            
            result.stats = self.stats
            logger.info(f"处理完成，输出数据量: {len(result.data)}")
            
        except Exception as e:
            logger.error(f"处理失败: {e}")
            result.errors.append(str(e))
        
        return result
    
    def _basic_cleaning(self, df: pd.DataFrame) -> pd.DataFrame:
        """基础数据清洗"""
        # 去重
        before = len(df)
        df = df.drop_duplicates(subset=['text', 'user_id', 'created_at'], keep='first')
        self.stats['duplicates_removed'] = before - len(df)
        
        # 去除空值
        df = df.dropna(subset=['text'])
        
        # 文本预处理
        df['text_clean'] = df['text'].apply(self._clean_text)
        
        return df
    
    def _clean_text(self, text: str) -> str:
        """文本清洗（纯函数，可独立测试）"""
        if not isinstance(text, str):
            return ""
        import re
        # 去除URL
        text = re.sub(r'http[s]?://\S+', '', text)
        # 去除@提及
        text = re.sub(r'@\w+', '', text)
        # 去除#话题标签的#号（保留话题文字）
        text = re.sub(r'#(\w+)#?', r'\1', text)
        # 去除多余空白
        text = re.sub(r'\s+', ' ', text).strip()
        return text
    
    def _normalize_format(self, df: pd.DataFrame) -> pd.DataFrame:
        """格式标准化"""
        # 日期标准化
        df['created_at'] = pd.to_datetime(df['created_at'], errors='coerce')
        df['date'] = df['created_at'].dt.strftime(self.config.date_format)
        
        # 平台名称标准化
        platform_map = {
            'weibo': '微博', 'wb': '微博', '微博': '微博',
            'douyin': '抖音', 'dy': '抖音', '抖音': '抖音',
            'xiaohongshu': '小红书', 'xhs': '小红书', '小红书': '小红书',
            'zhihu': '知乎', 'zh': '知乎', '知乎': '知乎',
        }
        df['platform'] = df['platform'].str.lower().map(platform_map).fillna(df['platform'])
        
        return df
    
    def _apply_filters(self, df: pd.DataFrame) -> tuple[pd.DataFrame, int]:
        """应用过滤规则"""
        before = len(df)
        
        # 过滤机器人账号（规则来源: 2024Q2报告-P8）
        if 'followers' in df.columns and 'daily_posts' in df.columns:
            bot_mask = (
                (df['followers'] < self.config.bot_follower_threshold) & 
                (df['daily_posts'] > self.config.bot_daily_post_threshold)
            )
            df = df[~bot_mask]
            self.stats['bots_filtered'] = bot_mask.sum()
        
        # 过滤过短文本
        if 'text_clean' in df.columns:
            short_mask = df['text_clean'].str.len() < self.config.min_text_length
            df = df[~short_mask]
            self.stats['short_text_filtered'] = short_mask.sum()
        
        return df, before - len(df)
    
    def _extract_features(self, df: pd.DataFrame) -> pd.DataFrame:
        """特征提取"""
        # 互动量
        engagement_cols = ['reposts', 'comments', 'likes']
        existing_cols = [c for c in engagement_cols if c in df.columns]
        if existing_cols:
            df['engagement'] = df[existing_cols].fillna(0).sum(axis=1)
        
        # 文本长度
        if 'text_clean' in df.columns:
            df['text_length'] = df['text_clean'].str.len()
        
        return df


# ─── 入口函数 ─────────────────────────────────────────────
def run_pipeline(input_path: str, output_path: str = None, **kwargs) -> ProcessingResult:
    """
    运行数据处理流水线。
    
    Args:
        input_path: 输入数据文件路径
        output_path: 输出数据文件路径（可选）
        **kwargs: 配置参数覆盖
    
    Returns:
        ProcessingResult: 处理结果
    """
    config = ProcessingConfig(input_path=input_path, output_path=output_path, **kwargs)
    
    # 读取数据
    logger.info(f"读取数据: {input_path}")
    if input_path.endswith('.csv'):
        df = pd.read_csv(input_path, encoding=config.encoding)
    elif input_path.endswith('.xlsx'):
        df = pd.read_excel(input_path)
    else:
        raise ValueError(f"不支持的文件格式: {input_path}")
    
    # 处理
    processor = DataProcessor(config)
    result = processor.process(df)
    
    # 保存结果
    if output_path and result.data is not None:
        Path(output_path).parent.mkdir(parents=True, exist_ok=True)
        result.data.to_csv(output_path, index=False, encoding=config.encoding)
        logger.info(f"结果已保存: {output_path}")
    
    return result


if __name__ == "__main__":
    import argparse
    parser = argparse.ArgumentParser(description="舆情数据处理流水线")
    parser.add_argument("input", help="输入文件路径")
    parser.add_argument("-o", "--output", help="输出文件路径")
    parser.add_argument("--encoding", default="utf-8", help="文件编码")
    args = parser.parse_args()
    
    result = run_pipeline(args.input, args.output, encoding=args.encoding)
    print(f"处理完成: {result.stats}")
```

### 脚本模板（计算器/判断器）

```python
"""
{计算器功能描述}

蒸馏来源：{产物列表}
验证状态：V1/V2/V3 PASS
"""

import pandas as pd
import numpy as np
from dataclasses import dataclass
from typing import Optional
import logging

logger = logging.getLogger(__name__)

# ─── 配置常量（来自验证通过的规则）──────────────────────
class Thresholds:
    """
    判断阈值配置。
    每个阈值标注来源和验证状态。
    """
    # 风险等级阈值（来源: 2024Q1-Q3月报，V1完全一致, V2 PASS）
    NEGATIVE_RATIO_CRITICAL = 0.60   # 负面占比>60% → CRITICAL
    NEGATIVE_RATIO_HIGH = 0.30       # 负面占比>30% → HIGH
    NEGATIVE_RATIO_MEDIUM = 0.15     # 负面占比>15% → MEDIUM
    NEGATIVE_RATIO_NORMAL = 0.00     # 负面占比<15% → NORMAL
    
    # 趋势判断阈值（来源: 2024Q2-Q3月报，V1基本一致, V2 PASS）
    TREND_SIGNIFICANCE = 0.15        # 环比变化>15%视为显著变化
    
    # 突发舆情阈值（来源: 应急手册, V1单源, V3 PASS）
    SUDDEN_SPIKE_MULTIPLIER = 3.0    # 单日声量>日均3倍视为突增


# ─── 判断结果数据结构 ────────────────────────────────────
@dataclass
class RiskAssessment:
    """风险评估结果"""
    level: str           # CRITICAL / HIGH / MEDIUM / NORMAL
    negative_ratio: float
    trigger_conditions: list[str]
    recommended_action: str
    confidence: float


@dataclass 
class TrendJudgment:
    """趋势判断结果"""
    direction: str       # improving / stable / deteriorating
    change_rate: float
    is_significant: bool
    detail: str


# ─── 核心判断函数 ────────────────────────────────────────
def assess_risk(sentiment_df: pd.DataFrame) -> RiskAssessment:
    """
    风险等级评估。
    
    规则来源: D.1（V1/V2/V3全部PASS）
    
    Args:
        sentiment_df: 包含sentiment_label列的DataFrame
    
    Returns:
        RiskAssessment: 风险评估结果
    """
    if sentiment_df.empty:
        return RiskAssessment(
            level="NORMAL",
            negative_ratio=0.0,
            trigger_conditions=["无数据"],
            recommended_action="检查数据源",
            confidence=0.0
        )
    
    total = len(sentiment_df)
    negative_count = (sentiment_df['sentiment_label'] == '负面').sum()
    negative_ratio = negative_count / total
    
    triggers = []
    
    # 判断风险等级
    if negative_ratio > Thresholds.NEGATIVE_RATIO_CRITICAL:
        level = "CRITICAL"
        triggers.append(f"负面占比 {negative_ratio:.1%} > {Thresholds.NEGATIVE_RATIO_CRITICAL:.0%}")
        action = "立即启动危机公关，2小时内出初步应对方案"
    elif negative_ratio > Thresholds.NEGATIVE_RATIO_HIGH:
        level = "HIGH"
        triggers.append(f"负面占比 {negative_ratio:.1%} > {Thresholds.NEGATIVE_RATIO_HIGH:.0%}")
        action = "24小时内出分析报告和应对建议"
    elif negative_ratio > Thresholds.NEGATIVE_RATIO_MEDIUM:
        level = "MEDIUM"
        triggers.append(f"负面占比 {negative_ratio:.1%} > {Thresholds.NEGATIVE_RATIO_MEDIUM:.0%}")
        action = "纳入周报跟踪，本周内分析原因"
    else:
        level = "NORMAL"
        action = "常规监控，月报汇总"
    
    # 检查突发舆情
    if 'date' in sentiment_df.columns:
        daily_counts = sentiment_df.groupby('date').size()
        if len(daily_counts) > 1:
            avg_daily = daily_counts.mean()
            max_daily = daily_counts.max()
            if max_daily > avg_daily * Thresholds.SUDDEN_SPIKE_MULTIPLIER:
                spike_date = daily_counts.idxmax()
                triggers.append(f"突发舆情: {spike_date} 声量 {max_daily} > 日均 {avg_daily:.0f} × {Thresholds.SUDDEN_SPIKE_MULTIPLIER}")
                if level in ("NORMAL", "MEDIUM"):
                    level = "HIGH"  # 突发舆情升级
    
    return RiskAssessment(
        level=level,
        negative_ratio=negative_ratio,
        trigger_conditions=triggers,
        recommended_action=action,
        confidence=0.9 if triggers else 0.7
    )


def analyze_trend(daily_data: pd.Series, window: int = 7) -> TrendJudgment:
    """
    趋势分析。
    
    规则来源: D.2（V1/V2 PASS）
    
    Args:
        daily_data: 日维度时间序列数据
        window: 移动平均窗口（默认7日）
    
    Returns:
        TrendJudgment: 趋势判断结果
    """
    if len(daily_data) < window * 2:
        return TrendJudgment(
            direction="insufficient_data",
            change_rate=0.0,
            is_significant=False,
            detail=f"数据不足（{len(daily_data)}天），需要至少{window*2}天数据"
        )
    
    # 计算移动平均
    ma = daily_data.rolling(window=window).mean().dropna()
    
    if len(ma) < 2:
        return TrendJudgment(
            direction="insufficient_data",
            change_rate=0.0,
            is_significant=False,
            detail="移动平均后数据不足"
        )
    
    # 计算最近期vs前一期的环比变化
    recent = ma.iloc[-1]
    previous = ma.iloc[-2]
    change_rate = (recent - previous) / previous if previous != 0 else 0.0
    
    is_significant = abs(change_rate) > Thresholds.TREND_SIGNIFICANCE
    
    if change_rate > Thresholds.TREND_SIGNIFICANCE:
        direction = "deteriorating"
        detail = f"7日移动均值环比上升 {change_rate:.1%}，趋势恶化"
    elif change_rate < -Thresholds.TREND_SIGNIFICANCE:
        direction = "improving"
        detail = f"7日移动均值环比下降 {abs(change_rate):.1%}，趋势改善"
    else:
        direction = "stable"
        detail = f"7日移动均值环比变化 {change_rate:.1%}，趋势平稳"
    
    return TrendJudgment(
        direction=direction,
        change_rate=change_rate,
        is_significant=is_significant,
        detail=detail
    )
```

---

## 3. 数据处理器架构规范

### 核心设计原则

#### 原则1：pandas 向量化优先

```python
# ❌ 错误：逐行迭代（慢）
for idx, row in df.iterrows():
    df.loc[idx, 'result'] = some_function(row['value'])

# ✅ 正确：向量化操作（快）
df['result'] = df['value'].apply(some_function)

# ✅ 更好：纯向量化（最快）
df['result'] = df['value'] * 2 + 1

# ✅ 复杂逻辑用 np.where / np.select
conditions = [
    df['score'] > 0.8,
    df['score'] > 0.5,
    df['score'] > 0.2
]
choices = ['高', '中', '低']
df['level'] = np.select(conditions, choices, default='极低')
```

#### 原则2：错误处理三级策略

```python
def robust_process(df: pd.DataFrame, column: str) -> pd.DataFrame:
    """
    三级错误处理：
    Level 1: 能修复的自动修复
    Level 2: 不能修复的记录警告并标记
    Level 3: 致命错误抛出异常
    """
    # Level 1: 自动修复
    if df[column].isna().any():
        nan_count = df[column].isna().sum()
        logger.warning(f"列 {column} 有 {nan_count} 个缺失值，使用前向填充")
        df[column] = df[column].ffill()
    
    # Level 2: 标记异常
    mean = df[column].mean()
    std = df[column].std()
    outlier_mask = (df[column] - mean).abs() > 3 * std
    if outlier_mask.any():
        outlier_count = outlier_mask.sum()
        logger.warning(f"列 {column} 有 {outlier_count} 个异常值(>3σ)，已标记")
        df[f'{column}_is_outlier'] = outlier_mask
    
    # Level 3: 致命错误
    if column not in df.columns:
        raise ValueError(f"必需列 {column} 不存在。现有列: {list(df.columns)}")
    
    return df
```

#### 原则3：日志规范

```python
# 日志级别使用规范
logger.debug("详细调试信息，仅开发时使用")
logger.info("处理进度：已完成数据清洗，共处理 10000 条")      # 关键节点
logger.warning("数据质量问题：50条记录的日期格式异常")       # 可恢复问题
logger.error("处理失败：无法解析输入文件格式")                # 不可恢复问题

# 结构化日志（便于后续分析）
logger.info(
    "处理完成",
    extra={
        'input_count': 10000,
        'output_count': 9850,
        'filtered_count': 150,
        'processing_time_ms': 2300
    }
)
```

---

## 4. 计算器架构规范

### 设计要求

| 要求 | 说明 |
|------|------|
| **纯函数优先** | 计算函数不修改输入，返回新对象 |
| **阈值可配置** | 阈值定义为类常量或配置参数，不硬编码在逻辑中 |
| **来源可追溯** | 每个阈值/规则标注产物来源 |
| **结果可解释** | 返回值包含判断依据（不只是结论） |
| **边界安全** | 处理空数据、零除、NaN等边界情况 |

### 输出结构规范

每个计算器函数必须返回结构化结果，包含：

```python
@dataclass
class CalculationResult:
    value: Any                    # 计算结果值
    is_valid: bool               # 结果是否有效
    confidence: float            # 结果置信度 (0-1)
    explanation: str             # 人类可读的解释
    inputs_summary: dict         # 输入数据摘要
    applied_rules: list[str]     # 应用的规则列表
```

---

## 5. 组装逻辑

### Skill 目录结构

```
{skill_name}/
├── SKILL.md                    # 主文档（使用说明）
├── README.md                   # 简要说明（可选）
├── clean_pipeline.py           # 数据处理器
├── {domain}_analyzer.py        # 计算器/判断器
├── config.yaml                 # 配置文件
├── requirements.txt            # Python依赖
├── tests/
│   ├── test_clean_pipeline.py  # 数据处理器测试
│   ├── test_analyzer.py        # 计算器测试
│   └── fixtures/               # 测试数据
│       └── sample_data.csv
└── methodology/                # 方法论引用（可选）
    └── (引用本方法论文档)
```

### 组装检查清单

- [ ] **SKILL.md** 包含：概述、适用场景、使用方法、组件说明、已知限制、来源追溯
- [ ] **数据处理器** 包含：配置类、结果类、处理流程、错误处理、日志
- [ ] **计算器** 包含：阈值配置（带来源）、判断函数（纯函数）、结构化输出
- [ ] **配置文件** 包含：所有可调参数、默认值、参数说明
- [ ] **测试** 包含：核心函数的单元测试、边界情况测试
- [ ] **requirements.txt** 包含：所有Python依赖及版本
- [ ] **数据处理与判断分离**：数据处理器和计算器在不同文件中
- [ ] **来源追溯**：所有核心规则标注了产物来源

### 舆情 Skill 组装示例

```
public-opinion-analyzer/
├── SKILL.md                      # "舆情分析Skill" 使用说明
├── clean_pipeline_v6.py          # 舆情数据清洗（去重/过滤机器人/文本预处理）
├── sentiment_analyzer.py         # 情感分析（加权计算/风险评估/趋势判断）
├── report_generator.py           # 报告生成（结论模板/建议生成）
├── config.yaml                   # 阈值配置
├── requirements.txt              # pandas, numpy, scikit-learn
├── tests/
│   ├── test_clean_pipeline.py
│   ├── test_sentiment_analyzer.py
│   └── fixtures/
│       └── sample_weibo_data.csv
└── methodology/ -> ../methodology/  # 方法论文档引用
```

`config.yaml` 示例：

```yaml
# 舆情分析 Skill 配置
# 所有阈值均经过三重验证（详见 methodology/03-triple-verify.md）

data_processing:
  encoding: "utf-8"
  date_format: "%Y-%m-%d"
  min_text_length: 5
  
  bot_filter:
    follower_threshold: 10        # V1: 2024Q2-P8, V2: PASS
    daily_post_threshold: 100     # V1: 2024Q2-P8, V2: PASS

risk_assessment:
  thresholds:
    critical: 0.60                # V1: 3份产物一致, V2: 100%准确率
    high: 0.30                    # V1: 3份产物一致, V2: 100%准确率
    medium: 0.15                  # V1: 3份产物一致, V2: 90%准确率
  
  sudden_spike_multiplier: 3.0   # V1: 应急手册, V2: PASS

trend_analysis:
  moving_average_window: 7        # 7日移动平均
  significance_threshold: 0.15    # 环比>15%视为显著
```

---

*下一步：[05-pressure-test.md - 压力测试](05-pressure-test.md)*
