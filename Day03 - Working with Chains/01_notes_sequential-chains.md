# Sequential Chains

## Learning Objectives

| # | Learning Objective | Description |
|---|-------------------|-------------|
| 1 | Understand Chains | Learn what a Chain is in LangChain and why it's useful |
| 2 | Build Sequential Chains | Create chains where one step's output becomes the next step's input |
| 3 | Design Multi-Step Workflows | Plan and implement pipelines with multiple AI calls |

## 1. Introduction

Imagine you want to write a blog post. You don't just ask an AI "write a blog post"—you might want to:
1. First, generate an outline
2. Then, expand that outline into a full article
3. Finally, maybe generate tags or a summary

Each step depends on the previous one. The outline from step 1 becomes the input for step 2. This is exactly what **Sequential Chains** do in LangChain—they connect multiple steps where the output of one step flows into the input of the next.

A **Chain** in LangChain is a way to connect multiple components (models, prompts, etc.) together to create a workflow. Sequential Chains are the simplest type—they run steps one after another, in order.

This topic matters because real-world GenAI applications rarely involve a single AI call. Most useful applications chain multiple steps together: summarize then analyze, generate then refine, extract then format. Understanding chains is essential for building sophisticated applications.

This fits into the "Chains" component from Day 1, and it's the foundation for more advanced patterns like parallel and conditional chains.

## 2. Deep-Dive Explanation

### What is a Chain in LangChain?

A Chain is a sequence of operations that process data step by step. Think of it like an assembly line:
- Raw material goes in (your input)
- Each station processes it (each step in the chain)
- Final product comes out (your output)

**Simple Chain Example:**
```
Input → Step 1 → Step 2 → Step 3 → Output
```

In LangChain, chains typically involve:
- Models (LLMs or Chat Models)
- Prompts (templates)
- Sometimes other processing steps

### Sequential Chains: Step-by-Step Processing

Sequential Chains run steps in order, where:
- **Step 1** takes your initial input
- **Step 1's output** becomes **Step 2's input**
- **Step 2's output** becomes **Step 3's input** (if there is a Step 3)
- And so on...

**Visual Representation:**
```
User Input
    │
    ▼
┌───────────┐
│  Step 1   │ → Generate Outline
│  (Model)  │
└─────┬─────┘
      │
      │ (Outline)
      ▼
┌───────────┐
│  Step 2   │ → Expand to Article
│  (Model)  │
└─────┬─────┘
      │
      │ (Article)
      ▼
   Output
```

### How Sequential Chains Work

**Key Concept:** Each step receives the output of the previous step as its input.

**Example Flow:**
1. **Input:** "Write about machine learning"
2. **Step 1:** Generate outline → "I. Introduction, II. What is ML, III. Applications..."
3. **Step 2:** Expand outline → Full article text
4. **Output:** Complete article

**In Code (Conceptual):**
```python
# Step 1: Generate outline
outline = model1.invoke("Create outline for: machine learning")

# Step 2: Expand outline (uses Step 1's output)
article = model2.invoke(f"Expand this outline into an article: {outline}")

# Final output
print(article)
```

### Why Use Sequential Chains?

1. **Break Complex Tasks into Steps:** Instead of one massive prompt, break it into manageable pieces
2. **Better Quality:** Each step can be optimized for its specific task
3. **Reusability:** Individual steps can be reused in different chains
4. **Debugging:** Easier to see where issues occur in a multi-step process
5. **Flexibility:** Can modify individual steps without changing the whole workflow

### Common Sequential Chain Patterns

**Pattern 1: Generate → Refine**
```
Input → Generate Draft → Refine Draft → Final Output
```

**Pattern 2: Extract → Analyze → Summarize**
```
Document → Extract Key Points → Analyze Points → Summary
```

**Pattern 3: Plan → Execute → Review**
```
Goal → Create Plan → Execute Plan → Review Results
```

## 3. Examples

### Example 1: Outline → Article Chain

**Scenario:** Generate a blog post by first creating an outline, then expanding it.

**Conceptual Flow:**
```python
from langchain.chains import LLMChain
from langchain.llms import OpenAI
from langchain.prompts import PromptTemplate

# Initialize model
llm = OpenAI(temperature=0.7)

# Step 1: Generate outline
outline_template = "Create a detailed outline for an article about {topic}."
outline_prompt = PromptTemplate(
    template=outline_template,
    input_variables=["topic"]
)
outline_chain = LLMChain(llm=llm, prompt=outline_prompt)

# Step 2: Expand outline to article
article_template = """Write a full article based on this outline:
{outline}

Make it engaging and well-structured."""
article_prompt = PromptTemplate(
    template=article_template,
    input_variables=["outline"]
)
article_chain = LLMChain(llm=llm, prompt=article_prompt)

# Run sequentially
topic = "Python programming"
outline = outline_chain.run(topic)
article = article_chain.run(outline)

print("Outline:", outline)
print("\nArticle:", article)
```

**Input:**
- `topic = "Python programming"`

**Step 1 Output (Outline):**
```
I. Introduction to Python
   A. What is Python?
   B. Why learn Python?
II. Python Basics
   A. Variables and Data Types
   B. Control Structures
...
```

