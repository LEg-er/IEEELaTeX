# 示例：模式 B -- 对照注释

## 场景
用户发来一段 Introduction，希望看到每处修改及其理由。

## 输入
```
source_text:
  "In recent years, with the rapid development of wireless
   communication technology, the demand for high-performance
   antennas is increasing. Many researchers have done a lot of
   work on this topic. However, it is still a challenge to
   achieve both wide bandwidth and compact size simultaneously."

polish_level: L3
output_mode: B
section_type: introduction
journal_style: neutral
```

## Agent 处理过程
1. 检测到无 LaTeX -> `latex_mode = off`
2. `section_type = introduction` + `polish_level = auto` -> 自动选 L3
3. L3 级别 -> 允许句群整合、主题句显化、段内逻辑递进强化
4. 识别问题：模板化开头 (`In recent years, with the rapid development of`)、空泛连接 (`Many researchers have done a lot of work`)、弱主题句

## 输出
```json
{
  "mode": "B",
  "changes": [
    {
      "change_id": "CHG001",
      "original": "In recent years, with the rapid development of wireless communication technology, the demand for high-performance antennas is increasing.",
      "polished": "The growing demand for high-data-rate wireless communication has driven the need for antennas with wide bandwidth and compact form factors.",
      "reason_zh": "将模板化开头改为具体需求驱动表述；用具体技术特征替换空泛的 high-performance",
      "risk_level": "low"
    },
    {
      "change_id": "CHG002",
      "original": "Many researchers have done a lot of work on this topic.",
      "polished": "Extensive research has addressed this challenge through approaches such as [brief summary of prior work].",
      "reason_zh": "删除空泛的 'done a lot of work'；为文献引述留出位置；[brief summary of prior work] 需作者补充",
      "risk_level": "medium"
    },
    {
      "change_id": "CHG003",
      "original": "However, it is still a challenge to achieve both wide bandwidth and compact size simultaneously.",
      "polished": "Simultaneously achieving wide bandwidth and compact size remains a persistent challenge.",
      "reason_zh": "强化主题句功能；用 persistent 替换 still，语气更学术化",
      "risk_level": "low"
    }
  ]
}
```

## 观察要点
- 未修改任何数据、引用、公式（输入中本无）
- 保留了专业术语 `bandwidth`、`compact size`
- 风险等级标注与 MODULE_05.2 定义一致：
  - CHG001 (low): 仅措辞修正
  - CHG002 (medium): 改变了句子结构，留白需作者确认
  - CHG003 (low): 仅措辞修正
