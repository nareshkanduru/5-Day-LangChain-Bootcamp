# Tools in LangChain

## Learning Objectives

| # | Learning Objective | Description |
|---|-------------------|-------------|
| 1 | Understand Tools | Learn what "Tools" are in LangChain and how they extend AI capabilities |
| 2 | Recognize Tool Types | Identify different types of tools and their use cases |
| 3 | Understand Tool Integration | See how tools connect to AI models |

## 1. Introduction

AI models are amazing at generating text, but they have limitations. They can't:
- Search the web for current information
- Perform calculations reliably
- Access databases or files
- Call APIs or external services

**Tools** in LangChain solve this by giving AI models access to external capabilities. Think of tools as extensions—like giving the AI a calculator, a web browser, or a database connection.

A tool is essentially a function that the AI can call when it needs to do something beyond generating text. The AI decides when to use a tool, calls it, gets the result, and uses that information to answer the user.

This topic matters because real-world applications need more than just text generation. A research assistant needs to search the web. A coding helper needs to run code. A personal organizer needs to access calendars. Tools make these capabilities possible.

This fits into the "Tools" component from Day 1, and it's the foundation for building agents—AI systems that can use tools to accomplish complex tasks.

## 2. Deep-Dive Explanation

### What are "Tools" in LangChain?

A **Tool** in LangChain is a function or capability that an AI model can use to perform actions beyond text generation. Tools extend what the AI can do by giving it access to:
- External APIs (web search, weather, etc.)
- Computational functions (calculator, code execution)
- Data sources (databases, files, knowledge bases)
- System operations (file I/O, network requests)

**Simple Analogy:**
- **AI Model** = A smart assistant who can think and write
- **Tools** = The assistant's toolkit (calculator, phone, computer, etc.)
- **Together** = An assistant who can both think AND take action

### Examples of Tools

#### 1. Web Search Tool
**What it does:** Searches the internet for current information
**When to use:** Questions about recent events, current data, real-time information
**Example:** "What's the weather today?" → Tool searches weather API → AI uses result

#### 2. Calculator Tool
**What it does:** Performs mathematical calculations
**When to use:** Math problems, computations, data analysis
**Example:** "What's 15% of 340?" → Tool calculates → AI provides answer

#### 3. Database / File Access Tool
**What it does:** Queries databases or reads files
**When to use:** Accessing stored information, retrieving data
**Example:** "What products do we have?" → Tool queries database → AI formats results

#### 4. Code Execution Tool
**What it does:** Runs code and returns results
**When to use:** Testing code, performing computations, data processing
**Example:** "Run this Python code" → Tool executes → AI explains results

### How Tools Extend Model Capabilities

**Without Tools:**
```
User: "What's the current price of Bitcoin?"
AI: "I don't have access to real-time data. Based on my training data..."
(Can only use knowledge from training)
```

**With Tools:**
```
User: "What's the current price of Bitcoin?"
AI: [Decides to use Web Search Tool]
Tool: Searches for current Bitcoin price
AI: "The current price of Bitcoin is $45,230..."
(Can access real-time information)
```

### The Key Concept: "LLM Decides When to Call a Tool"

This is the powerful part: **The AI model decides when it needs a tool.**

**The Flow:**
1. User asks a question
2. AI thinks: "Do I need external information?"
3. If yes → AI calls the appropriate tool
4. Tool returns result
5. AI uses the result to answer the user

**Example:**
```
User: "What's 25 * 17 and what's the weather in Paris?"

AI Reasoning:
- "I need to calculate 25 * 17" → Use Calculator Tool
- "I need current weather" → Use Weather Tool
- Combine results → Answer user
```

### Tool Structure

A tool typically has:
- **Name:** What the tool is called
- **Description:** What it does (AI uses this to decide when to use it)
- **Function:** The actual code that performs the action
- **Input/Output:** What it takes and returns

**Conceptual Structure:**
```python
Tool(
    name="calculator",
    description="Performs mathematical calculations",
    func=calculate,  # The actual function
    input_schema={"expression": "string"}  # What it needs
)
```

### How Tools Work with AI Models

**Integration Pattern:**
```
User Question
    │
    ▼
AI Model (thinks about the question)
    │
    ├─→ "I can answer this directly" → Generate response
    │
    └─→ "I need a tool" → Call Tool → Get result → Generate response
```

