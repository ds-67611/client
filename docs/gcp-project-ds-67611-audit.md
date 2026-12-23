# Read-only аудит проекта Google Cloud `ds-67611` (`854979983038`)

Дата проверки: `2026-12-23` / `2026-12-24`  
Режим: **строго read-only** (агенты не выполняли никаких мутаций, включений API, установок компонентов или правок конфига; единственное изменение состояния за время сессии — **ручная активация `developerknowledge.googleapis.com` пользователем**). Токены, ключи и содержимое учётных файлов не читались и не логировались.

---

## 1. Локальный CLI и аутентификация

- **Версия SDK:** `Google Cloud SDK 596.0.1`
- **Установленные компоненты (`gcloud components list --only-local-state`):** `core` (`2026.12.17`), `bq` (`2.1.43`), `gsutil` (`5.39`), `gcloud-crc32c` (`1.0.1`). Компоненты **`alpha` и `beta` не установлены**.
- **Активный аккаунт (`gcloud auth list`):** `devidscotti67611@gmail.com` (`ACTIVE`, единственный аккаунт).
- **Конфигурация (`default`, активна):**
  - `core.account = "devidscotti67611@gmail.com"`
  - `core.project = "ds-67611"`
  - `core.disable_prompts = "True"`
  - `core.disable_usage_reporting = "True"`
  - `accessibility.screen_reader = "False"`
- **Application Default Credentials (ADC):** файл `C:\Users\f\AppData\Roaming\gcloud\application_default_credentials.json` существует (`382` байт, `LastWriteTime = 12/24/2026 2:35:20 AM` на старте аудита, `type = "authorized_user"`). Изначально поле `quota_project_id` было пустым; в ходе сессии пользователь обновил его через `gcloud auth application-default set-quota-project ds-67611` (`quota_project_id=ds-67611`) и **полностью перезагрузил Antigravity**, после чего `developer-knowledge` MCP (`search_documents` и `get_documents`) **заработал нативно** (подробнее в [plugin-and-skills-experience.md](plugin-and-skills-experience.md)).
- **Переменные окружения (`CLOUDSDK_*`, `GOOGLE_APPLICATION_CREDENTIALS`, `DEVELOPERKNOWLEDGE_API_KEY`, `GOOGLE_API_KEY`):** все не заданы (`unset`).

---

## 2. Метаданные проекта, организация, тир и биллинг

- **`projectId` / `name`:** `ds-67611`
- **`projectNumber`:** `854979983038`
- **`lifecycleState`:** `ACTIVE`
- **`createTime`:** `2026-12-23T20:29:48.763Z`
- **`parent` (Workspace Organization / Folder):** отсутствует — **личный Gmail-проект** (поэтому User Type `Internal` недоступен, а также невозможен Google Workspace admin `Trusted` override).
- **Effective tags (`gcloud resource-manager tags bindings list --parent=//cloudresourcemanager.googleapis.com/projects/ds-67611 --effective`):** `[]`. Тег `google/system:managedBy/GCP-SaaS` отсутствует → **стандартный GCP-проект**, не Starter Tier.
- **Биллинг (`gcloud billing projects describe ds-67611`):** `billingEnabled: true`, `billingAccountName: billingAccounts/01F44E-4D4902-576562`.
- **IAM-политика (`gcloud projects get-iam-policy ds-67611`):** `version: 1`, `etag: BwZjUvPQiFI=`, единственная привязка `roles/owner` → `user:devidscotti67611@gmail.com`.
- **Сервисные аккаунты (`gcloud iam service-accounts list`):** `[]` (0 шт.).

---

## 3. Включённые и целевые API

На старте аудита в проекте было **23** стандартных API нового проекта; после ручной активации пользователем добавился 24-й — **`developerknowledge.googleapis.com`**:

| Service Name | Title |
| :--- | :--- |
| `analyticshub.googleapis.com` | Analytics Hub API |
| `apptopology.googleapis.com` | App Topology API |
| `bigquery.googleapis.com` | BigQuery API |
| `bigqueryconnection.googleapis.com` | BigQuery Connection API |
| `bigquerydatapolicy.googleapis.com` | BigQuery Data Policy API |
| `bigquerydatatransfer.googleapis.com` | BigQuery Data Transfer API |
| `bigquerymigration.googleapis.com` | BigQuery Migration API |
| `bigqueryreservation.googleapis.com` | BigQuery Reservation API |
| `bigquerystorage.googleapis.com` | BigQuery Storage API |
| `cloudapis.googleapis.com` | Google Cloud APIs |
| `cloudtrace.googleapis.com` | Cloud Trace API |
| `dataform.googleapis.com` | Dataform API |
| `dataplex.googleapis.com` | Cloud Dataplex API |
| `datastore.googleapis.com` | Cloud Datastore API |
| `developerknowledge.googleapis.com` | Developer Knowledge API *(включён пользователем в ходе сессии)* |
| `logging.googleapis.com` | Cloud Logging API |
| `monitoring.googleapis.com` | Cloud Monitoring API |
| `servicemanagement.googleapis.com` | Service Management API |
| `serviceusage.googleapis.com` | Service Usage API |
| `sql-component.googleapis.com` | Cloud SQL |
| `storage-api.googleapis.com` | Google Cloud Storage JSON API |
| `storage-component.googleapis.com` | Cloud Storage |
| `storage.googleapis.com` | Cloud Storage API |
| `telemetry.googleapis.com` | Telemetry API |

