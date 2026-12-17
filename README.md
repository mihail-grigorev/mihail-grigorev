<p>
  <img src="./assets/readme/hero.svg" width="100%" alt="Михаил Григорьев · AI · Data Engineering · Data Analytics · Systems Analysis">
</p>

**Ищу стажировку / Junior · Москва / удалённо**　**[Написать в Telegram](https://t.me/grigoriev_mihail)** · [Исходники профиля](https://github.com/mihail-grigorev/mihail-grigorev)

## Обо мне

Начинал с Python-бэкенда. **6 месяцев стажировался в медицинской компании** — проектировал базу данных заказов и аккаунтов, писал серверную логику.<br>
Учусь на 1-м курсе РЭУ им. Г. В. Плеханова (09.03.02). В проектах моделирую процессы, строю пайплайны данных и встраиваю языковые модели в сервисы.

## Что выделяет мои проекты

- **Спрос при пустой полке.** [Прототип закупок](https://github.com/mihail-grigorev/retail-demand-planning) восстанавливает спрос только за дни без товара. Если товар был на полке, ноль продаж остаётся нулём.
- **Работа с LLM.** CRM [маскирует идентификаторы пациента](https://github.com/mihail-grigorev/ilfa-ai-crm/blob/main/code/backend/app/services/pii_guard.py) до запроса к модели. При сбое [анализ продолжается по правилам](https://github.com/mihail-grigorev/ilfa-ai-crm/blob/main/code/backend/app/services/llm_service.py).
- **Сравнение цен.** В командном проекте «Барни» система автоматически сопоставила **41 из 46 предложений** в [тестовой выборке](https://github.com/mihail-grigorev/price_analytics/blob/main/docs/matching_full.csv). Остальные 5 передала на ручную проверку.
- **Защита от двойного назначения.** В ServFlow блокировка записи в БД не даёт отправить двух инженеров по одной заявке. Сценарий проверяет [тест с параллельными запросами](https://github.com/mihail-grigorev/ServFlow/blob/main/tests/test_duplicate_dispatch.py).

<p>
  <picture>
    <source media="(max-width: 600px)" srcset="./assets/readme/mono/ai-small.svg">
    <img src="./assets/readme/mono/ai.svg" width="100%" alt="Искусственный интеллект · Python · LLM API (Gemini) · Ollama · FastAPI · asyncio · aiogram">
  </picture>
</p>

<img src="./assets/readme/mono/ilfa.svg" width="22" alt="Значок Ильфа">  **[Ильфа · CRM для сети клиник](https://github.com/mihail-grigorev/ilfa-ai-crm)**<br>
Для повторного контакта с пациентом сервис анализирует визит и готовит [сценарий звонка](https://github.com/mihail-grigorev/ilfa-ai-crm/blob/main/code/backend/app/services/call_script.py). Основная модель работает локально через Ollama, резервная — через Gemini API.

<img src="./assets/readme/mono/aibot.svg" width="22" alt="Значок Платформа Telegram-ботов">  **[Платформа Telegram-ботов](https://github.com/mihail-grigorev/ai_bot_platform)**<br>
Для каждого бота можно задать свои инструкции и подключить оператора к диалогу. Асинхронный менеджер позволяет [запускать и останавливать ботов по отдельности](https://github.com/mihail-grigorev/ai_bot_platform/blob/main/backend/app/services/bot_manager.py).

<p>
  <picture>
    <source media="(max-width: 600px)" srcset="./assets/readme/mono/data-small.svg">
    <img src="./assets/readme/mono/data.svg" width="100%" alt="Инженерия данных · Apache Airflow · Apache Spark / PySpark · SQL · S3 / MinIO · Docker · Apache Kafka">
  </picture>
</p>

**[Продажи и возвраты интернет-магазина](https://github.com/mihail-grigorev/sneaker-data-lakehouse)** · учебный проект<br>
Настроил ежедневную обработку заказов в Airflow и PySpark. В [витрине PostgreSQL](https://github.com/mihail-grigorev/sneaker-data-lakehouse/blob/main/scripts/silver_to_gold.py) можно сравнить выручку за вычетом возвратов по брендам и каналам продаж.

<img src="./assets/readme/mono/omniretail.svg" width="22" alt="Значок OmniRetail">  **[OmniRetail · История заказов](https://github.com/mihail-grigorev/omniretail-pipeline)** · прототип<br>
Чтобы изменения профиля клиента не искажали старые отчёты, я [связал заказ с версией профиля на дату покупки](https://github.com/mihail-grigorev/omniretail-pipeline/blob/main/scripts/spark/etl_greenplum_scd2.py). В Spark для каждой версии рассчитывается период действия.

<p>
  <picture>
    <source media="(max-width: 600px)" srcset="./assets/readme/mono/bi-small.svg">
    <img src="./assets/readme/mono/bi.svg" width="100%" alt="Аналитика данных · SQL · ClickHouse · PostgreSQL · Python · DWH / Витрины данных · Data Quality">
  </picture>
</p>

**[Мониторинг цен конкурентов](https://github.com/mihail-grigorev/price_analytics)** · командный проект<br>
Чтобы сравнивать одинаковые товары из разных магазинов, команда привела характеристики к единому формату. Дашборд Superset показывает разброс цен, скидки и наличие.

<img src="./assets/readme/servflow.png" width="22" alt="Значок ServFlow">  **[ServFlow · Сервисные выезды](https://github.com/mihail-grigorev/ServFlow)**<br>
Диспетчеру нужна сводка по заявкам и динамика за период. Сервис сохраняет события в ClickHouse и строит по ним [сводные показатели и временные ряды](https://github.com/mihail-grigorev/ServFlow/blob/main/backend/analytics.py).

<p>
  <picture>
    <source media="(max-width: 600px)" srcset="./assets/readme/mono/analysis-small.svg">
    <img src="./assets/readme/mono/analysis.svg" width="100%" alt="Системный анализ · BPMN 2.0 · UML · C4 Model · REST API · OpenAPI · ER-моделирование · Проектирование БД">
  </picture>
</p>

**[Планирование закупок в рознице](https://github.com/mihail-grigorev/retail-demand-planning)** · учебный проект<br>
В [пяти BPMN-моделях](https://github.com/mihail-grigorev/retail-demand-planning/blob/main/processes/README.md) и [схемах C4](https://github.com/mihail-grigorev/retail-demand-planning/blob/main/architecture/README.md) разделил расчёт заказа и его согласование. Правила расчёта проверил [пятью тестами на Python](https://github.com/mihail-grigorev/retail-demand-planning/blob/main/prototype/test_rules.py).

**[Сопоставление ФИО в двух системах](https://github.com/mihail-grigorev/person-matching-etl)** · проектирование<br>
Описал, когда система может связать записи автоматически, а когда совпадение ФИО должен проверить человек. В [контракте API](https://github.com/mihail-grigorev/person-matching-etl/blob/main/docs/review-api.md) предусмотрел повтор запроса после сбоя связи и конфликт версий, если два специалиста меняют одну запись.

<p>
  <picture>
    <source media="(max-width: 600px)" srcset="./assets/readme/mono/backend-small.svg">
    <img src="./assets/readme/mono/backend.svg" width="100%" alt="Серверная разработка · Python · FastAPI · PostgreSQL · Flask · MongoDB · Git">
  </picture>
</p>

<img src="./assets/readme/mono/medical.svg" width="22" alt="Значок Медицинский центр">  **[Медицинский центр](https://github.com/mihail-grigorev/medical_center)**<br>
Реализовал вход в личный кабинет и обмен сообщениями с врачом через Flask и Socket.IO.

<img src="./assets/readme/mono/samara.png" width="22" alt="Значок Путеводитель по Самарской области">  **[Путеводитель по Самарской области](https://github.com/mihail-grigorev/samara-region-site)**<br>
Разработал API для поиска мест и работы с избранным. Подготовил перенос данных из MySQL в MongoDB.

**[SecuryVis · Учёт рабочего времени](https://github.com/mihail-grigorev/SecuryVis)**<br>
Реализовал приём событий через Flask API и разделил доступ к данным для сотрудников и администраторов.

## Опыт и образование

**Backend-разработчик · стажировка, 6 месяцев** — серверная логика медицинского сервиса, проектирование БД заказов и аккаунтов.<br>
**РЭУ им. Г. В. Плеханова · 1-й курс** — 09.03.02 «Информационные системы и технологии».

---

**Открыт к стажировкам и проектам — [написать в Telegram](https://t.me/grigoriev_mihail)** · [Исходники профиля](https://github.com/mihail-grigorev/mihail-grigorev)
