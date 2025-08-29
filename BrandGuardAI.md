# 🤖 BrandGuard AI
## Automated Brand Intelligence System powered by n8n, BrightData & Google AI

---

## 🎯 Project Overview

**BrandGuard AI** - это интеллектуальная система для мониторинга репутации бренда, которая использует AI-агентов для автоматического отслеживания, анализа и реагирования на упоминания бренда в интернете.

### ⭐ Key Innovation Points
- **Multi-Agent AI Architecture** - специализированные AI-агенты для разных задач
- **Automated Crisis Detection** - предсказание PR-кризисов за 24-48 часов
- **Multimodal Analysis** - анализ текста, изображений и мемов через Google Gemini
- **Global Multilingual Monitoring** - поддержка 100+ языков
- **Intelligent Automation** - от сбора данных до готовых рекомендаций

---

## 🏗️ System Architecture

### AI Agent Ecosystem
```
🧠 MASTER ORCHESTRATOR AGENT
├── 🕷️  Data Collection Agent (BrightData Powered)
├── 🌍  Translation Agent (Google Cloud Translation)
├── 🔍  Analysis Agent (Google Gemini Pro)
├── 📊  Sentiment Agent (Google Natural Language API)
├── 🚨  Crisis Detection Agent (Custom Logic)
├── 💡  Insight Generation Agent (Gemini Pro)
├── 📱  Alert Dispatch Agent (Multi-channel)
└── 📈  Reporting Agent (Dashboard Updates)
```

### Technology Stack
- **Workflow Orchestration**: n8n (8 specialized workflows)
- **Web Data Collection**: BrightData Verified Node
- **AI Processing**: Google Cloud AI (Gemini Pro, Natural Language API, Translation)
- **Automated Alerts**: Slack, Telegram, Email, SMS
- **Data Storage**: MongoDB with Mongo Express for management
- **Visualization**: Custom Dashboard + Google Sheets integration

---

## 🔄 Core Workflows

(Разделы Core Workflows, Key Features, Data Sources остаются без изменений, так как они не зависят от конкретной реализации БД)

---

## 🔧 Technical Implementation

### n8n Workflow Configuration

(Разделы n8n Workflow Configuration остаются без изменений)

### Database Schema

В MongoDB данные хранятся в коллекциях в виде BSON документов (бинарный JSON). Это идеально подходит для наших целей, так как структура документа может быть сложной и вложенной, полностью повторяя JSON-ответ от AI.

**Пример документа в коллекции `mentions`:**
```json
{
  "_id": "60d5ec49a6d3a2a8c8e4a3b2",
  "id": "www.reddit.com/r/somepost/12345",
  "source": "reddit",
  "content": "I really love the new BrandGuard AI product, it is amazing!",
  "author": "testuser",
  "url": "https://www.reddit.com/r/somepost/12345",
  "engagement_score": 150,
  "creation_date": "2025-08-20T10:00:00.000Z",
  "creation_timestamp": 1755722400,
  "sentiment_score": 0.9,
  "sentiment_confidence": 0.98,
  "urgency_level": 2,
  "action_required": false,
  "business_impact_severity": "low",
  "key_topics": ["product quality", "customer satisfaction"],
  "crisis_indicators": [],
  "recommended_response": "Thank you for your positive feedback!",
  "platform_specific": {
    "title": "My thoughts on BrandGuard AI",
    "num_comments": 25
  },
  "processed_timestamp": "2025-08-20T10:01:15.123Z"
}
```

---

## 🚀 MongoDB Advantages for BrandGuard AI

### Почему MongoDB отлично подходит для мониторинга бренда:

#### **1. Гибкая схема данных (BSON)**
- Прямое сохранение сложных, вложенных JSON-объектов, получаемых от AI, без необходимости сериализации в строку.
- Легкое добавление новых полей в будущем без изменения структуры всей таблицы.

#### **2. Мощный язык запросов (MQL)**
- Возможность выполнять сложные запросы (фильтрация по множеству полей, использование операторов `$gt`, `$lt`, `$in` и т.д.) "из коробки".
- Не требуется установка и настройка отдельных модулей для поиска, как Redis Search.

#### **3. Встроенное индексирование**
- Простое создание индексов для любого поля (или нескольких полей) для ускорения запросов.
- Встроенная поддержка **текстового поиска** по строковым полям, что идеально для реализации функции поиска по упоминаниям.
- Поддержка геопространственных индексов для анализа по местоположению.

#### **4. Платформа для агрегации данных**
- Мощный Aggregation Framework, который позволяет выполнять сложную аналитику и трансформацию данных прямо на стороне базы данных. Идеально для построения отчетов и дашбордов.

#### **5. Горизонтальная масштабируемость**
- Нативная поддержка шардирования, позволяющая распределять нагрузку и данные по нескольким серверам по мере роста проекта.

### Working with MongoDB in BrandGuard AI:
Для получения информации по первоначальной настройке MongoDB в этом проекте, см. следующий документ:
- [MONGODB_SETUP_NOTES.md](MONGODB_SETUP_NOTES.md) - Как настроить подключение к MongoDB из n8n.

---

## 📈 Analytics & Reporting

(Разделы Analytics, Business Value и т.д. остаются без изменений)

---

### Cost Analysis
```javascript
// Monthly Cost Breakdown
const monthlyCosts = {
  brightdata_api: 500,      // Web scraping at scale
  google_ai_apis: 300,      // Gemini + Natural Language
  n8n_cloud: 50,           // Workflow hosting
  mongodb_cloud: 150,      // MongoDB Atlas
  infrastructure: 100,      // Additional services
  total: 1100
};

// ROI Calculation
const preventedCrisisValue = 10000000; // $10M average crisis cost
const earlyDetectionRate = 0.15;       // 15% of crises prevented
const monthlyROI = (preventedCrisisValue * earlyDetectionRate) / 12 / monthlyCosts.total;
// ROI: 114x monthly investment
```

(Остальные секции документа остаются без изменений)