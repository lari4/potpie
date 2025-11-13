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

## ПАЙПЛАЙН 4: MULTI-AGENT SYSTEM (Координация через Supervisor)

**Назначение:** Решение сложных задач через оркестрацию нескольких специализированных агентов под управлением Supervisor agent.

**Расположение:** `app/modules/intelligence/agents/chat_agents/pydantic_multi_agent.py`

**ASCII Диаграмма:**
```
┌────────────────────────────┐
│  User Query + Context      │
│  (Complex Task)            │
└─────────────┬──────────────┘
              │
              ▼
┌─────────────────────────────────────────────────────────────┐
│  SUPERVISOR AGENT INITIALIZATION                            │
│                                                             │
│  Pydantic AI Agent создается с:                             │
│  ┌────────────────────────────────────────────────────────┐ │
│  │  Instructions (System Prompt):                         │ │
│  │  "Problem-solving supervisor who orchestrates          │ │
│  │   subagents to efficiently solve complex tasks"        │ │
│  │                                                        │ │
│  │  Phases:                                               │ │
│  │  🚀 MANDATORY PLANNING:                                │ │
│  │     1. Analyze (objectives, dependencies, constraints) │ │
│  │     2. Break down (logical, delegable chunks)          │ │
│  │     3. Create TODOs (use create_todo tool)             │ │
│  │     4. Plan delegation (execution order, context)      │ │
│  │     5. Document strategy                               │ │
│  │                                                        │ │
│  │  📋 EXECUTION & ADAPTATION:                            │ │
│  │     - Execute systematically                           │ │
│  │     - Track progress (update todo status)              │ │
│  │     - Adapt plan based on discoveries                  │ │
│  │     - Verify completion                                │ │
│  │                                                        │ │
│  │  🎯 INTELLIGENT DELEGATION:                            │ │
│  │     - When to delegate                                 │ │
│  │     - How to delegate effectively                      │ │
│  │     - Pass context via `context` parameter             │ │
│  │                                                        │ │
│  │  💾 CODE MANAGEMENT:                                   │ │
│  │     - ALWAYS use code changes tools                    │ │
│  │     - Fetch files with line numbers                    │ │
│  │     - Preserve indentation                             │ │
│  │     - Verify edits                                     │ │
│  └────────────────────────────────────────────────────────┘ │
│                                                             │
│  Tools Available:                                           │
│  - Delegation tools: delegate_to_think_execute              │
│  - Code management: add_file, update_lines, insert, delete  │
│  - Code display: show_updated_file, show_diff               │
│  - TODO management: create_todo, update_todo, get_todos     │
│  - Session tracking: get_session_metadata                   │
│  - Knowledge graph tools (all from QNA agent)               │
│  - External tools (web, github, linear, jira)               │
└─────────────┬───────────────────────────────────────────────┘
              │
              ▼
┌─────────────────────────────────────────────────────────────┐
│  PHASE 1: PLANNING (Обязательная фаза)                      │
│                                                             │
│  Supervisor Agent выполняет:                                │
│                                                             │
│  1. Анализирует запрос:                                     │
│     "User wants to implement authentication system          │
│      with JWT, need to analyze existing code,               │
│      implement new endpoints, write tests"                  │
│                                                             │
│  2. Разбивает на chunk'и:                                   │
│     ┌─────────────────────────────────────────────┐        │
│     │ Chunk 1: Analyze existing auth structure    │        │
│     │ Chunk 2: Design JWT implementation          │        │
│     │ Chunk 3: Implement JWT utilities            │        │
│     │ Chunk 4: Create auth endpoints              │        │
│     │ Chunk 5: Write unit tests                   │        │
│     │ Chunk 6: Write integration tests            │        │
│     └─────────────────────────────────────────────┘        │
│                                                             │
│  3. Создает TODOs через create_todo:                        │
│     ┌──────────────────────────────────────────────────┐   │
│     │ TODO 1: [pending] Analyze existing auth code     │   │
│     │ TODO 2: [pending] Design JWT structure           │   │
│     │ TODO 3: [pending] Implement create_token()       │   │
│     │ TODO 4: [pending] Implement verify_token()       │   │
│     │ TODO 5: [pending] Create /login endpoint         │   │
│     │ TODO 6: [pending] Create /verify endpoint        │   │
│     │ TODO 7: [pending] Write unit tests               │   │
│     │ TODO 8: [pending] Write integration tests        │   │
│     └──────────────────────────────────────────────────┘   │
│                                                             │
│  4. Документирует стратегию в ответе пользователю          │
└─────────────┬───────────────────────────────────────────────┘
              │
              ▼
┌─────────────────────────────────────────────────────────────┐
│  PHASE 2: EXECUTION LOOP                                    │
│                                                             │
│  Supervisor итеративно выполняет задачи:                    │
│                                                             │
│  ┌───────────────────────────────────────────────────────┐ │
│  │ Iteration 1: Analyze existing code                    │ │
│  │ ─────────────────────────────────────────────────────│ │
│  │                                                       │ │
│  │ 1. Update TODO 1: pending → in_progress              │ │
│  │    Tool: update_todo(id=1, status="in_progress")     │ │
│  │                                                       │ │
│  │ 2. Use knowledge graph tools directly:               │ │
│  │    Tool: ask_knowledge_graph_queries                  │ │
│  │    Input: "authentication user login"                 │ │
│  │    Result: Found existing auth module structure       │ │
│  │                                                       │ │
│  │ 3. Fetch existing code:                              │ │
│  │    Tool: get_code_from_probable_node_name            │ │
│  │    Input: "auth_service"                             │ │
│  │    Result: Current auth implementation details        │ │
│  │                                                       │ │
│  │ 4. Update TODO 1: in_progress → completed            │ │
│  │    Tool: update_todo(id=1, status="completed",       │ │
│  │                     notes="Found basic auth...")      │ │
│  └───────────────────────────────────────────────────────┘ │
│                                                             │
│  ┌───────────────────────────────────────────────────────┐ │
│  │ Iteration 2: Implement JWT token creation            │ │
│  │ ─────────────────────────────────────────────────────│ │
│  │                                                       │ │
│  │ 1. Update TODO 3: pending → in_progress              │ │
│  │                                                       │ │
│  │ 2. Fetch file structure:                             │ │
│  │    Tool: fetch_file                                   │ │
│  │    Input: path="app/auth/jwt.py",                    │ │
│  │           with_line_numbers=true                      │ │
│  │    Result: Existing file content with line numbers    │ │
│  │                                                       │ │
│  │ 3. Add new code:                                     │ │
│  │    Tool: insert_lines                                │ │
│  │    Input: file="app/auth/jwt.py",                    │ │
│  │           line_number=10,                            │ │
│  │           content="def create_access_token(...)..."  │ │
│  │    Result: Code inserted                             │ │
│  │                                                       │ │
│  │ 4. Verify changes:                                   │ │
│  │    Tool: fetch_file (с контекстом вокруг строки)     │ │
│  │    Проверка: indentation ✓, syntax ✓                 │ │
│  │                                                       │ │
│  │ 5. Display changes:                                  │ │
│  │    Tool: show_diff(project_id)                       │ │
│  │    Tool: show_updated_file                           │ │
│  │                                                       │ │
│  │ 6. Update TODO 3: in_progress → completed            │ │
│  └───────────────────────────────────────────────────────┘ │
│                                                             │
│  ┌───────────────────────────────────────────────────────┐ │
│  │ Iteration 3: Delegate test writing                   │ │
│  │ ─────────────────────────────────────────────────────│ │
│  │                                                       │ │
│  │ Decision: Тесты - это focused task, делегируем!      │ │
│  │                                                       │ │
│  │ 1. Update TODO 7: pending → in_progress              │ │
│  │                                                       │ │
│  │ 2. Prepare delegation:                               │ │
│  │    ┌─────────────────────────────────────────────┐   │ │
│  │    │ DELEGATION CALL                             │   │ │
│  │    │                                             │   │ │
│  │    │ Tool: delegate_to_think_execute             │   │ │
│  │    │                                             │   │ │
│  │    │ Input:                                      │   │ │
│  │    │   task_description:                         │   │ │
│  │    │     "Write unit tests for JWT functions     │   │ │
│  │    │      create_access_token and verify_token"  │   │ │
│  │    │                                             │   │ │
│  │    │   context:                                  │   │ │
│  │    │     "JWT implementation in app/auth/jwt.py  │   │ │
│  │    │      lines 10-50. Functions use SECRET_KEY  │   │ │
│  │    │      from config. Return format is dict     │   │ │
│  │    │      with 'access_token' and 'token_type'   │   │ │
│  │    │      keys. Test framework: pytest."         │   │ │
│  │    └─────────────────────────────────────────────┘   │ │
│  │                                                       │ │
│  │ 3. Delegation процесс запускается...                 │ │
│  │    (см. SUB-AGENT EXECUTION ниже)                    │ │
│  │                                                       │ │
│  │ 4. Получен результат от sub-agent:                   │ │
│  │    Result: "## Task Result\n\nCreated test suite..." │ │
│  │                                                       │ │
│  │ 5. Extract Task Result section:                      │ │
│  │    Extracted: "Created test suite with 8 tests..."   │ │
│  │                                                       │ │
│  │ 6. Update TODO 7: in_progress → completed            │ │
│  │    Notes: "Sub-agent created comprehensive tests"    │ │
│  └───────────────────────────────────────────────────────┘ │
│                                                             │
│  ... продолжение для остальных TODOs ...                   │
│                                                             │
└─────────────┬───────────────────────────────────────────────┘
              │
              ├──────────────────────────┐
              │                          │
              ▼                          ▼
┌─────────────────────────┐   ┌────────────────────────────────┐
│  DIRECT TOOL USAGE      │   │  SUB-AGENT EXECUTION           │
│                         │   │  (Delegation)                  │
│  Supervisor использует: │   │                                │
│  - Knowledge graph      │   │  ┌──────────────────────────┐  │
│  - Code management      │   │  │ 1. Create Delegate Agent │  │
│  - Web search           │   │  │    Type: think_execute   │  │
│  - GitHub/Jira/Linear   │   │  │                          │  │
│  - TODO management      │   │  │    Configuration:        │  │
│                         │   │  │    Role: "Task Execution │  │
│  Когда:                 │   │  │           Specialist"    │  │
│  - Нужен общий контекст │   │  │    Goal: "Execute        │  │
│  - Координация задач    │   │  │           specific tasks"│  │
│  - Управление кодом     │   │  │                          │  │
└─────────────────────────┘   │  │    Backstory: "Focused   │  │
                              │  │    task executor..."     │  │
                              │  │                          │  │
                              │  │    Task Description:     │  │
                              │  │    "Execute the specific │  │
                              │  │     well-defined task"   │  │
                              │  └──────────────────────────┘  │
                              │                                │
                              │  ┌──────────────────────────┐  │
                              │  │ 2. Build Delegation      │  │
                              │  │    Prompt                │  │
                              │  │                          │  │
                              │  │    Template:             │  │
                              │  │    "Execute this focused │  │
                              │  │     task for supervisor: │  │
                              │  │                          │  │
                              │  │     TASK:                │  │
                              │  │     {task_description}   │  │
                              │  │                          │  │
                              │  │     PROJECT CONTEXT:     │  │
                              │  │     {project_context}    │  │
                              │  │                          │  │
                              │  │     Task-specific:       │  │
                              │  │     {context}"           │  │
                              │  └──────────────────────────┘  │
                              │                                │
                              │  ┌──────────────────────────┐  │
                              │  │ 3. Run Delegate Agent    │  │
                              │  │                          │  │
                              │  │    Agent выполняет:      │  │
                              │  │    - Читает task + ctx   │  │
                              │  │    - Использует tools    │  │
                              │  │      (те же что у        │  │
                              │  │       supervisor)        │  │
                              │  │    - Формирует результат │  │
                              │  │      в "## Task Result"  │  │
                              │  │      секции              │  │
                              │  │                          │  │
                              │  │    Max iterations: 15    │  │
                              │  │    Independent usage     │  │
                              │  │    tracking              │  │
                              │  └──────────────────────────┘  │
                              │                                │
                              │  ┌──────────────────────────┐  │
                              │  │ 4. Return Result         │  │
                              │  │                          │  │
                              │  │    AgentDelegationResult:│  │
                              │  │    - agent_type          │  │
                              │  │    - result (str)        │  │
                              │  │    - success (bool)      │  │
                              │  │    - error (optional)    │  │
                              │  │    - usage (tokens)      │  │
                              │  └──────────────────────────┘  │
                              └────────────────────────────────┘
              │
              ▼
┌─────────────────────────────────────────────────────────────┐
│  PHASE 3: COMPLETION & VERIFICATION                         │
│                                                             │
│  1. Проверка всех TODOs:                                    │
│     Tool: get_todos()                                       │
│     Verify: all status === "completed"                      │
│                                                             │
│  2. Review session changes:                                 │
│     Tool: get_session_metadata()                            │
│     Returns: {                                              │
│       "files_modified": 5,                                  │
│       "total_lines_added": 234,                             │
│       "total_lines_removed": 12,                            │
│       "files": [...]                                        │
│     }                                                       │
│                                                             │
│  3. Display all changes:                                    │
│     Tool: show_diff(project_id) для каждого файла          │
│     Tool: show_updated_file для критичных файлов           │
│                                                             │
│  4. Final response generation                               │
└─────────────┬───────────────────────────────────────────────┘
              │
              ▼
┌─────────────────────────────────────────────────────────────┐
│  OUTPUT: ChatAgentResponse                                  │
│                                                             │
│  response: """                                              │
│    # JWT Authentication Implementation Complete             │
│                                                             │
│    ✅ Completed Tasks:                                      │
│    1. Analyzed existing auth structure                      │
│    2. Implemented JWT token functions                       │
│    3. Created authentication endpoints                      │
│    4. Written comprehensive tests                           │
│                                                             │
│    📦 Files Modified (5):                                   │
│    - app/auth/jwt.py (+89 lines)                           │
│    - app/api/endpoints/auth.py (+67 lines)                 │
│    - tests/test_jwt.py (+45 lines)                         │
│    - tests/test_auth_endpoints.py (+33 lines)              │
│    - app/core/config.py (+12 lines)                        │
│                                                             │
│    🔍 Changes Summary:                                      │
│    [Diff displays...]                                       │
│  """                                                        │
│                                                             │
│  tool_calls: [                                              │
│    {tool: "create_todo", ...},                             │
│    {tool: "ask_knowledge_graph_queries", ...},             │
│    {tool: "insert_lines", ...},                            │
│    {tool: "delegate_to_think_execute", ...},               │
│    {tool: "show_diff", ...},                               │
│    ...                                                      │
│  ]                                                          │
│                                                             │
│  citations: [file paths from code changes]                  │
└─────────────────────────────────────────────────────────────┘
```

