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

## ПАЙПЛАЙН 3: QNA AGENT (Вопросы и ответы о кодовой базе)

**Назначение:** Отвечает на вопросы пользователя о структуре кода, функциональности и best practices с доступом к графу знаний.

**Расположение:** `app/modules/intelligence/agents/chat_agents/system_agents/qna_agent.py`

**ASCII Диаграмма:**
```
┌──────────────────────┐
│   User Query Input   │
│   + Chat Context     │
└──────────┬───────────┘
           │
           ▼
┌───────────────────────────────────────────┐
│  Step 1: Prompt Enhancement (опционально) │
│                                           │
│  Если включено:                           │
│  - Enhancer_Prompt                        │
│  - Добавляет контекст из истории          │
│  - Разрешает неоднозначности              │
└──────────┬────────────────────────────────┘
           │
           ▼
┌───────────────────────────────────────────┐
│  Step 2: Classification                   │
│                                           │
│  QNA Classification Prompt:               │
│  - Анализ: требуется ли агент?            │
│  - Проверка: есть ли инфо в истории?      │
│  - Решение: LLM_SUFFICIENT /              │
│             AGENT_REQUIRED                │
└──────────┬────────────────────────────────┘
           │
           ├────────────────────┬────────────┐
           ▼                    ▼            │
    LLM_SUFFICIENT        AGENT_REQUIRED    │
           │                    │            │
           ▼                    ▼            │
┌──────────────────┐   ┌────────────────────────────────────┐
│  Direct Response │   │  Step 3: Agent Execution           │
│  using System +  │   │                                    │
│  Human Prompts   │   │  Pydantic AI Agent создается с:    │
│                  │   │                                    │
│  System Prompt:  │   │  ┌──────────────────────────────┐ │
│  - AI assistant  │   │  │  System Prompt (Stage 1):    │ │
│    with codebase │   │  │  "AI assistant with          │ │
│    knowledge     │   │  │   comprehensive knowledge    │ │
│                  │   │  │   of entire codebase"        │ │
│  Human Prompt:   │   │  │                              │ │
│  - Analyze input │   │  │  Persona:                    │ │
│  - Tailor resp.  │   │  │  Seasoned software architect │ │
│  - Ground in     │   │  │                              │ │
│    context       │   │  │  Guidelines:                 │ │
└──────────────────┘   │  │  1. Context Awareness        │ │
                       │  │  2. Reasoning Process        │ │
                       │  │  3. Response Structure       │ │
                       │  │  4. Honesty & Transparency   │ │
                       │  └──────────────────────────────┘ │
                       │                                    │
                       │  ┌──────────────────────────────┐ │
                       │  │  Task Description:           │ │
                       │  │  qna_task_prompt             │ │
                       │  │                              │ │
                       │  │  HOW TO traverse codebase:   │ │
                       │  │  1. Use websearch/docstrings │ │
                       │  │  2. AskKnowledgeGraphQueries │ │
                       │  │  3. GetCodeFromProbableNode  │ │
                       │  │  4. GetCodeFromMultipleNodes │ │
                       │  │  5. GetNodeNeighbours        │ │
                       │  │  6-9. Advanced navigation    │ │
                       │  │                              │ │
                       │  │  Output:                     │ │
                       │  │  - Analyze & enrich results  │ │
                       │  │  - Compose response          │ │
                       │  │  - Include citations         │ │
                       │  │  - Markdown formatting       │ │
                       │  └──────────────────────────────┘ │
                       └───────────┬────────────────────────┘
                                   │
                                   ▼
           ┌───────────────────────────────────────────────────┐
           │  Step 4: Tool Execution Loop                      │
           │                                                   │
           │  Agent имеет доступ к tools:                      │
           │  ┌──────────────────────────────────────────────┐ │
           │  │ Knowledge Graph Tools:                       │ │
           │  │ - get_code_from_multiple_node_ids            │ │
           │  │ - get_node_neighbours_from_node_id           │ │
           │  │ - get_code_from_probable_node_name           │ │
           │  │ - ask_knowledge_graph_queries                │ │
           │  │ - get_nodes_from_tags                        │ │
           │  │ - get_code_file_structure                    │ │
           │  │                                              │ │
           │  │ External Tools:                              │ │
           │  │ - webpage_extractor                          │ │
           │  │ - web_search_tool                            │ │
           │  │ - github_tool                                │ │
           │  │ - get_linear_issue, update_linear_issue      │ │
           │  │ - get_jira_issue, search_jira_issues         │ │
           │  └──────────────────────────────────────────────┘ │
           │                                                   │
           │  Execution Flow:                                  │
           │  1. Agent читает task prompt                      │
           │  2. Анализирует query                            │
           │  3. Выбирает подходящие tools                    │
           │  4. Последовательно вызывает tools               │
           │  5. Собирает результаты                          │
           │  6. Формирует ответ                              │
           │                                                   │
           │  Max iterations: from config (default 15)         │
           └───────────┬───────────────────────────────────────┘
                       │
                       ▼
           ┌───────────────────────────────────────┐
           │  Step 5: Response Generation          │
           │                                       │
           │  Human Prompt (Stage 2) применяется:  │
           │  {input} = user query                 │
           │                                       │
           │  Guiding principles:                  │
           │  - Tailor response to question type   │
           │  - Ground in code context & tools     │
           │  - Adapt to user's level              │
           │  - Maintain conversational tone       │
           │                                       │
           │  Output: Markdown formatted answer    │
           │  with code snippets, citations,       │
           │  file paths                           │
           └───────────┬───────────────────────────┘
                       │
                       ▼
           ┌───────────────────────────────────────┐
           │  ChatAgentResponse                    │
           │                                       │
           │  response: "..."  (Markdown)          │
           │  tool_calls: [ToolCallResponse, ...]  │
           │  citations: ["file1.py", ...]         │
           └───────────────────────────────────────┘
```

