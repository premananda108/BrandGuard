# Инструкция: Создание Workflow для Дашборда

Этот документ описывает, как создать workflow, который собирает и агрегирует данные из MongoDB для отображения на странице `dashboard.html`. Отчет будет генерироваться "на лету" при обращении к URL.

---

### **Общая схема workflow**

```
[1. Webhook (Триггер)] ---> [2. MongoDB (Агрегация данных)] ---> [3. HTML (Формирование страницы)] ---> [4. Respond to Webhook (Отправка ответа)]
```

---

### **Пошаговая настройка**

Создайте новый, пустой workflow.

#### **Шаг 1: Webhook-триггер**

1.  Добавьте стартовый узел **`Webhook`**.
2.  Он сразу предоставит вам URL-адреса (Test и Production). Вы можете использовать их для доступа к вашему дашборду.

#### **Шаг 2: Агрегация данных в MongoDB**

1.  Подключите узел **`MongoDB`** к выходу узла `Webhook`.
2.  Настройте его:
    *   **Credential:** Ваше подключение к MongoDB.
    *   **Operation:** `Aggregate`
    *   **Collection:** `mentions`
    *   **Aggregation Pipeline:** Убедитесь, что поле находится в режиме **JSON** (НЕ Expression), и вставьте в него следующий код:

```json
```json
{{ [
  {
    "$facet": {
      "mentionsByBrandByDay": [
        { "$project": { "date": { "$dateToString": { "format": "%Y-%m-%d", "date": { "$toDate": { "$multiply": ["$creation_timestamp", 1000] } } } }, "brand_name": 1 } },
        { "$group": { "_id": { "date": "$date", "brand": "$brand_name" }, "count": { "$sum": 1 } } },
        { "$sort": { "_id.date": 1 } },
        { "$project": { "_id": 0, "date": "$_id.date", "brand": "$_id.brand", "count": "$count" } }
      ],
      "sentimentByBrand": [
        { "$project": { "brand_name": 1, "sentiment_category": { "$switch": { "branches": [ { "case": { "$gt": ["$sentiment_score", 0.2] }, "then": "Positive" }, { "case": { "$lt": ["$sentiment_score", -0.2] }, "then": "Negative" } ], "default": "Neutral" } } } },
        { "$group": { "_id": { "brand": "$brand_name", "sentiment": "$sentiment_category" }, "count": { "$sum": 1 } } },
        { "$project": { "_id": 0, "brand": "$_id.brand", "sentiment": "$_id.sentiment", "count": "$count" } }
      ],
      "sourcesByBrand": [
        { "$group": { "_id": { "source": "$source", "brand": "$brand_name" }, "count": { "$sum": 1 } } },
        { "$sort": { "count": -1 } },
        { "$project": { "_id": 0, "source": "$_id.source", "brand": "$_id.brand", "count": "$count" } }
      ]
    }
  },
  {
    "$project": {
      "mentionsByBrandByDay": "$mentionsByBrandByDay",
      "sentimentByBrand": "$sentimentByBrand",
      "sourcesByBrand": "$sourcesByBrand"
    }
  }
] }}
```
```

#### **Шаг 3: Формирование HTML**

1.  После узла `MongoDB` добавьте узел **`HTML`**.
2.  Откройте файл `dashboard.html` в любом текстовом редакторе.
3.  Скопируйте **всё его содержимое** (Ctrl+A, Ctrl+C).
4.  Вставьте скопированный HTML-код в параметр `HTML` в настройках узла `HTML`.
5.  Внутри этого HTML-кода найдите строку `window.dashboardData = ...` и убедитесь, что она выглядит так:

    `window.dashboardData = {{ JSON.stringify($input.item.json) }};`

#### **Шаг 4: Отправка отчета в браузер**

1.  После узла `HTML` добавьте узел **`Respond to Webhook`**.
2.  Настройте его:
    *   **Respond With:** `Expression`
    *   **Expression:** `{{ $json.html }}`
3.  Ниже, в разделе **Options**, раскройте **Response Headers** и добавьте заголовок:
    *   **Name:** `Content-Type`
    *   **Value:** `text/html; charset=utf-8`

---

### **Завершение**

После сохранения и активации этого workflow, при переходе по Production URL вебхука вы будете получать готовую HTML-страницу с дашбордом.