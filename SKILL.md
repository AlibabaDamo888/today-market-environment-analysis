---
name: market-environment-analysis
description: "全球市场环境扫描：美/欧/亚股市、外汇、商品、经济日历与风险偏好（risk-on / risk-off），用联网搜索取数并给板块强弱。用户说「今天全球市场怎么样」时用。"
metadata:
  version: "today.1"
  today:
    category: finance
    include_in_prompt: [interaction, execution]
allowed-tools: "Read, Bash, WebFetch"
---

# market-environment-analysis（Today 改造版）

完整上游流程见 `references/upstream-skill.md`。本版脚本在 `scripts/`。

## 何时用 / 何时不用

- **用**：「今天全球市场怎么样」「今天该偏进攻还是防守」
- **用**：「哪些板块强」
- **不用**：个股分析（用 us-stock-analysis）
- **不用**：需要精确实时报价

## 怎么做

1. 搜当天的美股指数、欧亚主要指数、美元、黄金、原油、美债收益率。
2. 给 risk-on / risk-off 判断 + 依据的 3–5 个数字/事件。
3. 列强势/弱势板块与 2–3 个需要留意的日程。

## 规则

- 每个数字标时间与来源；搜不到就写「未取到」。
- 不把一天涨跌说成趋势。
