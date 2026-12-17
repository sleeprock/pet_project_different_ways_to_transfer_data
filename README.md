# Разные способы трансфера из OLTP → OLAP

- ✉️ Вопросы, обучение, консультации по Data Engineering — пиши в
  личку: https://korsak0v.notion.site/Data-Engineer-185c62fdf79345eb9da9928356884ea0
- 💥 Аналог Notion (если не работает ссылка выше) — https://www.dataengineers.pro/mentors/korsakov-ivan
- [Видео](https://youtu.be/EdUMzx7SCyQ) — https://youtu.be/EdUMzx7SCyQ

## О видео

🔥 Как правильно организовать ETL и переносить данные из OLTP в OLAP? Разбираемся на практике, какие инструменты можно использовать, как устроено перемещение данных и на что важно обращать внимание Data Engineer.

В этом [видео](https://youtu.be/EdUMzx7SCyQ) на примере PostgreSQL → ClickHouse рассмотрим 7 разных способов переноса данных: от встроенных возможностей ClickHouse и обычного Python до DuckDB, Pandas, Polars и Apache Spark. Покажу, как реализовать одну и ту же задачу разными инструментами и в чём заключаются основные различия между подходами.

💡 Перенос данных — это не просто SELECT из одной базы и INSERT в другую. Важно понимать, что происходит с данными физически: как они проходят через сеть, где материализуются, сколько оперативной памяти занимают и какие ресурсы требуются для выполнения ETL-процесса. Именно эти детали часто остаются за пределами обычных примеров.

В видео покажу:
- как устроен типовой pipeline переноса данных из OLTP в OLAP;
- как использовать PostgreSQL Table Function в ClickHouse;
- как создать таблицу в ClickHouse с PostgreSQL Engine;
- как организовать перенос данных с помощью обычного Python;
- как использовать DuckDB для работы с PostgreSQL и ClickHouse;
- как реализовать перенос данных через Pandas и Polars;
- как использовать Apache Spark для переноса данных;
- чем отличаются подходы с точки зрения сетевой нагрузки и использования оперативной памяти;
- что происходит с данными при десериализации, материализации и сериализации;
- почему важно учитывать часовые пояса при переносе данных;
- как оценивать ETL-процессы с точки зрения потребления RAM, CPU, Disk и стоимости инфраструктуры;
- какие инструменты выбирать в зависимости от задачи и объёма данных.

📦 Код проекта и примеры из видео:
https://github.com/k0rsakov/pet_project_different_ways_to_transfer_data

✉️ Вопросы, обучение и консультации по Data Engineering — пиши:
https://korsak0v.notion.site/Data-Engineer-185c62fdf79345eb9da9928356884ea0

💥 Альтернативная ссылка на менторство:
https://www.dataengineers.pro/mentors/korsakov-ivan

Мои соцсети и полезные ссылки:
- Менторство по Data Engineering — https://korsak0v.notion.site/Data-Engineer-185c62fdf79345eb9da9928356884ea0
- TG-канал — https://t.me/DataLikeQWERTY
- Instagram — https://www.instagram.com/i__korsakov/
- Habr — https://habr.com/ru/users/k0rsakov/publications/articles/

Таймкоды:
- 00:00 — Начало
- 01:11 — Объяснение типовой задачи дата-инженера
- 04:11 — Разбор инфраструктуры
- 04:48 — Инициализация таблицы и исследование проблематики
- 11:13 — Изучение ClickHouse ручек для работы
- 13:18 — Использование PostgreSQL Source в ClickHouse (FROM)
- 19:50 — Использование PostgreSQL Engine в ClickHouse
- 25:14 — Реализация ETL через Python
- 33:28 — Реализация ETL через DuckDB
- 37:57 — Реализация ETL через Pandas
- 41:54 — Реализация ETL через Polars
- 45:00 — Реализация ETL через Apache Spark
- 51:53 — Резюме и рекомендации 

#dataengineering #dataengineer #etl #postgresql #clickhouse #python #duckdb #pandas #polars #spark #apache spark #базыданных #переносданных #petproject

## О проекте

Запуск виртуального окружения для работы:

```bash
uv sync
```

Для запуска контейнеров с PostgreSQL и ClickHouse, выполните команду:

```bash
docker-compose up -d
```

### Как воссоздать демо-стенд

1) Создать виртуальное окружение через `uv`
2) Поднять инфраструктуру через Docker
3) Выполнить код [00_init_user_table_pg_ch.py](methods/00_init_user_table_pg_ch.py)
    - Можете параметризировать его самостоятельно
    - У вас будут созданы все таблицы необходимые для исследования
4) Создать подключение к БД через DBeaver или другой обозреватель
5) Выполнять примеры с `01 ... 07` в любом порядке. Все примеры изолированы и независимы.

## Полезные ссылки

- Мои видео:
  - [Лучший пет-проект для дата-инженера (The best pet-project for a data-engineer)](https://youtu.be/MQPHgUQvKnI)
  - [DuckDB: Ультимативный гайд за 2 часа. Полное погружение](https://youtu.be/9L63L__fX0k)
  - [Как задеплоить PostgreSQL на VDS | Docker + GitHub Actions для Data Engineer](https://youtu.be/9QX7HyQwLXI)
  - [Docker для Data Engineering: от простого контейнера до Airflow и DockerOperator](https://youtu.be/e2g-6Np6t20)
- Общие ссылки:
  - https://clickhouse.com/docs/reference/functions/table-functions/postgresql
  - https://clickhouse.com/docs/reference/engines/table-engines/integrations/postgresql
  - https://mvnrepository.com/artifact/org.postgresql/postgresql/42.7.14
  - https://mvnrepository.com/artifact/com.clickhouse/clickhouse-jdbc/0.9.8
  - https://duckdb.org/
