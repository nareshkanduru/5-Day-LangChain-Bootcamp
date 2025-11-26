# Prompt Templates

## Learning Objectives

| # | Learning Objective | Description |
|---|-------------------|-------------|
| 1 | Understand Prompt Templates | Learn what PromptTemplate is and why it's better than hard-coded strings |
| 2 | Use Variables in Prompts | Master creating dynamic prompts with placeholders |
| 3 | Build Reusable Prompts | Create templates that can be reused with different inputs |

## 1. Introduction

Imagine you're building a chatbot that explains concepts. Without templates, you'd write a new prompt for every single question:

```python
prompt1 = "Explain Python like I'm 10 years old"
prompt2 = "Explain Python like I'm 20 years old"
prompt3 = "Explain JavaScript like I'm 10 years old"
# ... and so on, hundreds of times!
```

This is tedious and error-prone. **Prompt Templates** solve this by letting you create one template with variables, then fill in those variables as needed.

A `PromptTemplate` in LangChain is a reusable prompt structure with placeholders (variables) that you can fill in dynamically. It's like a form letter—you write it once with blanks, then fill in the blanks for each use.

This topic matters because well-structured prompts are the foundation of good AI applications. Templates make your prompts maintainable, reusable, and easier to experiment with. They fit into the "Prompts" component we learned about in Day 1, and they're used in almost every LangChain application.

## 2. Deep-Dive Explanation

### What is a PromptTemplate?

A `PromptTemplate` is a LangChain class that lets you define a prompt with variables (placeholders) that get filled in later. Think of it like a Mad Libs game—you have a story with blanks, and you fill in the blanks to create different versions.

**Without Template (Hard-coded):**
```python
prompt = "Explain machine learning to a beginner"
# Every time you want to change the topic or audience, you rewrite the whole string
```

**With Template:**
```python
from langchain.prompts import PromptTemplate

template = "Explain {topic} to a {audience}"
prompt = PromptTemplate(template=template, input_variables=["topic", "audience"])

# Now you can reuse it:
prompt.format(topic="machine learning", audience="beginner")
prompt.format(topic="quantum physics", audience="expert")
```

### Why Templates are Better Than Hard-Coded Strings

1. **Reusability**: Write once, use many times with different values
2. **Maintainability**: Change the template structure in one place, affects all uses
3. **Consistency**: Ensures all prompts follow the same format
4. **Flexibility**: Easy to experiment with different inputs
5. **Less Code**: No need to concatenate strings or use complex formatting

### How Variables Work

Variables in templates are marked with curly braces: `{variable_name}`. When you call `.format()`, LangChain replaces these placeholders with actual values.

**Simple Example:**
```python
template = "Hello, {name}!"
prompt = PromptTemplate(template=template, input_variables=["name"])
result = prompt.format(name="Alice")
# Result: "Hello, Alice!"
```

**Multiple Variables:**
```python
template = "Explain {concept} at a {level} level in {language}"
prompt = PromptTemplate(
    template=template, 
    input_variables=["concept", "level", "language"]
)
result = prompt.format(concept="recursion", level="beginner", language="simple terms")
```

### Template Structure

A template has two parts:
1. **The template string** - Contains the text with `{variables}`
2. **Input variables** - A list of variable names that must be provided

```python
PromptTemplate(
    template="Your template text with {variables}",
    input_variables=["variables"]  # Must match variable names in template
)
```

### Common Patterns

**Pattern 1: Simple Variable Replacement**
```python
template = "What is {topic}?"
```

**Pattern 2: Multiple Variables**
```python
template = "Explain {topic} like I'm {age} years old"
```

**Pattern 3: Conditional Logic (via Variables)**
```python
template = "Write a {tone} explanation of {topic}"
# tone could be: "funny", "serious", "casual", etc.
```

## 3. Examples

### Example 1: "Explain Like I'm 10" Template

**Scenario:** Create a template that explains any concept at a child's level.

```python
from langchain.prompts import PromptTemplate

# Create the template
template = "Explain {topic} like I'm 10 years old. Use simple words and examples."
prompt = PromptTemplate(
    template=template,
    input_variables=["topic"]
)

# Use it with different topics
explanation1 = prompt.format(topic="gravity")
explanation2 = prompt.format(topic="photosynthesis")
explanation3 = prompt.format(topic="the internet")
```

