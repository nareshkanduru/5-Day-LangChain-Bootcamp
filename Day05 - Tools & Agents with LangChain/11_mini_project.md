# Day 5 — Mini Project

## Project Overview

**Project Name:** Simple Research Agent with a Tool

**What it does:**
You'll design and implement a simple research agent that can use a tool to answer questions requiring external information. The agent will decide when it needs to search for information, use a search tool (or mock tool), and synthesize results to answer user questions.

**Why it's useful:**
This project demonstrates the power of agents and tools working together. Real-world applications like research assistants, question-answering systems, and information retrieval tools all use this pattern. You're building a foundation for autonomous, tool-using AI systems.

**Real-world context:**
Research assistants, customer support bots that access knowledge bases, and information retrieval systems all use agent-tool patterns. Understanding how to build these workflows is essential for creating sophisticated GenAI applications.

## Project Requirements

Your research agent must:

1. **Define a tool** - Create at least one tool (can be a mock/placeholder tool for demonstration)
   - Tool should have: name, description, and a function
   - Tool should return some result (even if simulated)

2. **Create an agent** - Set up an agent that can use the tool
   - Agent should be able to reason about when to use the tool
   - Agent should have access to the tool

3. **Implement decision logic** - Write prompts/instructions that help the agent:
   - Decide if it needs the tool
   - Use the tool when appropriate
   - Process tool results

4. **Handle user questions** - Accept questions from users via console input

5. **Demonstrate tool usage** - Show when and how the agent uses the tool

6. **Synthesize information** - Combine tool results with agent reasoning to provide answers

7. **Display agent thinking** - Show the agent's decision-making process (optional but helpful)

8. **Handle different question types** - Work with questions that need tools and questions that don't

9. **Include error handling** - Handle tool failures, API errors, etc.

10. **Document the workflow** - Explain how the agent decides to use tools and processes results

## Step-by-Step Instructions

### Step 1: Set Up Your Environment

1. **Create a new Python file** named `research_agent.py`

2. **Install dependencies** (if not already installed):
   ```bash
   pip install langchain openai python-dotenv
   ```

3. **Set up API keys** in a `.env` file

### Step 2: Define a Tool

1. **Choose your tool type:**
   - Option A: Mock search tool (simulates web search)
   - Option B: Real search tool (if you have API access)
   - Option C: Simple calculator tool (for demonstration)

2. **Create the tool function:**
   - Write a function that performs the tool's action
   - It should take input and return output
   - For a mock tool, return simulated results

3. **Define the tool:**
   - Give it a name and description
   - The description is important—the agent uses it to decide when to use the tool
   - Connect it to your function

**Example Mock Search Tool:**
```python
def mock_search(query):
    # Simulate search results
    results = {
        "Python": "Python is a programming language...",
        "AI": "Artificial Intelligence is...",
        # etc.
    }
    return results.get(query, "No results found")

search_tool = Tool(
    name="web_search",
    description="Searches for information on the web. Use this when you need current or specific information.",
    func=mock_search
)
```

### Step 3: Create the Agent

1. **Set up the agent:**
   - Import necessary LangChain agent components
   - Create an agent that has access to your tool
   - Configure the agent's reasoning/decision-making

2. **Define agent instructions:**
   - Write prompts that help the agent decide when to use tools
   - Explain how to use tool results
   - Guide the agent's behavior

**Conceptual Setup:**
```python
# Agent should:
# - Analyze user questions
# - Decide if tool is needed
# - Use tool if needed
# - Synthesize results
# - Respond to user
```

### Step 4: Implement Decision Logic

1. **Plan the decision process:**
   - When should the agent use the tool?
   - What questions need tools vs. can be answered directly?
   - How should the agent process tool results?

2. **Implement the logic:**
   - You can use conditional logic or let the agent decide
   - For a simple version, you might check if the question needs current info
   - For an advanced version, let the agent decide autonomously

3. **Test the decision logic:**
   - Try questions that need tools
   - Try questions that don't need tools
   - Verify the agent makes appropriate decisions

### Step 5: Build the Main Workflow

1. **Create the main loop:**
   - Get user questions
   - Pass to agent
   - Agent decides and acts
   - Display results

2. **Implement the flow:**
   - User asks question
   - Agent analyzes
   - Agent uses tool (if needed)
   - Agent processes results
   - Agent responds

