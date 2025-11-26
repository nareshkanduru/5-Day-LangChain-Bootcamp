# Dynamic Messages in List of Messages

## Learning Objectives

| # | Learning Objective | Description |
|---|-------------------|-------------|
| 1 | Understand Message Lists | Learn how message lists represent conversation history |
| 2 | Build Messages Dynamically | Create messages programmatically based on user input and state |
| 3 | Manage Conversation State | Understand how to add, modify, and structure message lists |

## 1. Introduction

In a real chatbot, conversations aren't static—they grow and change. A user might ask a question, you respond, they ask a follow-up, and the conversation builds. Each interaction adds to the message list, creating a dynamic conversation history.

**Dynamic message building** means creating and modifying your message list programmatically based on:
- User input
- Application state
- Previous conversation turns
- Context you want to inject

This topic matters because static message lists are fine for demos, but real applications need to adapt. You might want to add context based on user preferences, inject system messages conditionally, or manage conversation length. Understanding how to build messages dynamically is essential for building production-ready chatbots.

This builds on the previous lesson about messages, but focuses on the "how" of constructing conversations programmatically rather than just the "what" of message types.

## 2. Deep-Dive Explanation

### Message Lists as Conversation History

A message list is more than just a list—it's a living record of the conversation. Think of it like a chat log that grows with each turn:

**Initial State:**
```python
messages = [
    SystemMessage(content="You are a helpful assistant.")
]
```

**After First Turn:**
```python
messages = [
    SystemMessage(content="You are a helpful assistant."),
    HumanMessage(content="Hello!"),
    AIMessage(content="Hi there!")
]
```

**After Second Turn:**
```python
messages = [
    SystemMessage(content="You are a helpful assistant."),
    HumanMessage(content="Hello!"),
    AIMessage(content="Hi there!"),
    HumanMessage(content="What's the weather?"),
    AIMessage(content="I don't have access to weather data...")
]
```

**Key Insight:** The list grows dynamically as the conversation progresses.

### Dynamically Building Messages

Dynamic message building means constructing your message list based on:
1. **User Input** - What the user just said
2. **Application State** - User preferences, session data, etc.
3. **Conversation History** - Previous messages
4. **Conditional Logic** - Adding messages based on conditions

### Common Patterns

#### Pattern 1: Adding User Messages
```python
# User sends input
user_input = input("You: ")

# Add to message list
messages.append(HumanMessage(content=user_input))
```

#### Pattern 2: Adding AI Responses
```python
# Get AI response
response = chat.invoke(messages)

# Add to message list for next turn
messages.append(AIMessage(content=response.content))
```

#### Pattern 3: Conditional System Messages
```python
# Add system message based on condition
if user_role == "student":
    messages.insert(0, SystemMessage(content="You are a tutor."))
elif user_role == "developer":
    messages.insert(0, SystemMessage(content="You are a coding assistant."))
```

#### Pattern 4: Injecting Context
```python
# Add context message before user question
if needs_context:
    messages.append(SystemMessage(content=f"Context: {additional_info}"))
messages.append(HumanMessage(content=user_question))
```

### Building Messages Based on User Input

You can construct messages based on what the user provides:

```python
# User provides topic and difficulty
topic = input("What topic? ")
difficulty = input("Difficulty (beginner/advanced)? ")

# Build system message dynamically
system_content = f"You are a {difficulty} level tutor explaining {topic}."
messages = [
    SystemMessage(content=system_content),
    HumanMessage(content=f"Explain {topic} to me.")
]
```

### Building Messages Based on State

Your application might have state (user preferences, session data) that influences messages:

```python
# Application state
user_name = "Alice"
user_goal = "learn Python"
previous_topics = ["variables", "loops"]

# Build personalized system message
system_msg = f"""You are a tutor helping {user_name} learn Python.
Their goal is: {user_goal}
They've already covered: {', '.join(previous_topics)}
Keep explanations building on previous knowledge."""

messages = [
    SystemMessage(content=system_msg),
    HumanMessage(content="What should I learn next?")
]
```

