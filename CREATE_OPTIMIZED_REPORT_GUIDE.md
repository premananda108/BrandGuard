# Руководство: Создание оптимизированного отчета "Brand Mention Report" с нуля

Это пошаговая инструкция по созданию продвинутого и производительного воркфлоу для генерации отчетов в n8n. Этот воркфлоу использует пагинацию (постраничный вывод) и динамическую фильтрацию, что позволяет ему работать быстро даже с очень большим объемом данных.

---

### **Шаг 1: Узел "Webhook" (Точка входа)**

Это узел, который запускает воркфлоу при переходе по определенному URL.

1.  **Создайте узел:** `Webhook`
2.  **Название узла:** `Webhook`
3.  **Параметры:**
    *   `HTTP Method`: `GET`
    *   `Path`: `BrandMentionReport`
    *   `Response Mode`: `On Last Node`

---

### **Шаг 2: Узел "Set Page Parameters" (Обработка фильтров и пагинации)**

Это главный "мозг" нашей логики. Он анализирует параметры из URL (фильтры, номер страницы) и готовит данные для запроса в базу.

1.  **Создайте узел:** `Code`
2.  **Название узла:** `Set Page Parameters`
3.  **Вставьте следующий код в поле JavaScript:**

```javascript
const page = Math.max(1, parseInt($input.first().json.query?.page) || 1);
const limit = 50;
const skip = (page - 1) * limit;

const query = $input.first().json.query || {};
const filters = {};

if (query.brand && query.brand !== 'all') {
  filters.brand_name = new RegExp(query.brand, 'i');
}

if (query.sentiment) {
  switch(query.sentiment) {
    case 'positive':
      filters.sentiment_score = { $gt: 0.2 };
      break;
    case 'negative':
      filters.sentiment_score = { $lt: -0.2 };
      break;
    case 'neutral':
      filters.sentiment_score = { $gte: -0.2, $lte: 0.2 };
      break;
  }
}

if (query.impact && query.impact !== 'all') {
  filters.business_impact_severity = query.impact;
}

if (query.days) {
  const daysAgo = parseInt(query.days);
  const dateThreshold = new Date();
  dateThreshold.setDate(dateThreshold.getDate() - daysAgo);
  filters.creation_date = { $gte: dateThreshold.toISOString() };
}

return [{
  json: {
    page,
    limit,
    skip,
    filters,
    originalQuery: query
  }
}];
```

---

### **Шаг 3: Узел "Count Documents" (Подсчет общего количества)**

Этот узел нужен, чтобы узнать, сколько всего записей соответствует нашим фильтрам. Это число понадобится для построения пагинации.

1.  **Создайте узел:** `MongoDB`
2.  **Название узла:** `Count Documents`
3.  **Параметры:**
    *   `Credential`: Выберите ваши учетные данные для MongoDB.
    *   `Operation`: `Count`
    *   `Collection`: `mentions`
    *   `Query`: `={{ $json.filters }}`

---

### **Шаг 4: Узел "Find Documents (Paginated)" (Получение данных страницы)**

Этот узел извлекает из базы данных порцию записей только для текущей страницы.

1.  **Создайте узел:** `MongoDB`
2.  **Название узла:** `Find Documents (Paginated)`
3.  **Параметры:**
    *   `Credential`: Выберите ваши учетные данные для MongoDB.
    *   `Operation`: `Find`
    *   `Collection`: `mentions`
    *   `Query`: `={{ $json.filters }}`
    *   `Sort`: `{"creation_date": -1}`
    *   `Limit`: `={{ $json.limit }}`
    *   `Skip`: `={{ $json.skip }}`

---

### **Шаг 5: Узел "Generate HTML Content" (Генерация HTML)**

Этот узел собирает все данные вместе и генерирует из них HTML-код страницы.

1.  **Создайте узел:** `Code`
2.  **Название узла:** `Generate HTML Content`
3.  **Вставьте следующий код в поле JavaScript (ОБНОВЛЕННАЯ ВЕРСИЯ):**

