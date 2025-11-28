### 3.1 Что такое React

* React — библиотека для создания интерфейсов.
* Основные понятия: **компоненты**, **props**, **state**, **events**, **hooks**.

---

### 3.2 Структура React-компонента

```javascript
import React, { useState } from 'react';

function Counter() {
  const [count, setCount] = useState(0);

  return (
    <div>
      <h1>Счетчик: {count}</h1>
      <button onClick={() => setCount(count + 1)}>Увеличить</button>
    </div>
  );
}

export default Counter;
```

**Объяснение:**

* `useState` — хук состояния компонента.
* `count` хранит текущее значение.
* `setCount` обновляет значение.
* При клике на кнопку вызывается функция увеличения счетчика.

---

### 3.3 Поток данных в React

```mermaid
graph LR
    A["Backend API"] --> B["Frontend: React Component"]
    B --> C["UI: DOM"]
    B --> D["State/Props"]
```

**Описание схемы:**

1. React-компонент получает данные с Backend через API.
2. State и Props управляют отображением данных в UI.
3. UI отображает актуальное состояние компонента пользователю.

---

### 3.4 Работа с API

```javascript
useEffect(() => {
  fetch('https://api.example.com/data')
    .then(res => res.json())
    .then(data => setData(data));
}, []);
```

* `useEffect` — выполняет побочные эффекты после рендера.
* Используется для запроса данных с сервера.

---

### 3.5 Организация проекта

* `src/components/` — компоненты
* `src/pages/` — страницы
* `src/services/` — функции для работы с API
* `src/styles/` — стили

---

### 3.6 Чеклист Frontend-разработчика

* [ ] Каждый компонент имеет смысловое имя
* [ ] State минимален и управляем
* [ ] Props используются для передачи данных
* [ ] Все API-запросы обрабатываются с ошибками
* [ ] Код читаем и отформатирован
