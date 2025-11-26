# Conditional Chains

## Learning Objectives

| # | Learning Objective | Description |
|---|-------------------|-------------|
| 1 | Understand Conditional Logic | Learn how to route inputs to different chains based on conditions |
| 2 | Design Conditional Workflows | Create chains that make decisions and branch based on input |
| 3 | Implement Routing Logic | Build applications that choose different processing paths |

## 1. Introduction

Not all inputs should be processed the same way. Sometimes you need to make decisions:
- If the text is short → use a simple chain
- If the text is long → use a complex chain with summarization
- If the input contains "code" → send it to a code-explainer chain
- Otherwise → send it to a general explainer chain

**Conditional Chains** let you route inputs to different chains based on conditions—like an if-else statement, but for AI workflows. They make your applications smarter by choosing the right processing path for each input.

This topic matters because real-world applications need to adapt to different inputs. A customer support bot might route technical questions differently than general inquiries. A content processor might handle short posts differently than long articles. Conditional chains enable this intelligent routing.

This builds on sequential and parallel chains, adding decision-making capability to create more sophisticated workflows.

## 2. Deep-Dive Explanation

### What is a Conditional Chain?

A Conditional Chain routes input to different chains based on some condition or logic. It's like a traffic controller that directs data to the right processing path.

**Simple Conditional Flow:**
```
Input
  │
  ├─→ [Condition Check]
  │
  ├─→ If condition A → Chain A → Output A
  │
  └─→ If condition B → Chain B → Output B
```

### The Key Idea: Routing Based on Logic

Conditional chains examine the input (or some property of it) and decide which chain to use:

**Example Conditions:**
- Input length (short vs. long)
- Keywords in input ("code", "math", "general")
- Input type (question vs. statement)
- User preferences or settings
- Previous conversation context

### How Conditional Routing Works

**Basic Pattern:**
```python
# Check condition
if condition(input):
    result = chain_a.run(input)
else:
    result = chain_b.run(input)
```

**Visual Representation:**
```
┌─────────────┐
│   Input     │
└──────┬──────┘
       │
       ▼
┌──────────────┐
│   Condition  │
│   Check      │
└──┬───────┬───┘
   │       │
   │       │
   ▼       ▼
┌─────┐ ┌─────┐
│Chain│ │Chain│
│  A  │ │  B  │
└──┬──┘ └──┬──┘
   │       │
   ▼       ▼
┌─────┐ ┌─────┐
│Out A│ │Out B│
└─────┘ └─────┘
```

### Common Conditional Patterns

**Pattern 1: Length-Based Routing**
```python
if len(input) < 100:
    # Short input → simple processing
    result = simple_chain.run(input)
else:
    # Long input → complex processing
    result = complex_chain.run(input)
```

**Pattern 2: Keyword-Based Routing**
```python
if "code" in input.lower():
    result = code_explainer_chain.run(input)
elif "math" in input.lower():
    result = math_helper_chain.run(input)
else:
    result = general_chain.run(input)
```

**Pattern 3: Type-Based Routing**
```python
if is_question(input):
    result = qa_chain.run(input)
else:
    result = general_chain.run(input)
```

### Why Conditional Chains Help