**Ключевые особенности Multi-Agent Pipeline:**

1. **Обязательная фаза планирования:**
   - TODO creation before execution
   - Strategy documentation
   - Dependency mapping

2. **Адаптивное выполнение:**
   - Plan evolves based on discoveries
   - TODO updates reflect progress
   - Context accumulation

3. **Умное делегирование:**
   - Context passing через `context` parameter
   - Targeted task delegation
   - Independent usage tracking для sub-agents

4. **Управление кодом:**
   - Persistent code changes manager
   - Line-level precision (insert_lines, delete_lines, update_file_lines)
   - Automatic indentation preservation
   - Verification after edits

5. **Streaming и события:**
   - Real-time TODO updates
   - Tool call streaming
   - Delegation progress tracking

**Когда используется Multi-Agent vs Single Agent:**
- **Multi-Agent:** Сложные задачи, требующие планирования, несколько этапов, code generation
- **Single Agent:** Простые lookup, Q&A, debugging assistance

---

## РЕЗЮМЕ ПАЙПЛАЙНОВ

### Основные типы пайплайнов

| Пайплайн | Сложность | Использование | Ключевые компоненты |
|----------|-----------|---------------|---------------------|
| Auto-Router | Низкая | Маршрутизация запросов | Classification LLM, Agent Descriptions |
| Classification | Средняя | Определение необходимости агента | 7 специализированных промтов |
| QNA Agent | Средняя-Высокая | Вопросы о кодовой базе | Knowledge Graph, 14+ tools |
| Multi-Agent | Очень высокая | Сложные задачи, code generation | Supervisor, Delegates, TODO system, Code Manager |