### Managing Message Lists

**Adding Messages:**
```python
messages.append(HumanMessage(content="New message"))
```

**Inserting Messages:**
```python
# Insert at beginning (after system message)
messages.insert(1, SystemMessage(content="Additional context"))
```

**Removing Messages:**
```python
# Remove last message
messages.pop()

# Remove specific messages (e.g., old ones to manage length)
if len(messages) > 10:
    # Keep system message, remove oldest
    messages = [messages[0]] + messages[-9:]
```

**Modifying Messages:**
```python
# Change system message
messages[0] = SystemMessage(content="New role")
```

### Programmatic Construction Example

Here's how you might build messages programmatically in a real app:

```python
def build_messages(user_input, conversation_history, user_context):
    """Build message list dynamically."""
    messages = []
    
    # 1. Add system message based on user context
    if user_context.get("role") == "student":
        messages.append(SystemMessage(content="You are a patient tutor."))
    else:
        messages.append(SystemMessage(content="You are a helpful assistant."))
    
    # 2. Add conversation history
    messages.extend(conversation_history)
    
    # 3. Add current user input
    messages.append(HumanMessage(content=user_input))
    
    return messages
```

## 3. Examples

### Example 1: Role-Playing System Message

**Scenario:** Dynamically set the AI's role based on user choice.

```python
from langchain.chat_models import ChatOpenAI
from langchain.schema import SystemMessage, HumanMessage

chat = ChatOpenAI()

# User chooses role
role = input("Choose role (tutor/chef/doctor): ")

# Build system message dynamically
role_prompts = {
    "tutor": "You are a friendly tutor who explains concepts clearly.",
    "chef": "You are a professional chef sharing cooking tips.",
    "doctor": "You are a medical assistant (provide general info only)."
}

system_content = role_prompts.get(role, "You are a helpful assistant.")

# Build messages
messages = [
    SystemMessage(content=system_content),
    HumanMessage(content="Tell me about Python.")
]

response = chat.invoke(messages)
print(response.content)
```

**Input:**
- User chooses: "tutor"
- Question: "Tell me about Python."

**What Happens:**
1. User selects a role
2. System message is built based on selection
3. Messages list is constructed
4. AI responds in character

**Key Point:** The system message changes based on user input, making the chatbot adaptable.

### Example 2: Appending Messages in a Loop

**Scenario:** Build conversation history dynamically as user chats.

```python
from langchain.chat_models import ChatOpenAI
from langchain.schema import SystemMessage, HumanMessage, AIMessage

chat = ChatOpenAI()

# Start with system message
messages = [
    SystemMessage(content="You are a helpful assistant. Remember what we discuss.")
]

print("Chat started! Type 'quit' to exit.\n")

while True:
    # Get user input
    user_input = input("You: ")
    
    if user_input.lower() == 'quit':
        break
    
    # Dynamically add user message
    messages.append(HumanMessage(content=user_input))
    
    # Get AI response
    response = chat.invoke(messages)
    
    # Dynamically add AI response
    messages.append(AIMessage(content=response.content))
    
    print(f"AI: {response.content}\n")
```

**Example Interaction:**
```
You: My name is Bob.
AI: Nice to meet you, Bob! How can I help?

You: What's my name?
AI: Your name is Bob!

You: What did I tell you earlier?
AI: You told me your name is Bob.
```

**What Happens:**
1. Each turn adds two messages (human + AI)
2. Message list grows: `[System, Human1, AI1, Human2, AI2, ...]`
3. AI has access to full history
4. Conversation context is maintained

### Example 3: Injecting Context Dynamically

**Scenario:** Add context messages based on application state.

