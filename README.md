# LLM Applications with LangChain and Groq

A collection of practical Python applications powered by Large Language Models (LLMs), built using LangChain and the Groq API.

## Overview

This repository explores the integration of LLMs into Python applications, including model initialization, prompt execution, interactive chatbots and AI-powered text processing.

## Technologies

- Python
- LangChain
- Groq API
- python-dotenv
- uv

## Features

- **LLM Integration:** Initialize and interact with language models using LangChain.
- **Interactive AI Chatbot:** Build a command-line chatbot that accepts continuous user input.
- **Text Summarization:** Generate concise summaries from customer feedback.
- **Model Integration:** Explore different ways to initialize Groq models.
- **Temperature Experimentation:** Understand how temperature influences response variation.
- **Token Usage Analysis:** Inspect input, output and total token usage.

## Project Structure

```text
.
├── main.py
├── provider_test.py
├── chat_loop.py
├── summarizer.py
├── temperature_test.py
├── pyproject.toml
├── uv.lock
├── .python-version
└── README.md
```

## Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/TharinduKariyawasam03/llm-applications-with-langchain.git
cd llm-applications-with-langchain
```

### 2. Install dependencies

```bash
uv sync
```

### 3. Configure API key

Create a `.env` file in the project directory:

```env
GROQ_API_KEY=your_groq_api_key
```

Never upload your `.env` file or expose your API key.

### 4. Run the applications

```bash
uv run python main.py
```

Other applications:

```bash
uv run python chat_loop.py
uv run python provider_test.py
uv run python summarizer.py
uv run python temperature_test.py
```

## Key Concepts

- Large Language Models (LLMs)
- LangChain model initialization
- Prompt invocation
- AIMessage responses
- Environment variable management
- Token usage and response metadata
- Interactive Python loops
- Temperature and response variation

## Author

**Tharindu Kariyawasam**

- GitHub: [TharinduKariyawasam03](https://github.com/TharinduKariyawasam03)

---

*Exploring and building practical applications with Generative AI and Agentic AI.*
