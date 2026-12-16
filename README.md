<p align="center">
  <a href="https://github.com/mihail-grigorev/retail-demand-planning"><img src="./assets/readme/order.svg" width="100%" alt="Михаил Григорьев. Пример расчёта закупки — при потребности 186,9 пачки нужно заказать 16 коробок по 12 пачек."></a>
</p>

Проектирую процессы и API, пишу на Python и SQL, собираю витрины данных. Мне интересно, как правило из разговора с заказчиком превращается в условие в коде и как проверить, что оно работает.

Например, **почему заказать 192 пачки кофе, если нужно 186,9?** Поставщик отгружает коробками по 12. В учебном проекте я связал [условия закупки](https://github.com/mihail-grigorev/retail-demand-planning/blob/main/docs/requirements.md), [расчёт](https://github.com/mihail-grigorev/retail-demand-planning/blob/main/prototype/forecast_and_procurement_engine.py) и [пять тестов](https://github.com/mihail-grigorev/retail-demand-planning/blob/main/prototype/test_rules.py). Один из них проверяет именно это округление.

## Проекты и навыки

В каждом разделе собраны работы одного профессионального направления. Название проекта ведёт в репозиторий, ссылки в описании открывают конкретные схемы, код или тесты.

### Системный и бизнес-анализ

**[person-matching-etl](https://github.com/mihail-grigorev/person-matching-etl) · Как различить тёзок**<br>
Описал, когда связывать записи из двух систем и когда отправлять их на ручную проверку. В [таблице решений](https://github.com/mihail-grigorev/person-matching-etl/blob/main/docs/matching.md) разобрал пороги 0,80 и 0,92. В [проекте Review API](https://github.com/mihail-grigorev/person-matching-etl/blob/main/docs/review-api.md) предусмотрел повтор запроса и конфликт версий.

**[retail-demand-planning](https://github.com/mihail-grigorev/retail-demand-planning) · От продажи до заказа поставщику**<br>
Сопоставил [процессы AS-IS и TO-BE](https://github.com/mihail-grigorev/retail-demand-planning/blob/main/processes/README.md) в BPMN, выделил точки согласования и описал [архитектуру C4](https://github.com/mihail-grigorev/retail-demand-planning/blob/main/architecture/README.md). В [схеме ClickHouse](https://github.com/mihail-grigorev/retail-demand-planning/blob/main/data/schema.sql) разделил рекомендованный и утверждённый объёмы закупки.

**[ilfa-ai-crm](https://github.com/mihail-grigorev/ilfa-ai-crm) · CRM для сети клиник**<br>
В проекте можно проследить путь данных о визите от [диаграммы последовательности UML](https://github.com/mihail-grigorev/ilfa-ai-crm/blob/main/component/UML_Sequence.png) и [модели данных](https://github.com/mihail-grigorev/ilfa-ai-crm/blob/main/component/ER-DIAGRAM.png) до [ночного расчёта в Airflow](https://github.com/mihail-grigorev/ilfa-ai-crm/blob/main/code/airflow/dags/ilfa_nightly.py). Отдельный [модуль обработки данных](https://github.com/mihail-grigorev/ilfa-ai-crm/blob/main/code/backend/app/services/pii_guard.py) маскирует идентификаторы перед обращением к языковой модели.

### Инженерия данных и хранилища

**[omniretail-pipeline](https://github.com/mihail-grigorev/omniretail-pipeline) · История заказов**<br>
Как узнать, какой профиль клиента действовал в момент покупки? В [преобразовании на Spark](https://github.com/mihail-grigorev/omniretail-pipeline/blob/main/scripts/spark/etl_greenplum_scd2.py) версии профиля имеют интервалы действия по модели SCD Type 2. Для аналитических запросов спроектирована [витрина ClickHouse](https://github.com/mihail-grigorev/omniretail-pipeline/blob/main/sql/clickhouse/03_wide_flat_mart.sql).

**[sneaker-data-lakehouse](https://github.com/mihail-grigorev/sneaker-data-lakehouse) · Выручка с учётом возвратов**<br>
Связал этапы Bronze, Silver и Gold в [DAG Airflow](https://github.com/mihail-grigorev/sneaker-data-lakehouse/blob/main/dags/sneakers_pipline_dag.py). В [коде PySpark](https://github.com/mihail-grigorev/sneaker-data-lakehouse/blob/main/scripts/silver_to_gold.py) продажи и возвраты агрегируются по бренду и каналу, а дневной результат загружается в PostgreSQL.

### Аналитика, BI и машинное обучение

**[price_analytics](https://github.com/mihail-grigorev/price_analytics) · Сравнение цен конкурентов**<br>
В командном проекте «Барни» сначала нужно понять, один ли это товар. [Правила сопоставления](https://github.com/mihail-grigorev/price_analytics/blob/main/barni_monitor/domain.py) приводят характеристики к общему формату. [Модель хранения](https://github.com/mihail-grigorev/price_analytics/blob/main/docs/normalization_and_storage.md) показывает, откуда берутся данные для сравнения цен в Superset.

**[receiptAI](https://github.com/mihail-grigorev/receiptAI) · Рекомендации по чекам**<br>
В командном исследовании из синтетического чека скрывали один товар и проверяли, попадёт ли он в три рекомендации. Здесь можно изучить [сравнение алгоритмов](https://github.com/mihail-grigorev/receiptAI/blob/main/research/methods/compare.py), [план пилота](https://github.com/mihail-grigorev/receiptAI/blob/main/research/business/pilot.md) и [отчёт](https://github.com/mihail-grigorev/receiptAI/blob/main/final/report.pdf). Влияние на продажи ещё предстоит измерить.

**[intro-profession](https://github.com/mihail-grigorev/intro-profession) · Анализ ассортимента**<br>
В Loginom исследовал продажи и разделил товары по вкладу в результат и стабильности спроса. В репозитории есть [разбор ABC–XYZ-анализа](https://github.com/mihail-grigorev/intro-profession/blob/main/reflection3.md) и [ноутбук с примером REST API](https://github.com/mihail-grigorev/intro-profession/blob/main/rest_api_demo.ipynb).

### Серверная разработка и интеграции

**[ServFlow](https://github.com/mihail-grigorev/ServFlow) · Выезды сервисных инженеров**<br>
[Правила обработки заявки](https://github.com/mihail-grigorev/ServFlow/blob/main/backend/rules_engine.py) помогают определить оборудование и проверить гарантию. [Тест повторного назначения](https://github.com/mihail-grigorev/ServFlow/blob/main/tests/test_duplicate_dispatch.py) показывает, как проверяется защита от дублей.

**[ai_bot_platform](https://github.com/mihail-grigorev/ai_bot_platform) · Управление Telegram-ботами**<br>
В [асинхронном менеджере](https://github.com/mihail-grigorev/ai_bot_platform/blob/main/backend/app/services/bot_manager.py) реализованы запуск и остановка отдельных ботов. За обращения к языковой модели отвечает [клиент Groq](https://github.com/mihail-grigorev/ai_bot_platform/blob/main/backend/app/services/groq_client.py).

**[medical_center](https://github.com/mihail-grigorev/medical_center) · Связь с врачом**<br>
В [приложении Flask](https://github.com/mihail-grigorev/medical_center/blob/main/backend/app.py) собраны регистрация, авторизация по JWT и обмен сообщениями через Socket.IO.

**[samara-region-site](https://github.com/mihail-grigorev/samara-region-site) · Путеводитель по Самарской области**<br>
В [серверной части](https://github.com/mihail-grigorev/samara-region-site/blob/main/back/main.py) можно посмотреть поиск мест и работу с избранным, в [скрипте переноса](https://github.com/mihail-grigorev/samara-region-site/blob/main/back/sql_to_mongo.py) — преобразование данных из SQL для MongoDB.

**[SecuryVis](https://github.com/mihail-grigorev/SecuryVis) · Учёт рабочего времени**<br>
В [API на Flask](https://github.com/mihail-grigorev/SecuryVis/blob/main/backend/main.py) разделены вход сотрудника и администратора, приём событий и работа с данными организации.

---

[Все публичные репозитории](https://github.com/mihail-grigorev?tab=repositories&type=public) · [Исходники этого профиля](https://github.com/mihail-grigorev/mihail-grigorev)
