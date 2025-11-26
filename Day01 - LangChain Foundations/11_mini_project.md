# Day 1 — Mini Project

## Project Overview

**Project Name:** Hello LangChain — Simple Question Answering Script

**What it does:**
You'll build a tiny console Python script that takes a user's question, sends it to an AI model through LangChain, and prints the answer. It's the "Hello World" of LangChain applications!

**Why it's useful:**
This project teaches you the absolute basics: installing LangChain, setting up a model, and making your first AI call. Every LangChain app starts with this foundation. Once you can do this, you're ready to add prompts, memory, chains, and more.

**Real-world context:**
Many production applications start with this simple pattern—a user asks something, the system queries an AI, and returns the answer. Customer support bots, FAQ systems, and Q&A tools all build on this foundation.

## Project Requirements

Your script must:

1. **Install LangChain** - Set up the LangChain library in your Python environment
2. **Initialize a model** - Create an instance of an LLM or Chat Model (you can use OpenAI, or a local model if preferred)
3. **Take user input** - Prompt the user to enter a question via the console
4. **Call the model** - Send the question to the model using LangChain's `.invoke()` method
5. **Display the answer** - Print the model's response to the console
6. **Handle basic errors** - Show a friendly message if something goes wrong (API key missing, network error, etc.)
7. **Be runnable** - The script should execute from the command line with `python script_name.py`
8. **Include comments** - Add comments explaining what each section does

## Step-by-Step Instructions

### Step 1: Set Up Your Environment

1. **Create a new Python file** named `hello_langchain.py` (or any name you prefer)

2. **Set up a virtual environment** (recommended):
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install LangChain**:
   ```bash
   pip install langchain
   ```

4. **Install a model provider** (choose one):
   - For OpenAI: `pip install openai`
   - For local models: `pip install langchain-community` (and set up Ollama or similar)

### Step 2: Configure API Keys (if using cloud models)

1. **Get an API key** from your chosen provider (e.g., OpenAI)

2. **Set up environment variables**:
   - Create a `.env` file in your project directory
   - Add: `OPENAI_API_KEY=your_key_here`
   - Install python-dotenv: `pip install python-dotenv`

3. **Load the key in your script** (we'll show the pattern, not full code)

### Step 3: Write the Basic Structure

1. **Import necessary modules**:
   - Import LangChain model classes
   - Import any utilities you need (like `os` for environment variables)

2. **Initialize the model**:
   - Create a model instance
   - Configure it (temperature, model name, etc.)

3. **Create a main function** or script flow:
   - Get user input
   - Call the model
   - Print the result

### Step 4: Implement User Interaction

1. **Prompt for input**:
   - Use `input()` to get the user's question
   - Add a friendly prompt like "Ask me anything: "

2. **Call the model**:
   - Use `.invoke()` method with the user's question
   - Store the response

3. **Display the result**:
   - Print the response in a readable format
   - Maybe add some formatting (separators, labels)

### Step 5: Add Error Handling

1. **Handle missing API keys**:
   - Check if the key exists
   - Show a helpful error message if missing

2. **Handle API errors**:
   - Wrap the model call in a try-except block
   - Show user-friendly error messages

3. **Handle empty input**:
   - Check if the user entered something
   - Prompt again if empty

### Step 6: Test Your Script

1. **Run the script**:
   ```bash
   python hello_langchain.py
   ```

2. **Test with different questions**:
   - Simple question: "What is Python?"
   - Follow-up: Try another question
   - Edge case: Empty input

3. **Verify the output**:
   - Does it print the question back?
   - Does it show the AI's response?
   - Are errors handled gracefully?

### Step 7: Add Comments and Polish

1. **Add comments** explaining:
   - What each import does
   - Why you chose certain parameters
   - What each section accomplishes

2. **Format your code**:
   - Use consistent indentation
   - Add blank lines for readability
   - Follow Python style guidelines (PEP 8)

## Example Interaction / Output

Here's what a successful run might look like:

```
$ python hello_langchain.py

=== Hello LangChain - Simple Q&A ===
Ask me anything: What is machine learning?

[Thinking...]

Answer:
Machine learning is a subset of artificial intelligence that enables 
computers to learn and make decisions from data without being explicitly 
programmed for every task. It involves training algorithms on datasets 
to recognize patterns and make predictions or classifications.

---

Ask another question? (y/n): n
Goodbye!
```

**Or with an error:**

```
$ python hello_langchain.py

=== Hello LangChain - Simple Q&A ===
Error: OpenAI API key not found. Please set OPENAI_API_KEY in your .env file.
```

**Key points about the output:**
- Clear prompts for the user
- Formatted responses that are easy to read
- Helpful error messages
- Professional, friendly tone

## Bonus Challenges (Optional)

Once you have the basic script working, try these extensions:

1. **Add a loop** - Let users ask multiple questions without restarting the script
2. **Add a quit command** - Allow users to type "quit" or "exit" to end the program
3. **Format responses better** - Add separators, timestamps, or colored output
4. **Try both model types** - Create versions using both an LLM and a Chat Model, and compare the outputs
5. **Add a welcome message** - Display instructions or a brief description when the script starts
6. **Save questions and answers** - Write the Q&A pairs to a text file for later review

## Tips & Hints

- **Start small:** Get the basic model call working first, then add features
- **Test each part separately:** Initialize the model and print a test response before adding user input
- **Print intermediate outputs:** Use `print()` statements to see what's happening at each step (you can remove them later)
- **Read error messages carefully:** LangChain error messages are usually helpful—they'll tell you what's missing
- **Use the documentation:** LangChain's docs are beginner-friendly—look up the model classes if you're stuck
- **Don't worry about perfection:** This is a learning project. Focus on getting it working, then refine
- **API keys:** Keep your keys secret! Never commit `.env` files to version control
- **Model choice:** If you don't have an OpenAI API key, consider using a local model (Ollama) or a free tier provider
- **Temperature setting:** Start with `temperature=0.7` for balanced responses, adjust if needed

## What You'll Learn

By completing this project, you'll understand:
- How to set up LangChain in a Python project
- How to initialize and configure AI models
- How to make your first AI API call
- Basic error handling in LangChain applications
- The foundation that all other LangChain features build upon

Good luck building your first LangChain application! 🎉

