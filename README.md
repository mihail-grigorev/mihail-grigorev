<p align="center">
  <picture>
    <source media="(max-width: 600px)" srcset="./assets/readme/hero-small.png">
    <img src="./assets/readme/hero.png" width="100%" alt="Михаил Григорьев — AI, Data Engineering, аналитика данных и системный анализ">
  </picture>
</p>

Начинал с бэкенда на **Python**. Сейчас проектирую системы, готовлю данные для аналитики и встраиваю AI в сервисы.

В [проекте по закупкам](https://github.com/mihail-grigorev/retail-demand-planning) я учёл, что **нулевые продажи могут означать пустую полку**. Для таких дней прототип оценивает спрос по дням, когда товар был в наличии.

**[Написать мне в Telegram](https://t.me/grigoriev_mihail)**

<p>
  <picture>
    <source media="(max-width: 600px)" srcset="./assets/readme/ai-small.svg">
    <img src="./assets/readme/ai.svg" width="100%" alt="AI и языковые модели · Python, Ollama, Gemini">
  </picture>
</p>

<img src="./assets/readme/ilfa.svg" width="24" alt="Значок Ильфа">  **[Ильфа · CRM для сети клиник](https://github.com/mihail-grigorev/ilfa-ai-crm)**<br>
Сервис готовит [сценарий звонка](https://github.com/mihail-grigorev/ilfa-ai-crm/blob/main/code/backend/app/services/call_script.py) после визита пациента. Перед запросом к языковой модели он [маскирует идентификаторы пациента](https://github.com/mihail-grigorev/ilfa-ai-crm/blob/main/code/backend/app/services/pii_guard.py). Если модель недоступна, [анализ продолжается по заданным правилам](https://github.com/mihail-grigorev/ilfa-ai-crm/blob/main/code/backend/app/services/llm_service.py).

<img src="./assets/readme/aibot.svg" width="24" alt="Значок AI Bot Platform">  **[Платформа Telegram-ботов](https://github.com/mihail-grigorev/ai_bot_platform)**<br>
Из одной панели можно [запускать и останавливать ботов](https://github.com/mihail-grigorev/ai_bot_platform/blob/main/backend/app/services/bot_manager.py), задавать каждому свои инструкции и подключать оператора к переписке.

<p>
  <picture>
    <source media="(max-width: 600px)" srcset="./assets/readme/data-small.svg">
    <img src="./assets/readme/data.svg" width="100%" alt="Инженерия данных · Airflow, Spark, Kafka">
  </picture>
</p>

**[Продажи и возвраты интернет-магазина](https://github.com/mihail-grigorev/sneaker-data-lakehouse)**<br>
Настроил ежедневную обработку заказов. В [итоговой витрине](https://github.com/mihail-grigorev/sneaker-data-lakehouse/blob/main/scripts/silver_to_gold.py) можно сравнить выручку за вычетом возвратов по брендам и каналам продаж.

<img src="./assets/readme/omniretail.svg" width="24" alt="Значок OmniRetail">  **[OmniRetail · История заказов](https://github.com/mihail-grigorev/omniretail-pipeline)**<br>
Если клиент изменил профиль, в отчёте по старой покупке важны данные на дату заказа. Для этого я [связал каждый заказ с нужной версией профиля](https://github.com/mihail-grigorev/omniretail-pipeline/blob/main/scripts/spark/etl_greenplum_scd2.py).

<p>
  <picture>
    <source media="(max-width: 600px)" srcset="./assets/readme/bi-small.svg">
    <img src="./assets/readme/bi.svg" width="100%" alt="Аналитика данных и BI · SQL, ClickHouse, Superset">
  </picture>
</p>

**[Мониторинг цен конкурентов](https://github.com/mihail-grigorev/price_analytics)** · командный проект<br>
Чтобы сравнивать одинаковые товары из разных магазинов, команда привела характеристики к единому формату. В [тестовой выборке](https://github.com/mihail-grigorev/price_analytics/blob/main/docs/matching_full.csv) система автоматически сопоставила **41 из 46 предложений**. Остальные 5 передала на ручную проверку.

<img src="./assets/readme/servflow.png" width="24" alt="Значок ServFlow">  **[ServFlow · Сервисные выезды](https://github.com/mihail-grigorev/ServFlow)**<br>
Для диспетчера важны и динамика заявок, и защита от повторного назначения. В проекте есть [отчёты по событиям](https://github.com/mihail-grigorev/ServFlow/blob/main/backend/analytics.py) и [проверки на дубли](https://github.com/mihail-grigorev/ServFlow/blob/main/tests/test_duplicate_dispatch.py), в том числе при одновременных запросах.

<p>
  <picture>
    <source media="(max-width: 600px)" srcset="./assets/readme/analysis-small.svg">
    <img src="./assets/readme/analysis.svg" width="100%" alt="Системный анализ · C4, BPMN, UML">
  </picture>
</p>

**[Планирование закупок в рознице](https://github.com/mihail-grigorev/retail-demand-planning)** · учебный проект<br>
Сопоставил текущий и целевой процессы в [пяти BPMN-моделях](https://github.com/mihail-grigorev/retail-demand-planning/blob/main/processes/README.md). В [архитектуре C4](https://github.com/mihail-grigorev/retail-demand-planning/blob/main/architecture/README.md) показал, где система рассчитывает заказ, а закупщик утверждает объём. [Пять тестов](https://github.com/mihail-grigorev/retail-demand-planning/blob/main/prototype/test_rules.py) проверяют восстановление спроса, учёт остатков, ограничения поставщика и порог ошибки прогноза.

**[Как не объединить данные двух тёзок](https://github.com/mihail-grigorev/person-matching-etl)** · проектирование<br>
Описал, когда можно автоматически связать записи из кадровой и проектной систем, а когда нужен человек. В [проекте API](https://github.com/mihail-grigorev/person-matching-etl/blob/main/docs/review-api.md) предусмотрел случай, когда два специалиста одновременно меняют одну карточку.

<p>
  <picture>
    <source media="(max-width: 600px)" srcset="./assets/readme/backend-small.svg">
    <img src="./assets/readme/backend.svg" width="100%" alt="Бэкенд и API · Flask, REST API, MongoDB">
  </picture>
</p>

В первых проектах я отвечал за серверную часть.

- <img src="./assets/readme/medical.svg" width="24" alt="Значок Медицинский центр">  **[Медицинский центр](https://github.com/mihail-grigorev/medical_center)** — вход в личный кабинет и обмен сообщениями с врачом.
- <img src="./assets/readme/samara.png" width="24" alt="Значок Самарская область">  **[Путеводитель по Самарской области](https://github.com/mihail-grigorev/samara-region-site)** — поиск мест, избранное и перенос данных между базами.
- **[SecuryVis](https://github.com/mihail-grigorev/SecuryVis)** — учёт рабочего времени и разделение доступа сотрудников и администраторов.

---

[Связаться в Telegram](https://t.me/grigoriev_mihail) · [Исходники профиля](https://github.com/mihail-grigorev/mihail-grigorev)
