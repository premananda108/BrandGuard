# Инструкция по исправлению пагинации в отчете Brand Mention (v2)

## В чем проблема?

Проблема в том, что HTML-код в узле `HTML Response` рабочего процесса "Brand Mention Report New" не использует информацию о текущей странице (`page`) и размере страницы (`size`) из узла `Pagination Controller`. Из-за этого ссылки "Вперед" и "Назад" не работают, и вы всегда видите только первую страницу.

Предыдущая версия инструкции содержала код, который мог приводить к ошибке и поломке страницы. Эта версия содержит более надежный код с обработкой ошибок.

## Как исправить

Вам нужно обновить код в узле `HTML Response`, чтобы он правильно генерировал ссылки для пагинации.

**Шаги:**

1.  **Откройте ваш рабочий процесс** "Brand Mention Report New" в интерфейсе n8n.
2.  **Найдите и откройте узел** с названием `HTML Response`.
3.  **Найдите блок пагинации.** Внутри параметра `HTML` найдите `<div>`, который отвечает за кнопки "Вперед" и "Назад". Скорее всего, он находится после закрывающего тега `</table>`.
4.  **Замените этот блок.** Полностью удалите существующий HTML-код для пагинации и замените его следующим блоком:

    **Важно:** При копировании убедитесь, что вы не захватили обрамление блока кода (```html ... ```), а скопировали только сам HTML.

```html
<!-- Pagination Controls -->
<div class="flex justify-between items-center mt-6 text-white">
  <%
    let currentPage = 0;
    let pageSize = 25; // Значение по умолчанию
    let prevPage = 0;
    let nextPage = 1;
    let isLastPage = true;

    try {
      // Безопасно получаем данные из другого узла
      const paginationData = $('Pagination Controller').first().json.pagination;
      if (paginationData && typeof paginationData.page !== 'undefined') {
        currentPage = paginationData.page;
        pageSize = paginationData.size || 25;
        isLastPage = $items.length < pageSize;
      }
      prevPage = currentPage - 1;
      nextPage = currentPage + 1;
    } catch (error) {
      // В случае ошибки, пагинация не сломает страницу
      console.log('Pagination error:', error.message);
    }
  %>

  <!-- Кнопка "Назад" -->
  <div>
    <% if (currentPage > 0) { %>
      <a href="?page=<%= prevPage %>&size=<%= pageSize %>" class="px-4 py-2 bg-blue-600 text-white rounded-lg hover:bg-blue-700 transition-colors duration-300">
        &larr; Назад
      </a>
    <% } else { %>
      <span class="px-4 py-2 bg-gray-700 text-gray-500 rounded-lg cursor-not-allowed">&larr; Назад</span>
    <% } %>
  </div>

  <!-- Номер страницы -->
  <div class="text-lg">
    Страница <%= currentPage + 1 %>
  </div>

  <!-- Кнопка "Вперед" -->
  <div>
    <% if (!isLastPage) { %>
      <a href="?page=<%= nextPage %>&size=<%= pageSize %>" class="px-4 py-2 bg-blue-600 text-white rounded-lg hover:bg-blue-700 transition-colors duration-300">
        Вперед &rarr;
      </a>
    <% } else { %>
      <span class="px-4 py-2 bg-gray-700 text-gray-500 rounded-lg cursor-not-allowed">Вперед &rarr;</span>
    <% } %>
  </div>
</div>
```

### Что делает этот код?

*   Он безопасно получает данные о пагинации из узла `Pagination Controller` с помощью `try...catch`, что предотвращает сбой всей страницы в случае ошибки.
*   Он проверяет, есть ли предыдущая страница (`currentPage > 0`), и соответственно отображает либо активную ссылку "Назад", либо неактивную кнопку.
*   Он проверяет, является ли текущая страница последней (сравнивая количество полученных записей `$items.length` с размером страницы `pageSize`), и на основе этого показывает кнопку "Вперед".
*   Все ссылки теперь будут содержать правильные параметры `?page=...&size=...`.

После того как вы сохраните эти изменения, пагинация в вашем отчете должна заработать корректно.