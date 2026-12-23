# Google Auth Platform → Data Access и Verification Center

Дата исследования: `2026-12-23`  
Проект: `ds-67611` (`854979983038`)  
Источники: **19 полных Markdown-документов** из Developer Knowledge REST API (`updateTime` до `2026-12-03`), **16 официальных страниц** `support.google.com/cloud/answer/*` и спецификация **`CASA Specification v2.1.1 (2026-06-03)`**.

*(Подтверждённая пользователем 2026-12-24 целевая область `ds-67611`: **Google Drive API (`drive.googleapis.com`)** — в первую очередь чтение, во вторую запись. Ниже приведена актуальная на 2026 г. классификация Drive API scopes.)*

---

## 1. Почему заблокирована кнопка `Prepare for verification` (разбор скриншота)

На скриншоте пользователя в `Google Auth Platform → Verification Center` для `ds-67611` видны две карточки:
- **`Branding status`:** *"Your branding is not being shown to users. Resolve the issues in the branding page and verify again."*
- **`Data access status`:** *"Your app's data access is not verified. Verification is required because your app requests sensitive or restricted scopes. You need to verify and publish your branding before you can request for verification."*

Обязательная цепочка зависимостей (`answer/15549049`, `sensitive-scope-verification`, `restricted-scope-verification`):

1. **`Overview` / `Audience`** (`answer/15544987`, `answer/15549945`): задаётся User Type (`Personal` — только на *новом* проекте; `Internal` — только Workspace; `External` → `Testing` или `In production`). В режимах `Personal`, `Internal` и `Testing` верификация не требуется.
2. **`Data Access`** (`answer/15549135`): объявляются scopes включённых API; наличие хотя бы одного `Sensitive` или `Restricted` scope у `External` + `In production` проекта запускает обязательную проверку `Data access status`.
3. **`Branding`** (`answer/15549049`, `brand-verification`): правки сохраняются в `Draft Branding` → нажимается `Verify Branding` (авто: минуты; ручное ревью: **2–3 рабочих дня**) → после `Ready to publish` необходимо нажать **`Publish branding` в течение 7 дней**, иначе статус сбросится в `Need to re-verify`.
4. **`Verification Center`**: запрос `Data access (scopes)` verification разблокируется **только после** статуса `Published branding`.