### Поток данных в системе

```
User Query
    │
    ├─→ [Prompt Enhancement] (опционально)
    │       └─→ Enhanced Query
    │
    ├─→ [Auto-Router] (если включен)
    │       └─→ Selected Agent
    │
    ├─→ [Classification]
    │       ├─→ LLM_SUFFICIENT → Direct LLM Response
    │       └─→ AGENT_REQUIRED → Full Agent Pipeline
    │
    └─→ [Agent Execution]
            ├─→ Single Agent (QNA, Debug, Test, etc.)
            │       ├─→ System Prompt (Stage 1)
            │       ├─→ Task Prompt
            │       ├─→ Tool Loop
            │       └─→ Human Prompt (Stage 2)
            │
            └─→ Multi-Agent System
                    ├─→ Supervisor Agent
                    │       ├─→ Planning Phase (TODOs)
                    │       ├─→ Execution Loop
                    │       │       ├─→ Direct Tool Usage
                    │       │       └─→ Delegation to Sub-Agents
                    │       └─→ Completion & Verification
                    │
                    └─→ Delegate Agents (Think-Execute)
                            ├─→ Delegation Prompt
                            ├─→ Tool Execution
                            └─→ Task Result
```

### Использование промтов по этапам

**Этап 1: Routing & Classification**
- Auto Router Classification Prompt
- Agent-specific Classification Prompts (7 типов)
- Prompt Enhancement (2 варианта)

