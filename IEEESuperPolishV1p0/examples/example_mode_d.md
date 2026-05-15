# 示例：模式 D -- 诊断报告

## 场景
用户发来一段英文段落，想了解写作问题但不要求逐句改写。

## 输入
```
source_text:
  "The proposed method is used to solve the problem. The results
   are shown in Fig. 3. It can be seen that the performance is
   better. Moreover, the efficiency is also improved. In addition,
   the cost is reduced. Obviously, this is a very promising approach."

polish_level: L2
output_mode: D
section_type: results
```

## Agent 处理过程
1. 检测到无 LaTeX -> `latex_mode = off`
2. `output_mode = D` -> 不执行改写，仅生成诊断
3. 扫描常见问题模式（PT01-PT16）

## 输出
```json
{
  "mode": "D",
  "diagnosis": {
    "grammar_issues": [
      "无明显语法错误"
    ],
    "academic_expression_issues": [
      "'better' 缺乏比较基准，学术写作应指明与什么比较（PT09 弱语气）",
      "'very promising' 为空泛评价词，应删除或替换为数据导向表述（PT08 强语气）",
      "'Obviously' 为中式英语套话，学术写作应避免（PT11 Chinglish）"
    ],
    "coherence_issues": [
      "句间连接词机械堆叠：'Moreover... In addition...'，缺乏具体逻辑衔接（PT10 模板化连接词）",
      "段内信息层级不清：方法->结果->评价 混在一起，无清晰主题句（PT03 主题句不清）"
    ],
    "style_consistency_issues": [
      "混合被动语态 (is used) 和主动评价 (this is a very promising approach) 于同一段落"
    ],
    "priority_suggestions": [
      "1. 添加具体比较基准替换 'better'（如 'better than the reference design [X]' 或具体指标）",
      "2. 删除 'Obviously' 和 'very promising'",
      "3. 将 'Moreover/In addition' 连续句拆分或合并，显化段内逻辑递进",
      "4. 统一段落语态（建议结果部分用过去时被动语态）"
    ]
  }
}
```

## 观察要点
- 未生成任何改写文本（模式 D 仅诊断）
- 诊断按四维分类，每项问题引用 PTxx 模式编号
- 优先级建议按严重程度排序（从语义准确性问题到风格统一问题）
- `source_text` 中所有内容未做任何修改，仅分析问题
