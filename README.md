# Запуск

Нужны Java 21, Node.js 20+ и PostgreSQL.

1. Запустите PostgreSQL на `localhost:5432` и создайте базу `student-db`. Логин и пароль должны соответствовать `src/main/resources/application.yml`.

2. Из папки проекта запустите бэкенд.

   macOS/Linux:

   ```sh
   sh mvnw spring-boot:run
   ```

   Windows (PowerShell):

   ```powershell
   .\mvnw.cmd spring-boot:run
   ```

3. В другом терминале из той же папки запустите фронтенд. Команда одинаковая для macOS/Linux и Windows:

   ```sh
   node frontend/server.mjs
   ```

4. Откройте http://127.0.0.1:3000.

Начальные учётные записи:

| Роль | Email | Пароль |
| --- | --- | --- |
| Преподаватель (`TEACHER`) | `teacher@example.com` | `teacher` |
| Администратор (`ADMIN`) | `admin@example.com` | `admin` |
| Суперадминистратор (`SUPER_ADMIN`) | `superadmin@example.com` | `superAdmin` |

# Миграции базы данных

Liquibase автоматически применяет миграции при запуске приложения. Главный файл —
`migrations/db.changelog-master.yaml`, изменения схемы находятся
в `migrations/changes/` в корне проекта.

Каждый changeset находится в отдельном файле:

- `000-create-schema.yaml` — схема приложения;
- `001-create-students-sequence.yaml` — последовательность для ID студентов;
- `002-create-students.yaml` — таблица студентов;
- `003-create-users.yaml` — таблица пользователей;
- `004-create-user-roles.yaml` — роли пользователей и связь с пользователями.

Liquibase сначала создаёт `students_schema`, затем последовательность и таблицы.
Имя схемы фиксировано в миграции и настройках JPA/Liquibase: `students_schema`.
Отдельная настройка Hikari не требуется: Spring Boot использует пул соединений
с параметрами по умолчанию. Служебные таблицы `databasechangelog` и
`databasechangeloglock` находятся в существующей схеме `public`.


```sql
BEGIN;
ALTER TABLE students_schema.databasechangelog SET SCHEMA public;
ALTER TABLE students_schema.databasechangeloglock SET SCHEMA public;
COMMIT;
```

Для новой базы перенос не нужен. Пользователь подключения должен иметь право
создавать схемы в базе `student-db`.

# Тесты

macOS/Linux:

```sh
sh mvnw clean verify
```

Windows (PowerShell):

```powershell
.\mvnw.cmd clean verify
```

В `ControllersTest` проверяются вход, CRUD студентов и пользователей, роли и ошибки API. Порог JaCoCo — 80% строк.
Тестовая база H2 также создаётся через Liquibase, после чего Hibernate проверяет схему.