**Visual Flow:**
```
┌─────────────┐
│   User      │
│   Question  │
└──────┬──────┘
       │
       ▼
┌─────────────┐
│   AI Model  │
│  (Decides)  │
└──┬──────┬───┘
   │      │
   │      └──→ Needs Tool?
   │              │
   │              ▼
   │         ┌─────────┐
   │         │  Tool   │
   │         │ (Runs)  │
   │         └────┬────┘
   │              │
   │              ▼
   │         ┌─────────┐
   │         │ Result  │
   │         └────┬────┘
   │              │
   └──────────────┘
           │
           ▼
    ┌─────────────┐
    │   AI Uses   │
    │   Result    │
    │   to Answer │
    └─────────────┘
```

## 3. Examples

### Example 1: Web Search Tool

**Scenario:** AI needs current information that's not in its training data.

**Conceptual Flow:**
```python
# Tool definition (conceptual)
search_tool = Tool(
    name="web_search",
    description="Searches the web for current information",
    func=search_web
)

# User asks question
user_question = "What happened in AI news today?"

# AI decides to use tool
# Tool searches web
results = search_tool.run("AI news today")

# AI uses results
response = "Based on recent news, [uses tool results]..."
```

**What Happens:**
1. User asks about current events
2. AI recognizes it needs current information
3. AI calls web search tool
4. Tool returns recent news
5. AI synthesizes results into answer

**Key Point:** Tool provides information AI doesn't have in its training data.

### Example 2: Calculator Tool

**Scenario:** User asks a math question that requires accurate calculation.

**Conceptual Flow:**
```python
# Tool definition
calc_tool = Tool(
    name="calculator",
    description="Performs accurate mathematical calculations",
    func=calculate
)

# User asks
user_question = "What's 15% of 1,450?"

# AI decides: "This needs calculation"
result = calc_tool.run("0.15 * 1450")

# AI uses result
response = "15% of 1,450 is 217.5"
```

**What Happens:**
1. User asks math question
2. AI recognizes it needs calculation
3. AI calls calculator tool
4. Tool performs calculation accurately
5. AI provides answer with confidence

**Key Point:** Tool ensures accuracy for computations.

### Example 3: Database Access Tool

**Scenario:** AI needs to retrieve information from a database.

**Conceptual Flow:**
```python
# Tool definition
db_tool = Tool(
    name="database_query",
    description="Queries the product database",
    func=query_database
)

# User asks
user_question = "What products do we have in stock?"

# AI decides to query database
products = db_tool.run("SELECT * FROM products WHERE stock > 0")

# AI formats results
response = "We have the following products in stock: [formats results]"
```

**What Happens:**
1. User asks about stored data
2. AI recognizes it needs database access
3. AI calls database tool
4. Tool queries database
5. AI formats and presents results

**Key Point:** Tool provides access to stored, structured data.

### Example 4: Multiple Tools

**Scenario:** User question requires multiple tools.

**Conceptual Flow:**
```python
# User asks complex question
user_question = "What's the weather in Paris and convert 75°F to Celsius?"

# AI reasoning:
# 1. Need weather → Use weather_tool
weather = weather_tool.run("Paris")
# 2. Need conversion → Use calculator_tool
celsius = calculator_tool.run("(75 - 32) * 5/9")

# AI combines results
response = f"The weather in Paris is {weather}. 75°F is {celsius}°C."
```

**What Happens:**
1. User asks multi-part question
2. AI identifies multiple needs
3. AI calls multiple tools
4. AI combines results
5. AI provides comprehensive answer

**Key Point:** AI can use multiple tools to answer complex questions.

## 4. Summary / Key Takeaways

- **Tools extend AI capabilities** by providing access to external functions, APIs, and data sources.

- **Common tool types include:** Web search, calculators, database access, code execution, file operations.

- **The AI decides when to use tools**—it analyzes the question and determines if a tool is needed.

- **Tools enable real-time information**—AI can access current data, not just training knowledge.

- **Tools ensure accuracy**—calculations, data queries, and computations are performed reliably.

- **Multiple tools can be used together**—complex questions may require multiple tools.

- **Tools have structure:** name, description, function, and input/output specifications.

- **Understanding tools** is the foundation for building agents—AI systems that can use tools autonomously.

- **Tools bridge the gap** between AI's text generation capabilities and real-world actions/data access.

- **Real-world applications** rely heavily on tools for web search, calculations, data access, and system integration.

