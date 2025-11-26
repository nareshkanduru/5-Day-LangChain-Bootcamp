# LangChain for GenAI — 5-Day Beginner Roadmap

A fast, structured **LangChain foundation** designed for beginners in GenAI development and developers who know Python but are new to LangChain.

This repository focuses on **practical building blocks** for building GenAI applications:
- Models
- Prompts
- Chains
- Memory
- Tools
- Agents

---

## How to Use This Repository

This repository is organized into **5 days of learning**, each building on the previous day's concepts.

### Learning Path

**Go day by day** (Day01 → Day05):

1. **Start with topic-wise notes** - In each `DayXX` folder, begin with the `NN_notes_*.md` files
   - Read them in order (01, 02, 03...)
   - Each file covers one specific topic
   - Examples and explanations are beginner-friendly

2. **Complete student tasks** - After reading the notes, work through `10_student_task.md`
   - Practice what you learned
   - Reinforce concepts
   - Some tasks involve code, others are conceptual

3. **Build the mini project** - Finish each day with `11_mini_project.md`
   - Hands-on application of that day's topics
   - Real-world project ideas
   - Step-by-step guidance

### Recommended Approach

- **One day at a time** - Don't rush. Take time to understand each concept.
- **Run code examples** - If you have LangChain set up, try running the code snippets.
- **Experiment** - Modify examples, try your own variations.
- **Use a virtual environment** - Keep your Python environment clean.
- **Take notes** - Write down questions and insights as you learn.

### Suggested Environment

- **Python 3.10+** - Required for LangChain
- **Jupyter Notebook or VS Code** - For running and experimenting with code
- **Virtual environment** - Isolate dependencies
- **`.env` file** - Store API keys securely (never commit this file!)

---

## Technical Requirements

### Required

