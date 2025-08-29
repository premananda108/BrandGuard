# План работ для Фазы 2: Настройка Агента Анализа с MongoDB

**Цель:** Создать workflow, который читает данные из MongoDB, готовит их, отправляет в Google AI для анализа и получает результат.

---

### **Шаг 1: Чтение данных из MongoDB**

Вместо чтения строки из Redis и ее парсинга, мы теперь можем напрямую получить готовый JSON-объект из MongoDB.

1.  Началом workflow может быть триггер, который передает `id` документа, или узел `MongoDB`.
2.  Используйте узел **`MongoDB`** с операцией **`Find One`**, чтобы получить один конкретный документ для анализа.
3.  **Преимущество:** Узел сразу вернет чистый JSON-объект, готовый к работе. Шаги по парсингу и очистке больше не нужны.

---

### **Шаг 2: Подготовка промпта для AI**

Этот шаг остается, но становится проще, так как мы работаем с чистым объектом.

1.  После узла `MongoDB` добавьте узел `Code`.
2.  Вставьте в него следующий код:

```javascript
// Получаем данные из предыдущего узла MongoDB
const data = $input.item.json;

// Формируем текстовый промпт для Gemini
const promptText = `Analyze this brand mention for reputation monitoring:\n\nContent: \"${data.content}\"\nSource: ${data.source}\nDate: ${data.creation_date}\n\nProvide analysis in JSON format:\n{\n  \"sentiment\": {\n    \"score\": [-1 to 1],\n    \"confidence\": [0 to 1],\n    \"emotion\": [\"joy\", \"anger\", \"fear\", \"sadness\", \"surprise\", \"neutral\"]\n  },\n  \"urgency_level\": [1-10],\n  \"key_topics\": [\"topic1\", \"topic2\"],\n  \"crisis_indicators\": [\"indicator1\", \"indicator2\"],\n  \"action_required\": boolean,\n  \"recommended_response\": \"string\",\n  \"business_impact\": {\n    \"category\": [\"product\", \"service\", \"leadership\", \"values\"],\n    \"severity\": [\"low\", \"medium\", \"high\", \"critical\"]\n  }\n}`;

// Возвращаем этот текст в новом поле, чтобы следующий узел мог его использовать
return {
  json: {
    prompt: promptText
  }
};
```

---

### **Шаг 3: Отправка запроса в Google Gemini**

Этот шаг остается практически без изменений.

1.  Добавьте узел `Google Gemini` (или `HTTP Request` для вызова API).
2.  В качестве промпта используйте поле, подготовленное на предыдущем шаге: `{{$json.prompt}}`.

---

### **Шаг 4: Настройка доступа и отладка**

(Этот раздел содержит инструкции по настройке Service Account / OAuth и решению проблем с аутентификацией. Он остается для справки).
