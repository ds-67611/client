# Контентное ТЗ, бренд-бриф и готовые тексты сайта — Oak Drawer (English)

Дата подготовки: `2026-12-24`  
Проект: `ds-67611` (`854979983038`)  
Назначение документа: полная структура контента и вычитанные **English**-тексты для трёх статических страниц сайта (`index.html`, `privacy.html`, `terms.html`) в точном соответствии с [site-requirements.md](site-requirements.md) и [data-access-and-verification.md](data-access-and-verification.md).  
Статус: **черновик контента для ревью** (вёрстка и логотип относятся к следующему этапу — см. `README.md`).

---

## 1. Фиксированные и подставляемые параметры

| Параметр | Значение / статус | Где должен совпадать |
| :--- | :--- | :--- |
| **`App Name`** | **`Oak Drawer`** *(утверждено `2026-12-24`; см. [naming-experiment.md](naming-experiment.md))* | `<title>`, `<h1>`, `og:site_name`, `alt` логотипа, текст Homepage, Privacy Policy, Limited Use, Terms of Service, `Google Auth Platform → Branding` |
| `{{SITE_BASE_URL}}` | `https://ds-67611.github.io/` *(при переезде на CNAME-поддомен меняется в одном месте)* | `og:url`, canonical-теги, ссылки в `Branding` (внутренние ссылки между страницами — **строго относительные** `./`, `./privacy.html`, `./terms.html`) |
| `{{SUPPORT_EMAIL}}` | `devidscotti67611@gmail.com` | Контакты в футере, FAQ, Privacy Policy, Terms of Service (`User support email` и `Developer contact information`) |
| `{{EFFECTIVE_DATE}}` | Например, `December 24, 2026` (обновить на дату публикации) | `Last updated` на `privacy.html` и `terms.html` |

---

## 2. Продуктовая легенда и архитектура (основа всех текстов)

