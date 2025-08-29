# Финальный план: Интеграция через нативный узел Google Gemini

Этот документ описывает самый простой и правильный способ интеграции с Google Gemini, используя встроенный узел n8n.

**Новая структура Workflow (всего 2 узла):**
1.  `MongoDB` (читает данные)
2.  `Google Gemini` (отправляет запрос и получает анализ)

---

### **Шаг 1: Получение API ключа из Google AI Studio**

Это новый, более простой способ аутентификации.

1.  Перейдите на сайт [Google AI Studio](https://aistudio.google.com/).
2.  Войдите с помощью вашего Google-аккаунта.
3.  Создайте новый проект (New project) или используйте существующий.
4.  Слева в меню нажмите **`Get API key`**.
5.  Нажмите **`Create API key in new project`** (или в существующем).
6.  Скопируйте сгенерированный длинный ключ. **Сохраните его, это ваш новый пароль.**

---

### **Шаг 2: Настройка Workflow в n8n**

Откройте ваш "Агент Анализа".

1.  **Начальный узел - `MongoDB`:**
    *   Workflow должен начинаться с узла `MongoDB`, который читает один документ для анализа (например, операция `Find One`).
    *   **Узел для парсинга JSON-строки больше не нужен**, так как MongoDB отдает чистый JSON.

2.  **Добавьте узел `Google Gemini`:**
    *   Нажмите `+` после узла `MongoDB`.
    *   Найдите и добавьте узел **`Google Gemini`**.

3.  **Настройте Credential:**
    *   В поле `Credential` выберите `Create New`.
    *   Дайте имя, например `Gemini API Key`.
    *   В поле `API Key` вставьте тот ключ, который вы скопировали из Google AI Studio.
    *   Нажмите `Save`.

4.  **Настройте сам узел:**
    *   **Resource:** `Message`
    *   **Action:** `Message a Model`
    *   **Model:** Выберите модель, например `gemini-1.5-flash-latest`.
    *   В поле **`Text`** вставьте следующее выражение. Оно объединяет наш промпт и текст упоминания из узла MongoDB.

        ```
        Analyze this brand mention for reputation monitoring:

        Content: "{{$node["MongoDB"].json.content}}"
        Source: {{$node["MongoDB"].json.source}}
        Date: {{$node["MongoDB"].json.creation_date}}

        Provide analysis in JSON format:
        {
          "sentiment": {
            "score": [-1 to 1],
            "confidence": [0 to 1],
            "emotion": ["joy", "anger", "fear", "sadness", "surprise", "neutral"]
          },
          "urgency_level": [1-10],
          "key_topics": ["topic1", "topic2"],
          "crisis_indicators": ["indicator1", "indicator2"],
          "action_required": boolean,
          "recommended_response": "string",
          "business_impact": {
            "category": ["product", "service", "leadership", "values"],
            "severity": ["low", "medium", "high", "critical"]
          }
        }
        ```

    *   **Важно:** Убедитесь, что имя узла в выражении `{{$node["MongoDB"].json.content}}` соответствует имени вашего узла MongoDB.

---

### **Шаг 3: Запуск и проверка**

Нажмите кнопку "Execute node" на узле `Google Gemini`. Он должен успешно выполниться и на выходе (вкладка `Output`) выдать ответ от AI, содержащий поле `text` с JSON-анализом.