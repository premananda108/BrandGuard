# Альтернативный способ аутентификации: Google OAuth 2.0

Этот документ описывает настройку доступа к Google API с помощью OAuth 2.0. Этот метод не требует копирования JSON-файлов и может быть проще в настройке.

---

### **Общий принцип**

1.  Мы начинаем в n8n, чтобы получить уникальный "Redirect URL".
2.  Мы идем в Google Cloud Console, создаем "OAuth Client ID" и указываем там этот Redirect URL.
3.  Google дает нам "Client ID" и "Client Secret".
4.  Мы вставляем эти ID и Secret в n8n.
5.  n8n просит нас залогиниться через всплывающее окно Google, чтобы подтвердить доступ.

---

### **Пошаговая инструкция**

#### **Шаг 1: Получение Redirect URL из n8n**

1.  В интерфейсе n8n откройте `Credentials` > `Add credential`.
2.  Найдите и выберите **`Google OAuth2 API`**.
3.  Вы увидите поле **`OAuth Redirect URL`**. Оно будет выглядеть примерно так: `http://localhost:5678/rest/oauth2-credential/callback`. **Скопируйте этот URL**, он понадобится нам в Google Cloud.
4.  Пока не закрывайте это окно в n8n.

#### **Шаг 2: Настройка в Google Cloud Console**

1.  **Экран согласия OAuth (OAuth consent screen):**
    *   В Google Cloud Console перейдите в `APIs & Services` > `OAuth consent screen`.
    *   Выберите тип пользователя **`External`** и нажмите `Create`.
    *   **App name:** Введите имя, например `n8n-BrandGuard`.
    *   **User support email:** Выберите ваш email.
    *   **Developer contact information:** Введите ваш email еще раз.
    *   Нажмите `SAVE AND CONTINUE` на всех шагах, ничего больше не меняя.
    *   Вернитесь на дашборд OAuth consent screen и нажмите **`Publish App`**, чтобы сделать его доступным (иначе аутентификация будет работать только 7 дней).

2.  **Создание OAuth Client ID:**
    *   Перейдите в `APIs & Services` > `Credentials`.
    *   Нажмите `+ CREATE CREDENTIALS` и выберите `OAuth client ID`.
    *   **Application type:** Выберите `Web application`.
    *   **Name:** Дайте имя, например `n8n-web-client`.
    *   В секции **`Authorized redirect URIs`**, нажмите `+ ADD URI`.
    *   Вставьте сюда тот самый **`OAuth Redirect URL`**, который вы скопировали из n8n на первом шаге.
    *   Нажмите `CREATE`.

#### **Шаг 3: Завершение настройки в n8n**

1.  Сразу после создания Client ID Google покажет вам всплывающее окно с вашими **`Your Client ID`** и **`Your Client Secret`**. Скопируйте их.
2.  Вернитесь в n8n (в то окно, где вы создавали новый credential).
3.  Вставьте скопированные `Client ID` и `Client Secret` в соответствующие поля.
4.  Нажмите кнопку **`Sign in with Google`**.
5.  Откроется окно входа в Google. Войдите в свой аккаунт и предоставьте разрешения, которые запросит приложение.
6.  После успешной авторизации окно закроется, и ваш новый credential будет сохранен в n8n.

---
**Решение проблем: Ошибка "Приложение ещё не прошло проверку Google"**

Если при попытке входа через Google вы видите это сообщение, не волнуйтесь. Это стандартное поведение для приложений в режиме тестирования.

**Что делать:**

Вам нужно добавить свой email в список разрешенных тестировщиков.

1. Вернитесь в **Google Cloud Console**.
2. Перейдите в `APIs & Services` > `OAuth consent screen`.
3. Найдите и выберите вкладку/раздел **"Test users"**.
4. Нажмите **`+ ADD USERS`**.
5. Введите тот же самый Google email, который вы используете для входа.
6. Нажмите **`SAVE`**.

После этого вернитесь в n8n и снова нажмите `Sign in with Google`. Теперь авторизация должна пройти успешно.

Шаг 6: Отправка запроса в Google Gemini**

Добавим узел, который будет обращаться к AI.

1. Нажмите на `+` после узла `Code` (который парсит JSON).
  
2. Найдите и добавьте узел `HTTP Request`.
  
3. Настройте его следующим образом:
  
  * **Method:** `POST`
    
  * **URL:** (с вашим Project ID)
    
        https://us-central1-aiplatform.googleapis.com/v1/projects/cleanforum-468014/locations/us-central1/publishers/google/models/gemini-pro:generateContent
    
  * **Authentication:** `Generic Credential Type`
    
  * **Generic Credential:** Выберите из списка ваши учетные данные для Google.
    
  * **Send Body:** `On`
    
  * **Body Content Type:** `application/json`
    
  * **Specify Body:**
    
    * **ВАЖНО:** Выберите здесь опцию **`JSON`**. Не используйте `Using Fields Below`.
  * **Body:** В появившееся текстовое поле вставьте следующий JSON-код. Это структура, которую ожидает Google.
    
        {
          "contents": [
            {
              "parts": [
                {
                  "text": "Analyze this brand mention for reputation monitoring:\n\nContent: \"{{$node[\"Code1\"]}}.json.mention_text}}\"\nSource: {{$node[\"Code1\"]}}.json.platform}}
        Date: {{$node[\"Code1\"]}}.json.published_at}}
        
    

Provide analysis in JSON format:\n{\n \"sentiment\": {\n \"score\": [-1 to 1],\n \"confidence\": [0 to 1],\n \"emotion\": [\"joy\", \"anger\", \"fear\", \"sadness\", \"surprise\", \"neutral\"]\n },\n \"urgency_level\": [1-10],\n \"key_topics\": [\"topic1\", \"topic2\"],\n \"crisis_indicators\": [\"indicator1\", \"indicator2\"],\n \"action_required\": boolean,\n \"recommended_response\": \"string\",\n \"business_impact\": {\n \"category\": [\"product\", \"service\", \"leadership\", \"values\"],\n \"severity\": [\"low\", \"medium\", \"high\", \"critical\"]\n }\n}" } ] } ] } ```

**Примечание по именам узлов:**Выражение `{{$node["Code1"].json.mention_text}}` берет текст из узла с именем `Code1`. Убедитесь, что ваш узел, который парсит JSON, называется именно так. Если имя другое (например, `Code`), измените его в коде выше.

* * *

### **Шаг 7: Отладка**

(Здесь содержатся инструкции по решению проблем с аутентификацией, которые мы уже проходили).

После выполнения этих шагов у вас будет рабочий способ подключения к Google. Затем в узле `HTTP Request` в поле `Authentication` нужно будет выбрать `Generic Credential Type`, а в `Generic Credential` — ваш новый OAuth2 credential.
