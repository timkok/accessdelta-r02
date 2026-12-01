# AccessDelta — 源码说明

美国制药 market access、定价与报销变化台（R01）。无第三方依赖：Node ≥ 18（测试用 v25.9.0）+ Python 3（仅用于本地静态服务）。

## 目录

| 路径 | 作用 |
|---|---|
| `research/batch-*.json` | 研究批次（正式数据的唯一输入）。每批含来源、事件、主张、变化、关键日期、覆盖范围与缺口 |
| `lib/core.js` | 纯函数逻辑：美东日期、7 天窗口、今日/补录判定、90 天前瞻、优先分、不确定性排序、筛选、简报生成。Node 与浏览器共用 |
| `pipeline/ingest.js` | 批次 → `../data/store.json`。稳定 ID（sha1）、批次级幂等、记录级校验（坏记录跳过，运行记为 partial）、修订历史、运行日志 |
| `pipeline/build.js` | store → `../data/*.json|csv`、截止时点快照 `../data/snapshot-2026-12-01T0700ET.json`、单文件站点 `site/dist/index.html` |
| `site/template.html`, `site/app.js` | 页面模板与前端（构建时内联 core、app 与数据） |
| `tests/run-tests.js`, `tests/fixtures/` | 验收测试 ①–⑥（合成夹具与正式数据隔离） |

## 初始化与启动

```bash
cd source
rm -f ../data/store.json      # 从零初始化（可选）
npm run update                # = ingest + build
npm test                      # 46 项逻辑/流水线验收检查
npm run serve                 # http://127.0.0.1:4402
```

也可直接用浏览器打开 `site/dist/index.html`（单文件，数据已内联；字体走 Google Fonts，离线时退回系统字体）。

## 更新流程（半自动）

1. 研究新动态，按 `research/batch-001.json` 的格式新建 `research/batch-00N.json`（新 `batch_id`；对已有事件只写 `key` 与要改的字段，可附 `revision_note`）。
2. `npm run update`。已导入且内容未变的批次自动跳过；同一事件再次导入不产生新 ID 或修订。
3. 查看输出的运行状态：`success` / `partial`（列出被跳过的记录与原因）/ `failed`。修正后用同一 `batch_id` 重跑即可补齐。
4. 重新发布 `site/dist/index.html`（Claude Artifact 私有页面：同一文件路径再次 publish 即保留同一 URL）。

页面顶部的“最近运行”“最近完整成功”“研究覆盖”均来自 `store.json` 运行日志。“按美东今天滚动”模式按浏览器当前美东日期重算今日/7 天/90 天视图；“初次评测快照”固定在 2026-12-01 07:00 ET。

## 关键规则

- **今日**只看真实变化日（`changes[].date`），不看录入时间 `recorded_at`；补录单独计数。
- 截止时点之后发布（`published_at` > cutoff）的变化不计入快照；当日但发布时刻无法证明早于截止的条目（`time_unverified`）进入“待核实”。
- 7 天窗口 = 截止日往前 6 天至截止日（美东日历日，含两端）；只有日期范围完全落在窗口内的变化才计数，月/年精度的日期单列。
- 重复报道是主事件下 `type: "repeat"` 的变化记录，按主事件只计一次。
- 日期保留原精度：`YYYY-MM-DD` / `YYYY-MM` / `YYYY`。

## 排除项

快照与源码不含任何凭据、令牌或本机缓存。
