# Agents in LangChain

## Learning Objectives

| # | Learning Objective | Description |
|---|-------------------|-------------|
| 1 | Understand Agents | Learn what an Agent is and how it differs from simple chains |
| 2 | Recognize Agent Behavior | Understand how agents decide which tools to use |
| 3 | Design Agent Workflows | See how agents plan and execute multi-step tasks |

## 1. Introduction

Imagine you have a project manager who can:
- Understand your goal
- Break it down into steps
- Decide which tools/people to use
- Execute the plan
- Adapt if something doesn't work

That's what an **Agent** is in LangChain—an AI system that can reason about tasks, decide which tools to use, and execute multi-step plans autonomously.

Unlike simple chains that follow a fixed sequence, agents can:
- **Think** about what needs to be done
- **Plan** a sequence of actions
- **Choose** which tools to use
- **Execute** the plan
- **Adapt** based on results

This topic matters because agents represent the next level of AI capability. They can handle complex, multi-step tasks that require reasoning and tool usage. Real-world applications like research assistants, coding helpers, and personal organizers all use agent-like behavior.

This builds on tools (from the previous lesson) and introduces the concept of autonomous decision-making and planning.

## 2. Deep-Dive Explanation

### What is an Agent?

An **Agent** in LangChain is an AI system that:
1. **Receives a task** from the user
2. **Reasons** about what needs to be done
3. **Plans** a sequence of actions
4. **Chooses tools** to accomplish the task
5. **Executes** the plan by calling tools
6. **Adapts** based on tool results
7. **Responds** to the user with the final answer

**Key Difference from Simple Chains:**

**Simple Chain:**
```
Input → Fixed Steps → Output
(Always does the same thing)
```

**Agent:**
```
Input → Think → Plan → Choose Tools → Execute → Adapt → Output
(Decides what to do based on the task)
```

### Difference Between Simple Chain vs Agent

**Simple Chain:**
- Follows a predetermined sequence
- Always does the same steps
- No decision-making
- Example: Always summarize → extract keywords → generate title

**Agent:**
- Analyzes the task
- Decides what steps are needed
- Chooses tools dynamically
- Adapts to results
- Example: User asks "Research X" → Agent decides to search web → Analyze results → Summarize

**Visual Comparison:**

**Chain:**
```
User: "Analyze this document"
    │
    ▼
Step 1: Summarize (always)
    │
    ▼
Step 2: Extract keywords (always)
    │
    ▼
Output
```

**Agent:**
```
User: "Research machine learning trends"
    │
    ▼
Agent thinks: "I need current information"
    │
    ▼
Agent decides: Use web search tool
    │
    ▼
Tool: Searches web
    │
    ▼
Agent thinks: "I have results, now summarize"
    │
    ▼
Agent: Generates summary
    │
    ▼
Output
```

### How Agents Decide Which Tool to Use

Agents use a process called **reasoning** to decide:

1. **Analyze the task:** "What does the user want?"
2. **Identify needs:** "What information/tools do I need?"
3. **Match tools:** "Which tool can provide what I need?"
4. **Plan sequence:** "What order should I use tools?"
5. **Execute:** Call the chosen tool(s)

**Example Reasoning Process:**
```
User: "What's the weather in Paris and what's 15 * 23?"

Agent Reasoning:
1. "User wants two things: weather and calculation"
2. "For weather, I need weather_tool"
3. "For calculation, I need calculator_tool"
4. "I can do these in parallel or sequence"
5. "Let me call both tools"
6. "Combine results and respond"
```

### How Agents Plan Steps to Solve Tasks

**Planning Process:**

1. **Break down the task:**
   - "What are the sub-tasks?"
   - "What dependencies exist?"

2. **Identify required tools:**
   - "Which tools can help?"
   - "What information do I need?"

3. **Order the steps:**
   - "What should happen first?"
   - "What depends on previous steps?"

4. **Execute and adapt:**
   - Run the plan
   - Check results
   - Adjust if needed

**Example Plan:**
```
Task: "Research Python frameworks and recommend one for web development"

Plan:
1. Search for "Python web frameworks" → Get list
2. Search for "Django vs Flask comparison" → Get comparison
3. Analyze results → Identify top options
4. Search for "Django tutorials" → Verify resources
5. Synthesize → Make recommendation
```

### Simple Mental Model: "AI Project Manager Calling Helpers"

Think of an agent like a project manager:

**Project Manager (Agent):**
- Receives a project request
- Breaks it down into tasks
- Assigns tasks to team members (tools)
- Coordinates the work
- Synthesizes results
- Delivers final outcome

**Team Members (Tools):**
- Web Search (researcher)
- Calculator (analyst)
- Database (data specialist)
- Code Executor (developer)

**The Flow:**
```
User Request
    │
    ▼
Project Manager (Agent)
    │
    ├─→ "I need research" → Assigns to Researcher (Web Search Tool)
    ├─→ "I need calculation" → Assigns to Analyst (Calculator Tool)
    └─→ "I need data" → Assigns to Data Specialist (Database Tool)
    │
    ▼
Project Manager synthesizes all results
    │
    ▼
Final Report to User
```

