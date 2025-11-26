# Memory in Chatbots

## Learning Objectives

| # | Learning Objective | Description |
|---|-------------------|-------------|
| 1 | Integrate Memory | Learn how to add memory to a chatbot application |
| 2 | Manage Conversation History | Understand how to store and retrieve conversation context |
| 3 | Apply Best Practices | Learn practical tips for using memory effectively |

## 1. Introduction

Building a chatbot is one thing. Building a chatbot that remembers is another. In this lesson, we'll see how to actually integrate memory into a chatbot, making it remember names, preferences, and conversation history.

**Integrating memory** means connecting the memory system to your chat model and message flow. It's the practical side of what we learned in the previous lesson—actually making it work in code.

This topic matters because knowing about memory conceptually is different from implementing it. You need to know how to load memory, save context, and manage conversation history in real applications. This is what separates a demo chatbot from a production-ready one.

This builds directly on memory basics, showing you the practical implementation patterns that make memory work in real chatbot applications.

## 2. Deep-Dive Explanation

### Integrating Memory into a Chatbot

To add memory to a chatbot, you need to:

1. **Initialize memory** - Create a memory object
2. **Load memory** - Retrieve past messages before each AI call
3. **Save context** - Store new exchanges after each response
4. **Manage memory** - Handle memory size and cleanup

### Basic Integration Pattern

**The Flow:**
```
1. User sends message
2. Load memory (get past messages)
3. Combine: Past messages + Current message
4. Send to chat model
5. Get AI response
6. Save to memory (user message + AI response)
7. Display response
```

**Code Pattern:**
```python
# 1. Initialize
memory = ConversationBufferMemory()

# 2. Load memory
past_messages = memory.load_memory_variables({})

# 3. Build message list
messages = past_messages["history"]  # Previous messages
messages.append(HumanMessage(content=user_input))

# 4. Get response
response = chat.invoke(messages)

# 5. Save to memory
memory.save_context(
    {"input": user_input},
    {"output": response.content}
)
```

### How Conversation History Gets Stored and Reused

**Storage Process:**
1. Each exchange (user input + AI output) is saved
2. Memory accumulates over time
3. Previous exchanges become available for future turns

**Retrieval Process:**
1. Before each AI call, memory is loaded
2. Past messages are added to the current message list
3. AI sees full conversation context
4. AI generates context-aware response

**Visual Flow:**
```
Turn 1:
Input: "My name is Alice"
Memory: [] (empty)
→ AI responds
Memory: [("My name is Alice", "Hi Alice!")]

Turn 2:
Input: "What's my name?"
Memory: [("My name is Alice", "Hi Alice!")]
→ AI sees: Previous exchange + Current question
→ AI responds: "Your name is Alice!"
Memory: [Previous + ("What's my name?", "Your name is Alice!")]
```

### Practical Example: User Introduction and Memory

**Scenario:** User introduces themselves, bot remembers.

```python
from langchain.chat_models import ChatOpenAI
from langchain.memory import ConversationBufferMemory
from langchain.schema import HumanMessage, AIMessage, SystemMessage

chat = ChatOpenAI()
memory = ConversationBufferMemory(return_messages=True)

# Turn 1: User introduces themselves
user_input1 = "Hi, my name is Bob and I'm learning Python"

# Load memory (empty first time)
past = memory.load_memory_variables({})
messages = past.get("history", [])

# Add system message if first turn
if not messages:
    messages = [SystemMessage(content="You are a helpful tutor.")]

# Add user message
messages.append(HumanMessage(content=user_input1))

# Get AI response
response1 = chat.invoke(messages)
print(f"AI: {response1.content}")

# Save to memory
memory.save_context(
    {"input": user_input1},
    {"output": response1.content}
)

# Turn 2: User asks follow-up
user_input2 = "What's my name?"

# Load memory (now has Turn 1)
past = memory.load_memory_variables({})
messages = past.get("history", [])

# Add current question
messages.append(HumanMessage(content=user_input2))

# Get AI response (with context)
response2 = chat.invoke(messages)
print(f"AI: {response2.content}")  # Should remember name!

# Save to memory
memory.save_context(
    {"input": user_input2},
    {"output": response2.content}
)
```

**What Happens:**
1. First turn: User introduces themselves, memory stores it
2. Second turn: Memory loads previous exchange
3. AI sees the introduction and can answer about the name
4. Memory grows with each turn

### Managing Memory in Long Conversations

**The Problem:**
- Memory can get very long
- Long context = expensive API calls
- May hit token limits
- Slower processing

**Solutions:**

**1. Limit Memory Size**
```python
# Keep only last N messages
if len(messages) > 20:
    # Remove oldest messages, keep system message
    messages = [messages[0]] + messages[-19:]
```

**2. Use Summary-Based Memory**
```python
from langchain.memory import ConversationSummaryMemory

# Summarizes old messages instead of storing all
memory = ConversationSummaryMemory(llm=chat)
```

**3. Clear Memory Periodically**
```python
# Clear memory after N turns or on command
if turn_count > 10:
    memory.clear()
```

### Practical Tips

**Tip 1: Not Storing Everything Forever**
- Set limits on memory size
- Clear memory when starting new topics
- Use summaries for very long conversations

**Tip 2: Avoiding Overly Long Context**
- Monitor memory length
- Summarize old conversations
- Remove irrelevant messages