```python
from langchain.chat_models import ChatOpenAI
from langchain.schema import SystemMessage, HumanMessage, AIMessage

chat = ChatOpenAI()

# Application state
user_profile = {
    "name": "Alice",
    "learning_goal": "web development",
    "experience": "beginner"
}

# Build initial messages
messages = [
    SystemMessage(content="You are a personalized learning assistant.")
]

# First interaction: capture user info
user_input = input("Tell me about yourself: ")
messages.append(HumanMessage(content=user_input))

# After getting user info, inject context
context_message = f"""User context:
- Name: {user_profile['name']}
- Goal: {user_profile['learning_goal']}
- Level: {user_profile['experience']}

Use this context in your responses."""

# Insert context before next user message
messages.append(SystemMessage(content=context_message))

# Continue conversation with context
next_question = input("\nAsk a question: ")
messages.append(HumanMessage(content=next_question))

response = chat.invoke(messages)
print(f"\nAI: {response.content}")
```

**What Happens:**
1. Initial conversation captures user info
2. Context is injected as a system message
3. Future messages have access to user context
4. AI can personalize responses

**Key Point:** You can inject context messages at any point to provide additional information to the AI.

### Example 4: Conditional Message Building

**Scenario:** Build different message structures based on conditions.

```python
from langchain.chat_models import ChatOpenAI
from langchain.schema import SystemMessage, HumanMessage

chat = ChatOpenAI()

# User input
user_query = input("Your question: ")
is_follow_up = input("Is this a follow-up? (y/n): ").lower() == 'y'

# Build messages conditionally
if is_follow_up:
    # For follow-ups, assume we have history
    messages = [
        SystemMessage(content="You are continuing a conversation."),
        HumanMessage(content="Earlier we discussed Python."),
        HumanMessage(content=user_query)
    ]
else:
    # For new topics, start fresh
    messages = [
        SystemMessage(content="You are starting a new conversation."),
        HumanMessage(content=user_query)
    ]

response = chat.invoke(messages)
print(response.content)
```

**What Happens:**
1. Application checks if it's a follow-up
2. Builds message list accordingly
3. Follow-ups include context, new questions don't
4. Message structure adapts to situation

### Example 5: Managing Long Conversations

**Scenario:** Limit conversation length by managing message list size.

```python
from langchain.chat_models import ChatOpenAI
from langchain.schema import SystemMessage, HumanMessage, AIMessage

chat = ChatOpenAI()

messages = [SystemMessage(content="You are a helpful assistant.")]
MAX_MESSAGES = 10  # Keep last 10 messages (excluding system)

while True:
    user_input = input("You: ")
    if user_input.lower() == 'quit':
        break
    
    messages.append(HumanMessage(content=user_input))
    response = chat.invoke(messages)
    messages.append(AIMessage(content=response.content))
    
    # Manage message list length
    if len(messages) > MAX_MESSAGES + 1:  # +1 for system message
        # Keep system message and last MAX_MESSAGES
        messages = [messages[0]] + messages[-(MAX_MESSAGES):]
    
    print(f"AI: {response.content}\n")
```

**What Happens:**
1. Conversation grows normally
2. When it exceeds limit, oldest messages (except system) are removed
3. Keeps conversation manageable
4. Prevents context from getting too long

**Key Point:** You can programmatically manage message lists to control conversation length and context.

## 4. Summary / Key Takeaways

- **Message lists are dynamic**—they grow and change as conversations progress, representing live conversation history.

- **Build messages programmatically** based on user input, application state, and conditional logic rather than hard-coding them.

- **Common operations** include appending new messages, inserting context, removing old messages, and modifying existing ones.

- **User input drives message construction**—each user message triggers adding to the list and getting a response.

- **Application state influences messages**—you can inject context, user preferences, or session data into message lists.

- **Conditional logic shapes conversations**—different conditions can lead to different message structures (roles, context, history).

- **Message list management is important**—for long conversations, you may need to limit length or summarize old messages.

- **Dynamic building enables flexibility**—your chatbot can adapt to different users, contexts, and situations.

- **Practice building messages step-by-step**—start with simple appends, then add conditional logic and state management.

