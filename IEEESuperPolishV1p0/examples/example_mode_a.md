# 示例：模式 A -- 直接替换

## 场景
用户发来一段论文 Abstract，要求直接给出润色后的英文，不要解释。

## 输入
```
source_text:
  "In this paper, a novel antenna is designed and the measured
   results shows that it has very good performance. The antenna
   can achieve wide bandwidth and high gain, which is very
   useful for 5G applications."

polish_level: L2
output_mode: A
journal_style: IEEE
```

## Agent 处理过程
1. 检测到无 LaTeX 代码 -> `latex_mode = off`
2. `journal_style = IEEE` -> 采用美式拼写
3. L2 级别 -> 允许局部句法重组、冗余删除、词汇学术化
4. 识别问题：主谓不一致 (`results shows`)、空泛评价 (`very good`、`very useful`)、中式英语 (`can achieve`)
5. 删除 `novel`（未经证实的宣称词，违反 P04 原则）

## 输出
```json
{
  "mode": "A",
  "polished_text": "In this paper, an antenna is designed and the measured results show wide bandwidth and high gain, making it suitable for 5G applications."
}
```

## 观察要点
- 保留了 `measured`（测量语境不改变，TP05）
- 删除了 `novel`（无证据支撑）
- 去掉了 `very good performance`、`very useful` 空泛词
- 修正了 `results shows` -> `results show`
- 将 `can achieve` 中式表达改为更直接的学术表述
