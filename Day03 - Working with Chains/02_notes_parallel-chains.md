# Parallel Chains

## Learning Objectives

| # | Learning Objective | Description |
|---|-------------------|-------------|
| 1 | Understand Parallel Execution | Learn how to run multiple chains simultaneously |
| 2 | Design Parallel Workflows | Create chains that process the same input in different ways |
| 3 | Combine Parallel Outputs | Merge results from multiple parallel chains |

## 1. Introduction

Sometimes you want to do multiple things at once with the same input. For example, given a document, you might want to:
- Generate a summary
- Extract keywords
- Create a title
- Identify the main topic

You could run these sequentially (one after another), but that's slow. Instead, you can run them **in parallel**—all at the same time, using the same input. This is what **Parallel Chains** do in LangChain.

Parallel Chains let you run multiple chains simultaneously, all processing the same input but producing different outputs. It's like having multiple workers all working on the same task but from different angles.

This topic matters because parallel execution is faster and more efficient when you need multiple perspectives on the same data. Real-world applications often need to analyze content from multiple angles simultaneously—think dashboards, content analysis tools, or multi-view understanding systems.

This builds on sequential chains but introduces the concept of running operations simultaneously rather than sequentially.

## 2. Deep-Dive Explanation

### What are Parallel Chains?

Parallel Chains run multiple chains at the same time, all using the same input. Instead of waiting for one chain to finish before starting the next, they all start together and run concurrently.

**Sequential (Slow):**
```
Input → Chain 1 → Wait → Chain 2 → Wait → Chain 3 → Outputs
```

**Parallel (Fast):**
```
Input ──→ Chain 1 ──→ Output 1
    │
    ├──→ Chain 2 ──→ Output 2
    │
    └──→ Chain 3 ──→ Output 3
```

### The Key Idea: Same Input, Multiple Outputs

Parallel chains take **one input** and produce **multiple outputs**, each from a different chain:

```
Input: "Document about machine learning"
    │
    ├──→ Summary Chain → "ML is a subset of AI..."
    │
    ├──→ Keywords Chain → "machine learning, AI, algorithms"
    │
    └──→ Title Chain → "Introduction to Machine Learning"
```

### When to Use Parallel Chains

