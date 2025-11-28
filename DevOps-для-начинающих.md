### 5.1 Что такое DevOps

* DevOps — культура объединения разработки и эксплуатации.
* Основные цели: ускорить выпуск продукта, повысить стабильность и автоматизировать процессы.

---

### 5.2 Docker и контейнеризация

* Контейнеры позволяют упаковать приложение со всеми зависимостями.
* Пример Dockerfile для FastAPI:

```dockerfile
FROM python:3.11-slim

WORKDIR /app

COPY requirements.txt .

RUN pip install --no-cache-dir -r requirements.txt

COPY . .

CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

* Docker Compose для запуска Backend + PostgreSQL + Redis:

```yaml
version: '3.9'
services:
  backend:
    build: .
    ports:
      - "8000:8000"
    depends_on:
      - db
      - redis
  db:
    image: postgres:15
    environment:
      POSTGRES_USER: user
      POSTGRES_PASSWORD: password
      POSTGRES_DB: app_db
  redis:
    image: redis:7
```

---

### 5.3 Поток работы DevOps (схема)

```mermaid
graph LR
    A["Developer"] --> B["Git Repository"]
    B --> C["CI/CD Pipeline"]
    C --> D["Build & Test"]
    D --> E["Deploy to Staging"]
    E --> F["Production Environment"]
```

**Описание схемы:**

1. Разработчик пушит код в Git.
2. CI/CD автоматически запускает сборку и тесты.
3. Если всё успешно, билд деплоится на staging/production.

---

### 5.4 CI/CD базовый пример

* GitHub Actions workflow для Python/FastAPI:

```yaml
name: CI

on: [push, pull_request]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Set up Python
        uses: actions/setup-python@v4
        with:
          python-version: 3.11
      - name: Install dependencies
        run: pip install -r requirements.txt
      - name: Run tests
        run: pytest
```

---

### 5.5 Практические советы DevOps

* Использовать `.env` файлы для переменных окружения.
* Логи и мониторинг — ключ к стабильности.
* Всегда тестировать CI/CD workflow на staging.

---

### 5.6 Чеклист DevOps новичка

* [ ] Контейнеризация приложения выполнена
* [ ] Все сервисы запускаются через Docker Compose
* [ ] CI/CD настроен и выполняет сборку и тесты
* [ ] Переменные окружения корректно настроены
* [ ] Логи собираются и доступны для просмотра