## 3. Examples

### Example 1: Research Agent

**Scenario:** Agent that researches topics using web search.

**Conceptual Flow:**
```python
# Agent has access to web_search_tool
agent = Agent(
    tools=[web_search_tool],
    llm=chat_model
)

# User asks
user_question = "What are the latest trends in AI?"

# Agent reasoning:
# 1. "User wants current AI trends"
# 2. "I need recent information → use web_search_tool"
# 3. Calls tool: web_search_tool.run("latest AI trends 2024")
# 4. Gets results
# 5. Analyzes and summarizes
# 6. Responds to user

response = agent.run(user_question)
# "Based on recent research, the latest AI trends include..."
```

**What Happens:**
1. Agent receives research question
2. Agent decides it needs current information
3. Agent chooses web search tool
4. Tool searches and returns results
5. Agent analyzes results
6. Agent provides synthesized answer

**Key Point:** Agent autonomously decides to use the tool and processes results.

### Example 2: Multi-Tool Agent

**Scenario:** Agent that uses multiple tools to answer complex questions.

**Conceptual Flow:**
```python
# Agent has multiple tools
agent = Agent(
    tools=[web_search_tool, calculator_tool, weather_tool],
    llm=chat_model
)

# User asks
user_question = "What's the weather in Paris, and if it's sunny, 
                 what's 20% of a $50 restaurant bill?"

# Agent reasoning:
# 1. "I need weather for Paris" → Use weather_tool
# 2. Weather result: "Sunny"
# 3. "User asked for calculation if sunny" → Use calculator_tool
# 4. Calculate: 20% of $50
# 5. Combine results and respond

response = agent.run(user_question)
# "The weather in Paris is sunny. 20% of a $50 bill is $10."
```

**What Happens:**
1. Agent breaks down the multi-part question
2. Identifies which tools are needed
3. Uses tools in appropriate order
4. Combines results intelligently
5. Provides comprehensive answer

**Key Point:** Agent coordinates multiple tools to handle complex requests.

### Example 3: Planning Agent

**Scenario:** Agent that plans and executes a multi-step task.

**Conceptual Flow:**
```python
# User asks for a plan
user_request = "Help me plan a Python learning path"

# Agent reasoning and planning:
# Step 1: "I need to understand Python basics" → Search for "Python basics"
# Step 2: "I need to find learning resources" → Search for "Python tutorials"
# Step 3: "I need to structure a path" → Analyze and organize
# Step 4: "I need to provide the plan" → Generate structured response

# Agent executes:
# 1. Calls web_search_tool("Python basics for beginners")
# 2. Calls web_search_tool("best Python learning resources")
# 3. Analyzes both results
# 4. Creates structured learning path
# 5. Responds with plan

response = agent.run(user_request)
# "Here's a Python learning path:
#  Week 1: Basics (variables, data types)
#  Week 2: Control structures
#  ..."
```

**What Happens:**
1. Agent receives planning request
2. Breaks it into research steps
3. Uses tools to gather information
4. Synthesizes into a plan
5. Delivers structured output

**Key Point:** Agent plans multi-step workflows and executes them autonomously.

### Example 4: Adaptive Agent

**Scenario:** Agent that adapts based on tool results.

**Conceptual Flow:**
```python
# User asks
user_question = "Find information about Python frameworks"

# Agent plan:
# 1. Search for "Python frameworks"
# 2. If results are too general → Search for specific ones
# 3. Analyze and respond

# Execution:
# Step 1: web_search_tool("Python frameworks")
# Result: Very general, many options

# Agent adapts:
# "Results are too broad, let me search for specific popular ones"
# Step 2: web_search_tool("Django Flask FastAPI comparison")
# Result: More specific information

# Agent synthesizes and responds
```

**What Happens:**
1. Agent starts with initial search
2. Evaluates results
3. Recognizes need for more specific search
4. Adapts plan
5. Executes refined search
6. Provides better answer

**Key Point:** Agents can adapt their plans based on intermediate results.

## 4. Summary / Key Takeaways

- **Agents are AI systems that can reason, plan, and execute tasks** autonomously using tools.

- **Agents differ from chains** by making decisions about what to do, rather than following fixed steps.

- **Agents decide which tools to use** by analyzing the task and matching needs to available tools.

- **Agents plan multi-step workflows** by breaking down tasks, identifying tools, and ordering steps.

- **Think of agents as "AI project managers"** that coordinate tools (helpers) to accomplish goals.

- **Agents can use multiple tools** and coordinate them to handle complex, multi-part questions.

- **Agents adapt based on results**—they can modify their plans if initial results aren't sufficient.

- **Agents enable autonomous task completion**—they can handle requests that require reasoning and tool usage.

- **Understanding agents** is the foundation for building intelligent, tool-using AI applications.

- **Real-world applications** like research assistants, coding helpers, and personal organizers use agent-like behavior.