**Step 2 Input:**
- Uses the outline from Step 1

**Step 2 Output (Article):**
```
Python Programming: A Comprehensive Guide

Introduction to Python
Python is a high-level programming language known for its simplicity...
[Full article text]
```

**What Happens:**
1. First chain generates a structured outline
2. Second chain takes that outline and expands it
3. Final output is a complete article based on the outline

### Example 2: Summarize → Extract Keywords

**Scenario:** Process a document by summarizing it, then extracting keywords from the summary.

**Conceptual Flow:**
```python
# Step 1: Summarize document
summary_template = "Summarize the following text in 3 sentences:\n\n{text}"
summary_prompt = PromptTemplate(
    template=summary_template,
    input_variables=["text"]
)
summary_chain = LLMChain(llm=llm, prompt=summary_prompt)

# Step 2: Extract keywords from summary
keywords_template = """Extract 5 key terms from this summary:
{summary}

List them as comma-separated keywords."""
keywords_prompt = PromptTemplate(
    template=keywords_template,
    input_variables=["summary"]
)
keywords_chain = LLMChain(llm=llm, prompt=keywords_prompt)

# Run sequentially
document = "Long document text here..."
summary = summary_chain.run(document)
keywords = keywords_chain.run(summary)

print("Summary:", summary)
print("Keywords:", keywords)
```

**Input:**
- `document = "Long article about machine learning..."`

**Step 1 Output (Summary):**
```
Machine learning is a subset of AI that enables computers to learn from data.
It has applications in healthcare, finance, and technology.
The field continues to evolve with new algorithms and techniques.
```

**Step 2 Input:**
- Uses the summary from Step 1

**Step 2 Output (Keywords):**
```
machine learning, artificial intelligence, data, algorithms, applications
```

**What Happens:**
1. First step condenses the document into a summary
2. Second step extracts key terms from that summary
3. Result is both a summary and relevant keywords

### Example 3: Question → Research → Answer

**Scenario:** Answer a question by first researching the topic, then formulating an answer.

**Conceptual Flow:**
```python
# Step 1: Generate research points
research_template = """For the question: {question}
Generate 3 key research points that should be explored to answer this question."""
research_prompt = PromptTemplate(
    template=research_template,
    input_variables=["question"]
)
research_chain = LLMChain(llm=llm, prompt=research_prompt)

# Step 2: Answer based on research
answer_template = """Question: {question}

Research points to consider:
{research_points}

Provide a comprehensive answer based on these research points."""
answer_prompt = PromptTemplate(
    template=answer_template,
    input_variables=["question", "research_points"]
)
answer_chain = LLMChain(llm=llm, prompt=answer_prompt)

# Run sequentially
question = "What are the benefits of renewable energy?"
research = research_chain.run(question)
answer = answer_chain.run(question=question, research_points=research)

print("Research Points:", research)
print("\nAnswer:", answer)
```

**Input:**
- `question = "What are the benefits of renewable energy?"`

**Step 1 Output (Research Points):**
```
1. Environmental benefits: reduction in greenhouse gas emissions
2. Economic benefits: job creation and energy cost savings
3. Energy security: reduced dependence on fossil fuels
```

**Step 2 Input:**
- Uses both the original question and research points

**Step 2 Output (Answer):**
```
Renewable energy offers numerous benefits across environmental, economic, 
and security dimensions. Environmentally, it reduces greenhouse gas emissions...
[Comprehensive answer]
```

**What Happens:**
1. First step breaks down the question into research areas
2. Second step uses those research points to craft a detailed answer
3. Result is a well-structured, research-based response

### Example 4: Simple Sequential Chain Pattern

**Scenario:** A generic pattern showing how data flows through steps.

```
Input: "Create a story about space"
    │
    ▼
Step 1: Generate story outline
    │
    │ (Outline: "Character goes to Mars, discovers alien life...")
    ▼
Step 2: Write full story from outline
    │
    │ (Full story text)
    ▼
Step 3: Generate a title for the story
    │
    │ (Title: "Journey to the Red Planet")
    ▼
Output: Complete story with title
```

**Key Insight:** Each step builds on the previous one, creating a pipeline of processing.

## 4. Summary / Key Takeaways

- **Chains connect multiple steps** to create workflows where data flows from one step to the next.

- **Sequential Chains run steps in order**—each step's output becomes the next step's input.

- **They break complex tasks into manageable pieces**—instead of one huge prompt, you have focused steps.

- **Common patterns include:** Generate → Refine, Extract → Analyze, Plan → Execute.

- **Each step can be optimized independently**—you can tune prompts and models for specific tasks.

- **Sequential chains improve quality** by allowing each step to focus on one aspect of the task.

- **They're easier to debug**—you can see outputs at each step to identify where issues occur.

- **Data flows linearly** through sequential chains: Input → Step 1 → Step 2 → ... → Output.

- **Understanding sequential chains** is the foundation for learning parallel and conditional chains.

- **Real-world applications** use sequential chains for content generation, document processing, and multi-step reasoning tasks.