Ориентировочные сроки ([answer/13463817](https://support.google.com/cloud/answer/13463817?hl=en)):
- **Brand Verification:** минуты (авто) / **2–3 рабочих дня** (ручное ревью).
- **Sensitive Scope Verification:** **~10 рабочих дней** (*"up to 10 days"*).
- **Restricted Scope Verification:** **~6 недель** (может занять несколько месяцев с учётом CASA).

---

## 2. Классификация Scopes (2026) — на примере Google Drive API

Определения ([api-specific-auth](https://developers.google.com/workspace/drive/api/guides/api-specific-auth), [answer/15549135](https://support.google.com/cloud/answer/15549135?hl=en), [answer/13463073](https://support.google.com/cloud/answer/13463073?hl=en)):
- **Non-sensitive:** узкий / per-file доступ; Data Access verification не требуется (Brand Verification нужна только для показа App Name / Logo в `External` + `In production`).
- **Sensitive:** конкретные приватные данные пользователя → Brand Verification + Scope Justification + YouTube Demo Video (+ Limited Use для Workspace scopes).
- **Restricted:** широкий доступ к высокочувствительным данным → всё вышеперечисленное + Permitted Application Type + строгий Limited Use + возможный ежегодный **CASA** Security Assessment.

| Scope URI (`https://www.googleapis.com/auth/...`) | Тир (2026) | Описание / примечание |
| :--- | :--- | :--- |
| `drive.appdata` | **Non-sensitive** | Скрытая папка конфигурации приложения (`appDataFolder`). |
| `drive.appfolder` | **Non-sensitive** | Указан в `api-specific-auth` в одной строке с `drive.appdata`. |
| `drive.install` | **Non-sensitive** | Отображение приложения в меню «Open with» / «New». |
| `drive.file` | **Non-sensitive** | Доступ только к файлам, созданным самим `client_id` или явно выбранным пользователем через Google Picker. |
| `drive.apps.readonly` | **Sensitive** | Просмотр приложений, авторизованных в Drive *(часто путают с non-sensitive)*. |
| `drive` | **Restricted** | Полный доступ (чтение, изменение, создание, удаление всех файлов Drive). |
| `drive.readonly` | **Restricted** | Просмотр и скачивание всех файлов Drive *(в сети ошибочно встречается как «Sensitive» — по первоисточникам Google это **Restricted**!)*. |
| `drive.activity` / `drive.activity.readonly` | **Restricted** | Просмотр / добавление записей активности файлов. |
| `drive.meet.readonly` | **Restricted** | Файлы Drive, созданные/изменённые Google Meet. |
| `drive.metadata` / `drive.metadata.readonly` | **Restricted** | Метаданные файлов Drive. |
| `drive.scripts` | **Restricted** | Изменение поведения Google Apps Script. |

**Пробелы в официальных таблицах:** `drive.photos.readonly` (есть в `oauth2/scopes`) и scopes Drive Labels API (`drive.labels*`) отсутствуют в `api-specific-auth` и `answer/13464325`; их фактический тир консоль определяет автоматически при добавлении в `Data Access` ([answer/13463073](https://support.google.com/cloud/answer/13463073?hl=en)).

**Разрешённые типы приложений для Drive Restricted scopes** (`api-specific-auth`): (1) **Backup and sync** (локальная синхронизация / автобэкап файлов пользователя из Drive), (2) **Productivity and education**, (3) **Reporting and security**. Запрещено (без письменного согласия Google): бэкап данных проекта разработчика в Drive (обратное направление), криптомайнинг, неавторизованное распространение контента, замена CDN, обход лимитов шардингом/мультиаккаунтингом, спам.

---

## 3. Требования Data Access Verification

### 3.1. Scope Justifications
Подробное объяснение, какие функции требуют каждый scope и почему более узкий scope не подходит (нельзя запрашивать «на вырост» — *future proofing*). Для Restricted — выбор разрешённого типа приложения; можно приложить до 3 ссылок на документацию фич (`sensitive-scope-verification`, `restricted-scope-verification`, `answer/13464321`).

### 3.2. YouTube Demo Video (`answer/13804565`, `sensitive-scope-verification`, `restricted-scope-verification`)
- Загрузка на YouTube с доступом **`Unlisted`** (в переписке по email допустима альтернативная ссылка, например Google Drive).
- **Язык: английский** (в т. ч. переключить язык в левом нижнем углу экрана OAuth consent screen на `English`).
- Показать полный end-to-end flow: вход, экран согласия с точным **App Name** и точным списком scopes.
- **Адресная строка браузера** должна быть видна и содержать **OAuth `client_id`**.
- Если в проекте **несколько `client_id`**, показать доступ к данным для **каждого** (неготовые лишние клиенты Google советует удалить заранее).
- Продемонстрировать работу **каждого** запрошенного sensitive/restricted scope; при обучении персонализированных AI-моделей — поток явного согласия пользователя.
- *Молчание доков:* явного правила про «блюр PII на видео» в просмотренных официальных текстах нет (хотя по соображениям безопасности личные данные лучше скрывать).

### 3.3. User Data Policy и Limited Use (2 документа!)
1. Общий: `developers.google.com/terms/api-services-user-data-policy` (`Last updated Feb 15, 2024`).
2. Профильный: **`developers.google.com/workspace/workspace-api-user-data-developer-policy`** (`updateTime = 2026-09-10`) — **новее и строже**:
   - Распространяет Limited Use **и на `Sensitive`, и на `Restricted` Workspace scopes** (в старом FAQ `answer/13463817` ещё осталась фраза только про restricted).
   - Разрешены только пользовательские функции, **видимые и явные в UI**.
   - Запрещены: передача третьим лицам (кроме видимых функций с согласия, безопасности, закона, M&A с явным согласием); чтение человеком (кроме явного согласия на конкретные файлы, безопасности, закона, агрегированных внутренних операций); реклама, data brokers, кредитный скоринг.
   - **AI/ML:** запрещено создавать/обучать/улучшать обобщённые / foundation / frontier / domain fine-tuned модели на данных Workspace APIs (кроме персонализированной модели конкретного пользователя/организации без смешивания данных).
   - **Безопасность:** шифрование at rest (включая OAuth access/refresh токены и портативные носители), TLS/HTTPS, защита от **prompt injection** (для AI/MCP), уведомление `security@google.com` об инцидентах до публичных заявлений.

### 3.4. CASA (Cloud Application Security Assessment — `CASA Specification v2.1.1` от `2026-06-03`)
Портал переехал с `appdefensealliance.dev/casa` на `https://www.appdefensealliance.org/standards/casa`.

- **Переименование уровней:** старый FAQ (`answer/13463817`) пишет **Tier 2 / Tier 3** (*LOA*); актуальные `answer/13465431`, `answer/13463816` и `CASA v2.1.1` используют **Assurance Levels AL1 / AL2** (*Letter of Validation — LOV*):
  - **AL1 (бывш. Tier 2) — Verified Self Assessment:** разработчик сдаёт результаты сканов/свидетельства по OWASP ASVS, авторизованная лаборатория ADA проверяет доказательства.
  - **AL2 (бывш. Tier 3) — Lab Assessment:** лаборатория ISO/IEC 17025 напрямую тестирует приложение (включая cloud deployment review); попав в AL2, приложение остаётся в AL2 ежегодно.
- **Порог и стоимость:** уровень задаёт сам Google (по риску данных, числу пользователей по типам данных и внутренним сигналам риска). **Фиксированного порога «до N пользователей CASA не нужен» в доках нет.** Google плату не берёт; расценки определяют лаборатории ADA (публичных прайс-листов нет).
- **Исключение для чисто локальных / desktop / CLI клиентов — неоднозначность:** `api-specific-auth` и `restricted-scope-verification` привязывают CASA к доступу/хранению данных *"from or through a third-party server"*, но более свежие `workspace-api-user-data-developer-policy` и `answer/13465431` описывают требование без отдельного исключения для desktop-приложений. Окончательное решение принимает Google Trust & Safety.
- **Ежегодная ресертификация:** каждые **12 месяцев** от даты вступления LOV — полная повторная проверка. (По добавлению нового scope к уже сертифицированному приложению в доках есть противоречие: `answer/13464018` vs `restricted-scope-verification` / `answer/13463817`.)

---

## 4. Сравнение 5 архитектурных вариантов (escape hatches)

| Критерий | 1. **`Personal mode`** (новинка 2026) | 2. Минимизация до Non-sensitive (`drive.file` / `drive.appdata`) | 3. `External` + **`Testing`** | 4. `External` + **`In production` (Unverified)** | 5. Полная верификация (Restricted + возможный CASA) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Data Access verification | **Нет** (ни Brand, ни Data Access!) | **Нет** (Brand только для имени/лого) | **Нет** | Не пройдена (`Unverified`) | **Да** (Brand + Restricted + возможный CASA) |
| Экран предупреждения | **Нет** | Нет (с verified brand; иначе только домен) | Tester warning screen | Жёсткий **Unverified app (Danger UI)** | Нет |
| Лимит пользователей | **1 аккаунт** (только создатель; другим — `client_user_mismatch`) | Без лимита | **100 test users** | **Пожизненный cap 100 новых пользователей** (не сбрасывается) | Без 100-user cap |
| Срок жизни `refresh_token` | **Нет 7-дневного истечения!** (`answer/15549945`) | Долгий (общие правила) | **Истекает через 7 дней!** *(кроме `openid`/`email`/`profile`)* | **В `oauth2#expiration` и `answer/15549945` правило 7 дней указано ТОЛЬКО для `Testing`** (для `In production` действуют общие правила: 6 мес. простоя, отзыв, лимит 100 токенов) | Долгий (общие правила) |
| Ограничения / оговорки | **Одноразовый выбор только на НОВОМ проекте** (`.../auth/overview/personal`) — текущий `External`-проект `ds-67611` переключить нельзя! | `drive.file` не видит произвольные чужие/ранее загруженные файлы (только созданные клиентом или через Google Picker) | Неудобно из-за переавторизации каждые 7 дней | `production-readiness/overview` помечает как *«Strongly discouraged»*; Workspace-админы могут заблокировать; сценарий описан в `answer/13464323` (*Limited Audience apps*) | Долго (~6 нед.+) и потенциально ежегодные расходы на CASA |

> **Зафиксированная позиция пользователя (2026-12-24):**
> - **Целевые API и scopes:** **Google Drive API (`drive.googleapis.com`)** — приоритет 1: чтение (`drive.readonly`), приоритет 2: запись (`drive`, либо связка `drive.readonly` + `drive.file`, если писать нужно только созданные приложением файлы). Оба основных варианта (`drive.readonly` и `drive`) относятся к **Restricted**.
> - **Аудитория и режим:** оценочно ~1 человек, использование ~3–4 раза в год (до 100 пользователей); режим `Testing` (7-дневный TTL `refresh_token`) и урезанные/ограниченные компромиссы **отклонены**.
> - **Оговорка по «<100 пользователей»:** исключение *Limited Audience* ([answer/13464323](https://support.google.com/cloud/answer/13464323?hl=en)) позволяет не проходить верификацию **вообще** (с экраном *Unverified app* / Danger UI), но **не** смягчает проверку владения доменом, если подаётся заявка `Verify Branding` ([answer/13804266](https://support.google.com/cloud/answer/13804266?hl=en)).
>
> **Важно про паузы >6 месяцев (действует ДАЖЕ у полностью верифицированного Production-приложения):**
> 1. Неиспользуемый `refresh_token` истекает через **6 месяцев** простоя ([oauth2#expiration](https://developers.google.com/identity/protocols/oauth2)).
> 2. С июня 2025 г. **неактивный OAuth-клиент автоматически удаляется через 6 месяцев** (с уведомлением за 30 дней и окном восстановления 30 дней — [answer/15549257](https://support.google.com/cloud/answer/15549257?hl=en)).
>
> При регулярных запусках 3–4 раза в год (интервал ~3–4 месяца) оба лимита не сработают, но при паузе дольше полугода токен или клиент потребуют перевыпуска/восстановления.

---

## 5. Влияние тира scopes на требования к сайту

| Элемент | Non-sensitive only | Sensitive scopes | Restricted scopes |
| :--- | :--- | :--- | :--- |
| Публичный Homepage на верифицированном домене | Нужен для Brand Verification | **Обязателен** | **Обязателен** |
| Privacy Policy (HTML, тот же домен, точное совпадение URL) | Нужна для Brand Verification | **Обязательна** | **Обязательна** (с отдельным блоком для restricted Google API data) |
| In-product privacy disclosures + удаление данных | Рекомендуется | **Обязательны** (`workspace-api-user-data-developer-policy`) | **Обязательны** |
| **Заявление Limited Use** | Не требуется | **Обязательно для Workspace scopes** (политика 2026) | **Обязательно** |

Два официальных варианта формулировки Limited Use:
- **`workspace-api-user-data-developer-policy` (`2026-09-10`):**
  > *"The use of information received from Google Workspace scopes will adhere to the Google User Data Policy, including the Limited Use requirements."* (со ссылками на `https://developers.google.com/terms/api-services-user-data-policy` и `#additional_requirements_for_specific_api_scopes`)
- **FAQ `support.google.com/cloud/answer/13463817`:**
  > *“{App’s} use of information received from Google APIs will adhere to Google API Services User Data Policy, including the Limited Use requirements.”*

Самый надёжный вариант — разместить формулировку **в Privacy Policy и продублировать на Homepage**.

---

## 6. Библиография первоисточников

### Из Developer Knowledge REST API (`https://developerknowledge.googleapis.com/v1`)
- `documents/developers.google.com/workspace/drive/api/guides/api-specific-auth` (`updateTime=2026-09-10`)
- `documents/developers.google.com/workspace/workspace-api-user-data-developer-policy` (`updateTime=2026-09-10`)
- `documents/developers.google.com/workspace/drive/api/terms` (`updateTime=2026-09-10`)
- `documents/developers.google.com/workspace/drive/api/guides/appdata` (`updateTime=2026-09-10`)
- `documents/developers.google.com/workspace/drive/picker/guides/overview` (`updateTime=2026-09-14`)
- `documents/developers.google.com/workspace/drive/labels/guides/authorize` (`updateTime=2026-09-10`)
- `documents/developers.google.com/workspace/guides/configure-oauth-consent` (`updateTime=2026-09-10`)
- `documents/developers.google.com/workspace/guides/auth-overview` (`updateTime=2026-09-10`)
- `documents/developers.google.com/identity/protocols/oauth2` (`updateTime=2026-10-29`)
- `documents/developers.google.com/identity/protocols/oauth2/native-app` (`updateTime=2026-10-30`)
- `documents/developers.google.com/identity/protocols/oauth2/scopes` (`updateTime=2026-09-14`)
- `documents/developers.google.com/identity/protocols/oauth2/policies` (`updateTime=2026-11-16`)
- `documents/developers.google.com/identity/protocols/oauth2/production-readiness/overview` (`updateTime=2026-05-22`)
- `documents/developers.google.com/identity/protocols/oauth2/production-readiness/brand-verification` (`updateTime=2026-12-03`)
- `documents/developers.google.com/identity/protocols/oauth2/production-readiness/sensitive-scope-verification` (`updateTime=2026-10-30`)
- `documents/developers.google.com/identity/protocols/oauth2/production-readiness/restricted-scope-verification` (`updateTime=2026-10-30`)
- `documents/developers.google.com/identity/protocols/oauth2/production-readiness/policy-compliance` (`updateTime=2026-12-03`)
- `documents/developers.google.com/identity/protocols/oauth2/production-readiness/google-workspace` (`updateTime=2026-05-26`)
- `documents/developers.google.com/terms/api-services-user-data-policy` (`updateTime=2025-08-06`)

### Прямые HTTP-загрузки (вне индекса Developer Knowledge)
- `https://support.google.com/cloud/answer/13463073` (*OAuth App Verification Help Center*, редирект с `9110914`)
- `https://support.google.com/cloud/answer/15549049` (*Manage OAuth App Branding*, редирект с `10311615`)
- `https://support.google.com/cloud/answer/7454865` (*Unverified apps*)
- `https://support.google.com/cloud/answer/13461325` (*Submitting your app for verification*)
- `https://support.google.com/cloud/answer/13464321` (*Verification requirements*)
- `https://support.google.com/cloud/answer/13464323` (*When is verification not needed*)
- `https://support.google.com/cloud/answer/13464325` (*Restricted Scopes*)
- `https://support.google.com/cloud/answer/13465431` (*Security Assessment*)
- `https://support.google.com/cloud/answer/13463816` (*Annual Recertification*)
- `https://support.google.com/cloud/answer/13463817` (*Frequently Asked Questions*)
- `https://support.google.com/cloud/answer/13464018` (*Changes to approved app*)
- `https://support.google.com/cloud/answer/13804565` (*Demo Video*)
- `https://support.google.com/cloud/answer/15544987` (*Get started with Google Auth Platform / Personal mode*)
- `https://support.google.com/cloud/answer/15548748` (*Overview*)
- `https://support.google.com/cloud/answer/15549135` (*Manage App Data Access*)
- `https://support.google.com/cloud/answer/15549945` (*Manage App Audience*)
- `https://www.appdefensealliance.org/standards/casa` (редирект с `appdefensealliance.dev/casa`)
- `https://raw.githubusercontent.com/appdefensealliance/ASA-WG/main/CASA/CASA%20Specification.md` (*CASA Specification v2.1.1 — 2026-06-03*)