### Статус ключевых целевых API

| API | Статус | Примечание |
| :--- | :--- | :--- |
| `storage.googleapis.com` | **ENABLED** | Включён по умолчанию |
| `developerknowledge.googleapis.com` | **ENABLED** | Включён пользователем во время сессии; REST работает (`200 OK`) |
| `iap.googleapis.com` | **DISABLED** | Cloud IAP API (а OAuth Admin APIs внутри него отключены 19.03.2026) |
| `identitytoolkit.googleapis.com` | **DISABLED** | Identity Platform / CIAM для логина в собственное веб-приложение |
| `siteverification.googleapis.com` | **DISABLED** | Site Verification API (подтверждение доменов) |
| `searchconsole.googleapis.com` | **DISABLED** | Google Search Console API |
| `run.googleapis.com` | **DISABLED** | Cloud Run Admin API (неожиданно требуется для `gcloud domains list-user-verified`) |
| `appengine.googleapis.com` | **DISABLED** | App Engine Admin API |
| `drive.googleapis.com` | **DISABLED** | Google Drive API |
| `cloudcli.googleapis.com` | **DISABLED** | Remote Cloud CLI MCP (не используется плагином) |
| `clientauthconfig.googleapis.com` | **PRIVATE / 403** | Нет в `--available` и публичном Discovery; `$discovery/rest` возвращает `403 Forbidden` |

---

## 4. Состояние ресурсов и OAuth / Brand

Проект **полностью чистый** с точки зрения облачных ресурсов:

- **API Keys (`gcloud services api-keys list`):** `[]` (0 шт., exit `0`).
- **IAM OAuth Clients (`gcloud iam oauth-clients list --location=global`):** `[]` (0 шт., exit `0`; это сущность для Workforce Identity Federation, не consumer OAuth!).
- **Cloud Storage Buckets (`gcloud storage buckets list`):** `[]` (0 шт., exit `0`).
- **App Engine (`gcloud app describe`):** не создано (`does not contain an App Engine application`, exit `1`).
- **IAP OAuth Brands (`gcloud iap oauth-brands list`):** exit `1` — `SERVICE_DISABLED` (`iap.googleapis.com`) + предупреждение о полном закрытии API 19 января / 19 марта 2026.
- **User-verified domains (`gcloud domains list-user-verified`):** exit `1` — неожиданная зависимость `SERVICE_DISABLED` для **`run.googleapis.com`**.
- **Google Auth Platform (из скриншота пользователя в Console UI):** раздел **Verification Center** уже открыт, на нём две блокирующие карточки — `Branding status` (*"Your branding is not being shown to users. Resolve the issues in the branding page and verify again."*) и `Data access status` (*"Your app's data access is not verified. Verification is required because your app requests sensitive or restricted scopes. You need to verify and publish your branding before you can request for verification."*), кнопка `Prepare for verification` отключена.

---

## 5. Граница: API/CLI vs Google Cloud Console для Google Auth Platform

Проверено по `gcloud help` (все группы GA), публичному Discovery API (`https://discovery.googleapis.com/discovery/v1/apis?preferred=true`) и прямым запросам `$discovery/rest`:

