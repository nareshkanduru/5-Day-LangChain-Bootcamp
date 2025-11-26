# Day 4 — Mini Project

## Project Overview

**Project Name:** Personalized Study Buddy Chatbot with Memory

**What it does:**
You'll build a chatbot that acts as a personalized study buddy. On the first interaction, it will ask for the user's name and learning goal. In future turns, it will use that information to provide personalized responses, addressing the user by name and tailoring explanations to their specific learning goal.

**Why it's useful:**
This project demonstrates practical memory usage: capturing user information, storing it, and using it to personalize responses. Real-world applications like learning platforms, personal assistants, and customer support bots all use this pattern. You're building a foundation for context-aware, personalized AI applications.

**Real-world context:**
Educational technology platforms use memory to create personalized learning experiences. Tutors, study apps, and learning management systems all track user progress and preferences to provide tailored guidance.

## Project Requirements

Your study buddy chatbot must:

1. **Capture user information** - On first interaction, ask for:
   - User's name
   - Learning goal (e.g., "interview prep", "college exam", "personal project")

2. **Store information in memory** - Save the name and goal so they're available in future turns

3. **Use memory in responses** - In future interactions:
   - Address the user by name
   - Reference their learning goal when relevant
   - Tailor explanations to their goal

4. **Maintain conversation context** - Remember what topics were discussed in previous turns

5. **Support multiple turns** - Allow users to have extended conversations with context

6. **Display personalized responses** - Show that the chatbot remembers and uses the information

7. **Handle first vs. subsequent turns** - Different behavior for initial setup vs. ongoing conversation

8. **Include error handling** - Handle missing inputs, API errors, etc.

9. **Include comments** - Document how memory is used and when information is captured/used

10. **Show example dialogues** - Demonstrate the personalized interaction

## Step-by-Step Instructions

### Step 1: Set Up Your Environment

1. **Create a new Python file** named `study_buddy.py`

2. **Install dependencies** (if not already installed):
   ```bash
   pip install langchain openai python-dotenv
   ```

3. **Set up API keys** in a `.env` file

### Step 2: Initialize Memory and Chat Model

1. **Import necessary components:**
   - `ChatOpenAI` for the chat model
   - `ConversationBufferMemory` for memory
   - Message types (`SystemMessage`, `HumanMessage`, `AIMessage`)

2. **Initialize the chat model:**
   - Create a `ChatOpenAI` instance
   - Set appropriate temperature (e.g., 0.7 for friendly, helpful responses)

3. **Initialize memory:**
   - Create a `ConversationBufferMemory` instance
   - Set `return_messages=True` to work with message objects

### Step 3: Design the First Interaction

1. **Plan the initial conversation:**
   - Welcome message
   - Ask for user's name
   - Ask for learning goal
   - Confirm and set up the relationship

2. **Create a system message:**
   - Set the chatbot's role as a personalized tutor
   - Include instructions to remember and use user information

3. **Implement the first turn:**
   - Display welcome message
   - Get user's name
   - Get learning goal
   - Build initial messages with this information
   - Get AI response
   - Save to memory

### Step 4: Implement Memory Storage

1. **Capture user information:**
   - Store name and goal (you can do this explicitly or let memory handle it)
   - Save the initial exchange to memory

2. **Structure the information:**
   - You can include name and goal in the system message or first user message
   - Example: "My name is {name} and I want to {goal}"

3. **Save to memory:**
   - Use `memory.save_context()` to store the exchange
   - Ensure the information is available for future turns

### Step 5: Build Ongoing Conversation Loop

1. **Create the main loop:**
   - Continue conversation after initial setup
   - Load memory before each turn
   - Add current user input
   - Get AI response
   - Save to memory

2. **Ensure memory is used:**
   - Past messages (including name and goal) should be included
   - AI should see full context

3. **Test memory:**
   - Ask the chatbot to use your name
   - Ask it to reference your learning goal
   - Verify it remembers from the first turn

### Step 6: Personalize Responses

