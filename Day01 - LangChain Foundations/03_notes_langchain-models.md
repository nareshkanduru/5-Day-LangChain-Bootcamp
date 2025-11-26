# LangChain Models

## Learning Objectives

| # | Learning Objective | Description |
|---|-------------------|-------------|
| 1 | Understand Model Types | Learn the difference between LLMs and Chat Models |
| 2 | Initialize Models | Know how to set up and configure models in LangChain |
| 3 | Call Models | Learn how to invoke models and get responses |

## 1. Introduction

When we say "Models" in LangChain, we're talking about the AI systems that generate text—the brains of your application. But not all models work the same way. Some are designed for simple text completion (like autocomplete), while others are designed for conversations (like chatbots).

Understanding models is the first practical step in building LangChain apps because everything else builds on top of models. You can't have prompts without a model to send them to, and you can't have chains without models to connect.

This topic matters because choosing the right model type and knowing how to use it correctly is fundamental to building effective GenAI applications. It fits at the foundation of LangChain—models are what make everything else possible.

## 2. Deep-Dive Explanation

### What "Models" Mean in LangChain

In LangChain, a "Model" is an interface to an AI system that can generate text. LangChain provides a standardized way to interact with different AI providers (OpenAI, Anthropic, local models, etc.) so you can switch between them easily.

Think of it like this: different car brands (OpenAI, Anthropic) make different engines (GPT-4, Claude), but LangChain gives you a universal steering wheel and pedals so you can drive any car the same way.

### Two Main Types of Models

LangChain distinguishes between two types of models:

#### 1. LLMs (Large Language Models)
- **Purpose:** Text completion
- **Input:** A single string (prompt)
- **Output:** A single string (completion)
- **Use Case:** Simple Q&A, text generation, summarization
- **Example:** "Complete this sentence: The capital of France is..."

#### 2. Chat Models
- **Purpose:** Conversational interactions
- **Input:** A list of messages (system, human, AI)
- **Output:** A message object
- **Use Case:** Chatbots, multi-turn conversations
- **Example:** Chatting with a tutor that remembers context

### The Key Difference

**LLMs** are like a typewriter—you give it text, it completes it.

**Chat Models** are like talking to a person—you have a conversation with back-and-forth messages.

### How LangChain Represents Models

LangChain wraps different AI providers in a consistent interface:

```python
# LLM example
from langchain.llms import OpenAI
llm = OpenAI(model_name="text-davinci-003")

# Chat Model example
from langchain.chat_models import ChatOpenAI
chat = ChatOpenAI(model_name="gpt-3.5-turbo")
```

Both follow similar patterns, but Chat Models work with message objects instead of plain strings.

### Providers (High-Level Overview)

LangChain supports many providers:
- **OpenAI** (GPT-3.5, GPT-4)
- **Anthropic** (Claude)
- **Local models** (via Ollama, HuggingFace)
- **Open-source models** (Llama, Mistral)

You don't need to learn each provider's API—LangChain handles that. You just need an API key (for cloud providers) or a local setup (for local models).

### Basic Model Interaction Flow

```
┌─────────────┐
│   Your      │
│   Code      │
└──────┬──────┘
       │
       ▼
┌─────────────┐
│  LangChain  │
│   Model     │  ← Standardized interface
│   Wrapper   │
└──────┬──────┘
       │
       ▼
┌─────────────┐
│   Actual    │
│   AI Model  │  ← OpenAI, Anthropic, etc.
│   (API)     │
└──────┬──────┘
       │
       ▼
┌─────────────┐
│   Response  │
│   (Text)    │
└─────────────┘
```

## 3. Examples

### Example 1: Calling an LLM for Text Completion

**Scenario:** You want to complete a sentence or answer a simple question.

```python
from langchain.llms import OpenAI

# Initialize the model
llm = OpenAI(temperature=0.7)

# Call the model with a prompt
prompt = "What is the capital of France?"
response = llm.invoke(prompt)

print(response)
```

**Expected Output:**
```
The capital of France is Paris.
```

**What Happens:**
1. You create an LLM instance
2. You pass a string prompt
3. The model generates a completion
4. You get back a string response

