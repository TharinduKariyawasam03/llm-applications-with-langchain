\# LLM Applications with LangChain and Groq



\## Overview



A collection of Python applications built using Large Language Models (LLMs), LangChain and the Groq API.



This project explores how to integrate LLMs into Python applications, interact with AI models, process user prompts and generate intelligent responses.



\## Technologies



\- Python

\- LangChain

\- Groq API

\- python-dotenv

\- uv



\## Features



\- \*\*LLM Integration:\*\* Initialize and interact with language models using LangChain.

\- \*\*Interactive AI Chatbot:\*\* Build a command-line chatbot that accepts continuous user input.

\- \*\*Text Summarization:\*\* Generate concise summaries from customer feedback.

\- \*\*Model Integration:\*\* Explore different ways to initialize Groq models.

\- \*\*Temperature Experimentation:\*\* Understand how temperature affects response variation.

\- \*\*Token Usage Analysis:\*\* Inspect input, output and total token usage.



\## Project Structure



| File | Description |

|---|---|

| `main.py` | Basic LLM application |

| `provider\_test.py` | Groq model integration |

| `chat\_loop.py` | Interactive AI chatbot |

| `summarizer.py` | Customer feedback summarization |

| `temperature\_test.py` | Temperature experimentation |



\## Setup and Installation



\### 1. Clone the repository



```bash

git clone YOUR\_GITHUB\_REPOSITORY\_URL

```



\### 2. Navigate to the project directory



```bash

cd 06-first-llm-app

```



\### 3. Install dependencies



```bash

uv sync

```



\### 4. Configure environment variables



Create a `.env` file:



```env

GROQ\_API\_KEY=your\_groq\_api\_key

```



Never commit your `.env` file or expose your API key.



\### 5. Run the applications



```bash

uv run python main.py

```



Other examples:



```bash

uv run python chat\_loop.py

uv run python summarizer.py

uv run python temperature\_test.py

uv run python provider\_test.py

```



\## Key Concepts



\- Large Language Models (LLMs)

\- LangChain model initialization

\- Prompt invocation

\- AIMessage responses

\- Environment variable management

\- Token usage and response metadata

\- Interactive Python loops

\- Temperature and response variation



\## Author



\*\*Tharindu Kariyawasam\*\*



\[GitHub](https://github.com/TharinduKariyawasam03)



\---



\*Exploring and building practical applications with Generative AI and Agentic AI.\*

