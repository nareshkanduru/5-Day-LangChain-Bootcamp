# Building a Chatbot with Messages

## Learning Objectives

| # | Learning Objective | Description |
|---|-------------------|-------------|
| 1 | Understand Chat Models | Learn the difference between chat models and text models |
| 2 | Work with Messages | Understand system, human, and AI message types |
| 3 | Build a Chat Loop | Create a simple conversational interface |

## 1. Introduction

When you chat with someone, you don't just send random text—you have a conversation with context. "Hey, how are you?" is followed by "I'm good, thanks!" because the second message understands the first.

**Chat Models** in LangChain are designed for exactly this—conversations with context. Unlike simple text completion models (LLMs), chat models work with structured messages that have roles: system messages (instructions), human messages (user input), and AI messages (responses).

This topic matters because most real-world GenAI applications are conversational. Whether it's a customer support bot, a tutor, or a personal assistant, they all need to understand context and maintain conversation flow. Understanding messages is the foundation of building any chatbot.

This fits into the "Models" component from Day 1, but focuses specifically on the conversational aspect that makes chatbots feel natural and helpful.

## 2. Deep-Dive Explanation

### Chat Models vs Text Models

**Text Models (LLMs):**
- Take a single string as input
- Return a single string as output
- No concept of conversation or roles
- Example: "Complete this sentence: The capital of France is..."

**Chat Models:**
- Take a list of messages as input
- Each message has a role (system, human, AI)
- Maintain conversation context
- Return a message object
- Example: A back-and-forth conversation

**Why the Difference Matters:**
Chat models are trained specifically for conversations, so they understand context better. They know when you're asking a follow-up question versus starting a new topic.

### Message Types in LangChain

LangChain represents messages using specific classes:

#### 1. SystemMessage
**Purpose:** Sets the AI's role, personality, or instructions
**When to use:** At the beginning of a conversation, or to change the AI's behavior
**Example:**
```python
SystemMessage(content="You are a helpful Python tutor.")
```

#### 2. HumanMessage
**Purpose:** Represents the user's input
**When to use:** Every time the user says something
**Example:**
```python
HumanMessage(content="What is a list in Python?")
```

#### 3. AIMessage
**Purpose:** Represents the AI's response
**When to use:** Storing the AI's previous responses for context
**Example:**
```python
AIMessage(content="A list is a collection of items...")
```

### How LangChain Represents Messages

Messages are objects, not just strings:

```python
from langchain.schema import SystemMessage, HumanMessage, AIMessage

# System message (sets context)
system_msg = SystemMessage(content="You are a friendly assistant.")

# Human message (user input)
human_msg = HumanMessage(content="Hello!")

# AI message (AI response)
ai_msg = AIMessage(content="Hi there! How can I help?")
```

**Key Point:** Messages have structure. The `content` is the text, but the message type (System/Human/AI) tells the model how to interpret it.

### Building a Simple Chat Loop

A chat loop is the pattern that makes a chatbot work:

```
1. User sends input
2. Add user message to conversation
3. Send all messages to chat model
4. Get AI response
5. Add AI response to conversation
6. Display response to user
7. Repeat
```

**Visual Flow:**
```
┌─────────────┐
│   User      │
│   Input     │
└──────┬──────┘
       │
       ▼
┌─────────────────┐
│  Add Human      │
│  Message to     │
│  Conversation   │
└──────┬──────────┘
       │
       ▼
┌─────────────────┐
│  Send All       │
│  Messages to    │
│  Chat Model     │
└──────┬──────────┘
       │
       ▼
┌─────────────────┐
│  Get AI         │
│  Response       │
│  (AIMessage)    │
└──────┬──────────┘
       │
       ▼
┌─────────────────┐
│  Add AI Message │
│  to Conversation│
└──────┬──────────┘
       │
       ▼
┌─────────────┐
│   Display   │
│   to User   │
└─────────────┘
```

### Message List Structure

A conversation is a list of messages in order:

```python
messages = [
    SystemMessage(content="You are a helpful tutor."),
    HumanMessage(content="What is Python?"),
    AIMessage(content="Python is a programming language..."),
    HumanMessage(content="Can you give an example?"),
    AIMessage(content="Sure! Here's an example...")
]
```

**Important:** The order matters! The model reads messages sequentially to understand context.

### Why Messages Matter

1. **Context Preservation:** Previous messages help the AI understand what you're talking about
2. **Role Clarity:** System messages set behavior, human messages are questions, AI messages are answers
3. **Conversation Flow:** Messages create a natural back-and-forth
4. **Flexibility:** You can modify the conversation history (add context, remove old messages, etc.)

## 3. Examples

### Example 1: Basic Chat with System Message

**Scenario:** Create a chatbot that acts as a Python tutor.