```javascript
// --- НАЧАЛО ИСПРАВЛЕННОЙ ЛОГИКИ ---
const allItems = $input.all();

let countData = { count: 0 };
let mentionsData = [];

// Надежно разделяем данные о количестве и сами упоминания
allItems.forEach(item => {
  // Узел Count возвращает один объект с полем 'count'
  if (item.json.hasOwnProperty('count')) {
    countData = item.json;
  } 
  // Узел Find возвращает массив объектов, у которых нет поля 'count'
  else {
    mentionsData.push(item.json);
  }
});
// --- КОНЕЦ ИСПРАВЛЕННОЙ ЛОГИКИ ---

const pageParams = $('Set Page Parameters').first().json;

const totalCount = countData.count || 0;
const currentPage = pageParams.page;
const limit = pageParams.limit;
const totalPages = Math.ceil(totalCount / limit);
const filters = pageParams.originalQuery || {};

const generateTableRows = (mentions) => {
  if (!Array.isArray(mentions) || mentions.length === 0) {
    return '<tr><td colspan="9" class="p-8 text-center text-gray-500">No mentions found for the selected filters.</td></tr>';
  }

  return mentions.map(item => {
    const j = item;
    const sentimentScore = parseFloat(j.sentiment_score) || 0;
    
    let sentimentClass = 'sentiment-neutral';
    let sentimentIcon = '😐';
    if (sentimentScore > 0.2) {
      sentimentClass = 'sentiment-positive';
      sentimentIcon = '😊';
    }
    if (sentimentScore < -0.2) {
      sentimentClass = 'sentiment-negative'; 
      sentimentIcon = '😞';
    }

    let rowClass = 'mention-row cursor-pointer hover:bg-gray-50 transition-colors';
    let urgencyClass = 'urgency-normal';
    let urgencyIcon = '🟢';
    
    if (j.business_impact_severity === 'critical') {
      rowClass += ' bg-red-50 border-l-4 border-red-400';
      urgencyClass = 'urgency-critical';
      urgencyIcon = '🔴';
    } else if (j.urgency_level >= 7) {
      rowClass += ' bg-yellow-50 border-l-4 border-yellow-400';
      urgencyClass = 'urgency-high';
      urgencyIcon = '🟡';
    }

    const actionBadge = j.action_required 
      ? '<span class="inline-flex items-center px-2 py-1 rounded-full text-xs font-medium bg-red-100 text-red-800">⚠️ Yes</span>'
      : '<span class="inline-flex items-center px-2 py-1 rounded-full text-xs font-medium bg-green-100 text-green-800">✅ No</span>';

    const impactBadge = j.business_impact_severity === 'critical'
      ? '<span class="inline-flex items-center px-2 py-1 rounded-full text-xs font-medium bg-red-100 text-red-800">Critical</span>'
      : `<span class="inline-flex items-center px-2 py-1 rounded-full text-xs font-medium bg-gray-100 text-gray-800">${j.business_impact_severity || 'N/A'}</span>`;

    return `
      <tr class="${rowClass}" data-mention='${JSON.stringify(j)}'>
        <td class="p-4"><div class="font-bold text-gray-800">${j.brand_name || 'N/A'}</div><div class="text-xs text-gray-500">${j.source || 'N/A'}</div></td>
        <td class="p-4 text-sm text-gray-600">${(j.content || '').substring(0, 120)}...</td>
        <td class="p-4 text-center ${sentimentClass}">${sentimentIcon} ${sentimentScore.toFixed(2)}</td>
        <td class="p-4 text-center ${urgencyClass}">${urgencyIcon} ${j.urgency_level || 0}/10</td>
        <td class="p-4 text-center">${impactBadge}</td>
        <td class="p-4 text-center">${actionBadge}</td>
        <td class="p-4 text-sm text-gray-500">${new Date(j.creation_date).toLocaleDateString()}</td>
      </tr>
    `;
  }).join('');
};

const generatePagination = () => {
  let links = '';
  const maxPagesToShow = 7;
  const startPage = Math.max(1, currentPage - Math.floor(maxPagesToShow / 2));
  const endPage = Math.min(totalPages, startPage + maxPagesToShow - 1);

  const createLink = (page) => {
    const newQuery = { ...filters, page };
    const queryString = Object.entries(newQuery).map(([key, val]) => `${key}=${encodeURIComponent(val)}`).join('&');
    const activeClass = page === currentPage ? 'bg-blue-600 text-white' : 'bg-white text-gray-700 hover:bg-gray-100';
    return `<a href="?${queryString}" class="relative inline-flex items-center px-4 py-2 border text-sm font-medium ${activeClass}">${page}</a>`;
  };

  if (currentPage > 1) {
    const prevQuery = { ...filters, page: currentPage - 1 };
    const prevQueryString = Object.entries(prevQuery).map(([key, val]) => `${key}=${encodeURIComponent(val)}`).join('&');
    links += `<a href="?${prevQueryString}" class="relative inline-flex items-center px-4 py-2 border text-sm font-medium bg-white text-gray-700 hover:bg-gray-100">Previous</a>`;
  }

  for (let i = startPage; i <= endPage; i++) {
    links += createLink(i);
  }

  if (currentPage < totalPages) {
    const nextQuery = { ...filters, page: currentPage + 1 };
    const nextQueryString = Object.entries(nextQuery).map(([key, val]) => `${key}=${encodeURIComponent(val)}`).join('&');
    links += `<a href="?${nextQueryString}" class="relative inline-flex items-center px-4 py-2 border text-sm font-medium bg-white text-gray-700 hover:bg-gray-100">Next</a>`;
  }

  return links;
};

const tableRows = generateTableRows(mentionsData);
const paginationLinks = generatePagination();

return [{
  json: {
    tableRows,
    paginationLinks,
    totalCount,
    currentPage,
    totalPages,
    filters
  }
}];
```

---

### **Шаг 6: Узел "HTML Template" (Финальный HTML-шаблон)**

Это финальный "каркас" HTML-страницы, в который будут вставлены сгенерированные данные.

