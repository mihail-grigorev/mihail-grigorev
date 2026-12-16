<p align="center">
  <img src="./assets/readme/profile.svg" width="100%" alt="Михаил Григорьев — AI, Data Engineering, аналитика данных и системный анализ">
</p>

Проектирую процессы и API, строю хранилища и витрины данных, подключаю языковые модели к сервисам. В проектах показываю, как связаны требования, реализация и проверка результата.

## AI и интеграция языковых моделей

**[ilfa-ai-crm](https://github.com/mihail-grigorev/ilfa-ai-crm) · Персонализация повторных визитов**<br>
В CRM для сети клиник [модуль подготовки данных](https://github.com/mihail-grigorev/ilfa-ai-crm/blob/main/code/backend/app/services/pii_guard.py) маскирует идентификаторы. В [сервисе анализа визитов](https://github.com/mihail-grigorev/ilfa-ai-crm/blob/main/code/backend/app/services/llm_service.py) можно посмотреть вызов Ollama, резервный API и обработку ответа модели.

**[ai_bot_platform](https://github.com/mihail-grigorev/ai_bot_platform) · Управление Telegram-ботами**<br>
В [асинхронном менеджере](https://github.com/mihail-grigorev/ai_bot_platform/blob/main/backend/app/services/bot_manager.py) реализованы запуск и остановка отдельных ботов. За обращения к языковой модели отвечает [клиент Groq](https://github.com/mihail-grigorev/ai_bot_platform/blob/main/backend/app/services/groq_client.py).

## Data Engineering

**[omniretail-pipeline](https://github.com/mihail-grigorev/omniretail-pipeline) · История заказов**<br>
Как узнать, какой профиль клиента действовал в момент покупки? В [преобразовании на Spark](https://github.com/mihail-grigorev/omniretail-pipeline/blob/main/scripts/spark/etl_greenplum_scd2.py) версии профиля имеют интервалы действия по модели SCD Type 2. Для аналитических запросов спроектирована [витрина ClickHouse](https://github.com/mihail-grigorev/omniretail-pipeline/blob/main/sql/clickhouse/03_wide_flat_mart.sql).

**[sneaker-data-lakehouse](https://github.com/mihail-grigorev/sneaker-data-lakehouse) · Выручка с учётом возвратов**<br>
Связал этапы Bronze, Silver и Gold в [DAG Airflow](https://github.com/mihail-grigorev/sneaker-data-lakehouse/blob/main/dags/sneakers_pipline_dag.py). В [коде PySpark](https://github.com/mihail-grigorev/sneaker-data-lakehouse/blob/main/scripts/silver_to_gold.py) продажи и возвраты агрегируются по бренду и каналу, а дневной результат загружается в PostgreSQL.

## Аналитика данных и BI

**[price_analytics](https://github.com/mihail-grigorev/price_analytics) · Сравнение цен конкурентов**<br>
В командном проекте «Барни» сначала нужно понять, один ли это товар. [Правила сопоставления](https://github.com/mihail-grigorev/price_analytics/blob/main/barni_monitor/domain.py) приводят характеристики к общему формату. [Модель хранения](https://github.com/mihail-grigorev/price_analytics/blob/main/docs/normalization_and_storage.md) показывает, откуда берутся данные для сравнения цен в Superset.

**[ServFlow](https://github.com/mihail-grigorev/ServFlow) · Аналитика сервисных выездов**<br>
В [аналитическом модуле](https://github.com/mihail-grigorev/ServFlow/blob/main/backend/analytics.py) события поступают в ClickHouse для расчёта сводных показателей и временных рядов. В [тестах](https://github.com/mihail-grigorev/ServFlow/blob/main/tests/test_analytics.py) можно посмотреть проверку аналитики.

## Системный анализ

**[person-matching-etl](https://github.com/mihail-grigorev/person-matching-etl) · Как различить тёзок**<br>
Описал, когда связывать записи из двух систем и когда отправлять их на ручную проверку. В [таблице решений](https://github.com/mihail-grigorev/person-matching-etl/blob/main/docs/matching.md) разобрал пороги 0,80 и 0,92. В [проекте Review API](https://github.com/mihail-grigorev/person-matching-etl/blob/main/docs/review-api.md) предусмотрел повтор запроса и конфликт версий.

**[retail-demand-planning](https://github.com/mihail-grigorev/retail-demand-planning) · От продажи до заказа поставщику**<br>
Сопоставил [процессы AS-IS и TO-BE](https://github.com/mihail-grigorev/retail-demand-planning/blob/main/processes/README.md) в BPMN, выделил точки согласования и описал [архитектуру C4](https://github.com/mihail-grigorev/retail-demand-planning/blob/main/architecture/README.md). В [схеме ClickHouse](https://github.com/mihail-grigorev/retail-demand-planning/blob/main/data/schema.sql) разделил рекомендованный и утверждённый объёмы закупки.

**[ilfa-ai-crm](https://github.com/mihail-grigorev/ilfa-ai-crm) · Архитектура CRM**<br>
[Контекст C4](https://github.com/mihail-grigorev/ilfa-ai-crm/blob/main/context/level1.png) определяет границы системы. [Диаграмма последовательности UML](https://github.com/mihail-grigorev/ilfa-ai-crm/blob/main/component/UML_Sequence.png) показывает путь записи о визите, а [ER-диаграмма](https://github.com/mihail-grigorev/ilfa-ai-crm/blob/main/component/ER-DIAGRAM.png) — связи данных в PostgreSQL и ClickHouse.

<details>
<summary><strong>Другие проекты · Серверная разработка и API</strong></summary>

**[medical_center](https://github.com/mihail-grigorev/medical_center) · Связь с врачом**<br>
В [приложении Flask](https://github.com/mihail-grigorev/medical_center/blob/main/backend/app.py) собраны регистрация, авторизация по JWT и обмен сообщениями через Socket.IO.

**[samara-region-site](https://github.com/mihail-grigorev/samara-region-site) · Путеводитель по Самарской области**<br>
В [серверной части](https://github.com/mihail-grigorev/samara-region-site/blob/main/back/main.py) можно посмотреть поиск мест и работу с избранным, в [скрипте переноса](https://github.com/mihail-grigorev/samara-region-site/blob/main/back/sql_to_mongo.py) — преобразование данных из SQL для MongoDB.

**[SecuryVis](https://github.com/mihail-grigorev/SecuryVis) · Учёт рабочего времени**<br>
В [API на Flask](https://github.com/mihail-grigorev/SecuryVis/blob/main/backend/main.py) разделены вход сотрудника и администратора, приём событий и работа с данными организации.

</details>

---

[Исходники профиля](https://github.com/mihail-grigorev/mihail-grigorev)
