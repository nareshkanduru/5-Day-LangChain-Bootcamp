# Day 2 — Mini Project

## Project Overview

**Project Name:** Mini Tutor Chatbot using PromptTemplate + Messages

**What it does:**
You'll build a simple CLI (command-line interface) chatbot that acts as a tutor. The chatbot will use prompt templates to structure questions and work with message lists to maintain conversation context. Users can specify a topic and difficulty level, and the chatbot will provide personalized explanations.

**Why it's useful:**
This project combines everything from Day 2: prompt templates for flexible, reusable prompts, and message-based conversations for context-aware interactions. In real-world applications, tutors, customer support bots, and educational assistants all use these patterns. You're building a foundation that scales to more complex applications.

**Real-world context:**
Educational platforms use similar systems to provide personalized learning experiences. The combination of templates (for consistent formatting) and messages (for context) is the standard approach for conversational AI in education.

## Project Requirements

Your chatbot must:

1. **Use PromptTemplate** - Create at least one template for structuring questions/explanations
2. **Define a system prompt** - Set the chatbot's role as a helpful tutor (stored as a SystemMessage)
3. **Accept user input** - Get topic and difficulty level from the user (via console input)
4. **Build prompts dynamically** - Use your template to create prompts based on user input
5. **Work with message lists** - Maintain a conversation using SystemMessage, HumanMessage, and AIMessage
6. **Send to chat model** - Use a ChatOpenAI (or similar) model to generate responses
7. **Display responses** - Print the AI's responses in a readable format
8. **Support multiple turns** - Allow users to ask follow-up questions in the same session
9. **Handle basic errors** - Show friendly messages for API errors or missing inputs
10. **Include comments** - Document your code explaining the template and message flow

## Step-by-Step Instructions

### Step 1: Set Up Your Environment

1. **Create a new Python file** named `tutor_chatbot.py`

2. **Install dependencies** (if not already installed):
   ```bash
   pip install langchain openai python-dotenv
   ```

3. **Set up API keys** in a `.env` file:
   ```
   OPENAI_API_KEY=your_key_here
   ```

### Step 2: Create the Prompt Template

1. **Design your template**:
   - Think about what variables you need (topic, difficulty, maybe language/style)
   - Create a template string that structures a good tutor question

2. **Implement the template**:
   - Import `PromptTemplate` from LangChain
   - Create a template with your chosen variables
   - Example structure: "Explain {topic} at a {difficulty} level..."

3. **Test the template** (optional):
   - Try formatting it with sample values
   - Print the result to verify it looks good

### Step 3: Set Up the Chat Model and System Message

1. **Initialize the chat model**:
   - Import `ChatOpenAI` (or your preferred chat model)
   - Create an instance with appropriate settings (temperature, model name)

2. **Create the system message**:
   - Define a system prompt that sets the tutor role
   - Example: "You are a helpful Python tutor who explains concepts clearly..."
   - Convert it to a `SystemMessage` object

3. **Initialize the message list**:
   - Start with just the system message
   - This list will grow as the conversation progresses

### Step 4: Build the Main Chat Loop

1. **Create the loop structure**:
   - Use a `while True` loop for continuous conversation
   - Add a way to exit (e.g., user types "quit")

2. **Get user input**:
   - For the first turn: Ask for topic and difficulty
   - For subsequent turns: Just ask for the question/input
   - Handle empty input gracefully

3. **Build the prompt using template**:
   - For the first turn: Use your template with user's topic/difficulty
   - Format the template to create the actual prompt string
   - Convert to a `HumanMessage`

4. **Add to message list**:
   - Append the human message to your messages list

5. **Get AI response**:
   - Call `chat.invoke(messages)` with your message list
   - Store the response

6. **Add AI response to history**:
   - Append the AI's response as an `AIMessage` to maintain context

7. **Display the response**:
   - Print the AI's response in a user-friendly format

### Step 5: Handle Multiple Conversation Turns

1. **Modify the loop**:
   - After the first turn, don't ask for topic/difficulty again
   - Just get the user's question/input
   - The topic/difficulty from the first turn should be remembered via context

