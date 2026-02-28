# LangChain Playground: A Comprehensive Guide

Welcome to the **langchain-playground--for-llms-** wiki! This repository serves as a hands-on playground for exploring LangChain, an open-source framework designed to build applications powered by large language models (LLMs). It organizes code snippets, notes in `.txt` format, and sample data into structured folders, making it an ideal resource for beginners and intermediate learners to master LangChain quickly through practical, real-world examples.

This wiki transforms the repository into a self-paced, in-depth tutorial. Follow the sections below to set up your environment (now including detailed Ollama integration), learn core concepts with expanded explanations and code samples, and build projects. The structure mirrors the repo's folders.

---

## Repository Overview

- **Repo Name**: langchain-playground--for-llms-
- **Owner**: himanshu231204
- **Description**: A personal learning space for LangChain, featuring code snippets, notes, and mini-projects to explore LLM integrations.
- **Key Features**:
  - Modular organization mirroring LangChain components
  - Clean code without hardcoded API keys
  - Focus on LCEL workflows
  - Sample data for RAG testing
  - Notes in `.txt` format for theory

---

## Setup Instructions

### 1. Clone the Repository

git clone https://github.com/himanshu231204/langchain-playground--for-llms-.git  
cd langchain-playground--for-llms-

---

### 2. Create Virtual Environment

python -m venv venv  
source venv/bin/activate  

Windows:  
venv\Scripts\activate

---

### 3. Install Dependencies

pip install -r requirements.txt  
pip install langchain-ollama  
pip install ollama

---

### 4. Install Ollama

Download from https://ollama.com

Verify installation:

ollama --version

---

### 5. Start Ollama Server

ollama serve  

Pull model:

ollama pull mistral  

Test:

ollama run mistral "Hello AI"

---

### 6. Environment Variables (.env)

OPENAI_API_KEY=your_key_here  
OLLAMA_BASE_URL=http://localhost:11434

---

## Suggested Learning Path

1. [[Prompts]]
2. [[Messages]]
3. [[chatmodel]]
4. [[EmbeddingModel]]
5. [[Output_Parsers]]
6. [[Structured Output]]
7. [[Chain]]
8. [[Runnables]]
9. [[chroma_db]]
10. [[Rag Components]]
11. [[Tools]]
12. [[Mini_projects]]

---

## Repository Structure

| Folder | Purpose |
|--------|----------|
| Prompts | Prompt Engineering |
| Messages | Chat schema |
| chatmodel | Chat LLMs |
| Chain | LCEL |
| Runnables | Workflow logic |
| EmbeddingModel | Embeddings |
| chroma_db | Vector store |
| Rag Components | RAG |
| Structured Output | Typed output |
| Output_Parsers | Parsers |
| Tools | Agents |
| Mini_projects | End-to-end apps |
| Sample Data | Datasets |

---

Back to Top