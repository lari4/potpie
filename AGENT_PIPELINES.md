# Potpie Agent Pipelines Documentation

Этот документ описывает все возможные схемы работы агентов (пайплайны), порядок вызова промтов, передачу данных между этапами и различные сценарии выполнения задач.

---

## ОБЗОР СИСТЕМЫ

Potpie использует многоуровневую агентную архитектуру с несколькими типами пайплайнов:

1. **Auto-Router Pipeline** - Автоматическая маршрутизация запросов
2. **Classification Pipeline** - Классификация необходимости использования агента
3. **Single Agent Pipeline** - Выполнение задачи одним агентом
4. **Multi-Agent Pipeline** - Координация через Supervisor agent
5. **Custom Agent Pipeline** - Пользовательские агенты

**Основные компоненты:**
- **LLM Provider Service** - Абстракция для работы с различными LLM (OpenAI, Anthropic, etc.)
- **Knowledge Graph** - Граф знаний о кодовой базе
- **Tools** - Инструменты для работы с кодом, веб-поиском, issue tracking
- **Prompt Service** - Управление и улучшение промтов
- **Code Changes Manager** - Управление изменениями кода

---

## ПАЙПЛАЙН 1: AUTO-ROUTER (Автоматическая маршрутизация запросов)

**Назначение:** Автоматически направляет запрос пользователя к наиболее подходящему специализированному агенту.

**Расположение:** `app/modules/intelligence/agents/chat_agents/auto_router_agent.py`

**ASCII Диаграмма:**
```
┌─────────────────────┐
│  User Query Input   │
└──────────┬──────────┘
           │
           ▼
┌──────────────────────────────────────┐
│   Auto Router Classification LLM     │
│                                      │
│  System Prompt:                      │
│  "Expert agent classifier that       │
│   helps route queries to most        │
│   appropriate agent"                 │
│                                      │
│  User Prompt:                        │
│  - User Query: {query}               │
│  - Current Agent ID: {agent_id}      │
│  - Chat History: {history}           │
│  - Available Agents: {descriptions}  │
└──────────┬───────────────────────────┘
           │
           │ Выполняет:
           │ 1. Semantic Analysis
           │ 2. Contextual Weighting
           │ 3. Multi-Agent Evaluation
           │ 4. Confidence Scoring
           │
           ▼
┌─────────────────────────────────────┐
│   Classification Response           │
│                                     │
│   {                                 │
│     "agent_id": "QNA_AGENT",        │
│     "confidence_score": 0.85        │
│   }                                 │
└──────────┬──────────────────────────┘
           │
           ▼
┌──────────────────────────────────────┐
│   Decision Logic                     │
│                                      │
│   if confidence >= 0.5               │
│      AND agent exists:               │
│        selected = agent_id           │
│   else:                              │
│        selected = current_agent_id   │
└──────────┬───────────────────────────┘
           │
           ▼
┌──────────────────────────────────────┐
│   Execute Selected Agent             │
│   (переход к соответствующему        │
│    agent pipeline)                   │
└──────────────────────────────────────┘
```

**Передаваемые данные:**

| Этап | Входные данные | Выходные данные |
|------|----------------|-----------------|
| 1. Получение запроса | `ChatContext` (query, history, curr_agent_id) | - |
| 2. Классификация | Query, History, Agent Descriptions, Current Agent ID | `ClassificationResponse` (agent_id, confidence_score) |
| 3. Выбор агента | Classification Response, Available Agents | Selected Agent Instance |
| 4. Выполнение | ChatContext | ChatAgentResponse (от выбранного агента) |

**Пример потока данных:**
```python
# Input
ChatContext(
    query="How does the authentication work in this codebase?",
    history=["Previous message 1", "Previous message 2"],
    curr_agent_id="GENERAL_PURPOSE_AGENT"
)

# Step 1: Classification
messages = [
    {"role": "system", "content": "You are an expert agent classifier..."},
    {"role": "user", "content": "Query: How does authentication work...\nHistory: ...\nAgents: ..."}
]

# Step 2: LLM Response
ClassificationResponse(
    agent_id="QNA_AGENT",  # Выбран QNA агент для вопросов о кодовой базе
    confidence_score=0.85   # Высокая уверенность
)

# Step 3: Execute QNA Agent
# Передается к QNA_AGENT Pipeline (см. Пайплайн 3)
```

**Особенности:**
- Использует structured output (Pydantic model) для надежности
- Fallback к текущему агенту при ошибках или низкой уверенности
- Поддержка контекстного взвешивания (+0.15 для core expertise текущего агента)
- Не выбирает GENERAL_PURPOSE_AGENT если нужен доступ к репозиторию

---

## ПАЙПЛАЙН 2: CLASSIFICATION (Определение необходимости агента)

**Назначение:** Определяет, может ли запрос быть обработан только с помощью LLM (LLM_SUFFICIENT) или требуется специализированный агент с доступом к инструментам (AGENT_REQUIRED).

**Расположение:** `app/modules/intelligence/prompts/classification_prompts.py`