**Передаваемые данные по этапам:**

| Этап | Входные данные | Инструменты/Промты | Выходные данные |
|------|----------------|-------------------|-----------------|
| 1. Enhancement | Query, History | Enhancer_Prompt | Enhanced Query |
| 2. Classification | Enhanced Query, History | QNA Classification Prompt | LLM_SUFFICIENT / AGENT_REQUIRED |
| 3. Agent Init | Query, Context | QNA System Prompt + Task Prompt | Agent Instance with Tools |
| 4. Tool Loop | Query + Task Instructions | Knowledge Graph Tools (9+), External Tools (5+) | Collected Context & Code |
| 5. Response | Tool Results + Human Prompt | LLM Generation | Markdown Response |
| 6. Output | Response + Metadata | - | ChatAgentResponse |

**Пример полного потока данных:**

```python
# ===== ВХОДНЫЕ ДАННЫЕ =====
query = "How does the user authentication system work in this codebase?"
history = [
    "We are building a web application with FastAPI",
    "The app uses JWT for authentication"
]

# ===== ЭТАП 1: ENHANCEMENT (опционально) =====
enhanced_query = """
How does the user authentication system work in this FastAPI codebase
that uses JWT for authentication? Please explain the implementation
details including token generation, validation, and user session management.
"""

# ===== ЭТАП 2: CLASSIFICATION =====
classification_input = {
    "query": enhanced_query,
    "history": history
}
# Применяется QNA Classification Prompt
# Результат: AGENT_REQUIRED (требуется анализ кода)

# ===== ЭТАП 3: AGENT INITIALIZATION =====
# Создается Pydantic AI Agent с:
# - System Prompt (QNA_AGENT stage 1)
# - Task Description (qna_task_prompt)
# - Tools (14 инструментов)

# ===== ЭТАП 4: TOOL EXECUTION =====

# Iteration 1: Поиск в графе знаний
tool_call_1 = {
    "tool": "ask_knowledge_graph_queries",
    "input": "authentication JWT user login"
}
tool_result_1 = {
    "nodes": [
        {"id": "node_123", "type": "function", "name": "create_access_token",
         "file": "app/auth/jwt.py", "docstring": "Creates JWT access token..."},
        {"id": "node_456", "type": "function", "name": "verify_token",
         "file": "app/auth/jwt.py", "docstring": "Verifies JWT token..."},
        {"id": "node_789", "type": "class", "name": "UserAuthService",
         "file": "app/services/auth_service.py", "docstring": "Handles user authentication..."}
    ]
}

# Iteration 2: Получение кода функций
tool_call_2 = {
    "tool": "get_code_from_multiple_node_ids",
    "input": ["node_123", "node_456", "node_789"]
}
tool_result_2 = {
    "node_123": {
        "code": "def create_access_token(data: dict, expires_delta: Optional[timedelta] = None):\n    to_encode = data.copy()...",
        "file": "app/auth/jwt.py",
        "line_start": 15,
        "line_end": 25
    },
    "node_456": {...},
    "node_789": {...}
}

# Iteration 3: Получение зависимостей
tool_call_3 = {
    "tool": "get_node_neighbours_from_node_id",
    "input": "node_789"  # UserAuthService
}
tool_result_3 = {
    "references": [
        {"id": "node_999", "name": "User", "type": "class", "file": "app/models/user.py"},
        {"id": "node_888", "name": "hash_password", "type": "function", "file": "app/utils/security.py"}
    ],
    "referenced_by": [
        {"id": "node_777", "name": "login_endpoint", "type": "function", "file": "app/api/endpoints/auth.py"}
    ]
}

# Agent собирает все результаты и анализирует

# ===== ЭТАП 5: RESPONSE GENERATION =====
# Применяется Human Prompt (stage 2) с collected data
# LLM генерирует структурированный ответ

# ===== ВЫХОДНЫЕ ДАННЫЕ =====
ChatAgentResponse(
    response="""
# User Authentication System

The authentication system in this FastAPI codebase uses JWT (JSON Web Tokens) for secure user authentication. Here's how it works:

## Core Components

### 1. Token Generation (`app/auth/jwt.py:15-25`)
```python
def create_access_token(data: dict, expires_delta: Optional[timedelta] = None):
    to_encode = data.copy()
    # ... implementation
