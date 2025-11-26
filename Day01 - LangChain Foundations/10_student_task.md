# Day 1 — Student Assignment

## Instructions

Welcome to your first LangChain assignment! Today, you'll practice the foundational concepts we covered: understanding what LangChain is, identifying its components, and working with models.

**Your goal:** Complete the tasks below to reinforce your understanding. Don't worry if you can't run code yet—some tasks are conceptual. If you have LangChain installed, try running the code snippets to see them in action!

**Encouragement:** Take your time, think through each task, and don't hesitate to refer back to the notes. Learning is about understanding, not speed.

## Tasks

### Task 1: Explain LangChain in Your Own Words
**Topic:** Introduction to LangChain

Write 2-3 sentences explaining what LangChain is and why it's useful. Use your own words—imagine you're explaining it to a friend who's new to GenAI development.

**What to do:**
- Think about what problem LangChain solves
- Consider how it makes building GenAI apps easier
- Write a simple, clear explanation

---

### Task 2: Identify Real-Life Use Cases
**Topic:** Introduction to LangChain

List 3 real-world scenarios where LangChain would be helpful. For each scenario, briefly explain:
- What the application does
- Why LangChain makes it easier to build

**Example format:**
1. **Use Case:** Customer Support Chatbot
   - **What it does:** Answers customer questions automatically
   - **Why LangChain helps:** Provides memory for context, easy integration with knowledge bases

**What to do:**
- Think about problems you've encountered that could use AI
- Consider how LangChain's components (memory, chains, tools) would help
- Be creative—there are many possibilities!

---

### Task 3: Map Components to a Problem
**Topic:** LangChain Components

Imagine you're building a **document summarizer** that:
- Takes a long document as input
- Splits it into chunks
- Summarizes each chunk
- Combines summaries into a final summary

**What to do:**
List which LangChain components you would need and explain why:

- Models: ?
- Prompts: ?
- Chains: ?
- Memory: ?
- Tools: ?
- Agents: ?

For each component you choose, write one sentence explaining its role.

---

### Task 4: Write Pseudo-Code for Calling a Model
**Topic:** LangChain Models

Write pseudo-code (or actual Python code if you have LangChain installed) that:
1. Initializes an LLM model
2. Calls it with a simple question
3. Prints the result

**What to do:**
- Use the pattern: `model = SomeModel()` then `response = model.invoke("question")`
- Don't worry about API keys or exact imports—focus on the structure
- If you're writing actual code, you can use a placeholder like `OpenAI()` or `ChatOpenAI()`

**Example structure:**
```python
# Step 1: Import (pseudo)
# from langchain.llms import OpenAI

# Step 2: Initialize model
# model = ...

# Step 3: Call model
# response = ...

# Step 4: Print result
# print(...)
```

---

### Task 5: Compare LLM vs Chat Model
**Topic:** LangChain Models

Write a short comparison (2-3 sentences) explaining when you would use:
- An **LLM** (like `OpenAI`)
- A **Chat Model** (like `ChatOpenAI`)

**What to do:**
- Think about the difference in input/output
- Consider use cases for each type
- Explain which one you'd choose for a chatbot vs. a simple Q&A

---

### Task 6: Design a Simple Application
**Topic:** All Topics Combined

Imagine you want to build a **study helper** that answers questions about any topic.

**What to do:**
1. List the LangChain components you'd need
2. Describe the flow: What happens when a user asks a question?
3. Draw a simple diagram (ASCII art is fine!) showing:
   - User input
   - Components used
   - Final output

**Example flow:**
```
User Question → [Component] → [Component] → Answer
```

## Expected Output (Description Only)

### Task 1 Expected Output
A clear, concise explanation (2-3 sentences) in your own words that shows you understand LangChain's purpose and value.

### Task 2 Expected Output
A list of 3 use cases, each with:
- A clear application description
- A brief explanation of why LangChain helps

### Task 3 Expected Output
A list of components needed for the document summarizer, with:
- Component name
- One-sentence explanation of its role
- At minimum: Models, Prompts, and Chains should be included

### Task 4 Expected Output
Pseudo-code or Python code showing:
- Model initialization
- Model invocation with a question
- Printing the result
- Code should be syntactically reasonable (even if imports are placeholders)

### Task 5 Expected Output
A 2-3 sentence comparison that clearly distinguishes:
- When to use LLMs (simple text completion)
- When to use Chat Models (conversations)
- A practical example of each

### Task 6 Expected Output
A design document including:
- List of components (at least 3)
- Step-by-step flow description
- A simple diagram (ASCII or text-based) showing the data flow

---

## Tips for Success

- **Don't overthink it:** These tasks are meant to reinforce concepts, not test advanced knowledge.
- **Refer to notes:** It's perfectly fine to look back at the notes while completing tasks.
- **Be creative:** There's no single "right" answer for use cases and designs—think about what interests you.
- **Ask questions:** If something is unclear, note it down and we'll address it in future lessons.

Good luck! 🚀

