# Полевой опыт: плагин `google-cloud-developer` и скилл `research`

Дата фиксации: `2026-12-24`  
Проект: `ds-67611` (`854979983038`)  
Назначение документа: полная техническая карта установленного плагина `google-cloud-developer`, результаты живых проверок всех его компонентов (включая «До и После» активации `developerknowledge.googleapis.com`), а также честный полевой разбор скилла `research` (`mattpocock/skills`).

---

## 1. Полная техническая карта плагина `google-cloud-developer`

- **Путь:** `C:\Users\f\.gemini\config\plugins\google-cloud-developer\`
- **Имя / версия:** `google-cloud-developer` (`Google Cloud Developer`) — `1.1.30-agy.d56e161c` (`plugin.json`), `1.1.30` (`gemini-extension.json`, `mcp_config.json`)
- **Автор / лицензия / источник:** Google LLC / Apache-2.0 / `https://github.com/google/skills` (`plugins/cloud/google-cloud-developer`)
- **Состав:** 23 файла в директории плагина + 4 файла MCP-схем (`C:\Users\f\.gemini\antigravity\mcp\google-cloud-developer_developer-knowledge\`).

### 1.1. MCP-конфиги и жёсткая граница взаимодействия

Все 4 конфигурационных файла плагина описывают **ровно один** удалённый MCP-сервер — **`developer-knowledge`** (`https://developerknowledge.googleapis.com/mcp`). Секретов, API-ключей или захардкоженных токенов в файлах нет (проверено полностью):

| Файл | URL / транспорт | Auth-механизм | Заголовки |
| :--- | :--- | :--- | :--- |
| `mcp.json` | `https://developerknowledge.googleapis.com/mcp` (`streamable-http`) | не указан | нет |
| `mcp_config.json` | `https://developerknowledge.googleapis.com/mcp` | `authProviderType: "google_credentials"` | `X-Goog-Api-Client: google-cloud-developer/1.1.30 agent-skills/1.0 (plugin:google-cloud-developer)` |
| `com.google.antigravity\mcp_config.json` | наследует `developer-knowledge` | `authProviderType: "google_credentials"` | нет |
| `gemini-extension.json` | `https://developerknowledge.googleapis.com/mcp` | `authProviderType: "google_credentials"` | `X-Goog-Api-Client: google-cloud-developer/1.1.30 agent-skills/1.0 (plugin:google-cloud-developer)` |

**Ключевая граница плагина:**
- **Есть ли в плагине MCP-сервер для управления Google Cloud?** **Нет.** Встроен только **read-only справочный MCP по документации** (`developer-knowledge`).
- **Расхождение с `skills/gcloud/references/mcp-usage.md`:** этот файл (189 строк) описывает отдельный удалённый **Cloud CLI Remote MCP server** (`https://cloudcli.googleapis.com/mcp`, `run_gcloud_command`, роль `roles/mcp.toolUser`), но он **не входит в плагин**, не настроен в Antigravity, а `cloudcli.googleapis.com` в `ds-67611` выключен.
- **Собственная авторизация в UI:** `list_plugin_accounts` возвращает `No installed plugins declare account sign-ins.` — плагин полностью полагается на локальные `google_credentials` (ADC / OAuth).
- **Реальное управление GCP:** происходит **исключительно через локальный `gcloud` CLI или прямые REST API** (в Windows-песочнице требует выхода из sandbox).

### 1.2. Три MCP-инструмента (`developer-knowledge`)

| Инструмент | Назначение | Ключевые особенности |
| :--- | :--- | :--- |
| `search_documents(query)` | Поиск чанков (`DocumentChunk`: `parent`, `id`, `content` в Markdown) | В описании схемы указано 22 домена (включая `docs.cloud.google.com`, `developers.google.com`, `knowledge.workspace.google.com` и др.) |
| `get_documents(names: string[])` | Получение полного Markdown (1–20 документов) по точным `parent` / `references` | Параметр — массив `names`, угадывать пути запрещено |
| `answer_query(query)` | Серверный RAG-синтез ответа (`answer_text` + `references`) | До 2000 символов, отдельная ограниченная квота; **в ходе теста показал критические галлюцинации (см. §2.3)** |

### 1.3. Все 5 встроенных скиллов и 2 always-on правила

| Компонент | Версия / тип | Суть | Полезность для `ds-67611` |
| :--- | :--- | :--- | :--- |
| `gcloud` | `v1.0.6` (skill) | Leaf-level проверка через `gcloud help <cmd>`, запрет web search для синтаксиса `gcloud`, `--limit`/`--filter`/`--format`, `--quiet` (для агента), явный `--project`, denylist (IAM, `services enable`, `billing *`, `delete`, установка компонентов) | **Высокая** при работе с CLI (реально ловит мёртвые API) |
| `google-cloud-recipe-auth` | `v1.0.5` (skill) | Decision tree по GCP IAM/ADC/SA impersonation/WIF/IAP/Identity Platform | **Средняя** (не покрывает Google Auth Platform / OAuth Consent Screen / Branding) |
| `google-cloud-recipe-onboarding` | `v1.0.3` (skill) | Пошаговый онбординг первого проекта, проверка `orgs`, создание проекта и линковка биллинга | Низкая (проект `ds-67611` уже создан и с биллингом) |
| `finding-google-skills` | `v1.4.0` (skill) | Динамическая загрузка скиллов из `https://raw.githubusercontent.com/google/skills/main/index.json` с fallback на GitHub Trees API и очисткой temp-папки | **Высокая** (качественный рабочий PowerShell-код), но по OAuth Branding каталог пуст |
| `retrieving-developer-knowledge` | `v1.0.3` (skill) | Протокол работы с `developer-knowledge` MCP + REST API v1 fallback (`searchDocumentChunks`, `batchGet`, `:answerQuery`) | **Высокая** при связке `searchDocumentChunks → batchGet` |
| `rules/google-cloud-discovery.md` | `always_on` (55 строк) | Роутинг-карта префиксов внешнего каталога `google/skills` | Справочная, низкий шум |
| `rules/remote-env-auth.md` | `always_on` (174 строки) | Инструкции для headless Linux-контейнеров, Starter Tier Express и деплоя Cloud Run с `--no-build` | **Лишний расход контекста** на локальной Windows-станции (пригодилась лишь проверка Starter Tier через effective tags) |

### 1.4. Живой разбор каталога `google/skills` (`index.json`)

Скилл `finding-google-skills` успешно скачал `index.json` (**258 379 байт**, **242 скилла**):

- **Категории (`entrypoint`):** `cloud` (**216**), `ads` (**17**), `developers` (**4**), `analytics` (**2**), `identity` (**2**), `platform-devices` (**1**).
- **Топ префиксов:** `google` (54), `gke` (46), `cloud` (23), `agent` (17), `bigquery` (13), `compute` (9), `secops` (7), `iam` (5).
- **Покрытие наших тем:**
  - **Google Auth Platform / OAuth Consent Screen / Branding / OAuth Verification:** **0 скиллов.**
  - **Search Console / Site Verification / Domain Verification:** **0 скиллов.**
  - **Firebase Hosting / Static Hosting (отдельный скилл):** **0 скиллов** (`firebase-basics` прямо запрещает использовать себя для хостинга; статика лишь упомянута в `google-cloud-storage-basics`, `google-cloud-storage-bucket-architect`, `google-cloud-global-frontend-configuration`).
  - **Identity (2 узких скилла):** `sign-in-with-google-web` (GIS / One Tap / FedCM) и `dpop-adoption` (RFC 9449 DPoP; исключает обычные OAuth 2.0 flows).
  - **IAM (5 скиллов):** `iam-helper-for-code-aware-access`, `iam-helper-for-policy-management`, `iam-helper-for-policy-simulator`, `iam-helper-for-privileged-access-management`, `iam-helper-for-troubleshooting`.
  - **IAP (1 узкий скилл):** `iap-agent-platform-troubleshooting` (не для веб-приложений).
  - **Cloud Run (2 скилла):** `cloud-run-basics`, `cloud-run-alert-configuration`.

---

## 2. Полевой опыт с `developer-knowledge`: «До и После» активации API

Изначально в `ds-67611` сервис `developerknowledge.googleapis.com` был выключен. В ходе сессии пользователь вручную активировал его в проекте, после чего были повторно протестированы все MCP-инструменты и REST API fallback.

### 2.1. Сравнительная таблица «До vs После»

| Поверхность / инструмент | ДО включения API | ПОСЛЕ включения API (до рестарта Antigravity) | ПОСЛЕ `set-quota-project` + полного рестарта Antigravity | Задержка / статус |
| :--- | :--- | :--- | :--- | :--- |
| **MCP `search_documents`** | `server name ... failed to load: sending "tools/call": Forbidden` | `calling "tools/call": sending "tools/call": Forbidden` | **Работает нативно** (`api-specific-auth`, `docs/api/auth` в Markdown) | `200 OK` |
| **MCP `get_documents`** | `Forbidden` | Падает до разбора аргументов | **Работает нативно** (полный документ `api-specific-auth`) | `200 OK` |
| **MCP `answer_query`** | `Forbidden` | `server name ... failed to load: sending "tools/call": Forbidden` | Не перезапускался (известный баг RAG — см. §2.3) | — |
| **MCP `list_resources`** | `Forbidden` | `server name ... failed to load: sending "tools/call": Forbidden` | Не перепроверялся после рестарта | — |
| **REST `documents:searchDocumentChunks`** (`X-Goog-User-Project: ds-67611`) | `403 SERVICE_DISABLED` (`projects/ds-67611`) | **200 OK** (22 вызова, чистые чанки Markdown) | — | `397–2180 ms` |
| **REST `documents:batchGet`** (`GET`, `X-Goog-User-Project: ds-67611`) | не дошло | **200 OK** (21 полный Markdown-документ, `updateTime` до `2026-12-03`) | — | `391–1785 ms` |
| **REST `:answerQuery`** (`X-Goog-User-Project: ds-67611`) | не дошло | **200 OK** (~61 KB JSON, `answer.answerText`, `citations`, `references`) | — | `4834–4960 ms` (**критические ошибки, см. §2.3**) |
| **REST с ADC-токеном БЕЗ `X-Goog-User-Project`** (симуляция MCP) | `403 SERVICE_DISABLED` | **`403 PERMISSION_DENIED / SERVICE_DISABLED` на `projects/764086051850`** | — | `311 ms` (первопричина сбоя MCP) |

### 2.2. Точная причина, почему MCP всё ещё возвращает `Forbidden`

Это **не** задержка пропагации:
1. В локальном ADC (`%APPDATA%\gcloud\application_default_credentials.json`, `type=authorized_user`, содержимое секретов не читалось) **поле `quota_project_id` пустое**.
2. Без заголовка `X-Goog-User-Project` (как ходит `authProviderType: "google_credentials"` в Antigravity) запросы уходят в дефолтный OAuth-проект gcloud SDK (`764086051850`), где `developerknowledge.googleapis.com` отключён:
   > `The developerknowledge.googleapis.com API requires a quota project, which is not set by default. reason: SERVICE_DISABLED, consumer: projects/764086051850`
3. MCP-клиент Antigravity **полностью проглатывает тело ошибки Google** и отдаёт голое `sending "tools/call": Forbidden`.

**Проверенный 3-шаговый рецепт запуска `developer-knowledge` MCP на локальной Windows:**
1. Включить `developerknowledge.googleapis.com` в GCP-проекте (`ds-67611`).
2. Прописать quota project в локальном ADC:
   ```powershell
   gcloud auth application-default set-quota-project ds-67611
   ```
3. **Полностью перезагрузить Antigravity** (рантайм кэширует старый ADC-профиль до перезапуска).

**Результат живой перепроверки (2026-12-24):**
- До рестарта Antigravity (даже после `quota_project_id=ds-67611` в `application_default_credentials.json`) MCP `search_documents` всё ещё возвращал `calling "tools/call": sending "tools/call": Forbidden`, а контрольный REST-вызов с токеном ADC **без** заголовка `X-Goog-User-Project` подтвердил, что сам Bearer-токен не содержит `quota_project_id` внутри себя (его обязан прочитать из JSON и передать клиентский рантайм).
- **После полного перезапуска Antigravity оба нативных MCP-вызова заработали:**
  - `search_documents(query="Google Drive API scopes restricted drive.readonly")` → **успех** (вернул полные Markdown-чанки `documents/developers.google.com/workspace/drive/api/guides/api-specific-auth` и `documents/developers.google.com/workspace/docs/api/auth`).
  - `get_documents(names=["documents/developers.google.com/workspace/drive/api/guides/api-specific-auth"])` → **успех** (вернул полный Markdown-документ).

### 2.3. Критический дефект `:answerQuery` (серверного RAG)

На вопрос *«Can Google Auth Platform OAuth consent screen branding, authorized domains, and OAuth verification be configured via gcloud CLI or REST API, or only in Google Cloud Console?»* `:answerQuery` вернул 15 чанков, из которых **10/15 — документация IAP** (`iap/docs/custom-oauth-configuration`, `iap/docs/programmatic-oauth-clients`, `iap/docs/allowed-domains`), и допустил **две критические фактические ошибки**:
1. Уверенно порекомендовал создавать OAuth brand через **`gcloud iap oauth-brands create`**, хотя API официально отключены **19 марта 2026 года**.
2. **Перепутал OAuth Consent Screen Authorized Domains с IAP Allowed Domains** (`gcloud iap settings set` / `PATCH iapSettings`).

Побочно: в REST v1 ответ упакован в `answer` (`answer.answerText`, `answer.citations[]`, `answer.references[]`), а часть `citations` содержит пустой `sources:[{}]`.  
**Практическое правило:** не полагаться слепо на `:answerQuery`; использовать связку **`searchDocumentChunks` → `batchGet` + проверку команд через `gcloud help`**.

### 2.4. Карта покрытия индекса Developer Knowledge (проверено live)

Агент 4 провёл 19 запросов `searchDocumentChunks` (170 чанков по `q1`–`q17`): `developers.google.com` (139), `docs.cloud.google.com` (14), `developer.android.com` (7), **`knowledge.workspace.google.com` (5)**, `docs.apigee.com` (4), `cloud.google.com` (1).

| Категория / домен | В индексе DK? | Подтверждение / примечание |
| :--- | :--- | :--- |
| `developers.google.com` (OAuth 2.0, Production Readiness, Policies, Workspace) | **Да (отлично)** | Свежие Markdown-страницы (`updateTime` до `2026-12-03`), включая `workspace-api-user-data-developer-policy` (`2026-09-10`) |
| `docs.cloud.google.com` (базовые сервисы: IAP, IAM, Cloud Run, Storage) | **Да** | Проверено запросами и `batchGet` |
| `knowledge.workspace.google.com` | **Да (но не указан в `supported-domains.md`!)** | Рассинхрон внутри плагина: `supported-domains.md` перечисляет 19 доменов (включая `ai.google.dev`), а схема `search_documents.json` — 22 (плюс `source.android.com`, `genkit.dev`, `aistudio.google.com`, `pay.google.com`, `knowledge.workspace.google.com`, без `ai.google.dev`) |
| **`support.google.com` (`/cloud/answer/*`, `/webmasters/answer/*`)** | **Нет (0 документов!)** | Проверено 3 способами: фильтр `data_source = "support.google.com"` → `0` результатов; прямые `GET` на `answer/10311615` и `answer/13463073` → **`404 Not Found`**. А именно там лежит ~70% требований к сайту, логотипу, Privacy Policy, Search Console, Personal mode и CASA FAQ! |
| **`docs.cloud.google.com/auth-platform/*`** | **Нет (0 документов!)** | Поиск `"Google Auth Platform"` по `docs.cloud.google.com` дал 0 URL с `/auth-platform/`; прямой `GET documents/docs.cloud.google.com/auth-platform/docs/overview` → **`404 Not Found`**. Проверка самой страницы `https://docs.cloud.google.com/auth-platform/docs/overview` в открытом вебе (`HEAD`) **тоже вернула `404 Not Found`** — значит, это не проблема прав `ds-67611`, а реальное отсутствие раздела: вся справка новой консоли живёт на `support.google.com/cloud/answer/*`! |
| `about.google`, `developers.googleblog.com`, `publicsuffix.org`, `github.com/google/guava/wiki`, `docs.github.com`, `appdefensealliance.org` | **Нет** | Внешние / не-Google / блог-источники |

---

## 3. Полевой опыт с `gcloud`, `finding-google-skills` и Windows PowerShell 5.1

### 3.1. Что реально хорошо сработало

1. **Leaf-level `gcloud help`** мгновенно поймал закрытие `iap oauth-brands` (19 января / 19 марта 2026) и ограниченный список scopes в `iam oauth-clients` — защитил от рекомендаций мёртвых API.
2. **Запрет автономной установки компонентов + `gcloud components list --only-local-state`**: в связке с обнаруженным `core.disable_prompts = True` это предотвратило скрытую автоустановку `alpha` при вызове `gcloud alpha ...`.
3. **Data reduction (`--format="json(...)"`, `--limit`)** подтвердил ценность: `gcloud config configurations list --format=json` без проекции выдал **11 790 байт** (сотни `null`-полей), а `gcloud help config list` — **71 961 байт**.
4. **`finding-google-skills` качественно адаптирован под Windows PowerShell 5.1**: оба шага (поиск + скачивание 6 файлов `sign-in-with-google-web` по массиву `files` из `index.json`, без fallback на GitHub Trees API) сработали с первого раза, temp-папка чисто удалена в `finally`.
5. **REST API fallback в `retrieving-developer-knowledge`** вскрыл точную причину `SERVICE_DISABLED` там, где MCP скрыл всё за немым `Forbidden`.

### 3.2. Реальные трения, нестыковки и баги плагина

1. **Bash-ориентированность 4 из 5 скиллов и конфликт `attribution.md` в PowerShell 5.1:**
   - `CLOUDSDK_METRICS_REQUEST_ATTRIBUTION="..." gcloud ...` в PowerShell 5.1 — синтаксическая ошибка.
   - Обход `$env:CLOUDSDK_METRICS_REQUEST_ATTRIBUTION='...'; gcloud ...` использует `;`, что нарушает собственное правило `gcloud/SKILL.md` («No command chaining or sequencing») и ломает prefix-matching автоодобрения.
   - Мелкий рассинхрон: в `SKILL.md` тег без `; plugin:google-cloud-developer`, в `references/attribution.md` — с ним.
   - `retrieving-developer-knowledge` даёт примеры REST только в bash `curl` с `$(...)`; `google-cloud-recipe-onboarding` использует `which gcloud`.
   - Примечание: `attribution.md` явно поддерживает **User Opt-Out** от тегов атрибуции — на Windows это упрощает команды `gcloud`.
2. **Устаревающий совет `--filter :` в `gcloud/SKILL.md`:** скилл прямо велит *«Prioritize `:` for pattern matching»*, но живой `gcloud` SDK `596.0.1` уже печатает warning об изменении поведения оператора `:` (и дал ложные подстроковые совпадения вроде `bigquerystorage.googleapis.com` и `devicerun.googleapis.com`). Для точных имён надёжнее `=`.
3. **Слишком широкий denylist `gcloud billing *`:** блокирует целиком группу, включая безопасный read-only `gcloud billing projects describe`.
4. **Конфликты с Windows-песочницей Antigravity:**
   - `gcloud` в `%LOCALAPPDATA%` недоступен из sandbox (`Access is denied`), включая локальный `gcloud help`.
   - Коварная ловушка: `Test-Path $env:APPDATA\gcloud\application_default_credentials.json` в песочнице вернул `False` (+ `PermissionDenied` в stderr), что легко принять за отсутствие ADC.
   - Шум `Access is denied` на профиле PowerShell в OneDrive и блокировка сети (`raw.githubusercontent.com`, `discovery.googleapis.com`) в sandbox.
5. **Мелочи PowerShell 5.1 при REST-вызовах:** `@($r.results)` при пустом `$null` даёт `Count = 1`; многострочный `python -c` ломает экранирование (пришлось выносить парсер в файл); статьи `support.google.com` весят ~1.65 MB каждая и грузятся по 4–17 с.
6. **Неожиданность живого GCP API:** `gcloud domains list-user-verified` внезапно требует включённого `run.googleapis.com`, хотя в `gcloud help` об этом не сказано; а `services api-keys list`, `iam service-accounts list` и `iam oauth-clients list` вернули `[]` с exit code `0`, даже без явного включения соответствующих API.

---

## 4. Честный вердикт по скиллу `research` (`mattpocock/skills`) vs ожидание Gemini Deep Research

Файл `C:\Users\f\.gemini\config\skills\research\SKILL.md` содержит **всего 12 строк** (4 строки frontmatter + 3 пункта: запустить background-агента с чистым контекстом → исследовать по первоисточникам → записать один Markdown-файл с цитированием в репо).

- **Сравнение с ожиданием «как Deep Research в gemini.google.com»:** сам по себе скилл `research` **не является аналогом Deep Research**. В нём отсутствуют декомпозиция подтем, протокол проверки противоречий между первоисточниками, правило явно маркировать «молчание документации», защита от AI-саммари `search_web` и шаблон структуры отчёта.
- **Опасность `search_web` на технических требованиях:** даже с параметром `domain` инструмент `search_web` подмешивает вторичные сайты (`stackoverflow.com`, `medium.com`, `gdpr.direct`, `nylas.com`, `deepstrike` и др.) и прячет URL за `vertexaisearch.cloud.google.com/grounding-api-redirect/...`. В прогоне Агента 4 `search_web` **допустил фактическую ошибку**, назвав `drive.readonly` «Sensitive» (со ссылкой на StackOverflow), тогда как первоисточники Google однозначно классифицируют его как **Restricted**.
- **Что реально дало качество уровня Deep Research:** ~15% дал сам скилл (изоляция контекста в subagent + установка на первоисточники), а ~85% — жёсткое ТЗ и инженерная дисциплина: прямой парсинг **42 официальных страниц** (Агент 3) + **19 полных Markdown-документов из DK REST и 16 страниц Help Center + `CASA Specification v2.1.1`** (Агент 4) с явной сверкой противоречий (например, `answer/13804266` vs `brand-verification`).
- **Прямой конфликт двух скиллов:** `research` требует *«Spin up a background agent»*, а `retrieving-developer-knowledge` прямо запрещает делегировать single lookup субагентам. Для объёмного исследования изоляция в subagent оказалась правильным выбором — в основной контекст не попали сотни КБ Markdown и десятки МБ HTML.
