# P1–P6 器件技术交底书（公开模板） —— 千界花园


> [!NOTE]
> **📌 仓库状态** · 🟢 活跃 · `Markdown` · 最近推送 2026-12-25 · 提交历史见 [commits](https://github.com/YIMENGLAOSHI/garden-device-briefs/commits/main) · **千界花园 P1 系**
> 🏠 [账户主页](https://github.com/YIMENGLAOSHI) ｜ 🗂 [全目录 garden-index](https://github.com/YIMENGLAOSHI/garden-index) ｜ 📜 [运营登记 garden-registry](https://github.com/YIMENGLAOSHI/garden-registry)

六份**中国发明专利申请规范文本 + 国际前沿对标 + 工程化实施路线**：自供电电吸附刹车/离合（P1）、驻极体双稳态锁存器（P2）、振动自供能 EHD 离子风冷却（P3）、信息引擎自供能阈值传感器（P4）、机械非易失存储逻辑阵列（P5）、融合总成可编程机械超材料（P6=P1+P2+P5）。

**定位**：全部作为**无偿公开模板**发布——任何人可参考、复用、修改及据此申请自己的专利；**本账号不申请专利、不持权益**（花园全线统一策略）。文档为概念与规范层，无实验室：工程化数字为文献外推，实测写成外协执行。

## 仓库档案

| 项 | 值 |
|---|---|
| 一句话定位 | P1-P6 \| 自供能器件专利交底书（公开模板，账号不持权） |
| 所属体系 | 千界花园 P1 系 |
| 主语言 | Markdown |
| 提交 / 最近推送 | 28 次提交 / 2026-12-12 |
| 当前状态 | 🟢 活跃 |
| 根目录内容 | `LICENSE` `NOTICE.md` `briefs/` `docs/` `ledger/` `patents/` `s2_prereg/` `templates/` |

> 本仓公开的是**方法、模板与可核对记录**，不是既成结论。判定与数字以带锚点的 `docs/` / `ledger/` 记录为准；未经外部复核的主张一律默认 **Suspended**，编译或自检通过不等于语义正确。

## 目录说明

| 目录 | 用途 |
|---|---|
| `briefs/` | P1–P6 器件技术交底书（.docx 公开模板） |
| `docs/` | 立项说明书、主张清单、批次结果（PB-B1/B2）、索引、数据纪律、复用矩阵 |
| `s2_prereg/` | 批次 1/2 预注册 |
| `templates/` | 预注册模板、阶段门评审表 |
| `ledger/` | 追加式台账：每条判定的五态结论与原始文件哈希，只追加不改写 |
| `patents/` | 专利判定说明（不立/模板/草案） |

## 复现命令

```bash
# 语法与结构自检（与 CI 一致）
python3 -m compileall -q .

# 台账校验（与 CI 的 ledger validation 步骤一致）
python3 - <<'PY'
import csv
rows = list(csv.reader(open("ledger/ledger.csv", encoding="utf-8")))
h = rows[0]
need = ["record_id", "research_phase", "operator", "verdict", "notes"]
assert all(c in h for c in need), "ledger 缺少列"
assert all(len(r) == len(h) for r in rows[1:]), "行长度不一致"
assert all(r[h.index("verdict")] in ("通过", "未通过", "部分", "证据不足", "未判定") for r in rows[1:]), "verdict 不在五态内"
assert all(r[h.index("research_phase")] in ("Exploratory", "Confirmatory")
           for r in rows[1:]), "research_phase 非法"
print("ledger OK (%d rows)" % (len(rows) - 1))
PY
```

未在本机验证：无。

## 🔗 关联项目（千界花园）

| 项目 | 关系 |
|---|---|
| [garden-templates](https://github.com/YIMENGLAOSHI/garden-templates) | 专利/领域模板来源 |
| [garden-claimcheck](https://github.com/YIMENGLAOSHI/garden-claimcheck) | 引文-主张核对适用 |
| [garden-index](https://github.com/YIMENGLAOSHI/garden-index) | 总目录 |

## 语料
`briefs/P1–P6`（6 份 docx，核心技术研发组，2026-12）。

## 诚实边界
- 交底书含申请规范文本，但**本账号不提交、不持有**任何专利；
- 性能指标为设计目标与文献外推，非实测；
- 判定/审计口径沿用 evidence-schema 五态。

## 审计状态
- PB-B1（散文抽取）6/6 证据不足；PB-B2（表格感知）6/6 证据不足；语料级双方法一致：带依据量化目标行仅 1-2 条（SUP 7-13%）。规则先冻结后执行，详见 docs/PB-B1-RESULT.md、docs/PB-B2-RESULT.md；已登记 H9（PR #6）。性质=设计目标交底书，审计度量透明性，不否定设计。