**Этап 2: Agent Initialization**
- System Prompts (Stage 1) - определяют личность и роль
- Task Prompts - детальные инструкции по выполнению

**Этап 3: Execution**
- Human Prompts (Stage 2) - обработка пользовательского ввода
- Delegation Prompts - для multi-agent системы

**Этап 4: Specialized Contexts**
- Multimodal Analysis Instructions - для изображений
- Code Management Guidelines - для работы с кодом

### Инструменты по категориям

**Knowledge Graph (9 инструментов):**
- `ask_knowledge_graph_queries` - NL запросы к графу
- `get_code_from_probable_node_name` - поиск по имени
- `get_code_from_multiple_node_ids` - batch получение кода
- `get_node_neighbours_from_node_id` - анализ зависимостей
- `get_nodes_from_tags` - поиск по тегам
- `get_code_file_structure` - структура файлов
- `fetch_file` - получение файла с опциональными line numbers
- `analyze_code_structure` - AST анализ

**Code Changes Management (7 инструментов):**
- `add_file_to_changes` - добавить новый файл
- `update_file_lines` - заменить строки
- `insert_lines` - вставить на позицию
- `delete_lines` - удалить диапазон
- `replace_in_file` - замена по паттерну
- `show_updated_file` - показать полный файл
- `show_diff` / `get_file_diff` - показать изменения

