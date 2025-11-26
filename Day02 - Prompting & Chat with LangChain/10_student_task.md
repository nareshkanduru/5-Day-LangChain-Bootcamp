# Day 2 — Student Assignment

## Instructions

Great job making it to Day 2! Today, you'll practice working with prompt templates and building chatbots with messages. These are essential skills for creating interactive GenAI applications.

**Your goal:** Complete the tasks below to reinforce your understanding of prompts and messages. Some tasks involve writing code—if you have LangChain set up, try running your code. If not, pseudo-code or structured descriptions are fine!

**Encouragement:** Prompt engineering and message handling are skills that improve with practice. Don't worry if your first attempts aren't perfect—focus on understanding the concepts.

## Tasks

### Task 1: Create a PromptTemplate for Difficulty Levels
**Topic:** Prompt Templates

Create a `PromptTemplate` that explains any topic at different difficulty levels (beginner, intermediate, advanced).

**What to do:**
1. Write a template string with variables for `topic` and `difficulty`
2. Create a `PromptTemplate` object
3. Show how you would use it with at least 2 different combinations:
   - Example 1: topic="recursion", difficulty="beginner"
   - Example 2: topic="recursion", difficulty="advanced"

**Format:**
- Show your template string
- Show how you create the PromptTemplate
- Show 2 example uses with `.format()`

---

### Task 2: Convert a Plain String to a Template
**Topic:** Prompt Templates

Take this hard-coded prompt and convert it to a reusable template:

```python
prompt = "Write a summary of machine learning in exactly 3 sentences. Make it professional."
```

**What to do:**
1. Identify what should be variables (topic, length, tone, etc.)
2. Create a template with those variables
3. Show how the original prompt would be recreated using the template
4. Show one additional use case with different values

**Requirements:**
- Your template should have at least 2 variables
- Show the template definition
- Show how to recreate the original prompt
- Show one new example

---

### Task 3: Build a Static Message List
**Topic:** Building a Chatbot with Messages

Create a static list of messages for a 3-turn conversation with a Python tutor chatbot.

**What to do:**
1. Include a system message setting the tutor role
2. Include 3 pairs of human/AI messages (3 turns)
3. Use proper message types: `SystemMessage`, `HumanMessage`, `AIMessage`
4. Write pseudo-code or actual code showing the message list structure

**Example structure:**
```python
messages = [
    SystemMessage(...),
    HumanMessage(...),
    AIMessage(...),
    HumanMessage(...),
    AIMessage(...),
    HumanMessage(...),
    AIMessage(...)
]
```

**Requirements:**
- At least 3 conversation turns
- Realistic conversation flow (each turn should make sense given previous context)
- Proper message types

---

### Task 4: Add Dynamic Behavior to Message List
**Topic:** Dynamic Messages in List of Messages

Write code (or pseudo-code) that demonstrates dynamically appending messages to a conversation.

**What to do:**
1. Start with a system message
2. Create a simple loop that:
   - Gets user input
   - Appends it as a HumanMessage
   - Simulates getting an AI response (you can use a placeholder)
   - Appends the AI response as an AIMessage
3. Show at least 2 iterations of the loop

**Requirements:**
- Show the initial message list
- Show the loop structure
- Show how messages are appended
- Demonstrate 2 loop iterations with example inputs/outputs

**Example format:**
```python
# Initial state
messages = [SystemMessage(...)]

# Loop
for i in range(2):
    user_input = input("You: ")
    # Append user message
    # Get AI response (placeholder)
    # Append AI message
    # Show current message list
```

---

### Task 5: Design a Personalized Chatbot
**Topic:** All Topics Combined

Design a chatbot that uses both prompt templates and dynamic messages to create a personalized experience.

**What to do:**
1. Describe the chatbot's purpose (e.g., study helper, cooking assistant, etc.)
2. List what prompt templates you would create and why
3. Describe how you would build messages dynamically:
   - What information would you capture from the user?
   - How would you inject that into messages?
   - How would the conversation flow?
4. Draw a simple flow diagram showing:
   - Initial setup
   - First interaction
   - Subsequent interactions

**Requirements:**
- Clear chatbot purpose
- At least 2 prompt templates with explanations
- Description of dynamic message building strategy
- Simple flow diagram (ASCII art or text description)

---

### Task 6: Compare Static vs Dynamic Messages
**Topic:** Dynamic Messages

Write a short comparison (3-4 sentences) explaining:
- When you would use a static message list
- When you would use dynamic message building
- One advantage of each approach

**What to do:**
- Think about use cases for each approach
- Consider complexity, flexibility, and use case fit
- Write a clear, concise comparison

## Expected Output (Description Only)

### Task 1 Expected Output
- A template string with `{topic}` and `{difficulty}` variables
- A `PromptTemplate` object definition
- Two example uses showing:
  - Beginner explanation of recursion
  - Advanced explanation of recursion
- Code should be syntactically correct (or clearly pseudo-code)

### Task 2 Expected Output
- A template with at least 2 variables (e.g., `{topic}`, `{length}`, `{tone}`)
- Code showing how to recreate the original prompt using the template
- One additional example with different values
- Clear demonstration of template reusability

### Task 3 Expected Output
- A complete message list with:
  - 1 system message
  - 3 human messages
  - 3 AI messages
- Messages should form a coherent 3-turn conversation
- Proper use of message types
- Code structure that could be used with a chat model

### Task 4 Expected Output
- Initial message list setup
- Loop structure that demonstrates:
  - Getting user input
  - Appending HumanMessage
  - Appending AIMessage (can be placeholder)
- At least 2 iterations shown with example data
- Clear demonstration of message list growth

### Task 5 Expected Output
- A clear chatbot purpose/description
- List of 2+ prompt templates with explanations of when/why they're used
- Description of dynamic message building including:
  - What user info is captured
  - How it's injected into messages
  - Conversation flow
- A simple flow diagram (text/ASCII) showing the process

### Task 6 Expected Output
- 3-4 sentence comparison that clearly distinguishes:
  - When to use static message lists (simple, one-off, demos)
  - When to use dynamic building (real apps, growing conversations)
  - One advantage of each approach
- Should demonstrate understanding of both concepts

---

## Tips for Success

- **Start simple:** Begin with basic templates and message lists, then add complexity
- **Test incrementally:** If writing code, test each part before moving to the next
- **Think about reusability:** Templates should be flexible enough for multiple uses
- **Consider context:** Messages should maintain conversation flow and context
- **Refer to notes:** It's fine to look back at the examples in the notes
- **Be creative:** There's no single "right" way—experiment with different approaches

Good luck! 🚀