**Input:**
- `topic="gravity"`

**Output (formatted prompt):**
```
Explain gravity like I'm 10 years old. Use simple words and examples.
```

**What Happens:**
1. Template defines the structure
2. `.format()` replaces `{topic}` with "gravity"
3. You get a complete prompt ready to send to a model

### Example 2: Reusable Summary Template

**Scenario:** Create a template for summarizing documents with customizable tone and length.

```python
from langchain.prompts import PromptTemplate

template = """Summarize the following text in a {tone} tone.
Keep it to approximately {length} sentences.

Text: {text}

Summary:"""

prompt = PromptTemplate(
    template=template,
    input_variables=["tone", "length", "text"]
)

# Use it
summary_prompt = prompt.format(
    tone="professional",
    length="3",
    text="Your document text here..."
)
```

**Input:**
- `tone="professional"`
- `length="3"`
- `text="Long document content..."`

**Output (formatted prompt):**
```
Summarize the following text in a professional tone.
Keep it to approximately 3 sentences.

Text: Long document content...

Summary:
```

**What Happens:**
1. Template includes instructions, variables, and structure
2. All three variables get filled in
3. Result is a complete, ready-to-use prompt

### Example 3: Multi-Purpose Explanation Template

**Scenario:** One template that adapts to different difficulty levels and topics.

```python
from langchain.prompts import PromptTemplate

template = """You are a {role} explaining {topic} to someone at a {difficulty} level.

Key points to cover:
- What is {topic}?
- Why is it important?
- How does it work?

Use {style} language and include {examples} examples."""

prompt = PromptTemplate(
    template=template,
    input_variables=["role", "topic", "difficulty", "style", "examples"]
)

# Example 1: Beginner explanation
beginner_prompt = prompt.format(
    role="friendly teacher",
    topic="Python",
    difficulty="beginner",
    style="simple",
    examples="2-3"
)

# Example 2: Advanced explanation
advanced_prompt = prompt.format(
    role="technical expert",
    topic="neural networks",
    difficulty="advanced",
    style="technical",
    examples="detailed"
)
```

**Input (beginner example):**
- `role="friendly teacher"`
- `topic="Python"`
- `difficulty="beginner"`
- `style="simple"`
- `examples="2-3"`

**Output:**
```
You are a friendly teacher explaining Python to someone at a beginner level.

Key points to cover:
- What is Python?
- Why is it important?
- How does it work?

Use simple language and include 2-3 examples.
```

**What Happens:**
1. One template serves multiple use cases
2. Variables make it flexible
3. Same structure, different content

### Example 4: Dynamic Question Generator

**Scenario:** Generate practice questions for any subject and difficulty.

```python
from langchain.prompts import PromptTemplate

template = """Create {count} {difficulty} practice questions about {subject}.

Each question should:
- Test understanding of {subject}
- Be appropriate for {level} students
- Include a brief explanation

Format: Question, then Answer."""

prompt = PromptTemplate(
    template=template,
    input_variables=["count", "difficulty", "subject", "level"]
)

# Generate math questions
math_questions = prompt.format(
    count="5",
    difficulty="intermediate",
    subject="algebra",
    level="high school"
)
```

**Input:**
- `count="5"`
- `difficulty="intermediate"`
- `subject="algebra"`
- `level="high school"`

**Output:**
```
Create 5 intermediate practice questions about algebra.

Each question should:
- Test understanding of algebra
- Be appropriate for high school students
- Include a brief explanation

Format: Question, then Answer.
```

**What Happens:**
1. Template defines question generation structure
2. Variables customize the output
3. Can be reused for any subject

## 4. Summary / Key Takeaways

- **PromptTemplate** lets you create reusable prompts with variables instead of hard-coding strings.

- **Variables are marked with curly braces** `{variable_name}` and replaced using `.format()`.

- **Templates improve maintainability**—change the structure once, affects all uses.

- **They enable consistency**—all prompts using the same template follow the same format.

- **Templates make experimentation easier**—try different variable values without rewriting code.

- **Common use cases** include explanations at different levels, summaries with different tones, and dynamic question generation.

- **You must declare all variables** in `input_variables` that appear in your template.

- **Templates are the foundation** for more advanced LangChain features like chains and agents.

