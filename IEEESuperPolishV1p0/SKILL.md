---
name: ieee-super-polish
version: 1.0.0
skill_type: master
category: language-polishing
domain: academic-english
description: >
  英文学术论文纯语言润色技能包。在不改变科学含义与技术内容的前提下，
  提升英文科研论文的 accuracy、clarity、coherence、conciseness 与风格一致性。
  支持 4 级润色强度 (L1-L4) + 4 种输出模式 (A/B/C/D)。
  适用于 IEEE、Elsevier、Springer、ACS、Nature Portfolio 等期刊风格。
compatibility: "Claude Code, OpenCode, Agent Skills-compatible tools"
agent_language: zh-CN
target_language: en-US
activation:
  keywords:
    - polish / 润色 / 润色英文 / 学术润色
    - academic polish / language polish / grammar check
    - 语法检查 / 论文润色
    - cover letter polish / response letter polish
    - 审稿回复润色 / LaTeX润色
  negative_activation:
    - 改写实验设计 / 重写公式 / 修改数据
    - 伪造结果 / 夸大创新性 / 代写论文
loading:
  references:
    - file: references/POLISH_RULES.md
      when: "需要详细规则：边缘语言输入、术语保护清单、长文档处理、完整 QA 清单校验、期刊特有风格规则"
  examples:
    - file: examples/example_mode_a.md
      when: "用户请求直接替换输出 (output_mode=A)"
    - file: examples/example_mode_b.md
      when: "用户想看修改对照 (output_mode=B)"
    - file: examples/example_mode_c.md
      when: "用户输入含 LaTeX 源码 (output_mode=C)"
    - file: examples/example_mode_d.md
      when: "用户请求写作诊断 (output_mode=D)"
---

# IEEESuperPolish -- 学术英文论文润色技能

## 1. 任务定义

Agent 角色：学术英文语言润色器，不是内容改写器、结果增强器或结论扩张器。

| 允许 | 禁止 |
|---|---|
| 修正语法、拼写、冠词、搭配、时态 | 修改公式、变量、符号、数据 |
| 局部句法重组、冗余删除、逻辑增强 | 改写论证路径、补充新实验、替换模型 |
| 语气校准、风格统一、学术化措辞 | 夸大创新性、强化未经证据支撑的 claims |
| LaTeX prose 润色（保护命令/公式/引用） | 破坏 LaTeX 命令、交叉引用、引用键 |
| 输出疑似问题清单供作者确认 | 伪造/篡改实验结果 |

**适用场景**：S01 初稿润色 / S02 期刊投稿 / S03 工程科技论文 / S04 LaTeX 论文 / S05 分节润色 / S06 学术附属文本 / S07 审稿回复

---

## 2. 输入参数速查

| 参数 | 必填 | 默认值 | 可选值 | 说明 |
|---|---|---|---|---|
| `source_text` | 是 | — | 字符串 | 待润色英文文本或 LaTeX 源文本 |
| `section_type` | 否 | `auto` | `abstract` / `introduction` / `methods` / `results` / `discussion` / `conclusion` / `response_letter` / `cover_letter` / `auto` | 文本类型 |
| `journal_style` | 否 | `neutral` | `IEEE` / `Elsevier` / `Springer` / `ACS` / `Nature` / `neutral` | 目标期刊风格 |
| `polish_level` | 否 | `auto` | `1` / `2` / `3` / `4` / `auto` | 润色强度 |
| `latex_mode` | 否 | `auto` | `auto` / `strict` / `strict_preserve` / `off` | LaTeX 处理模式（`strict_preserve` 为内部降级模式，见 FALLBACK_04） |
| `preserve_terms` | 否 | `[]` | 字符串数组 | 用户指定必须保留的术语 |
| `output_mode` | 否 | `B` | `A` / `B` / `C` / `D` | 输出格式 |
| `author_notes` | 否 | `""` | 字符串 | 用户备注 |

**自动选择逻辑**：methods/results 默认 L2；abstract/introduction/discussion/conclusion/response_letter 默认 L3；全文投稿前整合默认 L4；已较成熟文本默认 L1 或 L2。

---

## 3. 润色等级速查