- **Python 3.10 or higher**
  - Check your version: `python --version`
  - Download from [python.org](https://www.python.org/) if needed

- **LangChain library**
  - Install via: `pip install langchain`
  - Or with specific providers: `pip install langchain openai`

- **LLM Provider API Key**
  - **OpenAI** (recommended for beginners):
    - Sign up at [platform.openai.com](https://platform.openai.com/)
    - Get an API key
    - Set in `.env` file: `OPENAI_API_KEY=your_key_here`
  - **Alternative providers:** Anthropic, local models (Ollama), etc.

### Optional but Recommended

- **Jupyter Notebook** - For interactive learning
  - Install: `pip install jupyter`
  - Launch: `jupyter notebook`

- **VS Code** - Popular code editor with great Python support
  - Download from [code.visualstudio.com](https://code.visualstudio.com/)

- **python-dotenv** - For managing environment variables
  - Install: `pip install python-dotenv`
  - Use: Create a `.env` file in your project root

- **Git** - For version control (if you want to track your progress)
  - Download from [git-scm.com](https://git-scm.com/)

### Setup Instructions

1. **Create a virtual environment:**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

2. **Install LangChain:**
   ```bash
   pip install langchain openai python-dotenv
   ```

3. **Create a `.env` file:**
   ```
   OPENAI_API_KEY=your_actual_api_key_here
   ```

4. **Load environment variables in your code:**
   ```python
   from dotenv import load_dotenv
   load_dotenv()
   ```

---

## Roadmap Overview

| Day | Folder Name                             | Focus Area                                | Key Topics                                           |
| --- | --------------------------------------- | ----------------------------------------- | ---------------------------------------------------- |
| 1   | Day01 - LangChain Foundations           | What LangChain is, components, models     | Introduction, Components, Models (LLMs vs Chat)     |
| 2   | Day02 - Prompting & Chat with LangChain | Prompt templates, chat messages, dynamics | Prompt Templates, Messages, Dynamic Message Lists   |
| 3   | Day03 - Working with Chains             | Sequential, parallel, conditional chains  | Sequential Chains, Parallel Chains, Conditional     |
| 4   | Day04 - Memory & Conversation Flow      | Memory concepts and chatbot integration   | Memory Basics, Memory in Chatbots                    |
| 5   | Day05 - Tools & Agents with LangChain   | Tools, agents, simple agentic workflows   | Tools, Agents, Agentic Workflows                     |

### Day-by-Day Breakdown

**Day 1: LangChain Foundations**
- Learn what LangChain is and why it exists
- Understand the six core components
- Work with models (LLMs and Chat Models)
- **Project:** Simple Q&A script

**Day 2: Prompting & Chat**
- Create reusable prompt templates
- Build chatbots with message lists
- Manage dynamic conversations
- **Project:** Mini tutor chatbot

**Day 3: Working with Chains**
- Connect multiple steps with sequential chains
- Run operations in parallel
- Route inputs conditionally
- **Project:** Content helper with chains

**Day 4: Memory & Conversation Flow**
- Understand memory concepts
- Integrate memory into chatbots
- Maintain conversation context
- **Project:** Personalized study buddy

**Day 5: Tools & Agents**
- Extend AI with tools
- Build autonomous agents
- Create agentic workflows
- **Project:** Simple research agent

---

## Repository Structure

```
langchain-for-genai-roadmap/
│
├── Day01 - LangChain Foundations/
│   ├── 01_notes_introduction-to-langchain.md
│   ├── 02_notes_langchain-components.md
│   ├── 03_notes_langchain-models.md
│   ├── 10_student_task.md
│   └── 11_mini_project.md
│
├── Day02 - Prompting & Chat with LangChain/
│   ├── 01_notes_prompt-templates.md
│   ├── 02_notes_building-a-chatbot-messages.md
│   ├── 03_notes_dynamic-messages-in-list-of-messages.md
│   ├── 10_student_task.md
│   └── 11_mini_project.md
│
├── Day03 - Working with Chains/
│   ├── 01_notes_sequential-chains.md
│   ├── 02_notes_parallel-chains.md
│   ├── 03_notes_conditional-chains.md
│   ├── 10_student_task.md
│   └── 11_mini_project.md
│
├── Day04 - Memory & Conversation Flow/
│   ├── 01_notes_langchain-memory-basics.md
│   ├── 02_notes_memory-in-chatbots.md
│   ├── 10_student_task.md
│   └── 11_mini_project.md
│
├── Day05 - Tools & Agents with LangChain/
│   ├── 01_notes_tools-in-langchain.md
│   ├── 02_notes_agents-in-langchain.md
│   ├── 03_notes_building-a-simple-agentic-workflow.md
│   ├── 10_student_task.md
│   └── 11_mini_project.md
│
└── README.md (this file)
```

---

## Learning Tips

### For Beginners

- **Take your time** - Don't rush through the material. Understanding is more important than speed.
- **Run the code** - Even if examples are provided, type them out and run them yourself.
- **Experiment** - Modify examples, break things, and learn from errors.
- **Ask questions** - Note down questions as you learn. Many answers come from experimentation.
- **Build the projects** - The mini projects are designed to reinforce learning. Complete them!

### For Experienced Developers

- **Focus on patterns** - LangChain provides patterns for common GenAI tasks. Learn these patterns.
- **Read the docs** - LangChain documentation is excellent. Use it as a reference.
- **Extend examples** - Take the examples further. Add features, optimize, experiment.
- **Think about production** - Consider how you'd deploy these patterns in real applications.

### General Advice

- **Practice regularly** - Consistency is key. Even 30 minutes a day is better than cramming.
- **Build something** - Apply what you learn by building your own projects.
- **Join the community** - LangChain has a great community. Engage, ask questions, share.
- **Stay updated** - LangChain evolves quickly. Keep learning and adapting.

---

## Getting Help

### Resources

- **LangChain Documentation:** [docs.langchain.com](https://docs.langchain.com/)
- **LangChain GitHub:** [github.com/langchain-ai/langchain](https://github.com/langchain-ai/langchain)
- **LangChain Discord:** Join the community for help and discussions

### Common Issues

- **API Key Errors:** Make sure your `.env` file is set up correctly and not committed to git
- **Import Errors:** Ensure LangChain is installed: `pip install langchain`
- **Version Issues:** LangChain updates frequently. Check version compatibility if you encounter issues
- **Rate Limits:** API providers have rate limits. Be mindful of usage, especially with free tiers

---

## Next Steps

After completing this 5-day roadmap:

1. **Build your own project** - Apply what you've learned to a real problem
2. **Explore advanced topics** - Vector stores, embeddings, retrieval, etc.
3. **Join the community** - Share your projects, ask questions, help others
4. **Stay updated** - Follow LangChain updates and new features
5. **Experiment** - Try different models, providers, and patterns

---

## Credits

Created by **Chandra Sekhar**.

This roadmap is designed to provide a solid foundation in LangChain for building GenAI applications. The content is beginner-friendly, practical, and focused on hands-on learning.

---

## License

This educational content is provided for learning purposes. Feel free to use, modify, and share as needed for your learning journey.

---

**Happy Learning! 🚀**

Start with Day 1 and work through each day systematically. Remember: understanding the concepts is more important than rushing through. Take your time, experiment, and most importantly—have fun building with LangChain!

