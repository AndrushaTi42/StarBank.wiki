## 1. Project Summary

Это сервис рекомендаций банковских продуктов для банка «Стар». Сервис анализирует историю транзакций пользователя в базе данных (H2) и на основе заданного набора правил предлагает клиенту персонализированные банковские продукты (Invest 500, Top Saving, Простой кредит). Реализован на Spring Boot с использованием `JdbcTemplate`.

## 2. User Story + NFR/FR

User Story:
Как сотрудник банка, я хочу получать список рекомендованных продуктов для конкретного клиента, чтобы предложить ему персонализированные услуги.

Functional Requirements:
FR-1: Система должна предоставлять эндпоинт `GET /recommendation/{user_id}`.
FR-2: Система должна возвращать пустой список рекомендаций, если клиент не подходит ни под одно правило.
FR-3: Система должна выдавать рекомендацию "Invest 500", если у пользователя есть дебетовый продукт, нет инвестиционного, и сумма пополнений накопительных счетов > 1000.
FR-4: (для Top Saving и Простого кредита аналогично).

Non-Functional Requirements:
NFR-1: Время ответа API не должно превышать 500 мс.
NFR-2: База данных должна использоваться в режиме `READ_ONLY` (только для чтения).

## 3. Traceability Matrix

ID Требования | Описание | Ссылка на Issue в GitHub | Статус
-- | -- | -- | --
FR-1 | Эндпоинт `GET /recommendation/{user_id}` | #1 | Done
FR-3 | Правила `RecommendationRuleSet` | #2 | Done
NFR-2 | БД `READ_ONLY` | #3 | Done
FR-5 | Эндпоинт `POST /rule` для создания правил | #9 | Done
FR-6 | Эндпоинт `GET /rule` для получения списка | #9 | Done
FR-7 | Эндпоинт `DELETE /rule/{id}` | #9 | Done
NFR-3 | Динамические правила в отдельной БД PostgreSQL | #7 | Done
NFR-4 | Кеширование запросов (Caffeine) | #11 | Done
FR-8 | Команда `/recommend` в Telegram-боте | #12 | Done
FR-9 | Сбор статистики и `GET /rule/stats` | #13 | Done
FR-10 | Сброс кеша `POST /management/clear-caches` | #14 | Done
FR-11 | Информация о сборке `GET /management/info` | #14 | Done
NFR-5 | Атомарность счетчиков (защита от race condition) | #13 | Done
NFR-6 | Удаление статистики при удалении правила | #13 | Done







## 4. Component & Activity

Component Diagram:
<img width="2420" height="900" alt="deepseek_mermaid_20261107_5b57e3" src="https://github.com/user-attachments/assets/6b4ae355-a0f8-4a30-bd21-9a56aca38b21" />

Activity Diagram:

<img width="900" height="1400" alt="deepseek_mermaid_20261107_cef5c6" src="https://github.com/user-attachments/assets/1494d0e1-621c-4d5a-acc4-1cb59ab132e0" />


Use Case Diagram:

<img width="664" height="590" alt="Снимок экрана 2026-11-07 в 17 43 39" src="https://github.com/user-attachments/assets/eecb3054-2fb6-453f-8c48-3fa7658cfd27" />



## 5. Документ REST API

Сервис предоставляет один публичный эндпоинт для получения рекомендаций по банковским продуктам.

 Получить рекомендации для пользователя
Метод: GET
Путь: `/recommendation/{user_id}`

Path Variable:

 `user_id (UUID)` — уникальный идентификатор пользователя.


Успешный ответ (HTTP 200 OK):

```HTTP
{
  "user_id": "1f9b149c-6577-448a-bc94-16bea229b71a",
  "recommendations": [

    {
      "id": "ab138afb-f3ba-4a93-b74f-0fcee86d447f",
      "name": "Простой кредит",
      "text": "Откройте мир выгодных кредитов с нами! Ищете способ быстро и..."
    },

    {
      "id": "59efc529-2fff-41af-baff-90ccd7402925",
      "name": "Top Saving",
      "text": "Откройте свою собственную «Копилку» с нашим банком! «Копилка» — это..."
    }
  ]
}
```


Успешный ответ, если нет подходящих продуктов (HTTP 200 OK):
```HTTP
{
  "user_id": "fa9fd2e9-2c06-4336-a32e-bdec6e0c9cfb",
  "recommendations": []
}
```


Ответ с ошибкой, если пользователь не найден (HTTP 404 Not Found):
```HTTP
Пользователь с ID 00000000-0000-0000-0000-000000000000 не найден
```


Живая документация Swagger 

При локальном запуске проекта интерактивная документация доступна по адресу: `http://localhost:8080/swagger-ui/index.html`

<img width="750" height="820" alt="Снимок экрана 2026-11-01 в 22 10 22" src="https://github.com/user-attachments/assets/5c1749d6-4ed2-4c47-ac19-763bccc42753" />


## 6. Требования по развертыванию


Склонировать репозиторий.

Положить файл `transaction.mv.db` в папку `db/` в корне проекта.

Запустить проект через `./mvnw spring-boot:run`.

Приложение доступно на порту `8080`.


<img width="1505" height="770" alt="Снимок экрана 2026-11-06 в 20 22 58" src="https://github.com/user-attachments/assets/0522f738-82f1-43a9-aa57-243ed14fd40b" />