- **Позиционирование:** минималистичная **локальная (zero-backend) утилита** для периодического резервного копирования (холодных снимков) файлов из Google Drive на собственный диск пользователя и опциональной выборочной загрузки/восстановления файлов обратно в Google Drive.
- **Категория Google Drive Restricted Scopes:** прямое попадание в официально разрешённую категорию **Backup and sync** ([api-specific-auth](https://developers.google.com/workspace/drive/api/guides/api-specific-auth)): *"Platform-specific and web apps that provide local sync or automatic backup of users' Drive files."*
- **Ключевые факты, которые должны быть честными и сквозными во всех текстах:**
  - Нет собственного облачного бэкенда, аккаунтов, подписок, тарифов, рекламы, трекеров и телеметрии.
  - Сетевой обмен идёт напрямую по HTTPS/TLS между устройством пользователя и официальными Google APIs.
  - OAuth-токены (`access_token` / `refresh_token`) хранятся только локально на устройстве пользователя и отзываются в любой момент в настройках Google Account.
  - Нет обработки данных людьми и нет использования данных для разработки, улучшения или обучения AI/ML-моделей.
  - **Язык сайта:** строго **English** (единый язык для ревьюеров Google Trust & Safety, экрана согласия и demo video).

## 2.1. Брендовое и визуальное направление «Oak Drawer» (утверждено `2026-12-24`)

### Главный императив — «позитивный солнечный день как "да" без полутонов»
Открыв сайт, человек **с первой секунды без тени сомнения** должен чувствовать **ясное солнечное утро и позитивный солнечный день в живом дубовом лесу** — тепло, свет, живую зелень и спокойную уверенность взрослой, долговечной вещи.
- **Утверждённый визуальный эталон:** [assets/oak-drawer-hero-reference.jpg](assets/oak-drawer-hero-reference.jpg) — солнечные лучи сквозь свежую дубовую листву, фактура выдержанной седой нелакированной дубовой доски, натуральный светлый лён и один живой дубовый лист.
- **Тест первой секунды (обязательный критерий приёмки оформления):** если макет читается как приглушённый, пасмурный, «пыльный музейный пергамент», болотная темнота или серый корпоративный минимализм — он **отклоняется**.

### Утверждённая солнечная палитра (свет + живая зелень + благородная «седина» дуба)

| Роль | Описание / образ | HEX |
| :--- | :--- | :--- |
| **Основной холст** | Чистый утренний солнечный свет | `#FFFDF7` |
| **Вторичная поверхность** | Залитый солнцем светлый дуб | `#FAF5E6` |
| **Свет в Hero** | Тёплое утреннее свечение сквозь крону | `#FFF6D6 → #FFFDF7` |
| **Основной акцент** | Живая зелень дубовой листвы на солнце (кнопки, ссылки) | `#2D7A47` *(hover `#215E35`)* |
| **Живая зелень (доп.)** | Просвеченная солнцем листва (графика, акценты) | `#6FA84F` *(мягкая подложка `#E9F5E3`)* |
| **Солнечный луч** | Ясный позитивный акцент утра/дня | `#E8B931` *(мягкий ореол `#FFF1BF`)* |
| **Благородная «седина» дуба** | Выдержанный желтовато-седой дуб (*weathered / silvered oak*, «как седина, которая украшает взрослых мужчин» — без рыжего лака!) | `#B8AD8F` / `#CFC5A8` *(рамки, разделители, древесные линии, фаска ящика)* |
| **Основной текст** | Тёплая глубокая кора (высокий контраст на `#FFFDF7`) | `#2B2A24` |
| **Вторичный текст** | Мягкая тень коры | `#5C594D` |

### Типографика, ритм и графика
- **Шрифтовая пара:** характерная редакционная антиква для заголовков (`Fraunces` / `Newsreader` / `Source Serif 4`), чистый живой гротеск для текста и юридических страниц (`Plus Jakarta Sans` / `Instrument Sans` / `Source Sans 3`), аккуратный моноширинный для scopes/URL (`JetBrains Mono` / `IBM Plex Mono`).
- **Ритм и композиция:** светлые, дышащие экраны (`~68ch` ширина чтения на `privacy.html` и `terms.html`), мягкий утренний свет и живая ботаническая/лесная графика (солнечные лучи, дубовые листья, линии благородного седого дуба).
- **Жёсткие анти-слоп запреты:** никаких облачков-иконок, 3-колоночных SaaS-карточек с эмодзи, фейковых отзывов/тарифов, кислотных градиентов, тёмного неона и унылого серого фона.

### App Logo (`120×120 px`, квадрат, PNG/JPG/BMP, ≤ 1 MB, без брендов Google)
Плоские векторные черновики A и B **отклонены и удалены** по решению пользователя (`2026-12-24`). Финальный квадратный логотип `120×120 px` должен опираться органически на утверждённый визуальный эталон [assets/oak-drawer-hero-reference.jpg](assets/oak-drawer-hero-reference.jpg) (живая дубовая зелень, солнечный свет, фактура седого нелакированного дуба, без дешёвой плоской клипарт-графики и без знаков Google).

### Голос бренда (Tone of Voice)
Уверенный, тёплый, ясный и зрелый — без канцелярской сухости, без восклицательного маркетинга и без слов вроде *seamless* / *supercharge*.

---

## 3. Карта статических файлов и технических слотов

| Файл / путь | Назначение | Ключевые ограничения Google |
| :--- | :--- | :--- |
| `/index.html` | Application Home Page (`https://ds-67611.github.io/`) | Статический пререндеренный HTML (не пустой SPA `#root`!), `200 OK` без редиректов и логина, заметная ссылка `./privacy.html` |
| `/privacy.html` | Application Privacy Policy (`https://ds-67611.github.io/privacy.html`) | Отдельный HTML URL (не равен Homepage!), **строго HTML** (не PDF и не `iframe`), 5 обязательных блоков + Limited Use + AI/ML оговорка |
| `/terms.html` | Application Terms of Service (`https://ds-67611.github.io/terms.html`) | Отдельный HTML на том же домене (снимает неоднозначность `answer/15549049`) |
| `/assets/logo-120.png` | App Logo для загрузки в `Branding` | Квадрат **`120×120 px`**, PNG (допустимы JPG/BMP), `≤ 1 MB`, без иконок/названий/модифицированных знаков Google |
| `/google<TOKEN>.html` *(или `<meta name="google-site-verification" ...>` в `<head>` `/index.html`)* | Постоянный токен Google Search Console (URL-prefix) | **Не удалять** после подтверждения — перепроверяется ботом `Google Site Verifier` |

---

## 4. Готовый English copy — Homepage (`index.html`)

### Meta & Header
- **`<title>`:** `Oak Drawer — Local Google Drive Backup & Selective Sync Utility`
- **`og:site_name`:** `Oak Drawer`
- **`og:title`:** `Oak Drawer`
- **`og:description`:** `A lightweight local utility for periodic offline backups and optional selective uploads to your Google Drive, running directly on your device with no third-party servers.`
- **Top navigation:** `Oak Drawer` (logo + link `./`) · `How it works` (`#how-it-works`) · `Data access` (`#data-access`) · `Privacy Policy` (`./privacy.html`) · `Terms` (`./terms.html`)

*(Примечание: перед подачей на Brand Verification перепроверить, чтобы слово «Google Drive» в `<title>` не создавало риска ложного срабатывания на Brand Policy — в самом `App Name` его нет; при желании заменить `<title>` на `Oak Drawer — Local Offline Backup Utility`.)*

### Section 1: Hero
- **Heading (`<h1>`):** `Oak Drawer`
- **Lead paragraph:**
  > A small, local-only backup and file transfer utility for Google Drive. It runs directly on your own computer to save offline snapshots of your Drive files and, when explicitly requested, upload or restore selected files back to Drive.
- **Fact line (plain, no marketing badges):**
  > Runs locally · No third-party servers · No accounts or subscriptions · Read-first, selective write
- **Primary links (no fake download/signup buttons):**
  - `How it works` (`#how-it-works`)
  - `Read the Privacy Policy` (`./privacy.html`)

### Section 2: How It Works (`#how-it-works`)
- **Heading (`<h2>`):** `How it works`
- **3 concise steps:**
  1. **Authorize directly with Google**  
     When you launch Oak Drawer on your device, your browser opens Google's official OAuth 2.0 consent screen. You choose which Google account to connect and review the exact permissions requested.
  2. **Create local offline backups (primary use)**  
     Oak Drawer reads your Google Drive folder structure and downloads files directly from Google's APIs to a local folder you specify on your computer.
  3. **Optional selective upload or restore (secondary use)**  
     When you explicitly run a restore or upload command, Oak Drawer writes only the files you select back into your chosen Google Drive folder.

### Section 3: Google Drive Data Access & Permissions (`#data-access`)
- **Heading (`<h2>`):** `Why Oak Drawer requests Google Drive access`
- **Intro:**
  > Oak Drawer requests only the Google Drive permissions required for the backup and transfer operations you initiate:
- **Permission list** *(скорректировать 2-ю строку перед публикацией под реально выбранные scopes в `Data Access`)*:
  - **Read access (`drive.readonly`) — primary mode**  
    Used to list folder structures, read file metadata, and download files from your Google Drive to create local offline backup snapshots.
  - **Write access (`drive` or `drive.file`, when enabled) — secondary mode**  
    Used only when you explicitly upload local files or restore a backup into Google Drive. If you only need to create files managed by Oak Drawer, narrow per-file access (`drive.file`) is preferred.
- **What Oak Drawer does NOT do:**
  - Does not send your files, file names, metadata, or OAuth tokens to any developer-operated server.
  - Does not display ads, sell data, profile users, or share Google user data with third parties.
  - Does not use Google Workspace or Google Drive data to develop, improve, or train AI or machine-learning models.

### Section 4: Local-Only Architecture & Control
- **Heading (`<h2>`):** `Your data stays between your device and Google`
- **Body:**
  > Oak Drawer has no cloud backend, no telemetry service, and no hosted database. All network requests go directly over HTTPS/TLS between your machine and Google APIs. OAuth credentials and tokens are stored solely on your local device so you can keep running scheduled or quarterly backups without repeating sign-in after every short session.
  >
  > You can revoke Oak Drawer's access at any time from your Google Account permissions page: `https://myaccount.google.com/permissions`. Removing the local configuration folder deletes all locally cached tokens immediately.

### Section 5: FAQ & Support
- **Heading (`<h2>`):** `Common questions`
- **Does Oak Drawer require creating an account or signing in on this website?**  
  No. This website is strictly informational documentation and legal policy hosting. Authorization happens locally inside the utility via Google's official OAuth screen.
- **Where are my backups stored?**  
  Only in the local directory you choose on your own computer. Oak Drawer never copies files to developer storage.
- **Why does the app ask for broad Drive access?**  
  A full backup of existing folders and files stored across your Google Drive cannot be performed with per-file scopes (`drive.file`) alone, because those scopes only cover files created or individually picked through the app. Read-only access (`drive.readonly`) covers offline backups; write access is used solely for explicit restores or uploads.
- **How do I get help or report a problem?**  
  Email `{{SUPPORT_EMAIL}}`.

### Footer
- Links: `Home` (`./`) · `Privacy Policy` (`./privacy.html`) · `Terms of Service` (`./terms.html`) · `Support: {{SUPPORT_EMAIL}}`
- Compliance notice:
  > Oak Drawer's use of information received from Google APIs will adhere to the Google API Services User Data Policy, including the Limited Use requirements.
- Affiliation disclaimer:
  > Oak Drawer is an independent utility and is not affiliated with, endorsed by, or sponsored by Google LLC.

---

## 5. Готовый English copy — Privacy Policy (`privacy.html`)

*(Проверено против всех 5 обязательных блоков `answer/13806988`, `answer/13463817` и `workspace-api-user-data-developer-policy` от `2026-09-10`. Не является общим шаблоном — конкретно отражает zero-backend архитектуру `Oak Drawer`.)*

- **`<title>`:** `Privacy Policy — Oak Drawer`
- **`<h1>`:** `Privacy Policy`
- **Metadata line:** `Effective date: {{EFFECTIVE_DATE}} · Last updated: {{EFFECTIVE_DATE}} · Website: {{SITE_BASE_URL}} · Contact: {{SUPPORT_EMAIL}}`

### 1. Overview
> Oak Drawer is a local-only backup and selective file transfer utility for Google Drive. This Privacy Policy explains what data Oak Drawer accesses when you connect your Google account, how that data is used, how it is protected, and how you can remove it.
>
> Oak Drawer is operated by the independent developer reachable at `{{SUPPORT_EMAIL}}`. This informational website (`{{SITE_BASE_URL}}`) does not require accounts, does not use advertising cookies, and does not collect personal analytics data.

### 2. Google User Data Accessed
> When you authorize Oak Drawer through Google OAuth 2.0, the utility requests only the Google Drive API scopes needed for the backup and transfer functions you invoke:
>
> - **Read-only Drive access (`https://www.googleapis.com/auth/drive.readonly`)** — primary mode: reads file contents, file names, folder hierarchy, timestamps, checksums, and basic file metadata from your Google Drive to create local offline backups.
> - **Write / full Drive access (`https://www.googleapis.com/auth/drive` or `https://www.googleapis.com/auth/drive.file`, when enabled)** — secondary mode: uploads or restores local files you explicitly select into your chosen Google Drive folder.
>
> Oak Drawer does not request access to Gmail, Google Calendar, Google Contacts, Google Photos, or any unrelated Google services.

### 3. How Google User Data Is Used
> Google user data accessed by Oak Drawer is used solely to perform the user-visible backup, verification, restore, and file transfer actions you explicitly initiate on your local device:
>
> - listing folders and comparing local and remote file metadata to determine what needs to be backed up;
> - downloading selected Drive files to a local directory on your device;
> - uploading or restoring local files to Google Drive when you explicitly run a write operation.
>
> We do not use Google user data for advertising, retargeting, user profiling, credit scoring, analytics, or any secondary purpose unrelated to the utility's core backup and sync functionality.

### 4. Google API Services User Data Policy & Limited Use Compliance
> **Oak Drawer's use of information received from Google APIs will adhere to the [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), including the [Limited Use requirements](https://developers.google.com/terms/api-services-user-data-policy#additional_requirements_for_specific_api_scopes).**
>
> Specifically:
>
> - **No AI / ML training:** Oak Drawer does **not** use Google Workspace or Google Drive API data (including raw, aggregated, anonymized, or derived data) to develop, improve, or train generalized, foundation, or non-personalized artificial intelligence or machine-learning models.
> - **No human access:** Because Oak Drawer has no developer-operated backend, the developer cannot view, read, or inspect your Google Drive files or tokens. Human access occurs only if you voluntarily attach specific diagnostic details (without your private files or tokens) when emailing `{{SUPPORT_EMAIL}}`.
> - **No third-party transfers or sales:** Google user data is never sold, rented, traded, or transferred to advertisers, data brokers, information resellers, or other third parties.

### 5. Data Sharing, Transfer, and Disclosure
> Oak Drawer does **not** operate any remote server, cloud relay, or third-party data processor that receives your Google Drive files, metadata, or OAuth tokens. All API communication happens directly between your local device and Google's API endpoints.
>
> We share no Google user data with third parties except if strictly required by applicable law (and even then, we do not possess copies of user files or tokens on our own infrastructure).

### 6. Data Protection Mechanisms
> Oak Drawer relies on the following security measures to protect Google user data and credentials:
>
> - **Encryption in transit:** All connections between your device and Google APIs use HTTPS / TLS.
> - **Local-only credential storage:** OAuth access and refresh tokens are saved strictly inside your local user configuration file on your own computer; they are never transmitted to developer servers. Users should protect their local device and disk encryption settings accordingly.
> - **Minimal scope principle:** The utility separates read-only backup workflows from explicit write/restore operations and never requests unrelated Google API scopes.
> - **Zero server-side attack surface:** Because no user files or tokens are stored on external servers, developer infrastructure cannot be breached to expose your Drive contents.
> - **Incident notice:** If a security vulnerability is discovered in Oak Drawer, affected users and Google's security contact will be notified promptly before public disclosure.

### 7. Data Retention and Deletion
> - **On developer servers:** **None (0 bytes).** Neither your Google Drive files nor your OAuth tokens are stored on any server operated by the developer.
> - **On your local device:** Downloaded backup files and OAuth tokens remain solely on your own computer for as long as you choose to keep them.
> - **How to revoke access and delete data immediately:**
>   1. Open your Google Account permissions page at `https://myaccount.google.com/permissions`, select **Oak Drawer**, and click **Remove access** to invalidate all issued OAuth tokens immediately.
>   2. Delete the local Oak Drawer configuration file (containing tokens) and any local backup folder you no longer want to keep.
>   3. Optional: emailing `{{SUPPORT_EMAIL}}` is not required for data deletion because no remote copy exists, though you may contact us to confirm or delete any support correspondence you previously sent.

### 8. Static Website & Hosting
> This documentation website is served as static files via GitHub Pages (`{{SITE_BASE_URL}}`). Standard web-server request logs (such as IP address and requested path) may be processed temporarily by GitHub as the static host in accordance with GitHub's Privacy Statement. No personal Google Drive data passes through this website.

### 9. Children's Privacy
> Oak Drawer is a general-purpose local file utility not directed at children under 13 (or the minimum age required in your jurisdiction). We do not knowingly collect personal data from children.

### 10. Changes to This Policy & Contact
> If we update this Privacy Policy, we will post the revised version at this URL (`{{SITE_BASE_URL}}privacy.html`) and update the effective date above. Material changes affecting how Google user data is accessed will require renewed user consent on the Google OAuth screen.
>
> For privacy questions, support, or security reports, contact: **`{{SUPPORT_EMAIL}}`**.

---

## 6. Готовый English copy — Terms of Service (`terms.html`)

- **`<title>`:** `Terms of Service — Oak Drawer`
- **`<h1>`:** `Terms of Service`
- **Metadata line:** `Effective date: {{EFFECTIVE_DATE}} · Last updated: {{EFFECTIVE_DATE}} · Contact: {{SUPPORT_EMAIL}}`

### 1. Acceptance of Terms
> By using Oak Drawer (the "Utility") or accessing this documentation website (`{{SITE_BASE_URL}}`), you agree to these Terms of Service and acknowledge our [Privacy Policy](./privacy.html). If you do not agree, do not use the Utility.

### 2. Description of the Utility
> Oak Drawer is a local-only backup and selective file transfer utility designed to run on your own device and connect directly to Google Drive APIs using your own Google Account via OAuth 2.0. This website provides documentation and legal notices only; it does not host user files or provide a hosted SaaS account.

### 3. Proper Use & Your Responsibilities
> - You may use Oak Drawer only with Google accounts and files you own or are expressly authorized to access.
> - You are responsible for keeping your local device, backup storage, and locally stored OAuth tokens secure, and for verifying the destination folder before running any write, upload, or restore operation.
> - You must comply with Google's Terms of Service and the Google Drive Terms of Service when accessing Google APIs.
> - You may not use Oak Drawer for unlawful purposes, unauthorized access, bulk abuse of Google APIs, or attempting to bypass Google storage quotas or security controls.

### 4. Privacy & Google API Data
> Oak Drawer's handling of Google user data is governed by our [Privacy Policy](./privacy.html) and adheres to the Google API Services User Data Policy, including its Limited Use requirements.

### 5. Disclaimer of Warranties
> Oak Drawer is provided **"as is"** and **"as available"**, without warranties of any kind, express or implied, including fitness for a particular purpose, uninterrupted operation, or error-free execution. Always verify critical backups before deleting original files.

### 6. Limitation of Liability
> To the maximum extent permitted by applicable law, the developer of Oak Drawer shall not be liable for any indirect, incidental, special, consequential, or punitive damages, or for any loss of data, files, or access arising from your use of (or inability to use) the Utility, local storage failures, revoked OAuth tokens, or changes to Google APIs.

### 7. Availability & Token Expiration
> Google may change APIs, quotas, or OAuth policies independently (for example, revoking unused OAuth tokens or inactive OAuth clients after 6 months of inactivity). You may revoke Oak Drawer's access at any time at `https://myaccount.google.com/permissions`.

### 8. Changes & Contact
> We may update these Terms from time to time by publishing a revised version at `{{SITE_BASE_URL}}terms.html` with an updated effective date. Questions about these Terms may be sent to **`{{SUPPORT_EMAIL}}`**.

---

## 7. Матрица трассировки: требование Google → где закрыто

| Требование Google (первоисточник) | Где закрыто в текстах |
| :--- | :--- |
| App Name совпадает на сайте и consent screen (`answer/13804963`) | Единое имя `Oak Drawer` во всех 3 страницах и метатегах |
| Объяснение назначения и зачем нужны данные Google (`answer/13807376`) | Homepage §1–§3 + FAQ |
| Видимая ссылка на Privacy Policy с точным совпадением URL (`answer/15549049`) | Header + Hero + Footer + Terms §1/§4 (`./privacy.html`) |
| Отдельный HTML URL, не PDF / `iframe`, не равен Homepage (`answer/13806988`) | Отдельный `/privacy.html` |
| 5 обязательных раскрытий: Accessed / Usage / Sharing / Protection / Retention (`answer/13806988`) | Privacy Policy §2, §3, §5, §6, §7 |
| Отдельный блок для данных Google APIs (`answer/13463817`) | Privacy Policy §4 + §2 |
| Точная формулировка Limited Use + ссылки (`answer/13463817`, `workspace-api-user-data-developer-policy`) | Privacy Policy §4 + Footer на Homepage |
| Явный запрет обучения обобщённых AI/ML моделей (`answer/13806988`) | Homepage §3 + Privacy Policy §4 |
| Разрешённая категория Drive Restricted scopes (`api-specific-auth`) | Позиционирование `Backup and sync` в Homepage §1–§3 и Privacy Policy §1–§3 |
| In-product / понятная инструкция по отзыву доступа | Homepage §4 + Privacy Policy §7 (`myaccount.google.com/permissions`) |
| Terms of Service (снимает неоднозначность `answer/15549049`) | Отдельный `/terms.html` |
| Отказ от принадлежности к Google (Brand Resource Center) | Footer на Homepage |
| Портативность при смене домена (план Б на CNAME) | Все внутренние ссылки относительные (`./`, `./privacy.html`, `./terms.html`) |
