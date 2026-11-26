# 逆向基本面跟踪 · Codex 入口

本包的方法论写在 `skills/inverse-fundamental-tracker/SKILL.md`（Claude Code 等支持 Skill 规范的宿主直接加载该文件）。Codex 不做 skill 自动触发，因此本文件承担触发与导航。

## 何时加载

用户提出以下请求时，先完整读取 `skills/inverse-fundamental-tracker/SKILL.md`，然后按其 §0 的执行顺序工作：

- 分析某只股票的前景，或要求给出买入/持有/卖出倾向；
- 季报、半年报、年报、业绩预告发布后要求重新评估；
- 给出成本价，询问是否继续持有、加仓、减仓；
- 要止损线、止盈线，或要求"不给分析只给价格"；
- 问"下一个关注节点是什么"；
- 拆某细分业务的季度吨利润、价差或毛利趋势；
- 要求沿用"太阳纸业那套方法"分析公司。

**不加载**：宏观择时与大类资产配置、指数/ETF 定投与再平衡、纯技术面选股、一级市场与未上市公司、与投资无关的行业科普。这类问题正常回答即可。

## 读取顺序

| 步骤 | 文件 | 说明 |
|---|---|---|
| 1 | `skills/inverse-fundamental-tracker/SKILL.md` | 必读。十条硬约束、研究流程、十项输出框架、核查清单 |
| 2 | `references/valuation.md` | 涉及估值、目标价、建仓线时 |
| 3 | `references/industry-table.md` | 完整报告第03项、行业专题 |
| 4 | `references/risk.md` | 涉及仓位、补仓、退出、持续跟踪 |
| 5 | `references/cases.md` | 需要案例类比时（案例已冻结，不得当现状） |

不必一次读完，按任务需要读取；但第 1 步不能跳过。

## 使用约定

- **忽略 frontmatter**：`SKILL.md` 首部 `---` 包围的 YAML 是给支持 Skill 规范的宿主的元数据，Codex 从 `# 逆向基本面研究与持续跟踪` 开始读。
- **编号含义**：`§n` 指 `SKILL.md` 的章节；`Vn`/`In`/`Rn`/`Cn` 分别指 valuation / industry-table / risk / cases 内的编号。
- **相对路径**：均相对本文件目录（`inverse-fundamental-tracker-v2/`）。
- **无联网能力时**：按 `SKILL.md` §11 的时效规则处理，声明数据截止日期，且不输出精确执行价位。
- **输出**：结论为研究判断，不构成投资建议；不得伪造数据、概率或精确吨利润。
