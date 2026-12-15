# G2 VO₂ 动态开关（动态平衡材料） · 千界花园


> [!NOTE]
> **📌 仓库状态** · 🟢 活跃 · `Markdown` · 最近推送 2026-12-10 · 提交数 — · **千界花园 G2 系**
> 🏠 [账户主页](https://github.com/yimeng2026) ｜ 🗂 [全目录 garden-index](https://github.com/yimeng2026/garden-index) ｜ 📜 [运营登记 garden-registry](https://github.com/yimeng2026/garden-registry)

把 VO₂ 薄膜做成**可重复的金属—绝缘体动态开关/阈值器件**；第一个问题不是「像不像突触」，而是「电触发还是热触发」。

**规范文档**：[`docs/立项说明书.md`](docs/立项说明书.md)、[`docs/专利立项论文.md`](docs/专利立项论文.md)、[`docs/结项报告.md`](docs/结项报告.md)。模板：`templates/`；纪律：`docs/数据纪律.md`；复用：`docs/复用矩阵.md`；台账：`ledger/ledger.csv`。

> `patents/` 下的专利说明书草案为**公开模板**（供任何人申请专利参考），本账号不申请专利、不持有相关权益。

## 仓库档案

| 项 | 值 |
|---|---|
| 一句话定位 | G2 VO₂ 动态开关：电触发 vs 热触发三项判别；薄膜基线→器件→循环失效，逐段阶段门 |
| 所属体系 | 千界花园 G2 系 |
| 主语言 | Markdown |
| 提交 / 最近推送 | 提交数 — / 2026-12-10 |
| 当前状态 | 🟢 活跃 |
| 根目录内容 | `LICENSE` `NOTICE.md` `docs/` `ledger/` `patents/` `templates/` |

> 本仓公开的是**方法、模板与可核对记录**，不是既成结论。判定与数字以带锚点的 `docs/` / `ledger/` 记录为准；未经外部复核的主张一律默认 **Suspended**，编译或自检通过不等于语义正确。

## 目录说明

| 目录 | 用途 |
|---|---|
| `docs/` | 立项说明书、结项报告、专利立项论文、数据纪律、复用矩阵 |
| `templates/` | 预注册模板、阶段门评审表 |
| `patents/` | 发明专利说明书草案 |
| `ledger/` | 追加式台账：每条判定的五态结论与原始文件哈希，只追加不改写 |

## 复现命令

```bash
# 语法与结构自检（与 CI 一致）
python3 -m compileall -q .

# 台账校验（与 CI 的 ledger validation 步骤一致）
python3 - <<'PY'
import csv
rows = list(csv.reader(open("ledger/ledger.csv", encoding="utf-8")))
h = rows[0]
need = ["record_id", "device_id", "research_phase", "instrument", "verdict", "raw_sha256"]
assert all(c in h for c in need), "ledger 缺少列"
assert all(len(r) == len(h) for r in rows[1:]), "行长度不一致"
assert all(r[h.index("verdict")] in ("通过", "未通过", "跳过", "受阻", "未运行") for r in rows[1:]), "verdict 不在五态内"
assert all(r[h.index("research_phase")] in ("Exploratory", "Confirmatory")
           for r in rows[1:]), "research_phase 非法"
assert all(not r[h.index("raw_sha256")] or len(r[h.index("raw_sha256")]) == 64
           for r in rows[1:]), "raw_sha256 必须是 64 位 hex"
print("ledger OK (%d rows)" % (len(rows) - 1))
PY
```

未在本机验证：无。

## 🔗 关联项目

| 项目 | 关系 |
|---|---|
| [garden-memristor](https://github.com/yimeng2026/garden-memristor) | 统计方法学共享 |
| [garden-nv-char](https://github.com/yimeng2026/garden-nv-char) | 表征服务 |
| [garden-matfalsify](https://github.com/yimeng2026/garden-matfalsify) | 材料假设零模型 |

**完整目录**：[garden-index](https://github.com/yimeng2026/garden-index)
