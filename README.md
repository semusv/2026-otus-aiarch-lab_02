# Домашнее задание

Многоуровневое проектирование: от C4 Model до спецификации API

## Цель:

спроектировать многоуровневую архитектуру AI-сервиса с использованием диаграмм C4 и спецификации API для согласования интеграции.

## Описание/Пошаговая инструкция выполнения домашнего задания:

Контекст: Продолжаем работу над проектом из первого ДЗ (или выберите свой кейс).

## Шаги выполнения:

1. C2 Container Diagram: Нарисуйте диаграмму контейнеров всей системы. Выделите Frontend, Backend, AI Service, Vector DB, SQL DB.
2. C3 Component Diagram: «Провалитесь» внутрь контейнера AI Service. Покажите его внутренние компоненты (например, Controller, RAG Manager, LLM Client, Prompt Template Factory).
3. Sequence Diagram: Отрисуйте диаграмму последовательности для сценария «Пользователь запрашивает рекомендацию».
4. API Spec: Напишите спецификацию API (в формате YAML/Swagger) для взаимодействия между Backend и AI Service (эндпоинт).

## Формат сдачи:

Ссылка на диаграммы (Draw.io / Structurizr / Holst).
Файл или ссылка на Gist с OpenAPI спецификацией (YAML/JSON).

## Выполненные шаги и артефакты

### Шаг 1. C2 Container Diagram

Визуализация контейнеров системы и их взаимодействий. Выделены обязательные компоненты: `Frontend/Admin`, `Gateway`, `AI Service`, `Vector DB (Qdrant)`, `SQL DB (PostgreSQL)`. Отражены протоколы (HTTP/mTLS, TCP), направления вызовов и вспомогательные системы (`Cache`, `Model Serving`, `ETL`, `Observability`, `Secrets`).
**Файл:** `c2_container.drawio.xml`

[Ссылка на файл drawio](docs/diagrams/c2_container.drawio)

![alt text](docs/diagrams/c2_container.drawio.svg)


### Шаг 2. C3 Component Diagram (AI Service)

Детализация внутренней архитектуры контейнера `AI Service`. Компоненты: `Request Handler`, `Cache Manager`, `Search Orchestrator`, `LLM & Response Builder`, `Audit & Metrics`. Зафиксированы границы ответственности, внутренние потоки данных и зависимости от внешних сервисов.
**Файл:** `c3_ai_service.drawio.xml`
[Ссылка на файл drawio](docs/diagrams/c3_ai_service.drawio)
![alt text](docs/diagrams/c3_ai_service.drawio.svg)



### Шаг 3. Sequence Diagram

Сценарий «Пользователь запрашивает проверку дубликатов». Отражены:

- Основной поток: прием запроса → проверка кэша → эмбеддинг → векторный поиск → ранжирование → генерация ответа LLM.
- Ветки кэширования (Hit/Miss).
- Fallback-режимы: `status: empty` (нет кандидатов), `status: degraded` (LLM недоступен).
- Аудит, запись метрик, сквозная трассировка (`X-Trace-Id`).
  **Файл:** `sequence_search_material.md`