2. **Maintain context**:
   - Each turn should add to the message list
   - Previous messages provide context for follow-up questions

3. **Test the flow**:
   - First turn: Set topic and difficulty
   - Second turn: Ask a follow-up question
   - Verify the AI remembers the context

### Step 6: Add Error Handling

1. **Handle API errors**:
   - Wrap the `chat.invoke()` call in a try-except block
   - Show user-friendly error messages

2. **Handle missing inputs**:
   - Check if user provided topic/difficulty
   - Prompt again if missing

3. **Handle quit command**:
   - Check if user input is "quit", "exit", or "bye"
   - Break the loop and say goodbye

### Step 7: Polish and Test

1. **Add formatting**:
   - Add separators between turns
   - Format output nicely (maybe add "Tutor:" label)
   - Add a welcome message

2. **Test different scenarios**:
   - Test with different topics
   - Test with different difficulty levels
   - Test follow-up questions
   - Test the quit command
   - Test error cases (empty input, etc.)

3. **Add comments**:
   - Document what each section does
   - Explain the template usage
   - Explain the message list flow

## Example Interaction / Output

Here's what a successful interaction might look like:

```
=== Mini Tutor Chatbot ===

Welcome! I'm your tutor chatbot. Let's get started!

What topic would you like to learn about? Python
What difficulty level? (beginner/intermediate/advanced) beginner

[Building your personalized learning experience...]

Tutor: Great! I'll explain Python at a beginner level. Python is a 
high-level programming language known for its simplicity and readability...

---

Ask me anything about Python, or type 'quit' to exit.
You: What can I build with Python?

Tutor: With Python, you can build many things! As a beginner, you might 
start with simple programs like calculators, games, or web scrapers...

---

You: Can you give me an example?

Tutor: Absolutely! Here's a simple example: a program that greets the user...

---

You: quit
Thanks for learning with me! Goodbye!
```

**Or with an error:**

```
What topic would you like to learn about? 
Please provide a topic.

What topic would you like to learn about? Machine Learning
What difficulty level? (beginner/intermediate/advanced) expert

Error: Could not connect to the AI model. Please check your API key.
```

**Key points about the output:**
- Clear prompts for user input
- Personalized responses based on topic and difficulty
- Context is maintained across turns (AI remembers the topic)
- Friendly, tutor-like tone
- Graceful error handling
- Easy exit option

## Bonus Challenges (Optional)

Once you have the basic chatbot working, try these extensions:

1. **Add topic validation** - Check if the topic is valid or suggest alternatives
2. **Support multiple topics** - Let users switch topics mid-conversation
3. **Add a help command** - Type "help" to see available commands
4. **Save conversation** - Write the Q&A to a file for later review
5. **Add conversation summary** - After quitting, show a summary of what was discussed
6. **Support different languages** - Add a language variable to the template
7. **Add example requests** - Let users ask for code examples, and format them nicely
8. **Rate difficulty** - After explanation, ask if it was too easy/hard and adjust

## Tips & Hints

- **Start with the template:** Get your PromptTemplate working first, then add the chat model
- **Test incrementally:** Build the message list step by step, print it to see what's happening
- **Keep it simple initially:** Get a single-turn conversation working before adding multiple turns
- **Print intermediate values:** Use `print()` to see your message list, formatted prompts, etc. (remove later)
- **Message order matters:** Make sure system message is first, then human/AI pairs
- **Template variables:** Make sure all variables in your template are provided when formatting
- **Error messages are your friend:** Read LangChain error messages carefully—they usually tell you what's wrong
- **Temperature setting:** Use `temperature=0.7` for balanced, helpful tutor responses
- **First turn is special:** You might need different logic for the first turn (getting topic/difficulty) vs. subsequent turns
- **Don't overthink it:** Focus on getting the core flow working (template → messages → model → response)

## What You'll Learn

By completing this project, you'll understand:
- How to create and use PromptTemplates for dynamic prompts
- How to structure conversations using message lists
- How to build messages dynamically based on user input
- How to maintain conversation context across multiple turns
- How to combine templates and messages in a real application
- The foundation for building more complex conversational AI applications

Good luck building your tutor chatbot! 🎓