3. **Add user interaction:**
   - Prompt for questions
   - Handle quit command
   - Format output nicely

### Step 6: Demonstrate Tool Usage

1. **Show when tools are used:**
   - Display when the agent decides to use a tool
   - Show what the tool returns
   - Show how the agent uses the result

2. **Add visibility:**
   - Print agent's reasoning (optional)
   - Show tool calls and results
   - Make the process transparent

### Step 7: Handle Different Question Types

1. **Test with various questions:**
   - Questions that need tools (current info, calculations, etc.)
   - Questions that don't need tools (general knowledge)
   - Edge cases

2. **Verify behavior:**
   - Agent uses tools when appropriate
   - Agent answers directly when possible
   - Agent handles both cases gracefully

### Step 8: Add Error Handling

1. **Handle tool failures:**
   - What if the tool returns an error?
   - What if the tool returns no results?
   - Show user-friendly messages

2. **Handle API errors:**
   - Wrap agent calls in try-except
   - Show helpful error messages

3. **Handle edge cases:**
   - Empty questions
   - Invalid inputs
   - Tool timeouts

### Step 9: Document and Polish

1. **Add comments:**
   - Document the tool definition
   - Explain agent decision logic
   - Note the workflow steps

2. **Test thoroughly:**
   - Try different question types
   - Verify tool usage
   - Check error handling

3. **Refine the experience:**
   - Improve agent instructions
   - Enhance tool descriptions
   - Polish output formatting

## Example Interaction / Output

Here's what a successful interaction might look like:

```
=== Simple Research Agent ===

Ask me anything! Type 'quit' to exit.

You: What is Python?

[Agent reasoning: This is general knowledge, I can answer directly]

Agent: Python is a high-level programming language known for its 
simplicity and readability. It's widely used for web development, 
data science, AI, and more...

---

You: What are the latest Python features?

[Agent reasoning: This needs current information → using web_search tool]

[Using tool: web_search("latest Python features 2024")]
[Tool result: Python 3.12 introduced new features including...]

Agent: Based on current information, the latest Python features include:
- Pattern matching improvements
- Performance enhancements
- New typing features
[Detailed explanation based on tool results]

---

You: What's 15 * 23?

[Agent reasoning: This needs calculation → using calculator tool]

[Using tool: calculator("15 * 23")]
[Tool result: 345]

Agent: 15 * 23 = 345

---

You: quit
Goodbye!
```

**Key points about the output:**
- Shows agent's reasoning (when it decides to use tools)
- Shows tool usage and results
- Demonstrates different question types
- Clear, informative responses
- Transparent process

## Bonus Challenges (Optional)

Once you have the basic agent working, try these extensions:

1. **Add multiple tools** - Give the agent access to 2-3 different tools
2. **Improve decision logic** - Make the agent smarter about when to use tools
3. **Add tool chaining** - Agent uses multiple tools in sequence
4. **Add result validation** - Agent checks if tool results are sufficient
5. **Add conversation memory** - Remember previous questions and context
6. **Add tool result caching** - Don't search for the same thing twice
7. **Support follow-up questions** - "Tell me more about that"
8. **Add confidence scores** - Agent indicates how confident it is in answers

## Tips & Hints

- **Start with a mock tool:** Get the agent workflow working before integrating real APIs
- **Tool descriptions matter:** The agent uses tool descriptions to decide when to use them—make them clear
- **Test decision logic:** Verify the agent uses tools when appropriate and doesn't over-use them
- **Show the process:** Displaying agent reasoning helps you debug and understand what's happening
- **Keep it simple initially:** One tool, simple decision logic, then add complexity
- **Tool function should be reliable:** Make sure your tool function works correctly before giving it to the agent
- **Agent instructions are key:** Clear instructions help the agent make good decisions
- **Test with different questions:** Try questions that need tools and questions that don't
- **Read agent outputs:** The agent's reasoning can help you improve your setup
- **Don't overthink it:** Start with a simple "if question needs current info, use tool" logic, then refine

## What You'll Learn

By completing this project, you'll understand:
- How to define and create tools in LangChain
- How to set up agents that can use tools
- How agents decide when to use tools
- How to structure agentic workflows
- How tools and agents work together
- The foundation for building more complex agentic applications
- Practical patterns for tool-using AI systems

Good luck building your research agent! 🔍

