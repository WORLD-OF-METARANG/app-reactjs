<!-- METARANG-7LANG-HEADER-START -->
<!-- METARANG-DOC-REV: 2026-12-20T20:32:07Z | 882490eabb29 -->
<div dir="rtl" lang="fa-IR" itemscope itemtype="https://schema.org/SoftwareSourceCode">
  <meta itemprop="name" content="WORLD-OF-METARANG / app-reactjs" />
  <meta itemprop="codeRepository" content="https://github.com/WORLD-OF-METARANG/app-reactjs" />
  <meta itemprop="programmingLanguage" content="JavaScript, JSX, React 19, Vite 7, MapLibre GL, Three.js, Nginx" />
  <meta itemprop="license" content="https://www.gnu.org/licenses/agpl-3.0" />
  <meta itemprop="version" content="AUDIT-v2026.12.19-R3" />
  <meta itemprop="inLanguage" content="fa-IR" />

![Audit Version](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-audit-version.svg) ![40-Repo Readiness](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-stability.svg) ![8 Operational Flows](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-operational-flows.svg)

**زبان‌های رسمی (۷/۷):** [English](https://github.com/WORLD-OF-METARANG/app-reactjs/blob/main/README.md) · [فارسی](https://github.com/WORLD-OF-METARANG/app-reactjs/blob/main/docs/i18n/README.fa.md) · [العربية](https://github.com/WORLD-OF-METARANG/app-reactjs/blob/main/docs/i18n/README.ar.md) · [Русский](https://github.com/WORLD-OF-METARANG/app-reactjs/blob/main/docs/i18n/README.ru.md) · [简体中文](https://github.com/WORLD-OF-METARANG/app-reactjs/blob/main/docs/i18n/README.zh.md) · [Türkçe](https://github.com/WORLD-OF-METARANG/app-reactjs/blob/main/docs/i18n/README.tr.md) · [日本語](https://github.com/WORLD-OF-METARANG/app-reactjs/blob/main/docs/i18n/README.ja.md)

> **نقش معماری** (`frontend-engineering` · `REPO-013`): اپلیکیشن تعاملی ۲بعدی و ۳بعدی شهروندان متارنگ (`world.metarang.com`) با React 19 و Vite 7، نقشه MapLibre GL 6.9 و Three.js (`@react-three/fiber`)، ارتباط زنده Socket.IO v4، ۱۲ استور React Context، ۱۵ دامنه کاربری و اتصال کیف‌پول MetaMask/WalletConnect.
<!-- METARANG-7LANG-HEADER-END -->

# WORLD-OF-METARANG / `app-reactjs` (`REPO-013`)

**اپلیکیشن وب تعاملی شهروندان متارنگ (SPA)** (`metaverse-rang@1.1.119` با مجوز `GNU AGPL-3.0-only`) برای دامنه `world.metarang.com` در زیست‌بوم ۴۰ مخزنی **متاورس رنگ (متارنگ)**. این سامانه مبتنی بر **React 19.0.0**، **Vite 7.3.1**، **React Router 8.5.3**، **MapLibre GL 6.9.0**، **Three.js / `@react-three/fiber`**، **Socket.IO 4.8.3** و **i18next 27.2.10** (در کانتینر Nginx) مدیریت املاک و زمین سه‌بعدی، پروفایل شهروندی، سلسله‌ها، اسناد VOD، احراز هویت KYC، فروشگاه و اتصال کیف‌پول وب۳ را اجرا می‌کند (کامیت مرجع `87e3b0572173d32959a24dd37bfa6c1c478a9098`).

---

## ۱. نقش معماری و جدول طبقه‌بندی حاکمیتی چهاربعدی (4D Taxonomy)

| بُعد حاکمیتی | مقدار راستی‌آزمایی‌شده از کد منبع | منبع شواهد |
| :--- | :--- | :--- |
| **شناسه و اسلاگ مخزن** | `REPO-013` · `WORLD-OF-METARANG/app-reactjs` | `audit-engine/catalog/index-40-repos.json` |
| **بسته و نسخه** | `metaverse-rang@1.1.119 (React 19.0.0 / Vite 7.3.1 SPA)` (`AGPL-3.0-only`) | `package.json`, `LICENSE` |
| **شاخه علمی** | `frontend-engineering` (`stage5a-portals`, Wave `MR-README-02-WAVE2`) | `technical-analysis.json` (`2.3.0`) |
| **صفحه اجرا** | `Web-Portal-SSR-SPA · vite-spa-nginx-container` | `next.config.*` / `nginx.conf` / `Dockerfile` |
| **سطح بحرانیت و آمادگی** | Tier-1-Mission-Critical · **83%** (`AUDIT-v2026.12.19-R3`) | `FORENSIC_DOSSIER.md` |
| **هش کامیت پایه** | `87e3b0572173d32959a24dd37bfa6c1c478a9098` (`origin/main`) | `git rev-parse origin/main` |
| **ابعاد کدبیس** | `509` tracked files · `38,355` JS/JSX LOC (`325` `.jsx`, `33` `.js`) · `0` `.ts`/`.tsx` | Direct Git + AST scan |
| **نمادهای صادرشده و آزمون‌ها** | **`190`** exported symbols (`359` modules) · **`0`** automated tests (`SEC-AR-04` P0 gap) | `code-graph/snapshots/repos/app-reactjs.symbols.json` |
| **گروه کاری بله (Bale)** | `5619503559` (`repo:app-reactjs`) | `github-bale-router/kv-seed.json` |
| **همتایان قفل اتمی** | `shared-sdk`, `core-microservices`, `sso-web`, `sso-core`, `i18n-engine`, `ui-ux`, `map-api`, `ci-actions` | `repo-topology/topology/edges.json` |

---

## ۲. معماری بین‌مخزنی و نمودارهای جریان اجرا

### ۲.۱ نمودار توپولوژی بین‌مخزنی و شعاع انفجار

```mermaid
flowchart LR
    subgraph Citizen["Citizen Browser (world.metarang.com)"]
        UI["React 19 + Vite 7 SPA
12 Context Providers · 15 Feature Domains"]
        MAP["2D/3D Parcel Engine
MapLibre GL 6.9 + Three.js / R3F + react-three-map"]
        W3["Wallet Adapter
MetaMask + WalletConnect v2.26 (Chain 1 -> 42161 Target)"]
    end
    subgraph Edge["Nginx Static Container (nginx.conf)"]
        NGX["Port 80 SPA Fallback
/assets immutable · /llms.txt · /.well-known/ard.json"]
    end
    subgraph Mesh["Upstream MetaRang Services"]
        API["core-microservices
https://api.metarang.com/api/"]
        WS["websocket-gateway
wss://ws.metarang.com/socket.io/"]
        ADM["admin-panel
admin.metarang.com/api/translations"]
        SSO["sso-web / sso-core
accounts.irpsc.com (auth/redirect)"]
    end
    NGX --> UI
    UI --> MAP
    UI --> W3
    UI -->|"Bearer (localStorage)"| API
    UI <-->|"Socket.IO v4"| WS
    UI -->|"i18next cache"| ADM
    UI -. "Legacy ?token= Callback" .-> SSO
```

### ۲.۲ نمودار توالی درخواست و احراز هویت زمان‌اجرا

```mermaid
sequenceDiagram
    autonumber
    participant User as Citizen Browser
    participant AuthMW as AuthMiddleware.jsx
    participant Hook as useAuth.js / useRequest.js
    participant Core as api.metarang.com
    participant WS as ws.metarang.com (Socket.IO)
    participant Wallet as MetaMask / WalletConnect

    User->>Hook: Click Sign In -> GET auth/redirect?redirect_to=origin
    Hook-->>User: Redirect to Central SSO (accounts.irpsc.com)
    User->>AuthMW: Return to SPA with ?token=...&expires_at=...
    AuthMW->>AuthMW: Strip URL params (history.replaceState) & store localStorage['user']
    AuthMW->>Core: POST auth/me + GET user/wallet (Bearer token)
    Core-->>AuthMW: Citizen Profile + Wallet Balances
    AuthMW->>WS: Upgrade connectSocket(token) from public rooms to user:{id}
    User->>Wallet: Link Wallet -> GET wallet/link/nonce -> personal_sign -> POST wallet/link
```

---

## ۳. کالبدشکافی کدبیس و جدول کامل نمادهای کلیدی صادرشده

| مسیر ماژول | خطوط کد | نوع | نمادهای اصلی صادرشده / نقش ماژول |
| :--- | :---: | :--- | :--- |
| `src/App.jsx` | 86 | `root` | `App` — composes 12 React Context providers (`Language`, `MapLands`, `Theme`, `User`, `Wallet`, `Follow`, `Map`, `AccountSecurity`, …) + Socket.IO lifecycle |
| `src/layouts/map/Routers.jsx` | 354 | `router` | `Routers` — 45+ lazy-loaded routes across 15 domains (`documents`, `profile`, `settings`, `connectWallet`, `challenges`, `search`, `profit`, `verification`, `store`, `report`, `notifications`, `feature/:id`) |
| `src/middleware/AuthMiddleware.jsx` | 159 | `auth` | `AuthMiddleware` — parses `?token=&expires_at=`, strips URL via `history.replaceState`, schedules session expiry (`SEC-AR-01` PKCE migration target) |
| `src/hooks/useAuth.js` | 172 | `hook` | `useAuth` — `setUser`, `setUserWithToken`, `loadSession`, `logout`, `redirectToCentral` (`auth/redirect`) |
| `src/hooks/useRequest.js` | 104 | `hook` | `BASE_URL`, `useRequest` — Axios wrapper injecting `Authorization: Bearer` & handling `401`/`410` (`SEC-AR-02` hardcoded prod URL) |
| `src/hooks/useWalletLink.js` | 145 | `web3` | `useWalletLink` — MetaMask & WalletConnect v2.26 `personal_sign` flow (`SEC-AR-02`: hardcoded projectId & `CHAIN_IDS=[1]`) |
| `src/services/socket.js` | 150 | `realtime` | `connectSocket`, `connectPublicSocket`, `disconnectSocket`, `onSocketEvent` — Socket.IO v4 public/authenticated upgrade |
| `src/i18n/i18n.js` | 130 | `i18n` | `getLanguagesMeta`, `subscribeLanguagesMeta` — custom `i18next` backend with `localStorage` cache fetching `admin.metarang.com` |
| `src/services/reducers/ThemeContext.jsx` | 45 | `theme` | `ThemeProviderContext`, `useTheme` — `styled-components` light/dark toggle (`SEC-AR-05`: defaults to `'light'`) |
| `src/components/HtmlContent.jsx` | 45 | `security` | `HtmlContent` — DOMPurify-backed rich HTML renderer |
| `nginx.conf` | 65 | `infra` | Port 80 SPA fallback, immutable `/assets/`, `/llms.txt`, `/.well-known/ard.json` (`SEC-AR-03`: zero CSP/HSTS headers) |
| `vite.config.js` | 31 | `build` | Vite 7 + React + SVGR config (`sourcemap: 'hidden'`, requires 4GB heap in `package.json:build`) |
| `.github/workflows/metarang-core.yml` | 61 | `workflow` | `MetaRang Unified Governance & CI` (`ci-actions@v2` 4-gate caller) |

---

## ۴. ماتریس راستی‌آزمایی قراردادها، اتصال SDK و امنیت

| ویژگی قراردادی / معماری | وضعیت تأییدشده در کد منبع | همتای بین‌مخزنی / هدف هم‌ترازی |
| :--- | :--- | :--- |
| **SPA Routing & State Mesh** | `12` nested Context providers in `App.jsx` + `15` feature domains (`Routers.jsx`; duplicate `verification` route at lines `265,327`) | `core-microservices`, `map-api` |
| **Authentication & Token Security** | `SEC-AR-01` (CRITICAL): `?token=` URL query handoff + `localStorage['user']` Bearer token; zero PKCE | `shared-sdk` (`TimeTunnelSsoClient`), `sso-core` (`MR-AR-01`) |
| **Web3 Wallet & Chain Target** | `useWalletLink.js:14-15` hardcodes `WALLETCONNECT_PROJECT_ID` and `CHAIN_IDS = [1]` instead of Arbitrum One (`42161`) | `shared-sdk/web3` (`ARBITRUM_ONE_CHAIN_ID`), `MR-AR-02` |
| **Real-Time Gateway Contract** | Socket.IO v4 (`src/services/socket.js`) connecting to `ws.metarang.com` / `dev-ws.metarang.com` with public + `user:{id}` rooms | `core-microservices/services/websocket-gateway` |
| **i18n, Dark-Mode & SEO Meta** | `i18next` fetches `admin.metarang.com` with no `I18N_BUNDLE_SHA256` check; `ThemeContext` defaults `'light'`; placeholder meta in `index.html:9` | `i18n-engine`, `ui-ux` (`MR-AR-04`) |
| **Automated Testing & Nginx CSP** | `SEC-AR-04`: `0` test files (`0` tests); `SEC-AR-03`: `nginx.conf` sets zero CSP/HSTS/X-Frame-Options headers | `MR-AR-02`, `MR-AR-03` in `task-hub` |

### ۴.۱ الگوی استاندارد یکپارچه‌سازی و اعتبارسنجی

```js
// Recommended alignment target (MR-AR-01 / MR-AR-02): PKCE SSO + Arbitrum One via shared-sdk
import { TimeTunnelSsoClient } from "@world-of-metarang/shared-sdk/sso";
import { ARBITRUM_ONE_CHAIN_ID } from "@world-of-metarang/shared-sdk/contracts";

export const ssoClient = new TimeTunnelSsoClient({
  clientId: import.meta.env.VITE_SSO_CLIENT_ID,
  redirectUri: `${window.location.origin}/auth/callback`,
});
export const TARGET_CHAIN_ID = ARBITRUM_ONE_CHAIN_ID; // 42161
```

---

## ۵. دستورات دقیق نصب، همگام‌سازی، ساخت و آزمون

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

## ۶. ماتریس پیکربندی محیط و زمان‌اجرا

| متغیر محیطی | حوزه | الزامی | کاربرد تأییدشده و مرز امنیتی |
| :--- | :--- | :---: | :--- |
| `VITE_WEBSOCKET_URL` / `VITE_SOCKET_URL` | `Client (Build/Runtime)` | `No` | Overrides hostname-based `ws.metarang.com` / `dev-ws.metarang.com` Socket.IO endpoint (`src/services/socket.js:18`). |
| `VITE_API_BASE_URL` *(Planned `MR-AR-02`)* | `Client (Build)` | `Planned` | Replaces hardcoded `PROD_BASE_URL` & `DEV_BASE_URL` (`https://api.metarang.com/api/`) in `src/hooks/useRequest.js:11-12`. |
| `VITE_WALLETCONNECT_PROJECT_ID` *(Planned `MR-AR-02`)* | `Client (Build)` | `Planned` | Replaces hardcoded WalletConnect ID in `src/hooks/useWalletLink.js:14`. |
| `NODE_OPTIONS=--max-old-space-size=4096` | `Build Host` | `Built-in` | Configured inline in `package.json:build` to bundle MapLibre GL + Three.js + Turf. |

---

## ۷. دروازه‌های چهارگانه بدون استثنای `ci-actions@v2` (Zero-Override)

تمامی پول‌ریکوئست‌های هدف به `main` یا `staging` توسط `.github/workflows/metarang-core.yml` و موتور مرکزی `WORLD-OF-METARANG/ci-actions@v2` کنترل می‌شوند. هرگونه دستور دور زدن اسکنر امنیتی ممنوع است (`Zero-Override`)، تمام کامیت‌ها نیازمند امضای DCO (`git commit -s`) هستند و پایان خط تمامی فایل‌ها باید LF (`\n`) باشد.

| دروازه | ورک‌فلو قابل استفاده مجدد (`ci-actions@v2`) | کنترل‌ها و قوانین اجباری |
| :--- | :--- | :--- |
| **۱. حاکمیت (Governance)** | `reusable-pr-governance.yml@v2` | عنوان Conventional Commit، امضای DCO (`Signed-off-by`)، `Task-UID` معتبر، `Citizen-ID` (`HM-\d{4,10}`)، اتصال زیر‌ایشو و تایید تعهدنامه لایسنس. |
| **۲. آزمون خودکار (Auto-CI)** | `reusable-auto-ci.yml@v2` + Domain Gates | اجرای خودکار lint، بررسی تایپ TypeScript (`tsc --noEmit`)، آزمون‌های واحد/E2E و گیت‌های کیفیت فریم‌ورک. |
| **۳. دروازه امنیت (Security)** | `reusable-security-gate.yml@v2` | اسکن اسرار Gitleaks، تحلیل ایستای Semgrep SAST، اسکن آسیب‌پذیری Trivy، قفل ۴۰ کاراکتری SHA اکشن‌ها و AI Redteam. |
| **۴. دروازه انطباق هوش مصنوعی** | `reusable-ai-spec-gate.yml@v2` | `gemini-spec-hard-gate` برای راستی‌آزمایی معیارهای پذیرش، وجود `docs/tasks/<TASK-UID>/README.md` و محاسبه ۵ شاخص KPI. |

---

## ۸. گردش‌کار Issue-First در `task-hub`، امتیاز XP و پیوند ۵ خزانه حاکمیتی

1. پیش از پوش کردن شاخه، ایشوی موج فعال در `WORLD-OF-METARANG/task-hub` (اپیک `#97` و موج دوم `#101` برای `MR-README-02-WAVE2`) را بررسی کرده و زیر‌ایشوی مخزن را از طریق GitHub Sub-Issues API متصل نمایید.
2. تمام کامیت‌ها را با `git commit -s` و عنوان Conventional Commit شامل `(<TASK-UID>)` امضا کنید، همگام‌سازی کامل ۷ زبان مستندات را حفظ کرده و خروجی‌ها را در فایل دوزبانه `docs/tasks/<TASK-UID>/README.md` ثبت نمایید.
3. پول‌ریکوئست را با قالب ۴ بخشی دوزبانه (`Task-UID`، `Citizen-ID`، `Parent Hub Issue`، `Closes WORLD-OF-METARANG/<repo>#<num>` و تیک تعهدنامه DCO/لایسنس) ثبت کنید تا تحویل شما در **دفترکل منصفانه امتیاز XP و رزومه بین‌المللی** ثبت شود.

### پیوندهای همگام‌سازی‌شده ۵ خزانه حاکمیتی (`AUDIT-v2026.12.19-R3`)
- **Vault 1 (`audit-engine`):** `catalog/frontend-engineering/app-reactjs/FORENSIC_DOSSIER.md` & `technical-analysis.json` (`schema_version: 2.3.0`)
- **Vault 2 (`code-graph`):** `snapshots/repos/app-reactjs.symbols.json`
- **Vault 3 (`repo-topology`):** `topology/agents-guides/app-reactjs.GEMINI.md`
- **Vault 4 (`executive-specs`):** `architecture/dossiers/frontend-engineering/app-reactjs-charter.md`
- **Vault 5 (`metarang-media`):** `geo-dossiers/app-reactjs.md`

---

<!-- METARANG-GOV-GRAPH:START -->
## گراف زندهٔ حاکمیت، توپولوژی میان‌مخزنی و گوگل‌شیت مرکزی

![GOV-STAGE-11](https://img.shields.io/badge/GOV--STAGE--11-staging_%E2%86%92_Dokploy_%2B_k6_%E2%86%92_main-0ea5e9)

- **نقش رسمی و لایهٔ معماری:** `app-reactjs` · `frontend` / `frontend-engineering` (`ci_profile: node-react-vite`) — React 19 & Vite citizen SPA with Three.js 3D, MapLibre maps & i18n | وب‌اپلیکیشن شهروندی متارنگ با React 19، Vite و نقشه تعاملی
- **مسیر تحویل GOV-STAGE-11:** `staging -> Dokploy Stage + Grafana k6 (AUD-05) -> main` (`dokploy_stage_enabled: true`)
- **مخزن‌های صفحهٔ کنترل حاکمیت:** [`.github`](https://github.com/WORLD-OF-METARANG/.github) · [`task-hub`](https://github.com/WORLD-OF-METARANG/task-hub) · [`ci-actions`](https://github.com/WORLD-OF-METARANG/ci-actions) · [`executive-specs`](https://github.com/WORLD-OF-METARANG/executive-specs) · [`repo-topology`](https://github.com/WORLD-OF-METARANG/repo-topology) · [`code-graph`](https://github.com/WORLD-OF-METARANG/code-graph) · [`audit-engine`](https://github.com/WORLD-OF-METARANG/audit-engine) · [`ai-mcp-server`](https://github.com/WORLD-OF-METARANG/ai-mcp-server) · [`github-bale-router`](https://github.com/WORLD-OF-METARANG/github-bale-router) · [`core-algorithms`](https://github.com/WORLD-OF-METARANG/core-algorithms) · [قانون اساسی زنده `v2.3.0`](https://github.com/WORLD-OF-METARANG/executive-specs/blob/main/constitution/governance-constitution.json)
- **تأمین‌کنندگان بالادستی:** [`ci-actions`](https://github.com/WORLD-OF-METARANG/ci-actions) · [`core-microservices`](https://github.com/WORLD-OF-METARANG/core-microservices) · [`map-api`](https://github.com/WORLD-OF-METARANG/map-api) · [`shared-sdk`](https://github.com/WORLD-OF-METARANG/shared-sdk)
- **مصرف‌کنندگان پایین‌دستی (همتایان `LOCKSTEP`):** [`core-microservices`](https://github.com/WORLD-OF-METARANG/core-microservices) · [`world-3d-server`](https://github.com/WORLD-OF-METARANG/world-3d-server)
- **الگوریتم‌های ثبت‌شدهٔ هسته (`GOV-ALGO-10`):** [`ALG-GIS-09`](https://github.com/WORLD-OF-METARANG/app-reactjs/blob/main/src/layouts/map/MapPolygons.jsx#L67-L310) (MapPolygons) · [رجیستری مرکزی](https://github.com/WORLD-OF-METARANG/core-algorithms/blob/main/catalog/algorithms-registry.json)
- **گوگل‌شیت مرکزی ۱۰ تبه (لینک‌های مستقیم عمومی با سطح Commenter):** [1. `Discussions_Queue`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1003#gid=1003) · [2. `Repo_Registry`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=0#gid=0) · [3. `Issues_Queue`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1002#gid=1002) · [4. `Dashboard_Summary`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1001#gid=1001) · [5. `Repo_Readmes_Master`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=656180027#gid=656180027) · [6. `Org_Audit_Snapshots`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1005#gid=1005) · [7. `Contributors_Master`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=483767247#gid=483767247) · [8. `Forensic_Bugs_Tracker`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=491700838#gid=491700838) · [9. `Historical_Tasks_Catalog`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=25717900#gid=25717900) · [10. `Core_Algorithms_Registry`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1804485187#gid=1804485187)
<!-- METARANG-GOV-GRAPH:END -->

</div>
