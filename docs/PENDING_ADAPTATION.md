# FnPlus 待适配型号清单（无一手证据暂不收录）

> **宁缺毋滥原则**：本清单列出的型号因尚未获取官方原版 PDF 说明书逐键核验、或未开源 QMK/VIA 固件源码，**严格禁止盲猜、搬运营销图或复用相似型号模板**。
> 一旦获取官方 PDF 说明书或真机 VIA/说明书核验证据，可通过 `pnpm run extract:pdf` 证据链工具生成并双人/双模型交叉校验后自动转正，转正后将从此清单移除并进入正式配置库。

- **最后同步日期**：2026-12-15
- **已 100% 核验正式配置**：87 款
- **待适配型号总数**：0 款（覆盖 0 个品牌）

## 品牌汇总

| 品牌 | 已核验 | 待适配 | 优先补齐方向 |
|---|---:|---:|---|

## 官方说明书证据链转正流程（CLI）

```bash
# 1. 基于待适配 ID 与官方 PDF 初始化证据链草稿（自动计算 PDF SHA-256）
node scripts/extract-manual-pdf.mjs init --id vgn-s99 --pdf ./manuals/VGN_S99_Manual.pdf --url "https://vgnlab.com/pages/vgn-hub"

# 2. 双通交叉核验（必须 100% 一致、每键均有页码与原文引用）
node scripts/extract-manual-pdf.mjs cross-check --draft ./work/vgn-s99.draft.json --second ./work/vgn-s99.pass2.json

# 3. 自动校验并转正进入 profiles/，同时从 pending-adaptation.json 移除并重建索引
node scripts/extract-manual-pdf.mjs promote --draft ./work/vgn-s99.draft.json
```

---