1. **Efficiency:** Use the right tool for the job (don't over-process simple inputs)
2. **Quality:** Different chains optimized for different input types
3. **Flexibility:** Handle diverse inputs intelligently
4. **User Experience:** Provide appropriate responses based on context
5. **Resource Management:** Avoid unnecessary processing for simple cases

### Building Smarter Workflows

Conditional chains enable intelligent workflows that adapt to input:

**Without Conditionals:**
```
All inputs → Same chain → Same processing
```

**With Conditionals:**
```
Input → Check type → Route to appropriate chain → Optimized processing
```

## 3. Examples

### Example 1: Length-Based Routing

**Scenario:** Route short texts to a simple chain and long texts to a summarization chain.

**Conceptual Implementation:**
```python
from langchain.chains import LLMChain
from langchain.llms import OpenAI
from langchain.prompts import PromptTemplate

llm = OpenAI()

# Chain for short texts (simple processing)
short_template = "Provide a brief answer to: {text}"
short_chain = LLMChain(llm=llm, prompt=PromptTemplate(...))

# Chain for long texts (summarization first)
long_template = """This is a long text. First summarize it, then provide insights.
Text: {text}"""
long_chain = LLMChain(llm=llm, prompt=PromptTemplate(...))

# Conditional routing
def process_text(text):
    if len(text) < 200:
        # Short text → simple chain
        return short_chain.run(text)
    else:
        # Long text → complex chain
        return long_chain.run(text)

# Usage
short_input = "What is Python?"
long_input = "Very long article about machine learning..." * 10

result1 = process_text(short_input)  # Uses short_chain
result2 = process_text(long_input)    # Uses long_chain
```

**Input 1 (Short):**
- `text = "What is Python?"` (length < 200)

**Routing Decision:**
- Condition: `len(text) < 200` → True
- Route to: `short_chain`

**Output 1:**
```
Python is a high-level programming language known for its simplicity...
```

**Input 2 (Long):**
- `text = "Very long article..."` (length >= 200)

**Routing Decision:**
- Condition: `len(text) < 200` → False
- Route to: `long_chain`

**Output 2:**
```
Summary: This article discusses machine learning fundamentals...
[Detailed insights]
```

**What Happens:**
1. Input is evaluated for length
2. Short inputs go to a simple, fast chain
3. Long inputs go to a more complex chain that handles summarization
4. Each input gets appropriate processing

### Example 2: Keyword-Based Routing

**Scenario:** Route questions to different specialized chains based on keywords.

**Conceptual Implementation:**
```python
# Chain 1: Code explainer
code_template = "Explain this code-related question: {question}"
code_chain = LLMChain(llm=llm, prompt=PromptTemplate(...))

# Chain 2: Math helper
math_template = "Help solve this math problem: {question}"
math_chain = LLMChain(llm=llm, prompt=PromptTemplate(...))

# Chain 3: General assistant
general_template = "Answer this question: {question}"
general_chain = LLMChain(llm=llm, prompt=PromptTemplate(...))

# Conditional routing function
def route_question(question):
    question_lower = question.lower()
    
    if any(word in question_lower for word in ["code", "program", "function", "syntax"]):
        return code_chain.run(question), "code"
    elif any(word in question_lower for word in ["math", "calculate", "equation", "solve"]):
        return math_chain.run(question), "math"
    else:
        return general_chain.run(question), "general"

# Usage
question1 = "How do I write a Python function?"
answer1, route1 = route_question(question1)
# Route: "code"

question2 = "What is 15 * 23?"
answer2, route2 = route_question(question2)
# Route: "math"

question3 = "What is the capital of France?"
answer3, route3 = route_question(question3)
# Route: "general"
```

**Input 1:**
- `question = "How do I write a Python function?"`

**Routing Decision:**
- Contains "function" → code-related
- Route to: `code_chain`

**Output 1:**
```
To write a Python function, use the 'def' keyword...
```

**Input 2:**
- `question = "What is 15 * 23?"`

**Routing Decision:**
- Contains "calculate" (implicitly) → math-related
- Route to: `math_chain`

**Output 2:**
```
15 * 23 = 345
```

**Input 3:**
- `question = "What is the capital of France?"`

**Routing Decision:**
- No code/math keywords → general
- Route to: `general_chain`

**Output 3:**
```
The capital of France is Paris.
```

**What Happens:**
1. Question is analyzed for keywords
2. Routing decision is made based on content
3. Appropriate specialized chain processes the question
4. Result is optimized for that domain

### Example 3: Question vs Statement Routing

**Scenario:** Route questions to a Q&A chain and statements to a discussion chain.

**Conceptual Implementation:**
```python
# Chain 1: Question answering
qa_template = "Answer this question clearly and concisely: {input}"
qa_chain = LLMChain(llm=llm, prompt=PromptTemplate(...))

# Chain 2: Discussion/response
discussion_template = "Respond to this statement thoughtfully: {input}"
discussion_chain = LLMChain(llm=llm, prompt=PromptTemplate(...))

# Helper function to detect questions
def is_question(text):
    question_words = ["what", "how", "why", "when", "where", "who", "is", "can", "do"]
    text_lower = text.lower().strip()
    return text_lower.endswith("?") or any(text_lower.startswith(word) for word in question_words)

# Conditional routing
def process_input(user_input):
    if is_question(user_input):
        return qa_chain.run(user_input), "question"
    else:
        return discussion_chain.run(user_input), "statement"

# Usage
input1 = "What is machine learning?"
input2 = "I think AI will change the world."

result1, type1 = process_input(input1)  # Question → qa_chain
result2, type2 = process_input(input2)  # Statement → discussion_chain
```

**Input 1:**
- `input = "What is machine learning?"`

**Routing Decision:**
- Ends with "?" → Question
- Route to: `qa_chain`

**Output 1:**
```
Machine learning is a subset of artificial intelligence that enables...
```

**Input 2:**
- `input = "I think AI will change the world."`

**Routing Decision:**
- Statement (not a question) → Discussion
- Route to: `discussion_chain`

**Output 2:**
```
That's an interesting perspective. AI is indeed transforming many aspects...
```

**What Happens:**
1. Input is classified as question or statement
2. Questions go to Q&A chain (focused on answering)
3. Statements go to discussion chain (focused on engaging)
4. Each gets appropriate response style

### Example 4: Multi-Level Conditional Routing

**Scenario:** Complex routing with multiple conditions and fallbacks.

**Conceptual Flow:**
```python
def smart_route(input_text, user_level="beginner"):
    # First condition: Check for code
    if "code" in input_text.lower() or "function" in input_text.lower():
        if user_level == "beginner":
            return beginner_code_chain.run(input_text)
        else:
            return advanced_code_chain.run(input_text)
    
    # Second condition: Check length
    elif len(input_text) > 500:
        return long_text_chain.run(input_text)
    
    # Third condition: Check if it's a question
    elif input_text.strip().endswith("?"):
        return qa_chain.run(input_text)
    
    # Default: General processing
    else:
        return general_chain.run(input_text)
```

**What Happens:**
1. Multiple conditions checked in order
2. First matching condition routes to appropriate chain
3. Fallback to general chain if no conditions match
4. Enables complex, intelligent routing

## 4. Summary / Key Takeaways

- **Conditional Chains route inputs to different chains** based on conditions or logic, like if-else statements for AI workflows.

- **They enable intelligent routing** by examining input properties (length, keywords, type) and choosing the appropriate processing path.

- **Common routing conditions include:** Input length, keyword presence, input type (question vs. statement), user preferences.

- **Conditional chains improve efficiency** by using the right tool for each input type, avoiding over-processing simple inputs.

- **They enhance quality** by routing to chains optimized for specific input types or domains.

- **Use conditional chains when:** Inputs vary significantly, you need specialized processing, or you want to optimize resource usage.

- **Common patterns include:** Length-based routing, keyword-based routing, type-based routing, and multi-level conditional logic.

- **They make applications smarter** by adapting processing to input characteristics.

- **Conditional chains can combine with sequential and parallel chains** to create sophisticated, multi-path workflows.

- **Understanding conditional chains** helps you build applications that intelligently handle diverse inputs and use cases.

