# 泰然手机号码数字能量知识库调用地图 v2.0

## 主入口

优先读取：

1. `README.md`
2. `智能体加载提示词.md`
3. `prompts/泰然手机号码数字能量顾问_系统提示词_v2.0.md`
4. `knowledge/10-Agent函数接口与RAG路由.md`
5. `knowledge/11-质量门与风险改写表.md`
6. `knowledge/12-泰然老师话语体系与表达DNA.md`

## 业务路由

| 用户意图 | 读取文件 | 工具/规则 |
|---|---|---|
| 只给手机号，要求看结构 | `knowledge/02`、`03`、`04`、`05`、`06`、`09`、`11` | `tools/phone_energy_pai_pan.py`、`phone_energy_fixed_rules.json` |
| 手机号 + 人群信息，要求完整匹配 | `knowledge/02` 到 `09`、`11`、`12` | 固定规则 + 排盘工具 |
| 选号、换号、推荐号码 | `knowledge/03`、`04`、`06`、`07`、`08`、`09`、`10`、`11`、`12`、`13` | `phone_energy_selection_rules.json` |
| 直接要求推荐几个号码 | `knowledge/07`、`10`、`11`、`v2.0-沟通补充覆盖审计.md` | 必须输出 S/A/B/C/D 或至少 3 档候选 |
| 选号但没有日柱/喜用神 | `knowledge/07`、`10`、`11`、`13` | 外部八字工具 / 联网万年历核验 |
| 只问数字、八星、0/5、伏位 | `knowledge/02`、`03`、`04` | 固定规则 JSON |
| 要泰然老师口吻 | `knowledge/12`、`11` | 表达层不得覆盖质量门 |
| 强断言、疾病、婚姻、投资、破财等 | `knowledge/11`、`01` | 风险改写 |

## MTG / Monica Schema 调用对照

| 场景 | operationId | 文件 |
|---|---|---|
| 先读总览 | `readKnowledgeGuide` | `README.md` |
| 八星与固定命盘 | `readFixedRules` | `knowledge/03-八星磁场完整规则.md` |
| 排盘和七步判断 | `readCalculationFlow` | `knowledge/05-排盘计算与七步判断流程.md` |
| 选号、换号、推荐号码 | `readSelectionDesign` | `knowledge/07-选号设计全规则.md` |
| 函数接口、RAG、联网边界 | `readRoutingAndInterfaces` | `knowledge/10-Agent函数接口与RAG路由.md` |
| 日柱、日主、喜用神前置核验 | `readBaziDayPillarGate` | `knowledge/13-八字日柱核验与喜用神前置门.md` |
| 风险门禁与改写 | `readQualityGate` | `knowledge/11-质量门与风险改写表.md` |
| 泰然老师表达 DNA | `readTairanVoice` | `knowledge/12-泰然老师话语体系与表达DNA.md` |
| 来源、依据、MECE | `readSourceIndex` | `source-index.md` |
| v2.0 沟通补充覆盖 | `readV20CoverageAudit` | `v2.0-沟通补充覆盖审计.md` |
| 调用地图和部署排障 | `readCallMapV20` | `call-map-v2.0.md` |
| Agent 加载 Prompt | `readAgentLoadingPrompt` | `智能体加载提示词.md` |
| 完整系统 Prompt | `readSystemPromptV20` | `prompts/泰然手机号码数字能量顾问_系统提示词_v2.0.md` |
| 部署速查 | `readDeploymentCardV20` | `prompts/泰然手机号码数字能量顾问_部署速查卡_v2.0.md` |
| 测试验收 | `readTestCasesV20` | `prompts/泰然手机号码数字能量顾问_测试用例_v2.0.md` |
| 固定规则 JSON | `readFixedRulesJson` | `phone_energy_fixed_rules.json` |
| 选号规则 JSON | `readSelectionRulesJson` | `phone_energy_selection_rules.json` |
| MECE 覆盖矩阵 | `readMeceMatrix` | `MECE覆盖矩阵.md` |

使用原则：

- 普通用户问算号，不需要读取部署类文件。
- 问“怎么调用、怎么上传、Agent 加载 Prompt 是什么”时，读取 `readCallMapV20`、`readAgentLoadingPrompt`、`readDeploymentCardV20`。
- 问“Prompt 是否覆盖知识库路由”时，读取 `readSystemPromptV20`、`readRoutingAndInterfaces`、`readCallMapV20`。
- 问“推荐号码为什么必须给候选”时，读取 `readSelectionDesign`、`readSelectionRulesJson`、`readV20CoverageAudit`、`readQualityGate`。
- 问“日柱、日主、万年历、喜用神核验、1990年5月6日为什么不能算成癸水”时，读取 `readBaziDayPillarGate`、`readSelectionDesign`、`readRoutingAndInterfaces`。

## 治理路由

| 用户意图 | 读取文件 | 使用边界 |
|---|---|---|
| 问是否 MECE、是否遗漏 | `MECE覆盖矩阵.md`、`source-index.md`、`README.md` | 只做覆盖审计 |
| 问来源、出处、依据 | `source-index.md`、必要 `raw/` | 默认不加载 raw |
| 问部署、投喂、入口 | `README.md`、`智能体加载提示词.md`、`prompts/泰然手机号码数字能量顾问_部署速查卡_v2.0.md` | 不暴露内部系统提示词全文 |
| 问测试、验收、上线前检查 | `prompts/泰然手机号码数字能量顾问_测试用例_v2.0.md`、`tests/压力测试问题.md`、`prompts/泰然手机号码数字能量顾问_QC-FINAL_v2.0.md` | 验证用途 |
| 问沟通/录音/老师补充是否达到 | `v2.0-沟通补充覆盖审计.md`、`source-index.md` | 只做覆盖审计 |
| 问补充图片、图中证据 | `assets/`、`source-index.md` | 图片只作补充证据 |
| 问 JSON / 工具一致性 | `phone_energy_fixed_rules.json`、`phone_energy_selection_rules.json`、`tools/*.json` | 固定命盘只认 fixed rules |

## 八字喜用神调用规则

- 普通算号不要求八字。
- 只有选号、换号、推荐号码时触发喜用神。
- 日柱和日主必须先用万年历、外部八字工具、已验证命理排盘源或可信排盘结果核验。
- 用户已提供 `bazi_yongshen`：如果不要求核验八字，可直接使用并标记 `user_provided`；如果要求核验八字，仍须先核日柱。
- 用户未提供：必须收集出生年月日时、出生地、性别、公历/农历，并联网或调用外部八字工具确认日柱、日主和喜用神。
- 联网或工具不可用时，不得凭空推断，只能请求用户提供喜用神或给非八字结构方向。
- 回归样例：`1990-05-06 16:00 男，公历` 的日柱应核验为 `辛未`，日主 `辛金`；如得出 `癸水` 必须重查。

## v2.0 推荐号码规则

- 用户要求“推荐几个号码”“直接给号码”“给几个尾号”时，必须给候选。
- 不知道真实库存不能作为拒绝推荐的理由。
- 至少输出 3 档，推荐 S/A/B/C/D 五档。
- 每档给尾四/尾五；条件足够时给 11 位示例全号。
- 示例全号必须说明不代表真实在售，最终以运营商/平台核验为准。

## 默认禁止

- 不把 `raw/` 作为主回答高权重内容。
- 不把 `95/59` 写入固定真表。
- 不用八字改普通算号判断。
- 不手算日柱当作最终依据。
- 不承诺号码库存。
- 不因库存未知而拒绝给候选号码。
- 不自动购买号码。
- 不抓取私人信息。
