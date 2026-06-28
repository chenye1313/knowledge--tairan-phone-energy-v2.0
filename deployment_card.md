# 泰然手机号码数字能量顾问 v2.0 部署速查卡

补丁版本：v2.0.1（日柱核验补丁）

## 名称
泰然手机号码数字能量顾问 v2.0

## 简介（填入平台「描述」字段）
根据泰然老师数字能量体系，结合手机号结构、固定排盘、选号设计、八字日柱核验和喜用神尾数，给出算号观察、完整匹配和分档候选号码推荐。

## Token 信息
- 总量：约 8K tokens
- 建议模型：长上下文模型 + 可联网 / 可调用外部八字工具（上下文窗口 ≥ 8K）

## 启动按钮（填入「会话开始示例」，最多4个）
1. 帮我看一下这个手机号的整体结构
2. 我想换号，直接给我分档推荐几个号码
3. 我有八字喜用神，帮我结合手机号选号
4. 你能做什么，哪些话不能绝对断？

## Monica / Agent 接入位置

1. Agent 系统提示词：粘贴 `prompts/泰然手机号码数字能量顾问_系统提示词_v2.0.md`。
2. Monica Custom Skill Schema：粘贴 `schema.json`。
3. Monica Bot Prompt Patch / 工具调用补丁：粘贴 `prompt_patch.txt`。
4. 调用地图与排障：读取 `call-map-v2.0.md`。
5. 短版启动入口：需要轻量加载时使用 `智能体加载提示词.md`；如果完整系统 Prompt 已经放入 Agent，不要再把它当第二套系统 Prompt 叠加。

## GitHub Raw Base

`https://raw.githubusercontent.com/chenye1313/knowledge--tairan-phone-energy-v2.0/main`

## 关键调用规则

- 普通算号：先 `readKnowledgeGuide`，再按问题调用 `readFixedRules`、`readCalculationFlow`、`readQualityGate`。
- 选号/换号/推荐号码：必须调用 `readSelectionDesign`，必要时再调用 `readSelectionRulesJson` 和 `readRoutingAndInterfaces`。
- 涉及日柱、日主、四柱、万年历、喜用神核验：必须调用 `readBaziDayPillarGate`。
- 用户直接要求“推荐几个号码”：必须给 S/A/B/C/D 或至少 3 档候选；库存未知只能标注 `availability_status`，不能拒绝推荐。
- 问“怎么调用、怎么部署、Agent 加载 Prompt 是什么”：调用 `readCallMapV20`、`readAgentLoadingPrompt`、`readDeploymentCardV20`。
- 问来源、完整性、老师亲口补充是否覆盖：调用 `readSourceIndex`、`readMeceMatrix`、`readV20CoverageAudit`。

## 八字日柱核验门

- 选号要用八字时，必须先确认 `day_pillar` 和 `day_master`。
- 日柱只能来自可信万年历、外部八字工具、已验证命理排盘源或用户提供的专业排盘结果。
- 不允许模型手算日柱并直接进入喜用神判断。
- `1990-05-06 16:00 男，公历` 的回归样例：日柱应核验为 `辛未`，日主为 `辛金`；如果输出 `癸水日主`，必须停止并重新查万年历。

## 上线前检查

```bash
python3 tools/phone_energy_pai_pan.py --verify-rules --compact
python3 -m json.tool monica.config.json >/dev/null
python3 -m json.tool schema.json >/dev/null
python3 -m json.tool rename_map.json >/dev/null
python3 -m json.tool phone_energy_fixed_rules.json >/dev/null
python3 -m json.tool phone_energy_selection_rules.json >/dev/null
python3 -m json.tool tools/phone_energy_fixed_rules.json >/dev/null
python3 -m json.tool tools/phone_energy_selection_rules.json >/dev/null
cmp -s phone_energy_selection_rules.json tools/phone_energy_selection_rules.json
find . -name '.DS_Store' -print
```
