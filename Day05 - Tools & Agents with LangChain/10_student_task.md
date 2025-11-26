# Day 5 — Student Assignment

## Instructions

Welcome to Day 5—the final day! Today, you'll practice working with tools and agents, the most advanced concepts in LangChain. You'll design tool specs, plan agent behavior, and think about agentic workflows.

**Your goal:** Complete the tasks below to reinforce your understanding of tools and agents. These tasks focus on design and planning rather than implementation—think about how tools and agents work together.

**Encouragement:** Tools and agents are where LangChain gets really powerful. Don't worry if the concepts feel advanced—focus on understanding the patterns and when to use them. You're building the foundation for sophisticated AI applications!

## Tasks

### Task 1: List Useful Tools for Different Applications
**Topic:** Tools in LangChain

List useful tools for each of these applications:

1. **Research Assistant** - Helps users research topics
2. **Coding Helper** - Assists with programming tasks
3. **Personal Organizer** - Helps manage tasks and schedules

**What to do:**
- For each application, list 2-3 tools that would be helpful
- For each tool, briefly explain what it does and why it's useful
- Think about what capabilities each application needs

**Requirements:**
- 3 applications (research, coding, organizer)
- 2-3 tools per application
- Brief explanation of each tool's purpose

**Example format:**
```
Research Assistant:
1. Web Search Tool - Searches the internet for current information
2. Database Tool - Accesses research databases and papers
3. Citation Tool - Formats citations and references

Coding Helper:
[Your tools here]

Personal Organizer:
[Your tools here]
```

---

### Task 2: Plan Agent Steps for a Task
**Topic:** Agents in LangChain

Write a simple task and describe what an agent should do step-by-step.

**What to do:**
1. Choose a task (e.g., "Research Python frameworks and recommend one")
2. Break it down into steps:
   - What should the agent do first?
   - What should it do second?
   - What should it do third?
3. For each step, note:
   - What the agent is doing
   - Which tool (if any) it's using
   - Why that step is necessary

**Requirements:**
- Clear task description
- 3-5 steps in logical order
- Tool usage noted for each step
- Explanation of step purpose

**Example format:**
```
Task: "Research Python frameworks and recommend one for beginners"

Step 1: Search for Python web frameworks
  Tool: Web Search Tool
  Why: Need to find available frameworks

Step 2: Search for beginner-friendly comparisons
  Tool: Web Search Tool
  Why: Need to understand which is easier for beginners

Step 3: Analyze and compare results
  Tool: None (agent reasoning)
  Why: Synthesize information to make recommendation

Step 4: Provide recommendation with reasoning
  Tool: None (agent response)
  Why: Give user the answer with explanation
```

---

### Task 3: Design a Tool Spec
**Topic:** Tools in LangChain

Design a pseudo "tool spec" for a tool you would create.

**What to do:**
1. Choose a tool idea (e.g., "Weather Tool", "Calculator Tool", "Code Runner Tool")
2. Define:
   - **Name:** What the tool is called
   - **Purpose:** What it does and why it's useful
   - **Input:** What information it needs (parameters)
   - **Output:** What it returns
3. Give an example of how it would be used

**Requirements:**
- Tool name
- Clear purpose description
- Input specification
- Output specification
- One usage example

**Example format:**
```
Tool Spec: Weather Tool

Name: weather_tool
Purpose: Gets current weather information for any location
Input: 
  - location (string): City name or coordinates
  - units (string, optional): "celsius" or "fahrenheit"
Output:
  - temperature (number)
  - conditions (string): "sunny", "rainy", etc.
  - humidity (number)

Example Usage:
  Input: location="Paris", units="celsius"
  Output: {temperature: 22, conditions: "sunny", humidity: 65}
```

---

### Task 4: Compare Chain vs Agent
**Topic:** Agents in LangChain

Write a short comparison (3-4 sentences) explaining when you would use:
- A simple chain
- An agent

**What to do:**
- Think about the characteristics of each
- Consider use cases and requirements
- Explain when each is more appropriate