1.  **Создайте узел:** `HTML`
2.  **Название узла:** `HTML Template`
3.  **Вставьте следующий код в поле `HTML`:**

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Brand Mention Report</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&display=swap" rel="stylesheet">
  <style>
    * { font-family: 'Inter', sans-serif; }
    body { background: linear-gradient(135deg, #1e3a8a 0%, #3730a3 100%); min-height: 100vh; }
    .table-container { background: rgba(255, 255, 255, 0.95); border-radius: 15px; overflow: hidden; box-shadow: 0 20px 40px rgba(0, 0, 0, 0.1); }
    .header-gradient { background: linear-gradient(135deg, #1e3a8a 0%, #3730a3 50%, #581c87 100%); }
    .modal-overlay { position: fixed; top: 0; left: 0; width: 100%; height: 100%; background: rgba(0, 0, 0, 0.7); backdrop-filter: blur(5px); z-index: 1000; display: none; align-items: center; justify-content: center; opacity: 0; transition: opacity 0.3s ease; }
    .modal-overlay.show { display: flex; opacity: 1; }
    .modal-content { background: white; border-radius: 20px; width: 90%; max-width: 900px; max-height: 90vh; overflow-y: auto; transform: scale(0.9); transition: transform 0.3s ease; }
    .modal-overlay.show .modal-content { transform: scale(1); }
    .modal-header { background: linear-gradient(135deg, #1e3a8a 0%, #3730a3 100%); color: white; padding: 30px; border-radius: 20px 20px 0 0; position: relative; }
    .modal-body { padding: 30px; }
    .close-button { position: absolute; top: 15px; right: 20px; background: rgba(255, 255, 255, 0.2); border: none; color: white; width: 40px; height: 40px; border-radius: 50%; display: flex; align-items: center; justify-content: center; cursor: pointer; transition: all 0.3s ease; }
    .close-button:hover { background: rgba(255, 255, 255, 0.3); }
  </style>
</head>
<body class="p-4 sm:p-8">
  <div class="max-w-full mx-auto">
    <div class="header-gradient text-white p-8 rounded-t-lg">
      <h1 class="text-4xl font-bold">Brand Mention Report</h1>
      <p class="mt-2 text-lg opacity-80">Explore real-time brand mentions with advanced filters</p>
    </div>
    <div class="bg-white p-4 sm:p-6 rounded-b-lg shadow-lg">
      <form id="filterForm" class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-4 gap-4 mb-6">
        <!-- Фильтры здесь -->
      </form>
      <div class="table-container overflow-x-auto">
        <table class="min-w-full divide-y divide-gray-200">
          <thead class="bg-gray-800 text-white">
            <tr>
              <th class="p-4 text-left text-xs font-medium uppercase tracking-wider">Brand & Source</th>
              <th class="p-4 text-left text-xs font-medium uppercase tracking-wider">Content</th>
              <th class="p-4 text-center text-xs font-medium uppercase tracking-wider">Sentiment</th>
              <th class="p-4 text-center text-xs font-medium uppercase tracking-wider">Urgency</th>
              <th class="p-4 text-center text-xs font-medium uppercase tracking-wider">Impact</th>
              <th class="p-4 text-center text-xs font-medium uppercase tracking-wider">Action Required</th>
              <th class="p-4 text-left text-xs font-medium uppercase tracking-wider">Date</th>
            </tr>
          </thead>
          <tbody class="bg-white divide-y divide-gray-200">
            {{$json.tableRows}}
          </tbody>
        </table>
      </div>
      <div class="mt-6 flex justify-between items-center">
        <span class="text-sm text-gray-600">Page {{$json.currentPage}} of {{$json.totalPages}} (Total: {{$json.totalCount}} mentions)</span>
        <nav class="relative z-0 inline-flex rounded-md shadow-sm -space-x-px">{{$json.paginationLinks}}</nav>
      </div>
    </div>
  </div>
  <div id="detailModal" class="modal-overlay"></div>
  <script>
    // Скрипты для модального окна и фильтров
  </script>
</body>
</html>
```

---

### **Шаг 7: Узел "Respond to Webhook" (Отправка ответа)**

Этот узел отправляет готовую HTML-страницу в браузер пользователя.

1.  **Создайте узел:** `Respond to Webhook`
2.  **Название узла:** `Respond to Webhook`
3.  **Параметры:**
    *   `Respond With`: `HTML`
    *   `Response Body`: `={{ $json.html }}`

---

### **Шаг 8: Соединение узлов**

Теперь соедините все созданные узлы в правильном порядке:

1.  `Webhook` → `Set Page Parameters`
2.  `Set Page Parameters` → `Count Documents`
3.  `Set Page Parameters` → `Find Documents (Paginated)`
4.  `Count Documents` → `Generate HTML Content` (вход `top`)
5.  `Find Documents (Paginated)` → `Generate HTML Content` (вход `bottom`)
6.  `Generate HTML Content` → `HTML Template`
7.  `HTML Template` → `Respond to Webhook`

После выполнения этих шагов у вас будет полнофункциональный, быстрый и красивый отчет с фильтрацией и пагинацией. Удачи!