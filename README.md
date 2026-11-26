# 🤖 Basic LLM Integration Using Ollama & LangChain

A simple Python project demonstrating how to run a Large Language Model (Llama 3.2) locally using Ollama and LangChain.

## 🛠️ Technologies Used
- Python
- Ollama
- LangChain
- Llama 3.2

## 📦 Installation

Install the required library:

```bash
pip install langchain-ollama
```

Download the Llama 3.2 model:

```bash
ollama pull llama3.2:latest
```

## ▶️ Run the Project

```bash
python main.py
```

## 💻 Code

```python
from langchain_ollama import ChatOllama

model_name = "llama3.2:latest"

llm = ChatOllama(model=model_name)

response = llm.invoke("What is AI?")

print(response.content)
```

## 🎯 Purpose

To understand how to integrate locally running LLMs with Python using LangChain and Ollama.