**Requirements:**
- Clear distinction between chains and agents
- Explanation of when to use each
- 3-4 sentences total

---

### Task 5: Design an Agent Workflow
**Topic:** Building a Simple Agentic Workflow

Design a simple agentic workflow for a research assistant.

**What to do:**
1. Describe what the research assistant does
2. List the tools it would have access to
3. Describe the workflow:
   - What happens when a user asks a question?
   - How does the agent decide what to do?
   - What steps does it take?
   - How does it respond?
4. Give an example interaction

**Requirements:**
- Clear description of the research assistant
- List of 2-3 tools
- Step-by-step workflow description
- One example interaction

**Example format:**
```
Research Assistant Design:

What it does: Helps users research topics by searching the web and 
              providing summaries

Tools:
1. Web Search Tool - Searches for information
2. Summary Tool - Summarizes long articles

Workflow:
1. User asks a research question
2. Agent analyzes: "Do I need current information?"
3. Agent decides: "Yes, use web search tool"
4. Agent calls web_search_tool with user's question
5. Tool returns search results
6. Agent analyzes results
7. Agent uses summary_tool if results are too long
8. Agent synthesizes and responds to user

Example Interaction:
User: "What are the latest AI trends?"
Agent: "I'll search for current AI trends for you.
        [Uses web_search_tool]
        Based on recent information, the latest AI trends include..."
```

---

### Task 6: Identify Agent Decision Points
**Topic:** Building a Simple Agentic Workflow

List 2-3 decision points where an agent needs to make a choice.

**What to do:**
1. Think about situations where an agent must decide:
   - Which tool to use
   - Whether to use a tool at all
   - How to process results
   - When to stop and respond
2. For each decision point, explain:
   - What the decision is
   - What factors influence it
   - What the possible choices are

**Requirements:**
- 2-3 decision points identified
- Clear explanation of each decision
- Factors that influence the decision
- Possible choices/outcomes

## Expected Output (Description Only)

### Task 1 Expected Output
- 3 applications listed (research, coding, organizer)
- 2-3 tools per application with explanations
- Should demonstrate understanding of what tools are and when they're useful
- Tools should be relevant to each application's needs

### Task 2 Expected Output
- Clear task description
- 3-5 steps in logical sequence
- Tool usage noted for relevant steps
- Explanation of why each step is necessary
- Should show understanding of agent planning

### Task 3 Expected Output
- Tool name
- Clear purpose description
- Input specification (what it needs)
- Output specification (what it returns)
- One usage example
- Should demonstrate understanding of tool structure

### Task 4 Expected Output
- Clear distinction between chains (fixed steps) and agents (decision-making)
- Explanation of when to use each (chains for predictable workflows, agents for dynamic tasks)
- 3-4 sentences showing understanding of both concepts

### Task 5 Expected Output
- Clear research assistant description
- List of 2-3 tools with purposes
- Step-by-step workflow showing agent decision-making
- One example interaction
- Should demonstrate understanding of agentic workflows

### Task 6 Expected Output
- 2-3 decision points identified (e.g., tool selection, when to use tools, result processing)
- Explanation of each decision and influencing factors
- Possible choices/outcomes for each
- Should demonstrate understanding of agent reasoning

---

## Tips for Success

- **Think about real-world needs:** What capabilities would make each application useful?
- **Consider tool purposes:** Tools extend AI capabilities—what can't AI do that tools can help with?
- **Plan step-by-step:** Break down agent tasks into clear, logical steps
- **Think about decision-making:** When does an agent need to choose? What influences those choices?
- **Be specific:** Instead of "search tool," think "web search for current information"
- **Refer to notes:** Look back at the examples in the notes for inspiration
- **Focus on concepts:** Understanding when and why to use tools/agents is more important than perfect implementation
- **Think about workflows:** How do tools and agents work together to accomplish tasks?

Congratulations on making it to Day 5! 🎉

Good luck with your final assignment! 🚀