[Ссылка на файл](docs/diagrams/sequence_search_material.md)
```mermaid
sequenceDiagram
    autonumber
    actor Operator as Пользователь НСИ
    participant FE as ERP System
    participant GW as Gateway
    participant RH as AI Service: Request Handler
    participant CM as AI Service: Cache Manager
    participant Cache as Cache (Redis)
    participant SO as AI Service: Search Orchestrator
    participant Model as Model Serving (vLLM/TGI)
    participant VDB as Vector DB (Qdrant)
    participant LLM_RB as AI Service: LLM & Response Builder
    participant Audit as AI Service: Audit & Metrics
    participant SQLDB as SQL DB (PostgreSQL)
    participant Prom as Prometheus

    Operator->>FE: Вводит описание материала
    FE->>GW: POST /api/v1/ai/get_dublicates
    Note right of GW: X-Idempotency-Key, traceId
    GW->>RH: Маршрутизация + аутентификация

    Note over RH,Cache: Шаг 1 — Проверка кэша
    RH->>CM: Проверка кэша (hash запроса)
    CM->>Cache: GET hash(query + filters)
    alt Cache HIT
        Cache-->>CM: Кэшированный результат
        CM-->>RH: Результат из кэша
        RH->>Audit: Логирование (cache hit)
        Audit->>SQLDB: INSERT query_log
        Audit->>Prom: metrics_request_total{status=cache_hit}
        RH-->>GW: 200 OK (from cache)
        GW-->>FE: Рекомендации
        FE-->>Operator: Отображение результатов
    else Cache MISS
        Cache-->>CM: null
        CM-->>RH: Кэш пуст

        rect rgb(255, 248, 240)
            Note over RH,SO: Шаг 2 — Запрос на поиск
            RH->>SO: Запрос на поиск (описание материала)
        end

        rect rgb(240, 255, 240)
            Note over SO,VDB: Шаг 3 — Эмбеддинг + Векторный поиск + Ранжирование
            SO->>Model: Запрос эмбеддинга (Qwen embedding)
            Model-->>SO: Вектор запроса
            SO->>VDB: Search(vector, top_k, threshold)
            VDB-->>SO: Кандидаты [id, score, payload]
        end

        alt Qdrant вернул пустой результат
            rect rgb(255, 200, 200)
                Note over SO,RH: Fallback: status: empty
                SO->>SO: Кандидатов нет
                SO-->>RH: {status: empty, duplicates: [], dublicates: null}
            end
            RH->>Audit: Логирование (empty result)
            Audit->>SQLDB: INSERT query_log (status=empty)
            Audit->>Prom: metrics_request_total{status=empty}
            RH-->>GW: 200 OK {status: empty}
            GW-->>FE: Нет дубликатов
            FE-->>Operator: Сообщение: похожих материалов не найдено
        else Qdrant вернул кандидатов
            SO->>SO: Ранжирование по бизнес-правилам

            rect rgb(230, 230, 250)
                Note over SO,LLM_RB: Шаг 4 — Формирование ответа через LLM
                SO->>LLM_RB: Кандидаты + запрос (формирование ответа)
                LLM_RB->>Model: Вызов LLM (Qwen2.5)
            end

            alt LLM таймаут или ошибка
                rect rgb(255, 220, 200)
                    Note over LLM_RB,RH: Fallback: status: degraded
                    Model-->>LLM_RB: Ошибка / таймаут
                    LLM_RB->>LLM_RB: Сборка ответа без текста рекомендации
                end
                LLM_RB->>CM: Обновление кэша (degraded)
                CM->>Cache: SET hash → результат (TTL)
                LLM_RB-->>SO: {status: degraded, duplicates: [...], dublicates: null}
                SO-->>RH: Результат поиска (degraded)
                RH->>Audit: Логирование (degraded)
                Audit->>SQLDB: INSERT query_log (status=degraded)
                Audit->>Prom: metrics_request_total{status=degraded}
                RH-->>GW: 200 OK {status: degraded, duplicates: [...]}
                GW-->>FE: Частичный результат
                FE-->>Operator: Список дубликатов без текстовой рекомендации
            else LLM успешно ответил
                rect rgb(230, 230, 250)
                    Model-->>LLM_RB: Текст рекомендации
                    LLM_RB->>LLM_RB: Сборка финального ответа
                end

                rect rgb(224, 255, 255)
                    Note over LLM_RB,Cache: Шаг 5 — Обновление кэша
                    LLM_RB->>CM: Обновление кэша (результат)
                    CM->>Cache: SET hash → результат (TTL)
                end

                LLM_RB-->>SO: Рекомендация + список дубликатов
                SO-->>RH: Результат поиска

                rect rgb(255, 255, 224)
                    Note over RH,Prom: Шаг 6 — Логирование и метрики
                    RH->>Audit: Логирование запроса, метрики
                    Audit->>SQLDB: INSERT query_log (status=ok)
                    Audit->>Prom: metrics_request_total{status=ok}
                end

                RH-->>GW: 200 OK {dublicates, duplicates[], status: ok}
                GW-->>FE: JSON-ответ
                FE-->>Operator: Карточка рекомендации с дубликатами
            end
        end
    end
```

### Шаг 4. API Specification (OpenAPI 3.0)

Контракт взаимодействия `Backend ↔ AI Service`. Эндпоинт: `POST /ai/get_duplicates`.

- Схемы запроса/ответа, параметры конфигурации (`top_k`, `similarity_threshold`, `include_summary`).
- Механизмы идемпотентности (`X-Idempotency-Key`) и трассировки.
- Полный набор HTTP-кодов и контракты ошибок (`400`, `429`, `500`, `503`).
  **Файл:** `openapi.yaml`

[Ссылка на файл](docs/api/openapi.yaml)