**ASCII Диаграмма:**
```
┌─────────────────────┐
│  User Query Input   │
│  + Chat History     │
└──────────┬──────────┘
           │
           ▼
┌──────────────────────────────────────────┐
│   Select Classification Prompt           │
│                                          │
│   Based on Agent Type:                   │
│   - QNA_AGENT                            │
│   - DEBUGGING_AGENT                      │
│   - UNIT_TEST_AGENT                      │
│   - INTEGRATION_TEST_AGENT               │
│   - CODE_CHANGES_AGENT                   │
│   - LLD_AGENT                            │
│   - GENERAL_PURPOSE_AGENT                │
└──────────┬───────────────────────────────┘
           │
           ▼
┌──────────────────────────────────────────┐
│   Classification LLM Call                │
│                                          │
│   Prompt включает:                       │
│   - Query: {query}                       │
│   - History: {history}                   │
│   - Classification Guidelines            │
│   - Examples                             │
│   - Format Instructions                  │
└──────────┬───────────────────────────────┘
           │
           │ Анализирует:
           │ 1. Требуется ли специфичный код?
           │ 2. Есть ли контекст в истории?
           │ 3. Нужны ли проектные знания?
           │ 4. Требуется ли анализ кода?
           │
           ▼
┌──────────────────────────────────────────┐
│   Classification Result                  │
│                                          │
│   {                                      │
│     "classification":                    │
│       "LLM_SUFFICIENT" |                 │
│       "AGENT_REQUIRED"                   │
│   }                                      │
└──────────┬───────────────────────────────┘
           │
           ├─────────────────┬──────────────┐
           │                 │              │
           ▼                 ▼              ▼
    LLM_SUFFICIENT    AGENT_REQUIRED   ERROR
           │                 │              │
           ▼                 ▼              ▼
┌──────────────────┐  ┌─────────────┐  ┌─────────┐
│  Direct LLM      │  │ Execute     │  │ Fallback│
│  Response using  │  │ Full Agent  │  │ to LLM  │
│  System + Human  │  │ Pipeline    │  │         │
│  Prompts         │  │ with Tools  │  │         │
└──────────────────┘  └─────────────┘  └─────────┘
```

**Передаваемые данные:**

| Этап | Входные данные | Выходные данные |
|------|----------------|-----------------|
| 1. Входной запрос | Query, History, Agent Type | - |
| 2. Выбор промта | Agent Type | Classification Prompt Text |
| 3. LLM классификация | Query, History, Classification Prompt | ClassificationResult Enum |
| 4. Маршрутизация | Classification Result | Execution Path (LLM / Agent) |

**Примеры классификации:**

**Пример 1: LLM_SUFFICIENT (QNA Agent)**
```python
# Input
query = "What is a decorator in Python?"
history = []
agent_type = AgentType.QNA

# Classification Prompt применяет guidelines:
# "Is about general programming concepts" ✓
# "Can be answered with widely known information" ✓

# Output
ClassificationResult.LLM_SUFFICIENT

# Результат: Ответ дается напрямую через LLM без инструментов
```

**Пример 2: AGENT_REQUIRED (QNA Agent)**
```python
# Input
query = "Why is the login function in auth.py returning a 404 error?"
history = []
agent_type = AgentType.QNA

# Classification Prompt применяет guidelines:
# "Asks about specific functions, files" ✓
# "Requires analysis of current code implementation" ✓

# Output
ClassificationResult.AGENT_REQUIRED

# Результат: Запуск полного QNA Agent Pipeline с инструментами
```

**Пример 3: LLM_SUFFICIENT с контекстом (Unit Test Agent)**
```python
# Input
query = "Can you help me improve the unit tests we discussed earlier?"
history = [
    "Here are the unit tests for the UserService class.",
    "These tests cover the basic functionality, but we might need more edge cases."
]
agent_type = AgentType.UNIT_TEST

# Classification Prompt применяет guidelines:
# "Chat history contains relevant test plans, unit tests" ✓
# "Query refers to existing tests in the chat history" ✓

# Output
ClassificationResult.LLM_SUFFICIENT

# Результат: Улучшение существующих тестов без fetch нового кода
```

**Пример 4: AGENT_REQUIRED (Integration Test - обнаружение галлюцинации)**
```python
# Input
query = "You seem to have hallucinated this previous context. Please fetch the code for update_document again and generate test plans and code for it."
history = [
    "Here's the implementation of update_document: [potentially hallucinated code snippet]",
    "And here are some test cases for it: [potentially hallucinated test cases]"
]
agent_type = AgentType.INTEGRATION_TEST

# Classification Prompt применяет guidelines:
# "User explicitly mentions that previous information might be incorrect" ✓
# "User requests to fetch actual code" ✓
# "Generate new test plans based on current state" ✓

# Output
ClassificationResult.AGENT_REQUIRED

# Результат: Полный запуск агента для получения актуального кода
```

**Особенности:**
- Каждый тип агента имеет специализированный classification prompt
- Мультиперсонные классификаторы (Debug, Unit Test) для сложных решений
- Специальная обработка галлюцинаций для Test агентов
- LLD и Code Changes учитывают упоминания конкретных файлов/классов
- General Purpose агент проверяет необходимость интернет-доступа

---

