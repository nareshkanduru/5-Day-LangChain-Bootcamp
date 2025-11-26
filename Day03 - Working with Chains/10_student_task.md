# Day 3 — Student Assignment

## Instructions

Welcome to Day 3! Today, you'll practice working with chains—the powerful way to connect multiple AI operations together. You'll design sequential workflows, plan parallel processing, and create conditional routing logic.

**Your goal:** Complete the tasks below to reinforce your understanding of chains. Some tasks involve designing workflows or writing pseudo-code—focus on understanding the concepts and flow rather than perfect implementation.

**Encouragement:** Chains are where LangChain gets really powerful. Don't worry if the concepts feel complex at first—start with simple designs and build up. Understanding the flow is more important than perfect code.

## Tasks

### Task 1: Design a Sequential Chain
**Topic:** Sequential Chains

Design a simple 2-step Sequential Chain on paper or in pseudo-code.

**What to do:**
1. Choose a task that requires 2 steps (e.g., generate outline → expand to article)
2. Describe what Step 1 does and what it outputs
3. Describe what Step 2 does and how it uses Step 1's output
4. Draw a simple diagram showing the flow:
   - Input → Step 1 → Step 2 → Output
5. Write pseudo-code or describe the chain structure

**Requirements:**
- Clear description of each step
- Explanation of how data flows from Step 1 to Step 2
- A simple diagram (ASCII art or text description)
- Pseudo-code or structured description

**Example format:**
```
Task: Generate a story
Step 1: Create story outline
  Input: Topic
  Output: Story outline
Step 2: Write full story
  Input: Story outline (from Step 1)
  Output: Complete story

Flow: Topic → Outline → Story
```

---

### Task 2: Describe a Parallel Chain Use Case
**Topic:** Parallel Chains

Describe one real-world scenario where parallel chains would be useful.

**What to do:**
1. Think of a situation where you need multiple outputs from the same input
2. Describe:
   - What the input is
   - What 2-3 different outputs you need
   - Why running them in parallel is better than sequential
3. List the chains you would create (e.g., "Summary Chain", "Keywords Chain")

**Requirements:**
- Clear scenario description
- At least 2-3 parallel chains
- Explanation of why parallel is better
- Realistic use case

**Example format:**
```
Scenario: Analyzing a research paper
Input: Research paper text
Parallel Chains:
  1. Summary Chain - Creates a summary
  2. Keywords Chain - Extracts key terms
  3. Citation Chain - Formats citations
Why Parallel: All three can run simultaneously, saving time
```

---

### Task 3: Write Conditional Routing Logic
**Topic:** Conditional Chains

Write pseudo-code or half-code for a conditional routing system based on input length or keyword.

**What to do:**
1. Choose a routing condition (length-based OR keyword-based)
2. Define 2 different chains (e.g., "Simple Chain" and "Complex Chain")
3. Write the conditional logic that routes input to the right chain
4. Show at least 2 example inputs and which chain they would route to

**Requirements:**
- Clear condition (length OR keyword)
- 2 different chains described
- Conditional routing logic (if-else structure)
- 2 example inputs with routing decisions

**Example format:**
```python
# Pseudo-code
def route_input(text):
    if len(text) < 100:
        return simple_chain.run(text)
    else:
        return complex_chain.run(text)

# Example 1: "What is Python?" → simple_chain (short)
# Example 2: "Very long article..." → complex_chain (long)
```

---

### Task 4: Annotate a Chain Diagram
**Topic:** All Chain Types (Optional but Recommended)

Given this chain diagram, annotate it to explain what's happening:

```
Input: "Document about AI"
    │
    ├──→ Chain A → Output A
    │
    └──→ Chain B → Output B
```

**What to do:**
1. Identify what type of chain this is (sequential, parallel, or conditional)
2. Describe what Chain A might do
3. Describe what Chain B might do
4. Explain how the outputs might be used together
5. Suggest a real-world use case

**Requirements:**
- Correct identification of chain type
- Description of each chain's purpose
- Explanation of output usage
- Realistic use case

---

### Task 5: Design a Multi-Step Workflow
**Topic:** Combining Chain Types

Design a workflow that uses at least 2 different types of chains (sequential, parallel, or conditional).

**What to do:**
1. Describe a real-world application (e.g., content creation tool, document processor)
2. Break it down into steps
3. Identify which steps should be:
   - Sequential (one after another)
   - Parallel (at the same time)
   - Conditional (routed based on conditions)
4. Draw a flow diagram showing your design
5. Explain why you chose each chain type for each step

**Requirements:**
- Clear application description
- At least 2 different chain types used
- Flow diagram (ASCII or text)
- Explanation of chain type choices

**Example structure:**
```
Application: Blog Post Generator
1. Sequential: Topic → Outline → Article
2. Parallel: From article, generate (Summary, Tags, Title) simultaneously
3. Conditional: If article is long → add table of contents, else skip

Flow:
Topic → Outline → Article ──→ [Summary, Tags, Title] (parallel)
                              │
                              └──→ If long → TOC
```

---

### Task 6: Compare Chain Types
**Topic:** Understanding Chain Types

Write a short comparison (3-4 sentences) explaining when you would use:
- Sequential chains
- Parallel chains
- Conditional chains

**What to do:**
- Think about the characteristics of each type
- Consider use cases and requirements
- Write a clear, concise comparison

## Expected Output (Description Only)

### Task 1 Expected Output
- A clear description of a 2-step sequential chain
- Explanation of what each step does
- Description of data flow (Step 1 output → Step 2 input)
- A simple diagram showing the flow
- Pseudo-code or structured description

### Task 2 Expected Output
- A realistic scenario description
- List of 2-3 parallel chains with their purposes
- Clear explanation of why parallel execution is beneficial
- Should demonstrate understanding of when parallel chains are appropriate

### Task 3 Expected Output
- Conditional routing logic (if-else structure)
- 2 different chains described
- At least 2 example inputs showing routing decisions
- Code should be syntactically reasonable (pseudo-code is fine)
- Clear condition (length-based OR keyword-based)

### Task 4 Expected Output
- Correct identification of chain type (should be parallel based on the diagram)
- Description of Chain A's purpose
- Description of Chain B's purpose
- Explanation of how outputs work together
- A realistic use case

### Task 5 Expected Output
- A clear application description
- Breakdown into steps with chain type assignments
- Flow diagram showing the workflow
- Explanation of why each chain type was chosen
- Should use at least 2 different chain types

### Task 6 Expected Output
- 3-4 sentence comparison that clearly distinguishes:
  - When to use sequential chains (step-by-step, dependent steps)
  - When to use parallel chains (independent, multiple outputs)
  - When to use conditional chains (routing, different input types)
- Should demonstrate understanding of each chain type's strengths

---

## Tips for Success

- **Start simple:** Begin with basic 2-step sequential chains before designing complex workflows
- **Think about data flow:** Always consider what goes into each step and what comes out
- **Consider dependencies:** Sequential when steps depend on each other, parallel when they're independent
- **Use diagrams:** Visualizing the flow helps understand chain relationships
- **Be creative:** There are many ways to solve problems with chains—experiment with different designs
- **Refer to notes:** Look back at the examples in the notes for inspiration
- **Focus on concepts:** Understanding when to use each chain type is more important than perfect code

Good luck! 🚀

