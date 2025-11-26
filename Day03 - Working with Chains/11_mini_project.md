# Day 3 — Mini Project

## Project Overview

**Project Name:** Content Helper — Outline, Draft, and Summary with Chains

**What it does:**
You'll build a content creation tool that uses sequential chains to generate blog content. Given a topic, it will first create an outline, then expand that outline into a full blog draft. As a bonus, you can add parallel chains to generate tags or a title simultaneously.

**Why it's useful:**
This project demonstrates real-world chain usage: breaking complex tasks (content creation) into manageable steps (outline → draft). Content creators, marketers, and writers use similar tools to speed up their workflow. You're building a practical application that shows how chains make complex AI workflows manageable.

**Real-world context:**
Content management systems, blog platforms, and writing assistants use chain-based workflows to help users create content faster. Understanding how to structure these workflows is essential for building production GenAI applications.

## Project Requirements

Your content helper must:

1. **Use Sequential Chains** - Create a 2-step sequential chain:
   - Step 1: Generate an outline from a topic
   - Step 2: Expand the outline into a blog draft

2. **Accept user input** - Get a topic from the user via console input

3. **Define prompts for each step** - Create clear, focused prompts for:
   - Outline generation
   - Draft expansion

4. **Connect the chains** - Ensure Step 1's output (outline) becomes Step 2's input

5. **Display intermediate results** - Show the outline before generating the draft (so users can see progress)

6. **Display final output** - Show the complete blog draft

7. **Handle errors gracefully** - Show friendly messages for API errors or missing inputs

8. **Include comments** - Document your chain structure and data flow

9. **Bonus (Optional):** Add parallel chains to generate tags or title from the final draft

10. **Bonus (Optional):** Add conditional logic (e.g., different processing for short vs. long topics)

## Step-by-Step Instructions

### Step 1: Set Up Your Environment

1. **Create a new Python file** named `content_helper.py`

2. **Install dependencies** (if not already installed):
   ```bash
   pip install langchain openai python-dotenv
   ```

3. **Set up API keys** in a `.env` file

### Step 2: Design Your Chain Structure

1. **Plan your sequential chain:**
   - Step 1: Topic → Outline
   - Step 2: Outline → Blog Draft

2. **Think about the prompts:**
   - What should the outline include? (sections, key points)
   - How should the draft be structured? (introduction, body, conclusion)

3. **Consider the data flow:**
   - Step 1 takes: topic (string)
   - Step 1 outputs: outline (string)
   - Step 2 takes: outline (from Step 1)
   - Step 2 outputs: blog draft (string)

### Step 3: Create the Outline Generation Chain

1. **Design the prompt template:**
   - Create a template that asks for an outline based on a topic
   - Include structure requirements (sections, subsections)
   - Example: "Create a detailed outline for a blog post about {topic}..."

2. **Implement the chain:**
   - Import necessary LangChain components
   - Create a `PromptTemplate` for outline generation
   - Create an `LLMChain` (or similar) that uses this prompt
   - Test it with a sample topic

3. **Verify the output:**
   - Make sure the outline is structured and usable
   - It should be detailed enough for Step 2 to expand

### Step 4: Create the Draft Expansion Chain

1. **Design the prompt template:**
   - Create a template that expands an outline into a full draft
   - Include style and length requirements
   - Example: "Write a full blog post based on this outline: {outline}..."

2. **Implement the chain:**
   - Create a `PromptTemplate` for draft expansion
   - Create an `LLMChain` that uses this prompt
   - Note: This chain will receive the outline from Step 1

3. **Test the connection:**
   - Manually pass an outline to this chain
   - Verify it generates a good draft

### Step 5: Connect the Chains Sequentially

1. **Implement the sequential flow:**
   - Get user input (topic)
   - Run Step 1 (outline generation) with the topic
   - Store the outline
   - Run Step 2 (draft expansion) with the outline
   - Store the draft

2. **Display intermediate results:**
   - Show the outline after Step 1
   - Then show the draft after Step 2

3. **Test the full flow:**
   - Run with a sample topic
   - Verify data flows correctly from Step 1 to Step 2

### Step 6: Add User Interaction

1. **Create the main function:**
   - Prompt user for a topic
   - Validate input (not empty)
   - Run the sequential chain
   - Display results

2. **Format the output:**
   - Add separators and labels
   - Make it readable (maybe use sections for outline vs. draft)

