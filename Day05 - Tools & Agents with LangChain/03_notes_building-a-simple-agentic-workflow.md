# Building a Simple Agentic Workflow

## Learning Objectives

| # | Learning Objective | Description |
|---|-------------------|-------------|
| 1 | Combine Tools and Agents | Learn how to put tools and agents together in a workflow |
| 2 | Design Agent Workflows | Understand how to structure agent-based applications |
| 3 | Implement Agent Behavior | See practical patterns for agent implementation |

## 1. Introduction

Now that you understand tools and agents separately, it's time to put them together. An **agentic workflow** is an application where an agent uses tools to accomplish tasks autonomously.

In this lesson, we'll see how to combine tools and agents to build a simple but powerful workflow. We'll look at a research assistant that can search for information, analyze it, and provide answers—all autonomously.

This topic matters because agentic workflows represent the cutting edge of GenAI applications. They can handle complex, multi-step tasks that require reasoning, tool usage, and adaptation. Understanding how to build these workflows is essential for creating sophisticated AI applications.

This brings together everything from tools (capabilities) and agents (decision-making) into a complete, working system.

## 2. Deep-Dive Explanation

### Putting Tools + Agent Together

An agentic workflow combines:
1. **Tools** - The capabilities (search, calculate, etc.)
2. **Agent** - The decision-maker (chooses tools, plans, executes)
3. **Workflow** - The overall process (user question → agent → tools → answer)

**The Complete Flow:**
```
User Question
    │
    ▼
Agent (analyzes question)
    │
    ├─→ Decides: "I need tool X"
    │
    ▼
Tool X (executes)
    │
    ▼
Agent (receives result)
    │
    ├─→ Decides: "I have enough info" OR "I need tool Y"
    │
    ▼
Agent (synthesizes results)
    │
    ▼
Final Answer to User
```

### Example Workflow: Research Assistant

**The Setup:**
- **Tool:** Web search capability
- **Agent:** AI that can use the tool
- **Workflow:** User asks question → Agent searches → Agent answers

**The Process:**
1. User asks: "What are the latest AI trends?"
2. Agent thinks: "I need current information → use search tool"
3. Agent calls search tool with query
4. Tool returns search results
5. Agent analyzes results
6. Agent synthesizes into answer
7. Agent responds to user

### How the Workflow Works

**Step-by-Step Breakdown:**

**Step 1: User Provides Task**
```
User: "Research Python frameworks for web development"
```

**Step 2: Agent Analyzes**
```
Agent reasoning:
- "User wants information about Python web frameworks"
- "This requires current/recent information"
- "I should use the web search tool"
```

**Step 3: Agent Calls Tool**
```
Agent → Search Tool: "Python web frameworks 2024"
Tool → Returns: [Search results with framework information]
```

**Step 4: Agent Processes Results**
```
Agent reasoning:
- "I have search results about Django, Flask, FastAPI"
- "I should analyze and compare these"
- "I can provide a recommendation"
```

**Step 5: Agent Responds**
```
Agent → User: "Based on current information, the main Python web 
frameworks are Django (full-featured), Flask (lightweight), and 
FastAPI (modern, fast). For web development, I'd recommend..."
```

### Planning Behavior

Agents plan their approach:

1. **Understand the task:** What does the user want?
2. **Identify requirements:** What information/tools are needed?
3. **Plan steps:** What order should I do things?
4. **Execute:** Run the plan
5. **Evaluate:** Did I get what I need?
6. **Adapt:** Adjust if needed
7. **Respond:** Provide final answer

### Tool Usage Thinking

Agents think about tools:

**Tool Selection:**
- "Which tool can help with this?"
- "Do I need one tool or multiple?"
- "What order should I use them?"

**Tool Execution:**
- "What parameters should I pass?"
- "What do I expect to get back?"
- "How will I use the results?"

**Result Processing:**
- "Is this result sufficient?"
- "Do I need more information?"
- "How do I combine multiple results?"

### Clear, Human-Readable Explanation

Agents should explain their process:

**Good Agent Response:**
```
"I'll help you research Python frameworks. Let me search for 
current information about popular Python web frameworks.

[Uses search tool]

Based on my research, here are the main options:
1. Django - Best for large applications
2. Flask - Lightweight and flexible
3. FastAPI - Modern and fast

For web development, I'd recommend Django if you need many 
built-in features, or Flask if you prefer flexibility."
```

**What Makes It Good:**
- Explains what it's doing
- Shows tool usage
- Provides clear, structured answer
- Gives reasoning for recommendations

## 3. Examples

### Example 1: Simple Research Agent Workflow

**Scenario:** User asks a question requiring external information.

