# Формализованные требования к сайту для Google Auth Platform → Branding

Дата исследования: `2026-12-23`  
Проект: `ds-67611` (`854979983038`)  
Источники: **только официальные первоисточники** (42 напрямую загруженные и проверенные страницы `support.google.com`, `developers.google.com`, `docs.cloud.google.com`, `about.google`, `developers.googleblog.com`, `github.com/google/guava/wiki`, `publicsuffix.org`, `docs.github.com`). Зоны молчания и противоречий в документации Google отмечены явно.

*(Дополнительные требования, зависящие от тиров scopes и Data Access / Limited Use / CASA, вынесены в [data-access-and-verification.md](data-access-and-verification.md).)*

---

## 1. Контекст: переход на Google Auth Platform

28 апреля 2025 г. Google выделил настройки OAuth из `APIs & Services` в отдельный раздел **Google Auth Platform** (`https://console.cloud.google.com/auth`) ([Google Developers Blog](https://developers.googleblog.com/en/usability-and-safety-updates-to-google-auth-platform/)). Старая справка `googleapi/answer/6158849` помечена устаревшей, а `answer/10311615` редиректит на **Manage OAuth App Branding** (`answer/15549049`).

Разделы ([answer/15544987](https://support.google.com/cloud/answer/15544987?hl=en)):
- **Overview** (`.../auth/overview`, [answer/15548748](https://support.google.com/cloud/answer/15548748?hl=en)) — метрики, `Project Checkup`, быстрый онбординг `Personal mode`.
- **Branding** (`.../auth/branding`, [answer/15549049](https://support.google.com/cloud/answer/15549049?hl=en)) — имя, email поддержки, логотип, ссылки App Domain, Authorized Domains, контакты разработчика, версионирование `Draft Branding` / `Published Branding`.
- **Audience** (`.../auth/audience`, [answer/15549945](https://support.google.com/cloud/answer/15549945?hl=en)) — `External` / `Internal` / `Personal`, `Testing` / `In production`, Test Users, user cap.
- **Clients** (`.../auth/clients`, [answer/15549257](https://support.google.com/cloud/answer/15549257?hl=en)) — OAuth-клиенты, одноразовый показ/хэширование `client_secret`, **автоудаление неактивных клиентов через 6 мес.** (уведомление за 30 дней, восстановление 30 дней), чекбокс `Use this client for an AI-powered agent`.
- **Data Access** (`.../auth/scopes`, [answer/15549135](https://support.google.com/cloud/answer/15549135?hl=en)) — scopes, обоснования, Demo Video.
- **Verification Center** (`.../auth/verification`, [answer/13463073](https://support.google.com/cloud/answer/13463073?hl=en)) — `Branding status` и `Data access status`.

После первоначальной настройки OAuth consent screen **удалить его из проекта нельзя** ([configure-oauth-consent](https://developers.google.com/workspace/guides/configure-oauth-consent)). Программного API/CLI для Branding нет (подробнее в [gcp-project-ds-67611-audit.md](gcp-project-ds-67611-audit.md)).

---

## 2. Поля раздела `Google Auth Platform → Branding`

| Поле | Обязательность (`External` + `In production`) | Требования первоисточников | Источники |
| :--- | :--- | :--- | :--- |
| **App Name** | Обязательно | Уникально представляет приложение; **должно совпадать** с названием на Homepage и в заявке. **Запрещены** имена продуктов Google и их смешивание с общими словами (недопустимы: `Google`, `YouTube`, `Google Drive for iOS`, `Mobile YouTube app`, `Gmail for Android`, `Google Photo App`; допустимы: `Photo Browser`, `Inbox Assistant`, `PDF Viewer for Google Drive`, `Top YouTube Videos`). **Молчание доков:** точный лимит символов не документирован. Показывается на consent screen **только после Brand Verification** (без неё — лишь домен). | [15549049](https://support.google.com/cloud/answer/15549049?hl=en), [13804963](https://support.google.com/cloud/answer/13804963?hl=en), [Brand Resource Center](https://about.google/brand-resource-center/guidance/apis/) |
| **User support email** | Обязательно | Показывается пользователям на consent screen. Выбирается **только из dropdown**: Google Group под управлением текущего пользователя или email текущего залогиненного Google Account. Для non-Gmail нужно войти через Workspace или зарегистрировать non-Gmail как Google Account, дать роль Project Editor/Owner и войти под ним. | [15549049](https://support.google.com/cloud/answer/15549049?hl=en), [15544987](https://support.google.com/cloud/answer/15544987?hl=en), [brand-verification](https://developers.google.com/identity/protocols/oauth2/production-readiness/brand-verification) |
| **App Logo** | Опционально (**но триггерит Brand Verification!**) | Форматы: **JPG, PNG, BMP**. Макс. размер: **1 MB**. Форма/размер: **квадрат, рекомендовано 120×120 px**. Должен соответствовать сайту/заявке и не содержать названий/иконок/модифицированных товарных знаков Google. **Молчание доков:** авто-кроп неквадратных картинок и поддержка WebP/SVG/GIF не документированы. | [15549049](https://support.google.com/cloud/answer/15549049?hl=en), [13804963](https://support.google.com/cloud/answer/13804963?hl=en) |
| **Application home page** | Обязательно | Публичный статический URL без логина, редиректов и shorteners на верифицированном домене (см. §3). | [15549049](https://support.google.com/cloud/answer/15549049?hl=en), [13807376](https://support.google.com/cloud/answer/13807376?hl=en) |
| **Application privacy policy** | Обязательно | Отдельный HTML URL (отличный от Homepage!), без PDF и `iframe`, на верифицированном домене (см. §4). | [15549049](https://support.google.com/cloud/answer/15549049?hl=en), [13806988](https://support.google.com/cloud/answer/13806988?hl=en) |
| **Application terms of service** | **Неоднозначность** (де-факто опционально, см. §5) | Если указан — домен обязан быть в Authorized Domains и верифицирован. | [15549049](https://support.google.com/cloud/answer/15549049?hl=en), [brand-verification](https://developers.google.com/identity/protocols/oauth2/production-readiness/brand-verification), [7454865](https://support.google.com/cloud/answer/7454865?hl=en) |
| **Authorized domains** | Обязательно | Все Top Private Domains для App Domain и Web Redirect URIs / JS Origins. **Лимит: 10 уникальных доменов** на проект. Добавляются до ввода URL (см. §6). | [15549049](https://support.google.com/cloud/answer/15549049?hl=en), [13804266](https://support.google.com/cloud/answer/13804266?hl=en), [7650096](https://support.google.com/cloud/answer/7650096?hl=en) |
| **Developer contact information** | Обязательно | Мониторящиеся email-адреса для уведомлений Google (верификация, аудит, автоудаление клиентов). `Project Checkup` проверяет достижимость контактов и наличие **1–15** живых Owners/Editors. | [15549049](https://support.google.com/cloud/answer/15549049?hl=en), [15548748](https://support.google.com/cloud/answer/15548748?hl=en), [16868008](https://support.google.com/cloud/answer/16868008?hl=en) |

### Триггер Brand Verification и правило 7 дней

- **Загрузка логотипа (или желание показывать App Name) триггерит Brand Verification даже при только non-sensitive scopes** для `External` + `In production`. Без неё пользователям виден только домен приложения ([15549049](https://support.google.com/cloud/answer/15549049?hl=en), [13463073](https://support.google.com/cloud/answer/13463073?hl=en)).
- **Draft vs Published Branding** ([15549049](https://support.google.com/cloud/answer/15549049?hl=en)): правки копятся в `Draft Branding`. Нажатие **Verify Branding** запускает автопроверку (минуты; ручная / апелляция — **2–3 рабочих дня**). Во время проверки правки заблокированы (`Cancel`).
- **Ловушка 7 дней:** после статуса `Ready to publish` нужно нажать **`Publish branding`** в течение **7 дней**, иначе статус сбросится в `Need to re-verify`.
- **Блокировка Data Access:** статус `Published branding` **обязателен до** подачи заявки на верификацию sensitive/restricted scopes ([15549049](https://support.google.com/cloud/answer/15549049?hl=en)).
- Повторная Brand Verification при изменении имени/логотипа/URL у уже одобренного приложения **не включает** экран unverified app и 100-user cap ([13464018](https://support.google.com/cloud/answer/13464018?hl=en)).

---

## 3. Требования к Application Home Page URL

Источники: [15549049](https://support.google.com/cloud/answer/15549049?hl=en), [13807376](https://support.google.com/cloud/answer/13807376?hl=en), [13464321](https://support.google.com/cloud/answer/13464321?hl=en), [brand-verification](https://developers.google.com/identity/protocols/oauth2/production-readiness/brand-verification), [policy-compliance](https://developers.google.com/identity/protocols/oauth2/production-readiness/policy-compliance).

1. **Верифицированный собственный домен.** Явно запрещены площадки, где нельзя подтвердить владение поддоменом: **Google Sites, Facebook, Instagram, Twitter, листинг Google Play Store**.
2. **Публичность без логина** — страница не может быть экраном входа (`login-only`).
3. **Статический URL без редиректов и сокращённых ссылок** (`g.co` и аналоги запрещены; URL на consent screen должен совпадать с финальным URL в браузере).
4. **HTTPS:** жёстко обязателен для OAuth Redirect URIs / JS Origins ([15549257](https://support.google.com/cloud/answer/15549257?hl=en), [policy-compliance](https://developers.google.com/identity/protocols/oauth2/production-readiness/policy-compliance)); для Homepage используйте строго `https://`, чтобы избежать редиректа `http:// → https://`.
5. **Содержимое:**
   - **App Name** совпадает с consent screen ([13804963](https://support.google.com/cloud/answer/13804963?hl=en)).
   - Полноценное описание функциональности и назначения приложения (не заглушка / *under construction*).
   - Прозрачное объяснение, **зачем приложение запрашивает данные пользователя Google**.
6. **Видимая ссылка на Privacy Policy**, URL которой **точно совпадает** со ссылкой в настройках Branding.

---

## 4. Требования к Application Privacy Policy URL

Источники: [15549049](https://support.google.com/cloud/answer/15549049?hl=en), [13806988](https://support.google.com/cloud/answer/13806988?hl=en), [13463817](https://support.google.com/cloud/answer/13463817?hl=en), [User Data Policy](https://developers.google.com/terms/api-services-user-data-policy).

1. **Формат и URL:**
   - **Отдельная HTML-страница (plain/rich text)** — **запрещены** PDF, встроенные документы и `iframe`.
   - **URL обязан отличаться от Homepage URL** (совпадение — прямая причина отказа).
   - Публична без логина, не шаблон/example/sample.
2. **Домен (3 варианта из [13806988](https://support.google.com/cloud/answer/13806988?hl=en)):** (1) домен Homepage (предпочтительно), (2) другой верифицированный вами домен, (3) домен родительской организации при явном упоминании имени приложения, разработчика или организации в тексте.
3. **5 обязательных блоков раскрытия** (каждый — отдельная причина отказа):
   - **Data Accessed** — какие данные Google запрашиваются;
   - **Data Usage** — как они используются;
   - **Sharing / Transfer / Disclosure** — кому передаются/раскрываются;
   - **Data Protection Mechanisms** — механизмы защиты (шифрование в транзите/покое и т. п.);
   - **Data Retention & Deletion** — сроки хранения и порядок удаления (в т. ч. по запросу).
4. **Отдельный блок для данных Google APIs** (рекомендация [13463817](https://support.google.com/cloud/answer/13463817?hl=en)): отделяйте данные из sensitive/restricted Google scopes от прочей телеметрии, чтобы широкие формулировки не нарушали Limited Use.
5. **Официальная фраза Limited Use** ([13463817](https://support.google.com/cloud/answer/13463817?hl=en), [workspace-api-user-data-developer-policy](https://developers.google.com/workspace/workspace-api-user-data-developer-policy)):
   - *“{App’s} use of information received from Google APIs will adhere to Google API Services User Data Policy, including the Limited Use requirements.”* (подробное сравнение версий формулировок см. в [data-access-and-verification.md](data-access-and-verification.md)).
6. **AI/ML оговорка:** запрещено обучать/улучшать обобщённые / неперсонализированные / foundation AI/ML модели данными Google Workspace APIs; для AI/ML-кейсов политика обязана **явно** это заявлять ([13806988](https://support.google.com/cloud/answer/13806988?hl=en)).
7. **In-product уведомления:** ссылка на Privacy Policy должна совпадать на Homepage, в Branding и **внутри самого приложения**.

---

## 5. Требования к Application Terms of Service URL

В официальных доках зафиксирована **неоднозначность обязательности**:
- [brand-verification](https://developers.google.com/identity/protocols/oauth2/production-readiness/brand-verification), [policy-compliance](https://developers.google.com/identity/protocols/oauth2/production-readiness/policy-compliance) и [7454865](https://support.google.com/cloud/answer/7454865?hl=en) называют ToS **опциональным** (*"if you have them"*).
- [15549049](https://support.google.com/cloud/answer/15549049?hl=en) под общим заголовком `App Domain` формулирует расплывчато (*"These links are required..."*).

**Практическая рекомендация:** опубликовать лаконичную HTML-страницу Terms of Service на том же домене (в одном стиле с Privacy Policy) — это полностью снимает неоднозначность и повышает доверие при проверке. Если ToS указан, его домен обязан быть в Authorized Domains и верифицирован.

---

## 6. Глубокий разбор: Authorized Domains + Search Console + GitHub Pages (`<username>.github.io`)

### 6.1. Top Private Domain и Public Suffix List (PSL)

Google определяет Authorized Domain через **Top Private Domain** по спецификации Guava [`InternetDomainNameExplained`](https://github.com/google/guava/wiki/InternetDomainNameExplained) и Mozilla PSL ([public_suffix_list.dat](https://publicsuffix.org/list/public_suffix_list.dat)).

Проверка строки 14102 (`===BEGIN PRIVATE DOMAINS===`) первоисточника PSL подтверждает: **`github.io` входит в PSL**.
- **`github.io`** сам по себе — Public Suffix: **нельзя** добавить в Authorized Domains и **нельзя** верифицировать в Search Console ([webmasters/answer/34592](https://support.google.com/webmasters/answer/34592?hl=en)).
- **`<username>.github.io` (3-й уровень)** — валидный **Top Private Domain**, принимается в поле Authorized Domains (аналогично `myapp.appspot.com` из [7650096](https://support.google.com/cloud/answer/7650096?hl=en)) и покрывает все пути `/<repo>/` и поддомены.
- **Лимит:** максимум **10 уникальных Authorized Domains** на проект ([13804266](https://support.google.com/cloud/answer/13804266?hl=en), [7650096](https://support.google.com/cloud/answer/7650096?hl=en)).

### 6.2. Верификация `<username>.github.io` в Google Search Console

По [webmasters/answer/34592](https://support.google.com/webmasters/answer/34592?hl=en) и [webmasters/answer/9008080](https://support.google.com/webmasters/answer/9008080?hl=en):
- **Domain property (DNS TXT/CNAME)** на `*.github.io` **невозможна** (DNS-зоной владеет GitHub).
- Доступна **только URL-prefix property** (`https://<username>.github.io/` или `https://<username>.github.io/<repo>/`) через:
  - **HTML file upload** (`googleXXXXXXXX.html` в корень property, без изменений, без редиректов);
  - **HTML `<meta name="google-site-verification" content="..." />`** в `<head>` (в первых 2 MB HTML, публично без логина).
- Токен **нельзя удалять** (бот `Google Site Verifier` перепроверяет его периодически).
- Верификация родительского `https://<username>.github.io/` автоматически подтверждает дочерние `/<repo>/`, но **не наоборот**.

### 6.3. Критическое противоречие в официальных доках Google

- **Общие доки** ([brand-verification](https://developers.google.com/identity/protocols/oauth2/production-readiness/brand-verification), [13464321](https://support.google.com/cloud/answer/13464321?hl=en), [13807376](https://support.google.com/cloud/answer/13807376?hl=en), [7454865](https://support.google.com/cloud/answer/7454865?hl=en)) ссылаются на `webmasters/answer/9008080` в целом (включая HTML file / `<meta>` tag), допускают Project Owner/Editor, а [policy-compliance](https://developers.google.com/identity/protocols/oauth2/production-readiness/policy-compliance) лишь *рекомендует* свой домен.
- **НО Quick Reference Guide по ошибкам Domain Verification ([support.google.com/cloud/answer/13804266](https://support.google.com/cloud/answer/13804266?hl=en))** прямо требует verbatim:
  > **2. Verification Steps (Domain Property Method)**  
  > **You must verify the Domain Property (DNS-level), rather than a "URL prefix" or "Site," property.**  
  *(Плюс внутри той же статьи противоречие по ролям: «Project Owner» в п. 1 vs «GCP Owner/Editor account» в Step 1.)*

**Честный вывод:** URL-prefix верификация на `https://<username>.github.io/` **не имеет 100% гарантии** прохождения OAuth Domain Verification. Стратегия минимизации риска:
1. Если пробовать `<username>.github.io` — создать корневой репозиторий `<username>.github.io` и верифицировать **корневой** URL-prefix `https://<username>.github.io/` аккаунтом **Project Owner** (`devidscotti67611@gmail.com`).
2. Если Google выдаст ошибку `unverified domain` / `13804266` — подключить **собственный домен (custom domain)** к GitHub Pages и подтвердить его как **Domain Property (DNS TXT)**.

### 6.4. Подводные камни GitHub Pages

- **GitHub Free:** Pages работают только для **публичных** репозиториев ([GitHub Docs](https://docs.github.com/en/pages/getting-started-with-github-pages/about-github-pages)); опубликованный сайт всё равно обязан быть публичным без авторизации.
- **User site vs Project site:** без репозитория `<owner>.github.io` корень `https://<owner>.github.io/` отдаёт `404` и не даст верифицировать корневой URL-prefix.
- **HTTPS и слэш `/`:** всегда указывать `https://` и финальный URL со слэшем (`/<repo>/`), иначе GitHub Pages сделает 301-редирект `/<repo> → /<repo>/` в нарушение запрета редиректов из [13807376](https://support.google.com/cloud/answer/13807376?hl=en).
- **Никаких ссылок на `github.com/<user>/<repo>`** в полях App Domain (`github.com` не в PSL — владение подтвердить невозможно).
- **Web vs Desktop клиентов:** для Web-клиентов домены Redirect URIs и JS Origins тоже обязаны быть в Authorized Domains (без raw IP, `*`, `googleusercontent.com`, dev/test URLs). Для Desktop/CLI (loopback `127.0.0.1`) Authorized Domains определяются только полями App Domain.

---

## 7. Типовые причины отказов Google Trust & Safety и автоотмены

- **Homepage ([13807376](https://support.google.com/cloud/answer/13807376?hl=en)):** 404/таймаут; не верифицирован в Search Console; редирект; сокращённая ссылка; закрыт экраном логина; нет описания функций и цели запроса данных Google; нет ссылки на Privacy Policy или она не совпадает с Branding; сторонние платформы (Google Sites, соцсети, Play Store).
- **Privacy Policy ([13806988](https://support.google.com/cloud/answer/13806988?hl=en)):** PDF/embedded/`iframe`; 404; чужой неверифицированный домен; URL совпадает с Homepage; шаблон/example; нет одного из 5 обязательных блоков; допуск запрещённого использования (реклама, data brokers, кредитный скоринг, обучение обобщённых AI/ML моделей).
- **Identity & Branding ([13804963](https://support.google.com/cloud/answer/13804963?hl=en)):** несовпадение App Name или логотипа между сайтом и consent screen; бренды/иконки Google.
- **Domain Verification ([13804266](https://support.google.com/cloud/answer/13804266?hl=en)):** >10 Authorized Domains; неверифицированный домен (в т. ч. требование DNS Domain Property).
- **Процессуальные автоотмены ([16868008](https://support.google.com/cloud/answer/16868008?hl=en)):** таймаут **90 дней** без ответа на письмо `api-oauth-support@google.com`; **cooldown 24 часа** за частые переотправки/отмены (>1/24ч или >2/нед); автоотмена при переводе в `Testing`, смене типа на `Internal` или удалении sensitive/restricted scopes.

---

## 8. Чек-лист приёмки сайта (Acceptance Criteria для дальнейшей разработки)

- [ ] Домен выбран и добавлен в `Authorized domains` (≤10 доменов; `<username>.github.io` или собственный домен с DNS TXT).
- [ ] Корень домена верифицирован в Google Search Console аккаунтом Project Owner (`devidscotti67611@gmail.com`), проверочный HTML-файл / `<meta>`-тег сохранён на постоянной основе.
- [ ] Homepage (`https://.../`) публично доступна без логина, отдаёт `200 OK` без редиректов (и без `github.com` / shorteners).
- [ ] На Homepage точно указано то же `App Name`, что в Branding, понятно описаны назначение приложения и цель запроса данных Google, есть заметная ссылка на Privacy Policy с точным совпадением URL.
- [ ] Privacy Policy расположена на **отдельном HTML URL** (не PDF, не `iframe`, не равна Homepage URL), содержит все 5 обязательных блоков раскрытия + отдельный раздел про Google API data + точную фразу Limited Use (+ AI/ML оговорку при применимости).
- [ ] Terms of Service размещены на отдельной HTML-странице того же домена (закрывает неоднозначность `answer/15549049`).
- [ ] Если загружается App Logo: `JPG`/`PNG`/`BMP`, `≤1 MB`, квадрат **`120×120 px`**, без товарных знаков/иконок Google, визуально совпадает с сайтом.
- [ ] Выбраны и проверены `User support email` и `Developer contact information` (регулярно мониторятся).
- [ ] После `Ready to publish` не забыть нажать **`Publish branding`** в течение **7 дней**.

---

## 9. Зафиксированные решения пользователя (2026-12-24)

1. **Целевые Google API и scopes:** **Google Drive API (`drive.googleapis.com`)** — в первую очередь чтение (`drive.readonly`), во вторую — запись (`drive`, либо связка `drive.readonly` + `drive.file` для записи только созданных приложением файлов). Оба основных варианта (`drive.readonly` и `drive`) относятся к тиру **Restricted** (подробнее в [data-access-and-verification.md](data-access-and-verification.md)).
2. **Уровень проработки и брендинг:** максимальная профессиональная проработка ради практического опыта — полноценный сайт (Homepage + HTML Privacy Policy + HTML Terms of Service) и отдельный **App Logo** (`120×120 px`, квадрат, PNG/JPG/BMP, ≤1 MB, без товарных знаков Google, сознательно проходим Brand Verification); контактный и support email — `devidscotti67611@gmail.com` (Project Owner).
3. **Домен и базовый URL (без покупки нового домена):** корневой GitHub Pages **`https://ds-67611.github.io/`** (Authorized domain: `ds-67611.github.io`). Целевые маршруты: Homepage — `https://ds-67611.github.io/`, Privacy Policy — `https://ds-67611.github.io/privacy.html` (или `/privacy/`), Terms of Service — `https://ds-67611.github.io/terms.html` (или `/terms/`). Конкретный порядок подготовки:
   - чтобы сайт публиковался в корне `https://ds-67611.github.io/`, целевой репозиторий на GitHub должен называться **`ds-67611/ds-67611.github.io`** (публиковать **только** статический корень сайта: `index.html`, `privacy.html`, `terms.html`, `styles.css`, `assets/` через артефакт GitHub Actions или отдельный чистый репозиторий);

> **Предупреждение безопасности:** **НЕ** публикуйте текущий репозиторий `ds-67611/client` напрямую как публичный `ds-67611.github.io` — в открытый доступ утекут `docs/gcp-project-ds-67611-audit.md` (billing account ID, IAM `etag`) и русскоязычный `README.md`. Деплойте исключительно статические файлы корня сайта (`index.html`, `privacy.html`, `terms.html`, `styles.css`, `assets/`) через GitHub Actions artifact или отдельный чистый репозиторий.
   - верифицировать корневой URL-prefix `https://ds-67611.github.io/` в Search Console под аккаунтом Project Owner (`devidscotti67611@gmail.com`);
   - добавить `ds-67611.github.io` в `Authorized domains`;
   - указывать финальные URL с закрывающим `/` (для директорий) без 301-редиректов.
4. **Честная оговорка по малой ЦА (<100 пользователей):** по первоисточникам Google ([answer/13464323](https://support.google.com/cloud/answer/13464323?hl=en), [answer/7454865](https://support.google.com/cloud/answer/7454865?hl=en), [answer/13804266](https://support.google.com/cloud/answer/13804266?hl=en)), лимит «<100 пользователей» даёт исключение от верификации **в целом** (*Limited Audience / Unverified* с Danger UI), но **не** отменяет проверку владения доменом при прохождении `Verify Branding`. При этом общие доки Google допускают URL-prefix верификацию Search Console — поэтому пробуем `ds-67611.github.io` осознанно, держа в голове риск отказа по `answer/13804266`.
5. **Утверждённый бренд и визуальное направление:** **`App Name`: `Oak Drawer`** (0 IT/SaaS/Drive-коллизий по [naming-experiment.md](naming-experiment.md)); тематика леса, деревьев, дуба и природы; **личное обязательное требование пользователя** — безошибочный позитивный солнечный день / солнечное утро (*«как "да" без полутонов»*), живая солнечная зелень (`#2D7A47`, `#6FA84F`), тёплый солнечный свет (`#FFFDF7`, `#FFF6D6`, `#E8B931`) и благородные желтовато-седые оттенки выдержанного дуба (`#B8AD8F`, `#CFC5A8`). Полный бренд-бриф, концепции логотипа и готовые English-тексты — в [site-content-spec.md](site-content-spec.md).

*(Все базовые решения этапа 1 зафиксированы; `{{EFFECTIVE_DATE}}` подставляется при публикации, внутренние ссылки между страницами остаются относительными для быстрого переезда на CNAME-поддомен при необходимости.)*

---

## 10. Библиография первоисточников

### `support.google.com/cloud` и `webmasters` (вне индекса Developer Knowledge)
1. `https://support.google.com/cloud/answer/15549049?hl=en` — *Manage OAuth App Branding* (редирект с `10311615`)
2. `https://support.google.com/cloud/answer/15544987?hl=en` — *Get started with the Google Auth Platform*
3. `https://support.google.com/cloud/answer/15548748?hl=en` — *Google Auth Platform Overview*
4. `https://support.google.com/cloud/answer/15549945?hl=en` — *Manage App Audience*
5. `https://support.google.com/cloud/answer/15549135?hl=en` — *Manage App Data Access*
6. `https://support.google.com/cloud/answer/15549257?hl=en` — *Manage OAuth Clients*
7. `https://support.google.com/cloud/answer/13463073?hl=en` — *OAuth App Verification Help Center* (редирект с `9110914`)
8. `https://support.google.com/cloud/answer/13461325?hl=en` — *Submitting your app for verification*
9. `https://support.google.com/cloud/answer/13464321?hl=en` — *Verification requirements*
10. `https://support.google.com/cloud/answer/13464323?hl=en` — *When is verification not needed*
11. `https://support.google.com/cloud/answer/13463817?hl=en` — *Frequently Asked Questions (OAuth Verification)*
12. `https://support.google.com/cloud/answer/13464018?hl=en` — *Changes to approved app*
13. `https://support.google.com/cloud/answer/13807376?hl=en` — *App Homepage (Quick Reference Guide)*
14. `https://support.google.com/cloud/answer/13806988?hl=en` — *App Privacy Policy (Quick Reference Guide)*
15. `https://support.google.com/cloud/answer/13804963?hl=en` — *App Identity & Branding (Quick Reference Guide)*
16. `https://support.google.com/cloud/answer/13804266?hl=en` — *Domain Verification (Quick Reference Guide)*
17. `https://support.google.com/cloud/answer/13804565?hl=en` — *Demo Video (Quick Reference Guide)*
18. `https://support.google.com/cloud/answer/16868008?hl=en` — *Brand Approvals & Auto-Cancellations*
19. `https://support.google.com/cloud/answer/7454865?hl=en` — *Unverified apps*
20. `https://support.google.com/cloud/answer/7650096?hl=en` — *Domain Limit Exceeded FAQ*
21. `https://support.google.com/cloud/answer/9028764?hl=en` — *OAuth Application Rate Limits*
22. `https://support.google.com/cloud/topic/13841839?hl=en` — *OAuth Quick Reference Guides (index)*
23. `https://support.google.com/googleapi/answer/6158849?hl=en` — *Setting up OAuth 2.0 (legacy banner)*
24. `https://support.google.com/webmasters/answer/34592?hl=en` — *Add a website or platform property to Search Console*
25. `https://support.google.com/webmasters/answer/9008080?hl=en` — *Verify your site ownership*

### `developers.google.com` и `docs.cloud.google.com`
26. `https://developers.google.com/identity/protocols/oauth2`
27. `https://developers.google.com/identity/protocols/oauth2/production-readiness/overview`
28. `https://developers.google.com/identity/protocols/oauth2/production-readiness/brand-verification`
29. `https://developers.google.com/identity/protocols/oauth2/production-readiness/sensitive-scope-verification`
30. `https://developers.google.com/identity/protocols/oauth2/production-readiness/restricted-scope-verification`
31. `https://developers.google.com/identity/protocols/oauth2/production-readiness/policy-compliance`
32. `https://developers.google.com/terms/api-services-user-data-policy`
33. `https://developers.google.com/workspace/guides/configure-oauth-consent`
34. `https://docs.cloud.google.com/iap/docs/programmatic-oauth-clients`
35. `https://docs.cloud.google.com/sdk/gcloud/reference/iap/oauth-brands/create`

### Прочие официальные первоисточники
36. `https://developers.googleblog.com/en/usability-and-safety-updates-to-google-auth-platform/`
37. `https://about.google/brand-resource-center/guidance/apis/`
38. `https://github.com/google/guava/wiki/InternetDomainNameExplained`
39. `https://publicsuffix.org/list/public_suffix_list.dat` (строка 14102: `github.io`)
40. `https://docs.github.com/en/pages/getting-started-with-github-pages/about-github-pages`
