# 📄 PDF RAG Agent

A lightweight Streamlit web app that lets you upload any PDF and ask questions about its contents. Powered by **Google Gemini** (`langchain-google-genai`) and **FAISS**, the agent uses Retrieval-Augmented Generation (RAG) to answer strictly from the uploaded document with page citations and expandable source chunks.

## Features

- **Document-Grounded Answers:** Answers strictly from the uploaded PDF and responds with *"I couldn't find answer in the document."* if the information isn't present.
- **Page Citations & Transparency:** Cites page numbers directly in responses (e.g., `(p. 3)`) and includes an expandable **Sources (retrieved chunks)** section showing the exact text used.
- **Configurable RAG Pipeline:** Adjust the Gemini chat model, chunk size, chunk overlap, and number of retrieved chunks (`k`) from the sidebar.
- **Smart Re-indexing:** Automatically caches the FAISS vector store in Streamlit session state and only rebuilds it when the file, chunk size, or overlap changes.
- **Multi-turn Chat History:** Keeps your conversation history for the currently indexed document.

## Tech Stack

- **UI:** [Streamlit](https://streamlit.io/)
- **LLM & Embeddings:** Google Gemini (`gemini-3.6-flash`, `gemini-3.5-flash-lite`, `gemini-embedding-001`)
- **Orchestration:** [LangChain](https://www.langchain.com/) (`langchain-core`, `langchain-community`, `langchain-google-genai`, `langchain-text-splitters`)
- **PDF Parsing:** `pypdf` (`PyPDFLoader`)
- **Vector Store:** [FAISS](https://github.com/facebookresearch/faiss) (`faiss-cpu`)

## Prerequisites

- Python 3.9+
- A **Google Gemini API Key** (you can generate one in [Google AI Studio](https://aistudio.google.com/)).

## Installation

1. **Clone the repository** (or copy the script into a project folder):
   ```bash
   git clone <your-repo-url>
   cd <your-repo-folder>