**Workflow:**
```python
# Conceptual implementation
from langchain.agents import Agent
from langchain.tools import Tool

# Define a search tool (conceptual)
search_tool = Tool(
    name="web_search",
    description="Searches the web for current information",
    func=search_web
)

# Create agent with tool
agent = Agent(
    tools=[search_tool],
    llm=chat_model
)

# User asks question
user_question = "What are the latest developments in AI?"

# Agent workflow:
# 1. Agent receives question
# 2. Agent decides: "I need current info → use search_tool"
# 3. Agent calls: search_tool.run("latest AI developments 2024")
# 4. Tool returns: [Recent AI news and developments]
# 5. Agent analyzes results
# 6. Agent responds: "Based on recent information, the latest 
#    AI developments include..."
```

**What Happens:**
1. User asks about current events
2. Agent recognizes need for current information
3. Agent autonomously uses search tool
4. Agent processes search results
5. Agent provides informed answer

**Key Points:**
- Agent decides when to use tool
- Tool provides information agent doesn't have
- Agent synthesizes results into answer

### Example 2: Multi-Step Research Workflow

**Scenario:** Complex question requiring multiple searches and analysis.

**Workflow:**
```python
# User asks complex question
user_question = "Compare Python and JavaScript for web development. 
                 Which is better for beginners?"

# Agent workflow:
# Step 1: Agent thinks: "I need info about both languages"
#   → Calls search_tool("Python web development")
#   → Gets Python info

# Step 2: Agent thinks: "I need JavaScript info too"
#   → Calls search_tool("JavaScript web development")
#   → Gets JavaScript info

# Step 3: Agent thinks: "I need beginner-friendly comparison"
#   → Calls search_tool("Python vs JavaScript beginners")
#   → Gets comparison info

# Step 4: Agent analyzes all results
#   → Compares features
#   → Evaluates beginner-friendliness
#   → Synthesizes recommendation

# Step 5: Agent responds with comprehensive answer
```

**What Happens:**
1. Agent breaks down complex question
2. Agent performs multiple searches
3. Agent combines and analyzes results
4. Agent provides comprehensive comparison
5. Agent gives personalized recommendation

**Key Points:**
- Agent plans multi-step approach
- Agent uses tool multiple times
- Agent synthesizes multiple results
- Agent provides structured answer

### Example 3: Agent with Decision Logic

**Scenario:** Agent decides if it needs a tool or can answer directly.

**Workflow:**
```python
# User question 1: General knowledge
question1 = "What is Python?"
# Agent reasoning: "This is general knowledge, I can answer directly"
# Agent responds without using tool

# User question 2: Current information
question2 = "What's the current Python version?"
# Agent reasoning: "This needs current info → use search_tool"
# Agent uses tool, then responds

# User question 3: Calculation
question3 = "What's 15% of 340?"
# Agent reasoning: "This needs calculation → use calculator_tool"
# Agent uses tool, then responds
```

**What Happens:**
1. Agent evaluates each question
2. Agent decides if tool is needed
3. Agent uses tool only when necessary
4. Agent provides appropriate response

**Key Points:**
- Agent makes intelligent decisions
- Agent doesn't over-use tools
- Agent adapts to question type

### Example 4: Complete Agent Workflow

**Scenario:** End-to-end workflow from user question to final answer.

**Complete Flow:**
```
┌─────────────────────┐
│  User Question       │
│  "Research AI tools" │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│  Agent Receives     │
│  Analyzes: "Need    │
│  current info"      │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│  Agent Decides:     │
│  Use search_tool    │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│  Tool Executes:     │
│  Searches web       │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│  Tool Returns:     │
│  [Search Results]  │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│  Agent Analyzes     │
│  Results            │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│  Agent Synthesizes  │
│  Information        │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│  Agent Responds     │
│  to User            │
└─────────────────────┘
```

**What Happens:**
1. Complete workflow from question to answer
2. Agent makes all decisions autonomously
3. Tool provides necessary information
4. Agent processes and responds
5. User gets informed answer

## 4. Summary / Key Takeaways

- **Agentic workflows combine tools and agents** to create autonomous, intelligent systems.

- **The workflow follows a pattern:** User question → Agent analyzes → Agent uses tools → Agent responds.

- **Agents plan their approach** by understanding tasks, identifying needs, and ordering steps.

- **Agents think about tool usage** by selecting appropriate tools, executing them, and processing results.

- **Agents can handle multi-step tasks** by breaking them down, using tools multiple times, and synthesizing results.

- **Agents make intelligent decisions** about when to use tools vs. when to answer directly.

- **Clear explanations help users understand** what the agent is doing and why.

- **Agentic workflows enable complex tasks** that require reasoning, tool usage, and adaptation.

- **Understanding agentic workflows** is essential for building sophisticated GenAI applications.

- **Start simple, then add complexity**—begin with one tool and one agent, then expand.

