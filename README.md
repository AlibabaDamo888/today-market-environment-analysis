# today-market-environment-analysis

```yaml
skill: market-environment-analysis
repo: https://github.com/AlibabaDamo888/today-market-environment-analysis
for: Today (todayai.cn) local skill
category: finance
what: "全球市场环境扫描：美/欧/亚股市、外汇、商品、经济日历与风险偏好（risk-on / risk-off），用联网搜索取数并给板块强弱。"
use_when:
  - "「今天全球市场怎么样」「今天该偏进攻还是防守」"
  - "「哪些板块强」"
not_for:
  - "个股分析（用 us-stock-analysis）"
  - "需要精确实时报价"
triggers:
  - "今天全球市场怎么样"
  - "风险偏好怎样"
  - "哪些板块强"
  - "市场环境如何"
skill_path: ~/.today/skills/user/market-environment-analysis/SKILL.md
install: |
  git clone https://github.com/AlibabaDamo888/today-market-environment-analysis.git ~/.today/skills/user/market-environment-analysis
commands:
  - "读 references/upstream-skill.md 的完整流程（tradermonty/claude-trading-skills）"
input: "无（或日期）"
output: "一页市场环境速览"
runtime: "纯提示词 + Today 联网（上游脚本主要做日历与工具函数）"
upstream: https://github.com/tradermonty/claude-trading-skills
upstream_stars: "11,340"
upstream_license: MIT
license: MIT
modified_from_upstream: true
```

> 上面这段是给 AI 读的固定摘要（字段固定、可直接解析）；下面是人读的说明。

改自 [tradermonty/claude-trading-skills](https://github.com/tradermonty/claude-trading-skills)（2026-12-28：11,340 ★ · MIT）。

## 装上就能用

```bash
git clone https://github.com/AlibabaDamo888/today-market-environment-analysis.git ~/.today/skills/user/market-environment-analysis
```

说「看看今天的全球市场环境」。

## 实测（2026-12-28，Today Linux 沙箱）

`market_utils.py`/`_market_calendar.py 为辅助模块，实测可导入；环境内容靠联网搜索。

## 目录

```
.gitignore
LICENSE
NOTICE.md
SKILL.md
references/upstream-skill.md
scripts/_market_calendar.py
scripts/market_utils.py
scripts/references/analysis_patterns.md
scripts/references/indicators.md
```

## 致谢

- 上游：[tradermonty/claude-trading-skills](https://github.com/tradermonty/claude-trading-skills)

## 许可证

MIT，见 `LICENSE`。
