### 7.1 Что такое API

* API (Application Programming Interface) — интерфейс для взаимодействия между различными системами.
* В веб-разработке чаще используются **REST API**:

  * HTTP методы: `GET`, `POST`, `PUT`, `PATCH`, `DELETE`
  * Статусы: 200, 201, 400, 404, 500
  * Формат данных: JSON

---

### 7.2 Пример простого REST API на FastAPI

```python
from fastapi import FastAPI
from pydantic import BaseModel

app = FastAPI()

class User(BaseModel):
    name: str
    email: str

users = []

@app.post("/users/")
def create_user(user: User):
    users.append(user)
    return {"message": "User created", "user": user}
```

* `POST /users/` создаёт нового пользователя.
* Pydantic проверяет структуру JSON.

---

### 7.3 Поток данных веб-приложения

```mermaid
graph LR
    A["Frontend: React"] --> B["HTTP Request"]
    B --> C["Backend: FastAPI/Django"]
    C --> D["Business Logic"]
    D --> E["Database: PostgreSQL"]
    D --> F["Cache: Redis"]
    D --> G["Task Queue: Celery/RQ"]
    G --> C
    E --> C
    F --> C
    C --> H["Frontend: React"]
```

**Описание схемы:**

1. Пользователь взаимодействует с Frontend.
2. Frontend отправляет HTTP-запрос к Backend.
3. Backend обрабатывает данные через бизнес-логику, обращается к БД, кэшу или очередям.
4. Результат возвращается на Frontend.

---

### 7.4 Принципы организации архитектуры

* Разделение на **слои**:

  * `routes/controllers` — маршруты
  * `services` — бизнес-логика
  * `repositories` — работа с БД
* Использовать **модули и пакеты** для структуры проекта.
* В Frontend разделять **компоненты**, **страницы**, **сервисы для API**.

---

### 7.5 Советы по API

* Всегда возвращать корректные **HTTP-коды**.
* Использовать **единую структуру ответа** (`data`, `error`).
* Обрабатывать исключения и ошибки на сервере.
* Документировать API (FastAPI автоматически генерирует Swagger / Redoc).

---

### 7.6 Чеклист для архитектуры и API

* [ ] API корректно обрабатывает все запросы
* [ ] Все слои отделены: маршруты, логика, БД
* [ ] Ошибки возвращаются с понятным сообщением
* [ ] Frontend и Backend согласованы по формату данных
* [ ] Есть документация для API

---
