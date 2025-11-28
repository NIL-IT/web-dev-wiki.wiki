### 4.1 Архитектура Backend

```mermaid
graph LR
    A["HTTP Request"] --> B["FastAPI/Django"]
    B --> C["Business Logic / Services"]
    C --> D["Database: PostgreSQL"]
    C --> E["Cache: Redis"]
    C --> F["Task Queue: Celery/RQ"]
    F --> B
    D --> B
    E --> B
```

**Описание схемы:**

1. Сервер принимает HTTP-запросы от Frontend.
2. Обрабатывает бизнес-логику через сервисы.
3. Взаимодействует с PostgreSQL для хранения данных и Redis для кеша.
4. Долгие или асинхронные задачи отправляются в очередь Celery/RQ.

---

### 4.2 Пример FastAPI эндпоинта

```python
from fastapi import FastAPI
from pydantic import BaseModel

app = FastAPI()

class Item(BaseModel):
    name: str
    price: float

items = []

@app.post("/items/")
def create_item(item: Item):
    items.append(item)
    return {"message": "Item created", "item": item}
```

* Используется Pydantic для валидации данных.
* Эндпоинт `/items/` принимает POST-запрос с JSON.

---

### 4.3 Пример Django модели

```python
from django.db import models

class Product(models.Model):
    name = models.CharField(max_length=100)
    price = models.DecimalField(max_digits=10, decimal_places=2)
    created_at = models.DateTimeField(auto_now_add=True)
```

---

### 4.4 Очереди задач (Celery)

```python
from celery import Celery

app = Celery('tasks', broker='redis://localhost:6379/0')

@app.task
def send_email(email):
    print(f"Sending email to {email}")
```

* Асинхронные задачи обрабатываются воркерами, не блокируя основной поток сервера.

---

### 4.5 Чеклист Backend-разработчика

* [ ] Все эндпоинты имеют документацию
* [ ] Валидация данных реализована
* [ ] Ошибки обрабатываются и возвращаются корректные статус-коды
* [ ] Долгие задачи вынесены в очередь
* [ ] Код разделён на модули и сервисы

