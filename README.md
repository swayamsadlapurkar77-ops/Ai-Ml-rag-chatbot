
# AI/ML RAG Chatbot

An AI-powered Retrieval-Augmented Generation (RAG) chatbot that retrieves relevant information from uploaded documents and website content to generate context-aware, source-based responses.

## Overview

This project demonstrates a Retrieval-Augmented Generation pipeline that combines document ingestion, text processing, vector embeddings, semantic search, and Large Language Models (LLMs).

It is designed to answer user questions using relevant retrieved context rather than relying only on the model's pre-trained knowledge.

## Features

- PDF document ingestion
- CSV data ingestion
- Website content ingestion
- Text processing and chunking
- Semantic search and information retrieval
- Vector storage using ChromaDB
- HuggingFace sentence embeddings
- LLM-powered response generation using Groq
- Context-aware question answering
- Streamlit-based user interface

## Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| RAG Framework | LangChain |
| Vector Database | ChromaDB |
| Embeddings | HuggingFace |
| LLM Provider | Groq |
| Interface | Streamlit |
| Notebook | Jupyter Notebook |

## RAG Workflow

1. **Data Ingestion:** Load information from PDF files, CSV files, and website content.
2. **Text Processing:** Extract, clean, and split content into manageable chunks.
3. **Embedding Generation:** Convert text chunks into vector representations using HuggingFace embeddings.
4. **Vector Storage:** Store embeddings in ChromaDB.
5. **Retrieval:** Search for relevant information based on the user's question.
6. **Response Generation:** Use retrieved context with the Groq-powered LLM to generate an answer.

## Project Structure

```text
AI-ML-RAG-Chatbot/
│
├── AI_ML_RAG_Chatbot.ipynb
├── README.md
└── LICENSE
```

## Getting Started

### Prerequisites

- Python
- Jupyter Notebook
- Required Python libraries
- Groq API key

### Installation

Clone the repository:

```bash
git clone https://github.com/swayamsadlapurkar77-ops/ai-ml-rag-chatbot.git
```

Navigate to the project directory:

```bash
cd ai-ml-rag-chatbot
```

Install the required dependencies after they are listed in `requirements.txt`:

```bash
pip install -r requirements.txt
```

### API Configuration

Configure your Groq API key securely using an environment variable. Never upload API keys or secret credentials to GitHub.

## Learning Outcomes

- Understanding Retrieval-Augmented Generation architecture
- Working with document ingestion pipelines
- Implementing semantic search
- Using vector databases and embeddings
- Integrating LLMs into AI applications
- Building interactive AI applications

## Author

**Swayam Sadlapurkar**

GitHub: [@swayamsadlapurkar77-ops](https://github.com/swayamsadlapurkar77-ops)

---

If you find this project useful, consider giving the repository a star!