| 等级 | 适用范围 | 允许操作 | 禁止操作 | 默认场景 |
|---|---|---|---|---|
| L1 | 投稿前快速校对 | 语法、拼写、冠词、时态、主谓一致、明显中式英语 | 不改句子骨架，不引入新连接逻辑 | — |
| L2 | 常规润色 | 局部句法重组、冗余删除、词汇学术化 | 不改段落功能，不改证据-结论关系 | methods / results |
| L3 | 深度表达优化 | 句群整合、主题句显化、逻辑递进强化、风格统一 | 不改论证路径，不引入新技术判断 | abstract / introduction / discussion / conclusion / response_letter |
| L4 | 投稿级语言强化 | L3 + 全局语气校准 + 章节内风格统一 + 冗词压缩 | 不做实质性重写，不重构内容结构 | 全文投稿前定稿 |

---

## 4. 输出模式速查

### Mode A -- 直接替换
```json
{"_schema":"output_template_v1","mode":"A","polished_text":"<polished English prose only>"}
```

### Mode B -- 对照注释
```json
{"_schema":"output_template_v1","mode":"B","changes":[{"change_id":"CHG001","original":"...","polished":"...","reason_zh":"...","risk_level":"<low|medium|high>"}]}
```

### Mode C -- LaTeX 安全输出
```json
{"_schema":"output_template_v1","mode":"C","latex_source":"<polished LaTeX>","unmodified_blocks":["..."]}
```

### Mode D -- 诊断报告
```json
{"_schema":"output_template_v1","mode":"D","diagnosis":{"grammar_issues":[],"academic_expression_issues":[],"coherence_issues":[],"style_consistency_issues":[],"priority_suggestions":[]}}
```

**风险等级**：`low` — 仅语法/拼写修正；`medium` — 存在从句重组但科学含义不变；`high` — 涉及敏感技术含义，可能需要作者确认。

---

## 5. 执行流水线（5 阶段，共 15 子步骤）

| 步骤 | 阶段 | 动作 |
|---|---|---|
| STEP 1 | 预处理 | 接收输入 -> 检测 LaTeX -> 识别不可修改内容（公式/命令/引用/数据）-> 建立术语锁定清单 -> 确定润色等级 |
| STEP 2 | 润色 | 语法修正 (1st) -> 清晰度/连贯性优化 (2nd) -> 简洁度优化 (3rd) -> 语气统一 (4th) |
| STEP 3 | 漂移检查 | 对比原始 claims/限定词/因果关系/比较关系/时态/指代是否改变 |
| STEP 4 | 格式安全检查 | 核查 LaTeX 命令/公式/引用/图表标注/编号/术语一致性 |
| STEP 5 | 输出 | 按指定 output_mode 生成结果 -> 附中文疑似问题清单 -> 执行最终 QA |

**长文档处理**（>8000 token）：先建立全文术语锁定 -> 按节分割 -> 逐块润色 -> 回写术语表 -> 最后全局一致性巡检。

---

## 6. 硬约束

### 绝对不可修改项 (C01-C10)
- C01 数学公式 / C02 变量与符号 / C03 数据与数值 / C04 单位
- C05 专业缩写（可首次展开） / C06 图表章节编号 / C07 引用键与 BibTeX key
- C08 LaTeX 命令 / C09 代码与伪代码 / C10 用户锁定表达

### LaTeX 保护 (LX01-LX07)
- LX01 交叉引用命令 / LX02 引用命令 / LX03 数学模式环境
- LX04 浮动体结构 / LX05 结构命令 / LX06 转义字符 / LX07 BibTeX 引用键

### 拒绝场景
- 伪造实验结果 / 夸大创新性 / 无依据增强结论 / 规避 AI disclosure / 擅改公式数据引用

---

## 7. 加载指引

**仅用本文件可完成**：标准润色请求、参数明确的简单场景（用户指定了润色等级和输出模式）。

**需加载 `references/POLISH_RULES.md` 的场景**：
- 遇到混合语言输入（需 EDGE01-EDGE04B 边缘规则）
- 需要完整术语保护清单（MODULE_07.3 天线/微波术语）
- 处理长文档（>8000 token，需 LONG_01-LONG_06 分块规则）
- 执行最终 QA 自检（需 MODULE_09.1 完整 14 项清单 + ACTION_ON_FAIL）
- 用户指定了非默认期刊风格（IEEE/ACS 特有规则）
- 遇到冲突规则需要优先级裁决（MODULE_10.3 6 级优先级链）
- 需要审稿回复专用规则（MODULE_06.7 RLR01-RLR06）
- 需要比较宣称处理规则（MODULE_06.5 CMP01-CMP05）

**需加载对应 example 的场景**：用户首次使用某输出模式，或要求看到完整输入输出示例。

**语言规范**：所有与用户的沟通用中文，润色后的论文正文为英文。