**Tip 3: Managing Memory Efficiently**
- Only store what's needed
- Clear memory when appropriate
- Use appropriate memory type for your use case

**Tip 4: Testing Memory**
- Verify memory is being saved
- Check that past messages are loaded
- Test with multiple turns to ensure context works

## 3. Examples

### Example 1: Simple Chatbot with Memory

**Scenario:** Basic chatbot that remembers conversation.

```python
from langchain.chat_models import ChatOpenAI
from langchain.memory import ConversationBufferMemory
from langchain.schema import HumanMessage, SystemMessage

chat = ChatOpenAI()
memory = ConversationBufferMemory(return_messages=True)

# Initialize with system message
messages = [SystemMessage(content="You are a helpful assistant.")]

while True:
    user_input = input("You: ")
    if user_input.lower() == 'quit':
        break
    
    # Load memory
    past = memory.load_memory_variables({})
    current_messages = past.get("history", messages.copy())
    
    # Add user message
    current_messages.append(HumanMessage(content=user_input))
    
    # Get AI response
    response = chat.invoke(current_messages)
    print(f"AI: {response.content}")
    
    # Save to memory
    memory.save_context(
        {"input": user_input},
        {"output": response.content}
    )
```

**What Happens:**
1. Loop continues conversation
2. Each turn loads previous memory
3. AI has full context
4. Memory grows with each exchange

### Example 2: Personalized Tutor with Memory

**Scenario:** Tutor that remembers student's name and learning goals.

```python
from langchain.chat_models import ChatOpenAI
from langchain.memory import ConversationBufferMemory
from langchain.schema import HumanMessage, SystemMessage

chat = ChatOpenAI()
memory = ConversationBufferMemory(return_messages=True)

# First interaction: Capture user info
print("Welcome! Tell me about yourself.")
user_info = input("You: ")

# Build initial messages
messages = [
    SystemMessage(content="You are a personalized tutor. Remember student details."),
    HumanMessage(content=user_info)
]

response = chat.invoke(messages)
print(f"Tutor: {response.content}")

# Save to memory
memory.save_context({"input": user_info}, {"output": response.content})

# Continue conversation
while True:
    user_input = input("\nYou: ")
    if user_input.lower() == 'quit':
        break
    
    # Load memory (includes user info)
    past = memory.load_memory_variables({})
    current_messages = past.get("history", [])
    
    # Add current question
    current_messages.append(HumanMessage(content=user_input))
    
    # Get personalized response
    response = chat.invoke(current_messages)
    print(f"Tutor: {response.content}")
    
    # Save to memory
    memory.save_context(
        {"input": user_input},
        {"output": response.content}
    )
```

**Example Interaction:**
```
Welcome! Tell me about yourself.
You: My name is Sarah and I want to learn Python for data science

Tutor: Great to meet you, Sarah! Learning Python for data science is an excellent goal...

You: What should I start with?

Tutor: For data science with Python, Sarah, I'd recommend starting with...
```

**What Happens:**
1. First turn captures user information
2. Memory stores name and goal
3. Future responses are personalized
4. AI uses name and goal in responses

### Example 3: Managing Long Conversations

**Scenario:** Chatbot that limits memory to prevent overly long context.

```python
from langchain.chat_models import ChatOpenAI
from langchain.memory import ConversationBufferMemory
from langchain.schema import HumanMessage, SystemMessage

chat = ChatOpenAI()
memory = ConversationBufferMemory(return_messages=True)

MAX_MESSAGES = 10  # Keep last 10 exchanges

messages = [SystemMessage(content="You are helpful.")]
turn_count = 0

while True:
    user_input = input("You: ")
    if user_input.lower() == 'quit':
        break
    
    turn_count += 1
    
    # Load memory
    past = memory.load_memory_variables({})
    current_messages = past.get("history", messages.copy())
    
    # Manage memory size
    if len(current_messages) > MAX_MESSAGES + 1:  # +1 for system message
        # Keep system message and last MAX_MESSAGES
        current_messages = [current_messages[0]] + current_messages[-(MAX_MESSAGES):]
        # Update memory (simplified - in practice, you'd manage this more carefully)
    
    current_messages.append(HumanMessage(content=user_input))
    response = chat.invoke(current_messages)
    print(f"AI: {response.content}")
    
    memory.save_context(
        {"input": user_input},
        {"output": response.content}
    )
```

**What Happens:**
1. Memory grows normally
2. When it exceeds limit, oldest messages are removed
3. Keeps conversation manageable
4. Prevents context from getting too long

## 4. Summary / Key Takeaways

- **Integrating memory** involves initializing memory, loading it before AI calls, and saving new exchanges after responses.

- **Memory is loaded before each turn** to provide context to the AI model.

- **Memory is saved after each exchange** to store the conversation history.

- **Conversation history accumulates** over time, building a record of the entire conversation.

- **Memory enables personalization** by storing and using user information (names, preferences, goals).

- **Long conversations need management**—set limits, use summaries, or clear memory periodically.

- **Avoid storing everything forever**—monitor memory size and clean up when appropriate.

- **Test memory functionality** by verifying that past messages are being saved and loaded correctly.

- **Memory makes chatbots feel intelligent** by maintaining context and enabling natural follow-up questions.

- **Practical implementation** requires careful management of when to load, save, and clear memory.

