# План работ для Фазы 3: Обработка и сохранение анализа в MongoDB

**Цель:** Взять ответ от AI, обработать его и обновить существующий документ в MongoDB, обогатив его данными анализа.

**Структура Workflow (финальная):**
1.  `MongoDB` (читает исходные данные)
2.  `Google Gemini` (получает анализ)
3.  `Code` (парсит ответ AI и сливает данные)
4.  `MongoDB` (обновляет документ в базе) <-- **Финальный, правильный шаг**

---

### **Шаг 1: Разбор ответа от AI и слияние данных**

*Этот шаг остается без изменений. Он не зависит от базы данных.*

1.  После узла `Google Gemini` добавьте новый узел `Code`.
2.  Вставьте в него следующий код, чтобы извлечь JSON из ответа AI и добавить его к исходным данным:

```javascript
// Получаем исходные данные из самого первого узла (MongoDB Find One)
const originalData = $node["MongoDB"].json;

// Получаем весь объект ответа от Gemini
const geminiOutput = $input.item.json;

// Извлекаем сырой текст ответа
const rawText = geminiOutput.content.parts[0].text;

// Надежный парсинг JSON из текста
const firstBraceIndex = rawText.indexOf('{');
const lastBraceIndex = rawText.lastIndexOf('}');
let analysisData;
if (firstBraceIndex !== -1 && lastBraceIndex > firstBraceIndex) {
  const jsonString = rawText.substring(firstBraceIndex, lastBraceIndex + 1);
  try {
    analysisData = JSON.parse(jsonString);
  } catch (e) {
    throw new Error(`Failed to parse JSON: ${e.message}. String was: ${jsonString}`);
  }
} else {
  throw new Error(`Could not find JSON in response. Raw text was: ${rawText}`);
}

// Добавляем результаты анализа в исходный объект
originalData.analysis = analysisData;

// Возвращаем финальный, обогащенный объект
return { json: originalData };
```

---

### **Шаг 2: Обновление документа в MongoDB**

Это финальный и самый правильный способ сохранить наши обогащенные данные.

1.  После узла `Code` (который сливает данные) добавьте новый узел **`MongoDB`**.
2.  Настройте его следующим образом:
    *   **Credential:** Выберите ваше рабочее подключение к MongoDB.
    *   **Operation:** `Update One`
    *   **Collection:** `mentions`
    *   **Filter (вставьте как выражение):** `{{ { "id": $json.id } }}`
        *   *Это выражение говорит MongoDB найти один документ в коллекции, у которого поле `id` совпадает с `id` из наших данных.*
    *   **Update (вставьте как выражение):** `{{ { "$set": { "analysis": $json.analysis, "processed_timestamp": $now.toISO() } } }}`
        *   *Это выражение говорит MongoDB обновить найденный документ, добавив или перезаписав поля `analysis` и `processed_timestamp`.*

---

### **Шаг 3: Финальный запуск**

Запустите весь workflow. Если все шаги выполнены правильно, он должен отработать без ошибок, найти нужный документ в MongoDB и обогатить его результатом AI-анализа.