**Key Points:**
- `invoke()` is the method to call the model
- `temperature` controls randomness (0.0 = deterministic, 1.0 = creative)
- Input and output are both strings

### Example 2: Calling a Chat Model with Messages

**Scenario:** You want to have a conversation with context.

```python
from langchain.chat_models import ChatOpenAI
from langchain.schema import HumanMessage, SystemMessage

# Initialize the chat model
chat = ChatOpenAI(temperature=0.7)

# Create messages
messages = [
    SystemMessage(content="You are a helpful Python tutor."),
    HumanMessage(content="Explain what a list is in Python.")
]

# Call the model
response = chat.invoke(messages)

print(response.content)
```

**Expected Output:**
```
A list in Python is a collection of items that are ordered and changeable...
```

**What Happens:**
1. You create a Chat Model instance
2. You create a list of messages (system sets role, human asks question)
3. The model generates a response message
4. You access the content with `.content`

**Key Points:**
- Chat models use message objects, not strings
- `SystemMessage` sets the AI's role/personality
- `HumanMessage` is the user's input
- Response is a message object with `.content` attribute

### Example 3: Simple Q&A with LLM

**Scenario:** Quick one-off questions.

```python
from langchain.llms import OpenAI

llm = OpenAI()

# Simple question
answer = llm.invoke("What is 2+2?")
print(answer)
```

**Output:**
```
2+2 equals 4.
```

**When to Use LLMs:**
- Simple, single-turn questions
- Text completion tasks
- When you don't need conversation history

### Example 4: Conversational Chat with Chat Model

**Scenario:** Multi-turn conversation with context.

```python
from langchain.chat_models import ChatOpenAI
from langchain.schema import HumanMessage, AIMessage, SystemMessage

chat = ChatOpenAI()

# First turn
messages = [
    SystemMessage(content="You are a friendly assistant."),
    HumanMessage(content="My name is Alex.")
]
response1 = chat.invoke(messages)
print(f"AI: {response1.content}")

# Second turn (with context)
messages.append(AIMessage(content=response1.content))
messages.append(HumanMessage(content="What's my name?"))
response2 = chat.invoke(messages)
print(f"AI: {response2.content}")
```

**Expected Output:**
```
AI: Nice to meet you, Alex! How can I help you today?
AI: Your name is Alex!
```

**What Happens:**
1. First turn: User introduces themselves
2. AI responds
3. Second turn: Previous messages are included
4. AI remembers the name from context

**When to Use Chat Models:**
- Multi-turn conversations
- When you need the AI to remember context
- Chatbot applications

### Example 5: Comparing LLM vs Chat Model

**LLM Approach:**
```python
from langchain.llms import OpenAI
llm = OpenAI()
response = llm.invoke("Explain recursion simply.")
# Simple string in, string out
```

**Chat Model Approach:**
```python
from langchain.chat_models import ChatOpenAI
from langchain.schema import HumanMessage, SystemMessage

chat = ChatOpenAI()
messages = [
    SystemMessage(content="You are a teacher."),
    HumanMessage(content="Explain recursion simply.")
]
response = chat.invoke(messages)
# Message objects in, message object out
```

**Key Difference:**
- LLMs: String → String
- Chat Models: Messages → Message (with role information)

## 4. Summary / Key Takeaways

- **Models are the foundation** of LangChain applications—everything else builds on top of them.

- **There are two main types:** LLMs (text completion) and Chat Models (conversational).

- **LLMs take strings and return strings**—perfect for simple Q&A and text generation.

- **Chat Models take message objects and return message objects**—perfect for chatbots and multi-turn conversations.

- **LangChain provides a standardized interface** so you can switch between different AI providers (OpenAI, Anthropic, etc.) easily.

- **Use `invoke()` to call models**—this is the standard method for both LLMs and Chat Models.

- **Chat Models are better for conversations** because they maintain message structure and context.

- **LLMs are simpler for one-off tasks** where you don't need conversation history.

- **Temperature parameter controls creativity**—lower values (0.0-0.3) are more focused, higher values (0.7-1.0) are more creative.

- **Understanding models is the first step** to building any LangChain application.

