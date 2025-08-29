# Инструкция: Создание Workflow для генерации отчета с "Ленивой Загрузкой"

Этот документ описывает, как создать workflow, который генерирует главный HTML-отчет, используя принцип "ленивой загрузки".

**Цель:** Создать очень маленький и быстрый HTML-файл, который содержит только краткую информацию для таблицы. Полная информация будет подгружаться по клику через API, который мы создали на предыдущем шапе.

---

### **Общая схема workflow**

```
[1. MongoDB (Запросить КРАТКИЙ список)] ---> [2. Code (Вставить данные в HTML-шаблон)] ---> [3. Write File (Сохранить отчет)]
```

---

### **Пошаговая настройка**

Создайте новый, пустой workflow.

#### **Шаг 1: Получение краткого списка из MongoDB**

1.  Добавьте узел **`MongoDB`**.
2.  Настройте его:
    *   **Credential:** Ваше подключение к MongoDB.
    *   **Operation:** `Aggregate`
    *   **Collection:** `mentions`
    *   **Aggregation Pipeline (JSON):** Переключите поле в режим **Expression** и вставьте следующий код. Этот код выбирает только те поля, которые нужны для таблицы, и исключает тяжелые поля вроде `content`.

```javascript
{{ [
  {
    "$project": {
      "_id": 0,
      "id": 1,
      "brand_name": 1,
      "source": 1,
      "creation_date": 1,
      "author": 1,
      "business_impact_severity": 1,
      "urgency_level": 1,
      "sentiment_score": 1,
      "engagement_score": 1,
      "action_required": 1
    }
  }
] }}
```

*Результат: этот узел вернет массив упоминаний, но в каждом объекте будут только перечисленные выше поля.*

#### **Шаг 2: Вставка данных в HTML-шаблон**

1.  После узла `MongoDB` добавьте узел **`Code`**.
2.  Вставьте в него следующий JavaScript-код:

```javascript
// Читаем файл шаблона
const fs = require('fs');
const templatePath = 'D:\\BrandGuardAI\\Templates\\enhanced_report_with_details.html'; // Укажите ваш правильный путь
let templateHtml = fs.readFileSync(templatePath, 'utf8');

// Получаем данные из MongoDB
const mentionsData = $input.all().map(item => item.json);

// Вставляем данные в шаблон вместо плейсхолдера {{...}}
// Обратите внимание, что мы не используем шаблонизатор n8n, а делаем простую замену текста.
const finalHtml = templateHtml.replace(
  '{{ JSON.stringify($input.all().map(item => item.json), null, 2) }}',
  JSON.stringify(mentionsData)
);

// Возвращаем готовый HTML
return [{ json: { finalHtml: finalHtml } }];
```

**Важно:** Убедитесь, что путь в `templatePath` указан правильно с двойными обратными слэшами `\`.

#### **Шаг 3: Сохранение файла**

1.  После узла `Code` добавьте узел **`Write File`**.
2.  Настройте его:
    *   **File Path:** `D:\BrandGuardAI\mentions_report.html` (или любое другое имя)
    *   **Content:** `{{ $json.finalHtml }}`
    *   **Create Folders:** Включите эту опцию.

---

### **Завершение**

Теперь у вас есть workflow, который генерирует легкий и быстрый HTML-отчет. Не забудьте в самом HTML-файле (`enhanced_report_with_details.html`) вставить ваш рабочий URL от API в переменную `API_ENDPOINT_URL`.