**External Services (8+ инструментов):**
- `web_search_tool` - поиск в интернете
- `webpage_extractor` - извлечение контента
- `github_tool` - работа с GitHub
- `get_linear_issue`, `update_linear_issue` - Linear integration
- `get_jira_issue`, `search_jira_issues` - Jira integration

**TODO Management (3 инструмента):**
- `create_todo` - создать задачу
- `update_todo` - обновить статус/notes
- `get_todos` - получить список

### Паттерны обработки ошибок

**Classification Errors:**
```python
try:
    classification = await llm_provider.call_with_structured_output(...)
except (ValueError, TypeError, KeyError, Exception):
    # Fallback к текущему агенту
    selected_agent = ctx.curr_agent_id
```

**Delegation Errors:**
```python
AgentDelegationResult(
    agent_type=agent_type,
    success=False,
    error="timeout" | "empty_result" | "exception",
    result="## Task Result\n❌ ERROR: ..."
)
# Supervisor может retry или выбрать другой подход
```

**Tool Execution Errors:**
- Wrapped в try-except
- Возвращают error message string
- Agent может адаптировать стратегию

### Оптимизации и best practices

**Token Optimization:**
- Code changes tools вместо включения кода в response text (70-85% экономии)
- Task Result extraction для delegation (только нужная часть)
- Structured output (Pydantic) для надежности