| Область | Доступно через API / CLI? | Подтверждённый факт |
| :--- | :--- | :--- |
| **Google Auth Platform → Branding** (External OAuth Consent Screen: имя, логотип, homepage, privacy policy, ToS, authorized domains, App Verification, Test Users, Audience, Data Access) | **НЕТ — строго Console-only** | Публичных REST API или команд `gcloud` нет. Внутренний `clientauthconfig.googleapis.com` закрыт (`HTTP 403` на `v1` и `v1beta`, отсутствует в `--available`). |
| **`iap.googleapis.com/v1` (`projects.brands`, `gcloud iap oauth-brands`)** | **Закрыт (Turned down)** | С **19 января 2026** закрыт для новых проектов; с **19 марта 2026** окончательно выключен. Даже ранее имел лишь 4 поля (`name`, `applicationTitle`, `supportEmail`, `orgInternalOnly`), только `create/get/list` без `patch/update`, работал только для `internal only` Workspace-брендов. |
| **`iam.googleapis.com/v1` (`gcloud iam oauth-clients`)** | **Другая сущность** | Только для Workforce Identity Federation (`cloud-platform`, `openid`, `email`, `groups`). Не управляет consumer OAuth-клиентами и не содержит Branding. |
| **`oauth2/v2`** | **Только runtime** | `oauth2.googleapis.com/$discovery/rest?version=v2` → `404`; канонический документ содержит только `tokeninfo` и `userinfo`. |
| **`siteverification.googleapis.com/v1`** | **Да (после включения)** | Публичный Discovery `webResource` существует (сейчас `DISABLED`); привязка верифицированного домена к Authorized Domains всё равно делается в Console. |
| **API Keys (`gcloud services api-keys`)** | **Да** | Полный CRUD через CLI и API. |
| **Identity Platform (`identitytoolkit.googleapis.com`)** | **Да (другая задача)** | CIAM для логина в собственное веб-приложение; не заменяет Google Auth Platform OAuth Consent Screen. |

---

## 6. Ключевой журнал команд (исторические вызовы агента 2, read-only)

> *Ниже зафиксированы команды, выполненные самим субагентом в headless-терминале (поэтому содержат `--quiet` согласно требованиям скилла `gcloud`). Для ручного запуска пользователем флаг `--quiet` опускается.*

| # | Команда (сокращённо) | Режим | Exit / длительность | Результат |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `gcloud --version` | Sandbox | `1` | `Access is denied` |
| 2 | `Test-Path $env:APPDATA\gcloud\application_default_credentials.json` | Sandbox | `0` (с ошибкой) | Ложный `False` (`Access is denied` в stderr) |
| 3 | `gcloud --version` | Вне sandbox | `0` (`14s`) | `Google Cloud SDK 596.0.1` |
| 4 | `gcloud help <leaf>` (18+ команд) | Вне sandbox | `0` | Поймано закрытие `iap oauth-brands` и назначение `iam oauth-clients` |
| 5 | `gcloud auth list --format=json --quiet` | Вне sandbox | `0` | `devidscotti67611@gmail.com` (`ACTIVE`) |
| 6 | `gcloud config list --format=json --quiet` | Вне sandbox | `0` | `core.project=ds-67611`, `disable_prompts=True` |
| 7 | `gcloud projects describe ds-67611 --format=json --quiet` | Вне sandbox | `0` | `854979983038`, `ACTIVE`, создан `2026-12-23T20:29:48.763Z`, без `parent` |
| 8 | `gcloud resource-manager tags bindings list ... --effective` | Вне sandbox | `0` | `[]` (не Starter Tier) |
| 9 | `gcloud billing projects describe ds-67611 --format=json --quiet` | Вне sandbox | `0` (`40s`) | `billingEnabled: true` |
| 10 | `gcloud projects get-iam-policy ds-67611 --format=json --quiet` | Вне sandbox | `0` | `roles/owner` → `user:devidscotti67611@gmail.com` |
| 11 | `gcloud services list --enabled --project=ds-67611 ...` | Вне sandbox | `0` | 23 API (позже + `developerknowledge.googleapis.com` = 24) |
| 12 | `gcloud components list --only-local-state ...` | Вне sandbox | `0` | Нет `alpha`/`beta` (поэтому `gcloud alpha iap --help` намеренно не запускался) |
| 13 | `gcloud iap oauth-brands list --project=ds-67611 ...` | Вне sandbox | `1` | Deprecation/shutdown warning + `SERVICE_DISABLED` (`iap.googleapis.com`) |
| 14 | `gcloud services list --available --project=ds-67611 --filter=...` | Вне sandbox | `0` (`74s`) | Предупреждение про оператор `:`; отсутствие `clientauthconfig` |
| 15 | `gcloud domains list-user-verified --project=ds-67611 ...` | Вне sandbox | `1` | `SERVICE_DISABLED` (`run.googleapis.com`) |
| 16 | `gcloud services api-keys list` / `iam service-accounts list` / `iam oauth-clients list` / `storage buckets list` | Вне sandbox | `0` | Все вернули `[]` |
| 17 | `gcloud app describe --project=ds-67611 --quiet` | Вне sandbox | `1` | App Engine app отсутствует |
| 18 | `Invoke-RestMethod` к `discovery.googleapis.com` + 7 `$discovery/rest` | Вне sandbox | `0` | Подтверждены закрытый `clientauthconfig` (`403`) и схемы `iap/v1`, `iam/v1`, `oauth2/v2` |
