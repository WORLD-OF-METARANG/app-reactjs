# MR-README-02-WAVE2 — Full-Depth 7-Language Documentation & Forensic Alignment (`app-reactjs`)

## English Architecture & Handoff Summary

- **Task-UID:** `MR-README-02-WAVE2`
- **Citizen-ID:** `HM-2000001` (`@hosseinqadiri`)
- **Parent Hub Issue:** `WORLD-OF-METARANG/task-hub#101`
- **Linked Sub-Issue:** `WORLD-OF-METARANG/app-reactjs#213`
- **Stage & Audit Baseline:** `stage5a-portals` (`frontend-engineering`) · `AUDIT-v2026.12.19-R3` · Baseline SHA `87e3b0572173d32959a24dd37bfa6c1c478a9098`

### Verified Deliverables
1. **Code-Grounded Root `README.md` (`en-US`, `dir="ltr"`):** Prepended canonical `<!-- METARANG-7LANG-HEADER-START -->` block with `Schema.org/SoftwareSourceCode`, `AUDIT-v2026.12.19-R3`, 3 live `audit-engine` SVG badges, 7-locale switcher, and complete 8-section architecture documentation with two `mermaid` diagrams.
2. **Full-Depth 6-Language Localization Bundle (`docs/i18n/README.{fa,ar,ru,zh,tr,ja}.md`):** Complete un-summarized 8-section translations with `dir="rtl"` for `fa-IR` and `ar-SA`, and `dir="ltr"` for `ru-RU`, `zh-CN`, `tr-TR`, and `ja-JP`.
3. **Canonical Agent Guardrails (`GEMINI.md`):** Synchronized verbatim with `WORLD-OF-METARANG/repo-topology/topology/agents-guides/app-reactjs.GEMINI.md`.
4. **Synchronized 5 Governance Vaults:** Archived in `audit-engine#10`, `code-graph#8`, `repo-topology#7`, `executive-specs#4`, and `metarang-media#109`.

### Local Verification Commands
```bash
# 1. Install dependencies (Node.js 22 LTS)
npm ci

# 2. Static quality checks (ESLint, unused-code Knip, duplicate-code JSCPD)
npm run lint
npm run knip
npm run jscpd

# 3. Production Vite build (runs prebuild MapLibre worker copy + 4GB heap)
npm run build

# 4. Local development & production preview
npm run dev
npm run preview
```

---

<div dir="rtl" lang="fa-IR">

## خلاصه معماری و تحویل تسک (فارسی)

- **شناسه تسک (`Task-UID`):** `MR-README-02-WAVE2`
- **شناسه شهروندی (`Citizen-ID`):** `HM-2000001` (`@hosseinqadiri`)
- **ایشوی والد:** `WORLD-OF-METARANG/task-hub#101`
- **زیر‌ایشوی مخزن:** `WORLD-OF-METARANG/app-reactjs#213`
- **مرحله و نسخه بازرسی:** `stage5a-portals` (`frontend-engineering`) · `AUDIT-v2026.12.19-R3` · کامیت پایه `87e3b0572173d32959a24dd37bfa6c1c478a9098`

### اقلام تحویلی راستی‌آزمایی‌شده
1. بازنویسی کامل و ۸ بخشی `README.md` ریشه (`en-US`) همراه با بلوک `Schema.org/SoftwareSourceCode`، سه نشان زنده `audit-engine`، نوار ۷ زبان و دو نمودار `mermaid` منطبق بر کد منبع واقعی.
2. تولید هر ۶ ترجمه کامل و هم‌عمق بدون خلاصه‌سازی در `docs/i18n/README.{fa,ar,ru,zh,tr,ja}.md` با جهت `dir="rtl"` برای فارسی و عربی.
3. استقرار فایل مرجع `GEMINI.md` همگام با `repo-topology` و هم‌ترازی کامل با هر ۵ خزانه حاکمیتی بدون هیچ‌گونه تغییر در کد تولیدی مخزن و با رعایت پایان خط LF و امضای DCO.

</div>