```python
from langchain.chat_models import ChatOpenAI
from langchain.schema import SystemMessage, HumanMessage

# Initialize chat model
chat = ChatOpenAI(temperature=0.7)

# Create messages
messages = [
    SystemMessage(content="You are a helpful Python tutor. Explain concepts clearly with examples."),
    HumanMessage(content="What is a variable in Python?")
]

# Get response
response = chat.invoke(messages)
print(response.content)
```

**Input Messages:**
- System: Sets the tutor role
- Human: Asks about variables

**Expected Output:**
```
A variable in Python is like a container that stores a value...
[Explanation with examples]
```

**What Happens:**
1. System message sets the AI's personality/role
2. Human message is the user's question
3. Chat model generates a response in character
4. Response is contextually appropriate (tutor style)

### Example 2: Multi-Turn Conversation

**Scenario:** Continue a conversation with context from previous messages.

```python
from langchain.chat_models import ChatOpenAI
from langchain.schema import SystemMessage, HumanMessage, AIMessage

chat = ChatOpenAI()

# Start conversation
messages = [
    SystemMessage(content="You are a friendly assistant."),
    HumanMessage(content="My name is Alice.")
]

# First turn
response1 = chat.invoke(messages)
print(f"AI: {response1.content}")

# Add AI response to messages
messages.append(AIMessage(content=response1.content))

# Second turn (with context)
messages.append(HumanMessage(content="What's my name?"))
response2 = chat.invoke(messages)
print(f"AI: {response2.content}")
```

**Input (First Turn):**
- System: Sets friendly assistant role
- Human: "My name is Alice."

**Output (First Turn):**
```
AI: Nice to meet you, Alice! How can I help you today?
```

**Input (Second Turn):**
- Previous messages (including name)
- Human: "What's my name?"

**Output (Second Turn):**
```
AI: Your name is Alice!
```

**What Happens:**
1. First turn: User introduces themselves
2. AI responds and name is stored in message history
3. Second turn: User asks for their name
4. AI remembers from context and responds correctly

### Example 3: Simple Chat Loop

**Scenario:** Build a basic interactive chatbot.

```python
from langchain.chat_models import ChatOpenAI
from langchain.schema import SystemMessage, HumanMessage, AIMessage

chat = ChatOpenAI()

# Initialize conversation
messages = [
    SystemMessage(content="You are a helpful assistant. Keep responses concise.")
]

# Chat loop
while True:
    # Get user input
    user_input = input("\nYou: ")
    
    if user_input.lower() in ['quit', 'exit', 'bye']:
        print("Goodbye!")
        break
    
    # Add user message
    messages.append(HumanMessage(content=user_input))
    
    # Get AI response
    response = chat.invoke(messages)
    
    # Add AI response to history
    messages.append(AIMessage(content=response.content))
    
    # Display response
    print(f"AI: {response.content}")
```

**Example Interaction:**
```
You: Hello!
AI: Hello! How can I help you today?

You: What is 2+2?
AI: 2+2 equals 4.

You: What did I just ask you?
AI: You just asked me what 2+2 equals, and I told you it's 4.

You: quit
Goodbye!
```

**What Happens:**
1. Loop continues until user types "quit"
2. Each user message is added to the conversation
3. AI response is added to maintain context
4. Next turn has full conversation history

### Example 4: Changing System Message Mid-Conversation

**Scenario:** Switch the AI's role during a conversation.

```python
from langchain.chat_models import ChatOpenAI
from langchain.schema import SystemMessage, HumanMessage, AIMessage

chat = ChatOpenAI()

# Start as a tutor
messages = [
    SystemMessage(content="You are a math tutor."),
    HumanMessage(content="Explain algebra.")
]

response1 = chat.invoke(messages)
print(f"Tutor: {response1.content}")

# Change to a storyteller
messages[0] = SystemMessage(content="You are a creative storyteller.")
messages.append(AIMessage(content=response1.content))
messages.append(HumanMessage(content="Now tell me a story about algebra."))

response2 = chat.invoke(messages)
print(f"Storyteller: {response2.content}")
```

**What Happens:**
1. First: AI acts as a math tutor
2. System message is changed
3. Second: AI acts as a storyteller (same topic, different style)

**Key Point:** You can modify the message list to change behavior, add context, or remove old messages.

## 4. Summary / Key Takeaways

- **Chat models are designed for conversations**—they work with structured messages, not just text strings.

- **There are three main message types:** SystemMessage (sets role/instructions), HumanMessage (user input), AIMessage (AI responses).

- **Messages maintain context**—the AI can reference previous messages in the conversation.

- **A conversation is a list of messages** in chronological order, which the model reads sequentially.

- **Chat loops follow a pattern:** Add user message → Send to model → Get response → Add AI message → Repeat.

- **System messages set behavior**—they tell the AI how to act (tutor, assistant, expert, etc.).

- **Message order matters**—the model processes messages in sequence to understand context.

- **You can modify message lists**—add, remove, or change messages to control conversation flow.

- **Chat models are better for multi-turn conversations** than simple text completion models.