3. **Add a loop (optional):**
   - Allow users to generate multiple pieces of content
   - Add a quit command

### Step 7: Add Error Handling

1. **Handle API errors:**
   - Wrap chain calls in try-except blocks
   - Show user-friendly error messages

2. **Handle missing input:**
   - Check if topic is provided
   - Prompt again if empty

3. **Handle chain failures:**
   - If Step 1 fails, don't run Step 2
   - Show appropriate error messages

### Step 8: Polish and Test

1. **Add comments:**
   - Document the chain structure
   - Explain data flow
   - Note any design decisions

2. **Test different scenarios:**
   - Test with different topics
   - Test with empty input
   - Test error cases

3. **Refine prompts:**
   - Adjust prompts if outputs aren't good
   - Experiment with different instructions

### Step 9: Bonus - Add Parallel Chains (Optional)

1. **Design parallel chains:**
   - After generating the draft, create parallel chains for:
     - Tag generation
     - Title generation
     - (Optional) Summary generation

2. **Implement parallel execution:**
   - Run all chains with the draft as input
   - Collect all outputs
   - Display them together

3. **Combine results:**
   - Show draft, tags, and title in a formatted output

## Example Interaction / Output

Here's what a successful run might look like:

```
=== Content Helper - Blog Post Generator ===

Enter a topic for your blog post: Python for Beginners

[Generating outline...]

--- Outline ---
I. Introduction to Python
   A. What is Python?
   B. Why learn Python?
   C. Who should learn Python?
II. Getting Started
   A. Installation
   B. Your First Program
   C. Basic Syntax
III. Core Concepts
   A. Variables and Data Types
   B. Control Structures
   C. Functions
IV. Next Steps
   A. Learning Resources
   B. Practice Projects

[Expanding outline into full draft...]

--- Blog Draft ---
Python for Beginners: Your Complete Guide

Introduction to Python
Python is a high-level programming language known for its simplicity...
[Full blog post text continues...]

---

Generation complete! Your blog post is ready.
```

**Or with parallel chains (bonus):**

```
--- Blog Draft ---
[Full draft text...]

--- Generated Tags ---
Python, Programming, Beginners, Tutorial, Coding

--- Suggested Title ---
"Python for Beginners: A Complete Guide to Getting Started"
```

**Key points about the output:**
- Clear progression: topic → outline → draft
- Intermediate results shown (outline)
- Final output is a complete blog draft
- Well-formatted and readable
- Shows the sequential flow working

## Bonus Challenges (Optional)

Once you have the basic sequential chain working, try these extensions:

1. **Add parallel chains** - Generate tags, title, and summary from the draft simultaneously
2. **Add conditional logic** - Different outline styles for technical vs. general topics
3. **Save to file** - Write the outline and draft to separate files
4. **Add editing step** - A third sequential step that refines/edits the draft
5. **Support different content types** - Add options for articles, tutorials, guides
6. **Add word count control** - Let users specify desired length
7. **Generate multiple drafts** - Create 2-3 variations and let user choose
8. **Add a review step** - Chain that reviews the draft for clarity and suggests improvements

## Tips & Hints

- **Start with Step 1:** Get the outline generation working perfectly before moving to Step 2
- **Test each chain independently:** Make sure each chain works on its own before connecting them
- **Print intermediate values:** Use `print()` to see the outline before passing it to Step 2
- **Keep prompts focused:** Each chain should have one clear job
- **Data flow is key:** Make sure Step 1's output format matches what Step 2 expects
- **Temperature settings:** Use `temperature=0.7` for creative but focused content
- **Outline quality matters:** A good outline leads to a good draft—spend time refining the outline prompt
- **Don't overcomplicate:** Start with a simple 2-step chain, then add complexity
- **Read chain outputs:** Check that the outline is actually usable for expansion
- **Error handling:** If Step 1 fails, there's no point running Step 2—handle errors appropriately

## What You'll Learn

By completing this project, you'll understand:
- How to design and implement sequential chains
- How data flows from one chain step to the next
- How to structure prompts for multi-step workflows
- How to display intermediate results in a user-friendly way
- How to handle errors in chain-based applications
- The foundation for building more complex chain workflows
- How to combine sequential and parallel chains (if you do the bonus)

Good luck building your content helper! ✍️