```
This function creates JWT tokens with user data and expiration time.

### 2. Token Verification (`app/auth/jwt.py:27-40`)
The `verify_token` function validates incoming JWT tokens...

### 3. Authentication Service (`app/services/auth_service.py`)
```python
class UserAuthService:
    def authenticate_user(self, username: str, password: str):
        # Uses hash_password from app/utils/security.py
        # Retrieves User model from app/models/user.py
        ...
```

## Authentication Flow

1. User sends credentials to `login_endpoint` (app/api/endpoints/auth.py)
2. `UserAuthService.authenticate_user` validates credentials
3. `create_access_token` generates JWT
4. Token returned to client
5. Client includes token in subsequent requests
6. `verify_token` validates token on protected endpoints

## Key Files
- `app/auth/jwt.py` - JWT token operations
- `app/services/auth_service.py` - Authentication business logic
- `app/models/user.py` - User data model
- `app/utils/security.py` - Password hashing utilities
- `app/api/endpoints/auth.py` - Authentication API endpoints
    """,
    tool_calls=[
        ToolCallResponse(
            tool_name="ask_knowledge_graph_queries",
            tool_input={"query": "authentication JWT user login"},
            tool_output="Found 3 relevant nodes..."
        ),
        ToolCallResponse(
            tool_name="get_code_from_multiple_node_ids",
            tool_input={"node_ids": ["node_123", "node_456", "node_789"]},
            tool_output="Retrieved code for 3 nodes..."
        ),
        ToolCallResponse(
            tool_name="get_node_neighbours_from_node_id",
            tool_input={"node_id": "node_789"},
            tool_output="Found 2 references and 1 referencing node..."
        )
    ],
    citations=[
        "app/auth/jwt.py",
        "app/services/auth_service.py",
        "app/models/user.py",
        "app/utils/security.py",
        "app/api/endpoints/auth.py"
    ]
)
```

**Особенности QNA Pipeline:**
- Поддержка streaming responses для реал-тайм вывода
- Автоматическое форматирование путей к файлам (удаление project prefix)
- Кэширование результатов инструментов в рамках сессии
- Адаптивная глубина анализа (max_iter может быть изменен)
- Интеграция с внешними сервисами (Linear, Jira, GitHub)
- Мультимодальность: поддержка анализа изображений (диаграммы, скриншоты)

**Типичные паттерны использования инструментов:**

1. **Широкий поиск → Углубление:**
   ```
   ask_knowledge_graph_queries →
   get_code_from_probable_node_name →
   get_node_neighbours_from_node_id
   ```

2. **Структурный анализ:**
   ```
   get_code_file_structure →
   get_nodes_from_tags →
   get_code_from_multiple_node_ids
   ```

3. **Трассировка зависимостей:**
   ```
   get_code_from_probable_node_name →
   get_node_neighbours_from_node_id (recursive) →
   get_code_from_multiple_node_ids
   ```

---