**Context Management:**
- Context passing в delegation (избежать повторного fetch)
- Session-based code changes (персистентность)
- TODO system для tracking прогресса

**Tool Usage Patterns:**
1. **Wide → Deep:** ask_knowledge_graph → get_code → get_neighbours
2. **Structure First:** get_file_structure → analyze_code → get_code
3. **Dependency Tracing:** get_code → get_neighbours (recursive)

### Различия между агентами

| Агент | Фокус | Ключевые промты | Специализация tools |
|-------|-------|-----------------|---------------------|
| QNA | Объяснение кода | Context awareness, Citations | Knowledge Graph |
| Debug | Поиск проблем | Error analysis, Hypotheses | KG + Logging suggestions |
| Unit Test | Генерация тестов | Test plans, Coverage | KG + Test frameworks |
| Integration Test | Интеграционные тесты | Component analysis, Mocking | KG + Imports resolution |
| Code Changes | Blast radius | Impact analysis, Entry points | KG + Change analysis |
| LLD | Дизайн | Architecture, Consistency | KG + Design patterns |
| Code Gen | Генерация кода | Precise editing, Indentation | Code Changes Manager |
| General Purpose | Общие запросы | Web access, Simple lookups | Web tools, No KG |

### Streaming и Real-time Updates

**Supported Events:**
- `PartStartEvent` - начало генерации
- `PartDeltaEvent` - инкрементальный текст
- `FunctionToolCallEvent` - вызов инструмента
- `FunctionToolResultEvent` - результат инструмента
- TODO updates - обновления статуса задач
- Delegation events - начало/завершение delegation

**User Experience:**
```
User видит в реальном времени:
1. "🤔 Analyzing query..."
2. "📋 Created TODO: Analyze existing code"
3. "🔍 Using tool: ask_knowledge_graph_queries"
4. "✅ Completed TODO: Analyze existing code"
5. "👥 Delegating to think_execute agent..."
6. "✅ Received result from sub-agent"
7. "📝 Final response..."
```

---

## ЗАКЛЮЧЕНИЕ

Система Potpie использует сложную архитектуру агентов с четкими пайплайнами для обработки различных типов запросов. Ключевые принципы:

1. **Модульность:** Каждый агент специализирован, но использует общую инфраструктуру
2. **Адаптивность:** Classification и routing обеспечивают правильный выбор агента
3. **Эффективность:** Structured output, token optimization, context reuse
4. **Прозрачность:** Detailed tool calls, citations, streaming updates
5. **Масштабируемость:** Multi-agent система для сложных задач

**Общее количество промтов:** 30+
**Общее количество инструментов:** 27+
**Типов агентов:** 8 (7 специализированных + 1 multi-agent)
**Пайплайнов:** 5 основных + варианты

