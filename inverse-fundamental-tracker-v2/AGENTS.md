# 逆向基本面跟踪 · Codex 入口

本包的方法论写在 [skills/inverse-fundamental-tracker/SKILL.md](skills/inverse-fundamental-tracker/SKILL.md)（v3.2）。支持 Skill 规范的宿主加载该入口；通过仓库 `AGENTS.md` 路由的宿主按本文件导航。包目录名保留 `inverse-fundamental-tracker-v2`，不表示内部规则版本仍为v2。

## 何时加载

用户提出以下请求时，先完整读取 `skills/inverse-fundamental-tracker/SKILL.md`，然后按其 §0 的执行顺序工作：

- 独立建立、更新或比较行业周期模型，复核行业库、时效或行业变更对关联公司的影响；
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
| 1 | [SKILL.md](skills/inverse-fundamental-tracker/SKILL.md) | 必读，按 §0 识别独立行业或个股模式 |
| 2 | [industry-model.md](skills/inverse-fundamental-tracker/references/industry-model.md) | 行业基线检查/复用、版本及更新顺序、I01–I08、公司影响桥 |
| 3 | [industry-cycle.md](skills/inverse-fundamental-tracker/references/industry-cycle.md)、[industry-table.md](skills/inverse-fundamental-tracker/references/industry-table.md) | 初建/完整复核行业模型；完整个股报告第03项或产业假设变化 |
| 4 | [investment-routes.md](skills/inverse-fundamental-tracker/references/investment-routes.md)、[lifecycle.md](skills/inverse-fundamental-tracker/references/lifecycle.md) | 个股路线、四类边际、六维评分、估值阶段、领先信号与预期差；行业估值阶段取 lifecycle L1 |
| 5 | [valuation.md](skills/inverse-fundamental-tracker/references/valuation.md)、[risk.md](skills/inverse-fundamental-tracker/references/risk.md) | 估值、目标回报与压力测试；仓位、补仓、退出、持续跟踪及时间成本 |
| 6 | [reporting.md](skills/inverse-fundamental-tracker/references/reporting.md) | 个股最终结论与验收；独立行业采用 industry-model M3/M6 |
| 7 | [cases.md](skills/inverse-fundamental-tracker/references/cases.md) | 需要案例类比时，冻结案例不得当现状 |
| 8 | [行业档案模板](skills/inverse-fundamental-tracker/assets/industry-cycle-baseline.md) | 新建行业档案时复制到数据目录，按 M2 版本化保存 |

不必一次读完，按任务需要读取；但第 1 步不能跳过。

## 使用约定

- **忽略 frontmatter**：`SKILL.md` 首部 `---` 包围的 YAML 是给支持 Skill 规范的宿主的元数据，Codex 从 `# 逆向基本面研究与持续跟踪` 开始读。
- **编号含义**：`§n` 指 `SKILL.md` 章节；V/I/R/C 分别指 valuation / industry-table / risk / cases；T/L/H/M 分别指 investment-routes / lifecycle / industry-cycle / industry-model。I01–I08 是行业报告固定栏目，区别于 industry-table 的 I1–I5。
- **相对路径**：本文件中的链接相对本文件；`SKILL.md` 中路径相对技能目录，各细则路径相对其自身。持久化路径统一相对仓库根目录，用户指定目录优先。
- **持久化**：个股使用 `data/inverse-fundamental-tracker/<代码>/`，行业使用 `data/inverse-fundamental-tracker/industry/<industry_id>/`；保留历史快照，行业变更与个股复核分开记录。不能仅因更新规则包就声称实际行业模型已建立。
- **无联网能力时**：按 `SKILL.md` §11 的时效规则处理，声明数据截止日期，且不输出精确执行价位。
- **输出**：结论为研究判断，不构成投资建议；不得伪造数据、概率或精确吨利润。
