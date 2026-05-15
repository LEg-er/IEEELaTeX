# 示例：模式 C -- LaTeX 安全润色

## 场景
用户发来一段含 LaTeX 命令、数学模式、引用的论文段落。

## 输入
```
source_text:
  "As shown in Fig.~\\ref{fig_array}, the simulated $|S_{11}|$
   is lower than $-10$ dB from 26 to 31 GHz, which means the
   antenna is very good in impedance matching. The measured
   realized gain, as reported in \\cite{smith2024mmwave}, is
   higher than 8 dBi across the operating band."

polish_level: L2
output_mode: C
latex_mode: auto
```

## Agent 处理过程
1. 检测到 `\ref{fig_array}`、`$|S_{11}|$`、`\cite{smith2024mmwave}` -> `latex_mode = strict`
2. 建立冻结映射：
   - `\ref{fig_array}` (LX01 交叉引用)
   - `$|S_{11}|$` (LX03 数学模式)
   - `$-10$ dB` (C03 数据 + C04 单位)
   - `26 to 31 GHz` (C03 数据 + C04 单位)
   - `\cite{smith2024mmwave}` (LX02 引用命令)
   - `8 dBi` (C03 数据 + C04 单位)
   - `realized gain`、`impedance matching` (TP01 专业术语)
3. L2 级别 -> 局部句法优化
4. 仅润色外层英文 prose，不进入数学模式/命令内部

## 输出
```json
{
  "mode": "C",
  "latex_source": "As shown in Fig.~\\ref{fig_array}, the simulated $|S_{11}|$ remains below $-10$ dB from 26 to 31 GHz, indicating that the impedance-matching criterion is satisfied over this range. The measured realized gain, as reported in \\cite{smith2024mmwave}, exceeds 8 dBi across the operating band.",
  "unmodified_blocks": [
    "Fig.~\\ref{fig_array}",
    "$|S_{11}|$",
    "$-10$ dB",
    "26 to 31 GHz",
    "\\cite{smith2024mmwave}",
    "8 dBi",
    "realized gain",
    "impedance matching"
  ]
}
```

## 观察要点
- `\ref{fig_array}` 原样保留（LX01 规则）
- 数学模式 `$|S_{11}|$`、`$-10$` 原样保留（LX03 规则）
- `\cite{smith2024mmwave}` 原样保留（LX02 规则）
- 仅润色程度副词 (`very good` -> `criterion is satisfied`) 和动词 (`is lower than` -> `remains below`、`is higher than` -> `exceeds`)
- 专业术语 `realized gain`、`impedance matching` 锁定不变（TP01）
- `unmodified_blocks` 字段列出所有确认未修改的锁定内容
