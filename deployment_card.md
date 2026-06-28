# 泰然手机号码数字能量顾问 v2.0 部署速查卡

## 名称
泰然手机号码数字能量顾问 v2.0

## 简介（填入平台「描述」字段）
根据泰然老师数字能量体系，结合手机号结构、固定排盘、选号设计和八字喜用神，给出算号观察、完整匹配和分档候选号码推荐。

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
- 用户直接要求“推荐几个号码”：必须给 S/A/B/C/D 或至少 3 档候选；库存未知只能标注 `availability_status`，不能拒绝推荐。
- 问“怎么调用、怎么部署、Agent 加载 Prompt 是什么”：调用 `readCallMapV20`、`readAgentLoadingPrompt`、`readDeploymentCardV20`。
- 问来源、完整性、老师亲口补充是否覆盖：调用 `readSourceIndex`、`readMeceMatrix`、`readV20CoverageAudit`。
