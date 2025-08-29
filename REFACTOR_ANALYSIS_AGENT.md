# Инструкция: Рефакторинг "Агента Анализа" для MongoDB

**Цель:** Адаптировать workflow "Агент Анализа" для работы с реальной структурой данных, получаемой от BrightData, и для сохранения результатов в MongoDB, используя надежную и профессиональную схему с узлом `Merge`.

---

### **Правильная архитектура Workflow**

Цепочка узлов должна выглядеть так:

1.  **`Manual Trigger`**: Получает объект с данными поста от "Оркестратора".
2.  **`Google Gemini`**: Анализирует текст поста.
3.  **`Code (Parse)`**: Обрабатывает ответ от Gemini.
4.  **`Merge`**: Объединяет исходные данные с данными анализа.
5.  **`MongoDB (Save)`**: Сохраняет итоговый объект в MongoDB.

---

### **Пошаговое руководство**

Откройте ваш workflow "Analysis Agent".

#### **Шаг 1: Очистка**

Удалите все узлы, кроме самого первого - **`Manual Trigger`**.

#### **Шаг 2: Настройка узла `Google Gemini`**

1.  Добавьте узел `Google Gemini` и соедините его с `Manual Trigger`.
2.  Настройте его. В поле **`Text`** вставьте следующий промпт, который использует **новые, реальные имена полей** из данных BrightData:

    ```
    Analyze this brand mention for reputation monitoring:

    Content: "{{$json.description}}"
    Source: {{$json.community_name}}
    Date: {{$json.date_posted}}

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

#### **Шаг 3: Настройка узла `Code (Parse)`**

1.  После `Google Gemini` добавьте узел `Code`.
2.  **Цель этого узла** - взять ответ от Gemini и вернуть чистый JSON с анализом.
3.  Вставьте в него этот код:
    ```javascript
    const geminiOutput = $input.item.json;
    const rawText = geminiOutput.content.parts[0].text;

    const firstBraceIndex = rawText.indexOf('{');
    const lastBraceIndex = rawText.lastIndexOf('}');
    let analysisData;
    if (firstBraceIndex !== -1 && lastBraceIndex > firstBraceIndex) {
      const jsonString = rawText.substring(firstBraceIndex, lastBraceIndex + 1);
      analysisData = JSON.parse(jsonString);
    } else {
      throw new Error(`Could not find JSON in response.`);
    }

    // Возвращаем ТОЛЬКО объект с анализом
    return { json: { analysis: analysisData } };
    ```

#### **Шаг 4: Настройка узла `Merge`**

1.  Добавьте узел `Merge` на холст.
2.  **Подключите к нему два входа:**
    *   Проведите линию от узла **`Manual Trigger`** ко входу `Input 1` узла `Merge`.
    *   Проведите линию от узла **`Code (Parse)`** ко входу `Input 2` узла `Merge`.
3.  Настройте узел `Merge`:
    *   **Mode:** `Merge By Position`.

#### **Шаг 5: Настройка узла `MongoDB (Save)`**

1.  После узла `Merge` добавьте финальный узел **`MongoDB`**.
2.  Настройте его:
    *   **Credential:** Выберите ваше подключение к MongoDB.
    *   **Operation:** `Insert One`
    *   **Collection:** `mentions`
    *   **Document:** `{{$json}}`

---

После пересборки workflow по этой схеме он будет готов к работе с реальными данными и будет сохранять их в MongoDB.