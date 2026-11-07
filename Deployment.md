# Инструкция по развертыванию (Deployment)

Данный документ описывает процесс подготовки и запуска сервиса **StarBank Recommendation Service** в рабочей среде.

## 1. Необходимые сервисы и окружение
Для успешного запуска приложения на сервере должны быть установлены:
*   **Java Runtime Environment (JRE) версии 17** или выше.
*   **PostgreSQL** (версия 14 или выше) — используется для хранения динамических правил.
*   Файл базы данных H2 (`transaction.mv.db`) — используется как read-only источник транзакций клиентов.

## 2. Сборка проекта
Для сборки исполняемого JAR-архива выполните следующую команду в корне проекта (где находится файл `mvnw`):
```bash
./mvnw clean package -DskipTests
```
После успешной сборки готовый JAR-файл будет находиться в директории `target/bank-0.0.1-SNAPSHOT.jar`.

## 3. Настройка переменных среды (Environment Variables)
Для безопасного развертывания все чувствительные данные (пароли, токены, URL) должны передаваться через переменные среды, а не храниться в application.properties.

Spring Boot автоматически конвертирует имена свойств в переменные среды: точки заменяются на нижнее подчеркивание, а все буквы становятся заглавными.

Необходимо задать следующие переменные среды:


Переменная среды | Описание | Пример значения
-- | -- | --
`SPRING_DATASOURCE_JDBC_URL` | Путь к файловой базе H2 | `jdbc:h2:file:./db/transaction;IFEXISTS=TRUE;ACCESS_MODE_DATA=r`
`RULES_DATASOURCE_JDBC_URL` | URL подключения к PostgreSQL | `jdbc:postgresql://localhost:5432/rules_db`
`RULES_DATASOURCE_USERNAME` | Логин для PostgreSQL | `admin`
`RULES_DATASOURCE_PASSWORD` | Пароль для PostgreSQL | `qwerty123` (your secure password)
`TELEGRAM_BOT_TOKEN` | Токен вашего Telegram-бота | `123456789:AAH...`

## 4. Подготовка баз данных
PostgreSQL: Создайте пустую базу данных `rules_db`. Схема таблиц (Liquibase) развернется автоматически при первом запуске приложения.

H2: Поместите файл `transaction.mv.db` в папку `db/` рядом с JAR-файлом (или укажите абсолютный путь в переменной `SPRING_DATASOURCE_JDBC_URL`).

## 5. Запуск приложения
Выполните следующую команду в директории, где лежит JAR-файл, предварительно установив все переменные среды:
```bash
java -jar target/bank-0.0.1-SNAPSHOT.jar
```

После запуска приложение будет доступно по адресу `http://localhost:8080`.

Документация Swagger UI: `http://localhost:8080/swagger-ui/index.html`.