1. **Verify personalization:**
   - Responses should include the user's name
   - Responses should reference the learning goal when relevant
   - Responses should build on previous conversation

2. **Test different scenarios:**
   - Ask for explanations (should be tailored to goal)
   - Ask for next steps (should consider goal)
   - Ask follow-up questions (should maintain context)

### Step 7: Add Error Handling

1. **Handle missing information:**
   - Check if name/goal were provided
   - Prompt again if missing

2. **Handle API errors:**
   - Wrap AI calls in try-except blocks
   - Show user-friendly error messages

3. **Handle quit command:**
   - Allow users to exit gracefully
   - Maybe show a summary of what was discussed

### Step 8: Polish and Test

1. **Add formatting:**
   - Clear separators between turns
   - Friendly prompts
   - Well-formatted output

2. **Test the full flow:**
   - First interaction: Name and goal capture
   - Second turn: Verify name is used
   - Third turn: Verify goal is referenced
   - Fourth turn: Test context maintenance

3. **Add comments:**
   - Document memory usage
   - Explain when information is captured
   - Note how memory enables personalization

## Example Interaction / Output

Here's what a successful interaction might look like:

```
=== Personalized Study Buddy ===

Welcome! I'm your study buddy. Let's get to know each other!

What's your name? Alex

Nice to meet you, Alex! What's your learning goal? 
(Examples: interview prep, college exam, personal project)
> interview prep

Great! So you're Alex, and you're preparing for interviews. 
Let's get started! What would you like to learn about today?

You: I want to learn about data structures

Study Buddy: Perfect, Alex! For interview prep, understanding data 
structures is crucial. Let's start with arrays and linked lists, 
which are commonly asked about in technical interviews...

---

You: Can you give me an example?

Study Buddy: Absolutely, Alex! Here's a practical example that 
interviewers often ask about: [example tailored for interview prep]...

---

You: What should I focus on next?

Study Buddy: Since you're preparing for interviews, Alex, I'd 
recommend focusing on hash tables and trees next, as these come 
up frequently in coding interviews...

---

You: quit

Thanks for studying with me today, Alex! Good luck with your 
interview prep!
```

**Key points about the output:**
- First interaction captures name and goal
- Subsequent responses use the name
- Responses reference the learning goal
- Context is maintained across turns
- Personalized, friendly tone throughout

## Bonus Challenges (Optional)

Once you have the basic chatbot working, try these extensions:

1. **Track topics covered** - Maintain a list of topics discussed and avoid repetition
2. **Add difficulty adjustment** - Ask about experience level and adjust explanations
3. **Save conversation summary** - When user quits, generate a summary of what was learned
4. **Add progress tracking** - Track how many topics covered, time spent, etc.
5. **Support multiple goals** - Let users have multiple learning goals
6. **Add memory management** - Limit conversation length or summarize old messages
7. **Personalized study plan** - Generate a study plan based on goal and progress
8. **Add reminders** - Remember what user struggled with and revisit later

## Tips & Hints

- **Start with first interaction:** Get the name/goal capture working before adding the loop
- **Test memory step by step:** Verify memory is saving and loading correctly
- **Print memory contents:** Use `print(memory.load_memory_variables({}))` to debug
- **System message matters:** Include instructions about using name and goal in the system message
- **First turn is special:** You might need different logic for setup vs. ongoing conversation
- **Memory accumulates:** Each turn adds to memory, so context builds naturally
- **Personalization is key:** Make sure responses actually use the stored information
- **Test with different goals:** Try "interview prep" vs. "college exam" to see personalization
- **Keep it simple initially:** Get basic memory working, then add features
- **Read the memory docs:** LangChain memory has helpful methods—explore them

## What You'll Learn

By completing this project, you'll understand:
- How to capture and store user information in memory
- How to use memory to personalize responses
- How to structure conversations that build context over time
- How memory enables natural, context-aware interactions
- The foundation for building personalized AI applications
- Practical patterns for memory management in chatbots
- How to test and verify memory functionality

Good luck building your personalized study buddy! 📚