**Use parallel chains when:**
1. You need multiple views of the same data
2. The chains are independent (don't depend on each other)
3. You want faster execution
4. You're building dashboards or multi-perspective analysis

**Don't use parallel chains when:**
1. One chain needs the output of another (use sequential)
2. Chains depend on each other's results
3. You need to process data in a specific order

### How Parallel Execution Works

**Conceptual Flow:**
```python
# All chains start at the same time
input_data = "Your input text"

# These run simultaneously (in parallel)
result1 = chain1.run(input_data)  # ← All three
result2 = chain2.run(input_data)  # ← start at
result3 = chain3.run(input_data)  # ← the same time

# Results come back (may finish in different order)
outputs = {
    "summary": result1,
    "keywords": result2,
    "title": result3
}
```

**Visual Representation:**
```
┌─────────────┐
│   Input     │
│   Data      │
└──────┬──────┘
       │
       ├──────────────┬──────────────┐
       │              │              │
       ▼              ▼              ▼
┌──────────┐    ┌──────────┐    ┌──────────┐
│ Chain 1  │    │ Chain 2  │    │ Chain 3  │
│ (Summary)│    │(Keywords)│    │ (Title)  │
└────┬─────┘    └────┬─────┘    └────┬─────┘
     │              │              │
     ▼              ▼              ▼
┌──────────┐    ┌──────────┐    ┌──────────┐
│ Output 1 │    │ Output 2 │    │ Output 3 │
└──────────┘    └──────────┘    └──────────┘
```

### Combining Parallel Outputs

After running parallel chains, you typically want to combine or use the outputs together:

**Option 1: Dictionary of Results**
```python
results = {
    "summary": summary_chain.run(text),
    "keywords": keywords_chain.run(text),
    "title": title_chain.run(text)
}
```

**Option 2: List of Results**
```python
results = [
    summary_chain.run(text),
    keywords_chain.run(text),
    title_chain.run(text)
]
```

**Option 3: Further Processing**
```python
# Get parallel results
summary = summary_chain.run(text)
keywords = keywords_chain.run(text)

# Use them together in another step
final_output = combine_chain.run(summary=summary, keywords=keywords)
```

### Use Cases for Parallel Chains

1. **Content Analysis:** Analyze a document from multiple angles simultaneously
2. **Dashboards:** Generate multiple metrics/views at once
3. **Multi-View Understanding:** Get different perspectives on the same topic
4. **Efficiency:** Speed up processing when you need multiple outputs

## 3. Examples

### Example 1: Document Analysis (Summary, Keywords, Title)

**Scenario:** Analyze a document by generating a summary, extracting keywords, and creating a title—all in parallel.

**Conceptual Implementation:**
```python
from langchain.chains import LLMChain
from langchain.llms import OpenAI
from langchain.prompts import PromptTemplate

llm = OpenAI()

# Chain 1: Summary
summary_template = "Summarize this text in 3 sentences:\n\n{text}"
summary_prompt = PromptTemplate(template=summary_template, input_variables=["text"])
summary_chain = LLMChain(llm=llm, prompt=summary_prompt)

# Chain 2: Keywords
keywords_template = "Extract 5 key terms from this text:\n\n{text}\n\nKeywords:"
keywords_prompt = PromptTemplate(template=keywords_template, input_variables=["text"])
keywords_chain = LLMChain(llm=llm, prompt=keywords_prompt)

# Chain 3: Title
title_template = "Generate a concise title for this text:\n\n{text}\n\nTitle:"
title_prompt = PromptTemplate(template=title_template, input_variables=["text"])
title_chain = LLMChain(llm=llm, prompt=title_prompt)

# Run all three in parallel (conceptually)
document = "Long article about artificial intelligence..."

# In practice, you might use threading or async, but conceptually:
summary = summary_chain.run(document)
keywords = keywords_chain.run(document)
title = title_chain.run(document)

# Combine results
analysis = {
    "title": title,
    "summary": summary,
    "keywords": keywords
}

print(analysis)
```

**Input:**
- `document = "Article about AI and machine learning..."`

**Parallel Outputs:**
```
{
    "title": "The Future of Artificial Intelligence",
    "summary": "AI is transforming industries through machine learning...",
    "keywords": "artificial intelligence, machine learning, automation, neural networks, data"
}
```

**What Happens:**
1. All three chains receive the same document
2. They process it simultaneously (in parallel)
3. Each produces a different type of output
4. Results are combined into a single analysis object

**Key Point:** All chains use the same input but produce different outputs.

### Example 2: Multi-Perspective Analysis

**Scenario:** Analyze a topic from different perspectives: technical, business, and educational.

**Conceptual Flow:**
```python
# Chain 1: Technical perspective
technical_template = "Explain {topic} from a technical perspective, focusing on implementation details."
technical_chain = LLMChain(llm=llm, prompt=PromptTemplate(...))

# Chain 2: Business perspective
business_template = "Explain {topic} from a business perspective, focusing on value and ROI."
business_chain = LLMChain(llm=llm, prompt=PromptTemplate(...))

# Chain 3: Educational perspective
educational_template = "Explain {topic} for beginners, using simple language and examples."
educational_chain = LLMChain(llm=llm, prompt=PromptTemplate(...))

# Run in parallel
topic = "cloud computing"
technical_view = technical_chain.run(topic)
business_view = business_chain.run(topic)
educational_view = educational_chain.run(topic)

# Combine for multi-perspective understanding
perspectives = {
    "technical": technical_view,
    "business": business_view,
    "educational": educational_view
}
```

**Input:**
- `topic = "cloud computing"`

**Parallel Outputs:**
```
{
    "technical": "Cloud computing involves virtualization, distributed systems...",
    "business": "Cloud computing reduces IT costs by 30-50% through...",
    "educational": "Think of cloud computing like renting storage space online..."
}
```

**What Happens:**
1. Same topic goes to three different chains
2. Each chain has a different perspective/prompt
3. All run in parallel
4. Results provide a comprehensive, multi-angle view

### Example 3: Content Generation Dashboard

**Scenario:** Generate multiple content pieces from one input: social media post, blog summary, and email.

**Conceptual Implementation:**
```python
# Chain 1: Social media post
social_template = "Create a short social media post (1-2 sentences) about: {content}"
social_chain = LLMChain(llm=llm, prompt=PromptTemplate(...))

# Chain 2: Blog summary
blog_template = "Write a 100-word blog summary about: {content}"
blog_chain = LLMChain(llm=llm, prompt=PromptTemplate(...))

# Chain 3: Email
email_template = "Draft a professional email about: {content}"
email_chain = LLMChain(llm=llm, prompt=PromptTemplate(...))

# Run in parallel
content = "New product launch: AI-powered assistant"

social_post = social_chain.run(content)
blog_summary = blog_chain.run(content)
email_draft = email_chain.run(content)

# Dashboard output
dashboard = {
    "social_media": social_post,
    "blog": blog_summary,
    "email": email_draft
}
```

**Input:**
- `content = "New product launch: AI-powered assistant"`

**Parallel Outputs:**
```
{
    "social_media": "🚀 Excited to announce our new AI-powered assistant!",
    "blog": "We're thrilled to introduce our latest innovation...",
    "email": "Dear Team, I'm pleased to announce the launch of..."
}
```

**What Happens:**
1. One content input goes to three different chains
2. Each chain formats it for a different platform/use case
3. All generate simultaneously
4. Results ready for different channels

### Example 4: Parallel vs Sequential Comparison

**Sequential Approach (Slow):**
```python
# Takes 3x longer (each waits for previous)
summary = summary_chain.run(text)      # Wait...
keywords = keywords_chain.run(text)    # Wait...
title = title_chain.run(text)          # Wait...
# Total time: time1 + time2 + time3
```

**Parallel Approach (Fast):**
```python
# All run at the same time
summary = summary_chain.run(text)      # All three
keywords = keywords_chain.run(text)    # start
title = title_chain.run(text)          # together
# Total time: max(time1, time2, time3) - much faster!
```

**Key Insight:** Parallel execution is faster when chains are independent.

## 4. Summary / Key Takeaways

- **Parallel Chains run multiple chains simultaneously** using the same input, producing different outputs.

- **They're faster than sequential chains** when you need multiple independent analyses of the same data.

- **Use parallel chains when:** You need multiple views/perspectives, chains are independent, or you want faster execution.

- **Common use cases include:** Document analysis (summary + keywords + title), multi-perspective views, content dashboards.

- **All chains receive the same input** but produce different outputs based on their specific prompts/tasks.

- **Outputs are typically combined** into dictionaries or lists for easy access and further processing.

- **Parallel execution improves efficiency** by running operations concurrently instead of waiting for each to finish.

- **They're ideal for dashboards and multi-view analysis** where you need several perspectives on the same data.

- **Understanding parallel chains** helps you design faster, more efficient GenAI applications.

- **Combine with sequential chains** when you need both parallel processing and step-by-step workflows.

