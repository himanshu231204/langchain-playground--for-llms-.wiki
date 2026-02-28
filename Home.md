# LangChain Playground: A Comprehensive Guide

Welcome to the **langchain-playground--for-llms-** wiki! This repository serves as a hands-on playground for exploring LangChain, an open-source framework designed to build applications powered by large language models (LLMs). It organizes code snippets, notes in `.txt` format, and sample data into structured folders, making it an ideal resource for beginners to learn LangChain quickly through practical examples.

This wiki page transforms the repository into a self-paced tutorial. Follow the sections below to set up, learn core concepts, and build projects. The structure mirrors the repo's folders, with explanations, code tips, and a progressive learning path.

## Repository Overview
- **Repo Name**: langchain-playground--for-llms-
- **Owner**: himanshu231204
- **Description**: A personal learning space for LangChain, featuring code snippets, notes, and mini-projects to explore LLM integrations. Ideal for beginners aiming to learn quickly through structured examples.
- **Key Features**:
  - Modular organization mirroring LangChain's components.
  - Clean code without API keys (use your own for models like OpenAI or Ollama).
  - Focus on practical concepts like LCEL (LangChain Expression Language) for composable workflows.
  - Sample data for testing retrieval and embeddings.
- **Target Audience**: Beginners in AI/ML with Python basics, seeking to build LLM apps efficiently.

## Setup Instructions
To get started:
1. **Clone the Repository**:
   ```
   git clone https://github.com/himanshu231204/langchain-playground--for-llms-.git
   cd langchain-playground--for-llms-
   ```
2. **Create a Virtual Environment** (Python 3.8+ recommended):
   ```
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```
3. **Install Dependencies**:
   From `requirements.txt` (includes LangChain, Ollama, Chroma, etc.):
   ```
   pip install -r requirements.txt
   ```
   Note: For local models like Mistral, install Ollama separately ([ollama.ai](https://ollama.ai)) and pull models via `ollama pull mistral`.
4. **Environment Variables**: Add API keys (e.g., for OpenAI) to a `.env` file (ignored by `.gitignore`):
   ```
   OPENAI_API_KEY=your_key_here
   ```
🧠 Local LLM (Ollama) Integration
This repository also supports Local LLM execution using Ollama.

You can run models locally without relying on paid APIs.

Install Ollama
Download from: https://ollama.com/

Pull a model:

ollama pull llama3
Run locally:

ollama run llama3
Using Ollama with LangChain
from langchain_community.chat_models import ChatOllama

llm = ChatOllama(model="llama3")

response = llm.invoke("Explain Retrieval Augmented Generation in simple words")
print(response.content)
This allows:

100% local inference
No API cost
Privacy-focused development
Offline experimentation

5. **Test Setup**: Run `test.py` to verify output parsers:
   ```
   python test.py
   ```
6. **Editor Setup**: Use VS Code with settings in `.vscode` for debugging and extensions (e.g., Python, Jupyter).

## Suggested Learning Path
Follow this sequence to learn LangChain progressively:
1. **Basics**: [[Prompts]] → [[Messages]] → [[chatmodel]] → [[EmbeddingModel]].
2. **Core Building Blocks**: [[Output_Parsers]] → [[Structured Output]].
3. **Workflows**: [[Chain]] → [[Runnables]].
4. **Advanced Integrations**: [[chroma_db]] → [[Rag Components]] → [[Tools]].
5. **Applications**: [[Mini_projects]], using [[Sample Data]] for testing.

This path builds from simple prompting to full agents, taking ~10-20 hours with hands-on coding.

## Repository Structure
The repo includes 15 root-level folders: configuration ones (`.github`, `.vscode`) and concept-specific ones. Below is a table mapping folders to LangChain components, with learning objectives and inferred contents (based on commit histories).

| Folder Name        | LangChain Component(s)                  | Learning Objective                                                                 | Inferred Files (from Commits)                          | Usage Tips |
|--------------------|-----------------------------------------|------------------------------------------------------------------------------------|-------------------------------------------------------|------------|
| `.github`         | CI/CD Workflows                         | Automate testing and deployment for LangChain apps.                                | `workflows/python-app.yml` (build/test script).       | Run GitHub Actions for validation. |
| `.vscode`         | Editor Configurations                   | Optimize development environment for debugging chains.                             | Settings files, launch.json.                          | Open in VS Code for auto-suggestions. |
| `Chain`           | Chains, LCEL                            | Learn to sequence LLM calls and operations.                                        | `lcel_chains.py`, `ollama_mistral_chain.py`, `notes.txt`. | Experiment with sequential/parallel chains. |
| `EmbeddingModel`  | Embedding Models                        | Convert text to vectors for similarity search.                                     | `embedding_setup.py`, `notes.txt`.                    | Use with Hugging Face models. |
| `Messages`        | Schema (ChatMessages)                   | Handle conversational inputs/outputs.                                              | `message_formats.py`, `notes.txt`.                    | Build chat histories. |
| `Mini_projects`   | Full Applications                       | Apply concepts in end-to-end projects.                                             | Versioned scripts like `project1.py`.                 | Build a simple chatbot. |
| `Output_Parsers`  | Output Parsers                          | Structure LLM responses (e.g., JSON).                                              | `parser_examples.py`, `notes.txt`.                    | Parse lists or dicts. |
| `Prompts`         | Prompts, Templates                      | Craft effective prompts dynamically.                                               | `prompt_templates.py`, `example_selectors.py`, `notes.txt`. | Use PromptTemplate class. |
| `Rag Components`  | Retrievers, RAG                         | Augment LLMs with external data retrieval.                                         | `contextual_compression.py`, `multi_query_retriever.py`, `notes.txt`. | Integrate with vector stores. |
| `Runnables`       | Runnables (Branch, Lambda, LCEL)        | Create composable, executable workflows.                                           | `runnable_branch.py`, `runnable_lambda.py`, `notes.txt`. | Chain with pipes (\|). |
| `Sample Data`     | Documents, Loaders                      | Test data for indexing and retrieval.                                              | PDFs, TXTs, CSVs (e.g., AI overviews).                | Load with DocumentLoader. |
| `Structured Output`| Structured Responses (Pydantic, JSON)  | Enforce typed outputs from LLMs.                                                   | `structured_json.py`, `notes.txt`.                    | Use with parsers for APIs. |
| `Tools`           | Tools, Agents                           | Integrate external APIs/functions.                                                 | `tools_calling.py`, `duckduckgo_search.py`, `notes.txt`. | Build agents with tool calls. |
| `chatmodel`       | Chat Models                             | Conversational LLMs like GPT or Mistral.                                           | `chat_lcel.py`, `notes.txt`.                          | Handle multi-turn chats. |
| `chroma_db`       | Vector Stores (Chroma)                  | Store/query embeddings efficiently.                                                | `chroma_setup.py`, `notes.txt`.                       | Persist data for RAG. |

For detailed explanations of each folder, see the linked wiki pages (e.g., [[Prompts]]).

## Complementary Files
- `.gitignore`: Excludes unnecessary files.
- `README.md`: Basic repo overview (this wiki expands on it).
- `requirements.txt`: Dependency list.
- Sample files: `Titanic-Dataset.csv`, `notes.txt`, `sample.pdf`, `sample_data.txt`, `test.py`—use for testing and documentation.

## Additional Resources
- [Official LangChain Docs](https://docs.langchain.com)
- [LangChain Tutorials on YouTube](https://www.youtube.com/results?search_query=langchain+tutorial)
- Community: [Reddit r/LangChain](https://www.reddit.com/r/LangChain/)

## Contributing
Fork the repo and submit pull requests for improvements, like adding more examples or wiki pages.

---

This wiki provides a thorough exploration of LangChain through your repository's structure, serving as a complete learning resource.

---
LangChain is an open-source framework that simplifies building LLM-powered applications by offering modular components for prompts, chains, models, and integrations with tools like vector databases. It supports Python and JavaScript, enabling developers to create chatbots, agents, and retrieval-augmented systems efficiently.

The repository's 15 folders align closely with LangChain's architecture. For instance, folders like `Chain` and `Runnables` emphasize LCEL, which allows piping components (e.g., `prompt | model | parser`) for dynamic workflows. Commit histories reveal practical implementations, such as using Ollama's Mistral model in chains, ensuring code is executable without sensitive keys.

### In-Depth Conceptual Breakdown
LangChain's core benefits include abstraction of LLM complexities, such as token management and output parsing, into reusable modules. This repo exemplifies this by categorizing:
- **Basic Interactions**: Starting with prompts and messages to build conversational foundations.
- **Data Handling**: Embeddings and vector stores (e.g., Chroma in `chroma_db`) for semantic search.
- **Advanced Features**: RAG in `Rag Components` to ground responses in external data, reducing hallucinations.
- **Agentic Systems**: Tools and mini-projects for real-world applications.

Each folder contains `.py` scripts for code execution and `.txt` notes for conceptual notes, troubleshooting, and best practices. For example, in `Prompts`, you'll find templates for few-shot prompting, which improves LLM accuracy by providing examples.

### Detailed Folder Pages
Below is the content for each sub-page, ready to copy into GitHub wiki pages. Each page title matches the folder name (e.g., Prompts.md). These pages provide in-depth explanations, examples, and tips, linking back to the [[Home]] page where relevant.

#### Prompts.md
# Prompts Folder

Prompts are the entry point for LLM interactions. This folder teaches engineering techniques using `PromptTemplate` for dynamic inputs. Files include `prompt_templates.py` for basics and `example_selectors.py` for few-shot examples. Notes in `notes.txt` cover optimization tips, like using placeholders for variables.

## Why It's Important
Effective prompts guide LLMs to produce desired outputs, reducing ambiguity and improving accuracy. LangChain's templates make prompts reusable and adaptable.

## Example Code
```python
from langchain.prompts import PromptTemplate

template = PromptTemplate(input_variables=["topic"], template="Explain {topic} simply.")
prompt = template.format(topic="LangChain")
# Invoke with a model
```

## Experiment Tips
- Vary templates to see how phrasing affects outputs.
- Combine with few-shot examples for better results on complex tasks.

Back to [[Home]].

#### Messages.md
# Messages Folder

Handles chat schemas, including system, user, and AI messages for context preservation. Files: `message_formats.py`, `notes.txt`. Essential for multi-turn conversations.

## Why It's Important
Messages maintain conversation history, enabling context-aware responses in chat applications.

## Example Code
```python
from langchain.schema import SystemMessage, HumanMessage, AIMessage

messages = [
    SystemMessage(content="You are a helpful assistant."),
    HumanMessage(content="What is LangChain?"),
]
# Pass to a chat model
```

## Experiment Tips
- Test with different message orders to understand context impact.
- Use for building simple chat histories.

Back to [[Home]].

#### chatmodel.md
# chatmodel Folder

Focuses on conversational models like ChatOpenAI or Ollama's Mistral. Includes LCEL examples in `chat_lcel.py`. Notes discuss model selection based on use cases (e.g., local vs. cloud).

## Why It's Important
Chat models handle dialogue flows, distinct from base LLMs for interactive apps.

## Example Code
```python
from langchain.chat_models import ChatOllama

model = ChatOllama(model="mistral")
response = model.invoke(messages)  # From Messages example
```

## Experiment Tips
- Compare local (Ollama) vs. API-based models for speed and privacy.
- Chain with prompts for customized chats.

Back to [[Home]].

#### EmbeddingModel.md
# EmbeddingModel Folder

Converts text to vectors for tasks like similarity search. Files: `embedding_setup.py`, `notes.txt`. Integrates with providers like Hugging Face.

## Why It's Important
Embeddings enable semantic understanding, foundational for RAG and search.

## Example Code
```python
from langchain.embeddings import HuggingFaceEmbeddings

embeddings = HuggingFaceEmbeddings(model_name="sentence-transformers/all-MiniLM-L6-v2")
vector = embeddings.embed_query("What is LangChain?")
```

## Experiment Tips
- Compute similarities between vectors to test semantic matching.
- Use with sample data for vector storage.

Back to [[Home]].

#### Output_Parsers.md
# Output_Parsers Folder

Structures raw LLM outputs, e.g., into JSON or lists. Files: `parser_examples.py`, `notes.txt`. Link to root `test.py` for validation.

## Why It's Important
Parsers make LLM outputs reliable and usable in applications.

## Example Code
```python
from langchain.output_parsers import PydanticOutputParser
from pydantic import BaseModel, Field

class Response(BaseModel):
    answer: str = Field(description="The answer")

parser = PydanticOutputParser(pydantic_object=Response)
```

## Experiment Tips
- Parse unstructured text to extract data.
- Handle errors with custom parsers.

Back to [[Home]].

#### Structured Output.md
# Structured Output Folder

Extends parsers with typed schemas (e.g., Pydantic). Files: `structured_json.py`, `notes.txt`. Useful for API-compatible responses.

## Why It's Important
Ensures outputs conform to specific formats, like JSON for downstream processing.

## Example Code
```python
# Building on Output_Parsers
prompt = PromptTemplate(template="Answer in JSON: {question}", input_variables=["question"])
chain = prompt | model | parser
```

## Experiment Tips
- Enforce schemas for complex data extraction.
- Integrate with APIs.

Back to [[Home]].

#### Chain.md
# Chain Folder

Sequences components for multi-step logic. Emphasizes LCEL in `lcel_chains.py` and model-specific like `ollama_mistral_chain.py`.

## Why It's Important
Chains orchestrate workflows, combining prompts, models, and parsers.

## Example Code
```python
from langchain_core.runnables import RunnableSequence

chain = prompt | model | parser
result = chain.invoke({"question": "What is AI?"})
```

## Experiment Tips
- Build sequential and parallel chains.
- Debug with LCEL expressions.

Back to [[Home]].

#### Runnables.md
# Runnables Folder

For composable workflows with branching. Files: `runnable_branch.py`, `runnable_lambda.py`. Advanced for conditional routing.

## Why It's Important
Runnables add flexibility, like conditional logic in agents.

## Example Code
```python
from langchain_core.runnables import RunnableBranch

branch = RunnableBranch(
    (lambda x: "yes" in x.lower(), yes_chain),
    no_chain
)
```

## Experiment Tips
- Create decision-based workflows.
- Combine with lambdas for custom functions.

Back to [[Home]].

#### chroma_db.md
# chroma_db Folder

Sets up Chroma vector database for embedding storage. Files: `chroma_setup.py`. Pairs with `Sample Data` for persistence.

## Why It's Important
Vector stores enable efficient querying of embeddings for RAG.

## Example Code
```python
from langchain.vectorstores import Chroma
from langchain.embeddings import OpenAIEmbeddings

db = Chroma.from_documents(documents, OpenAIEmbeddings())
```

## Experiment Tips
- Index sample data and query for similarities.
- Persist databases for reuse.

Back to [[Home]].

#### Rag Components.md
# Rag Components Folder

Builds RAG pipelines with retrievers. Files: `contextual_compression.py`, `multi_query_retriever.py`. Enhances accuracy by fetching relevant documents.

## Why It's Important
RAG grounds LLMs in external knowledge, reducing errors.

## Example Code
```python
from langchain.retrievers.multi_query import MultiQueryRetriever

retriever = MultiQueryRetriever.from_llm(llm=model, vectorstore=db)
```

## Experiment Tips
- Compress contexts for efficiency.
- Test with multiple queries for better retrieval.

Back to [[Home]].

#### Tools.md
# Tools Folder

Enables agents to call external functions, e.g., search APIs. Files: `tools_calling.py`, `duckduckgo_search.py`. Foundation for autonomous agents.

## Why It's Important
Tools extend LLMs with real-world actions.

## Example Code
```python
from langchain.tools import DuckDuckGoSearchRun

tool = DuckDuckGoSearchRun()
result = tool.run("Current AI news")
```

## Experiment Tips
- Build agents that use tools reactively.
- Integrate with chains for tool-calling.

Back to [[Home]].

#### Sample Data.md
# Sample Data Folder

Datasets for loading and testing, including CSVs and PDFs. Use with loaders for RAG experiments.

## Why It's Important
Provides real data for practical testing of embeddings and retrieval.

## Example Code
```python
from langchain.document_loaders import CSVLoader

loader = CSVLoader(file_path="Titanic-Dataset.csv")
documents = loader.load()
```

## Experiment Tips
- Split documents for chunking in RAG.
- Use for embedding and querying.

Back to [[Home]].

#### Mini_projects.md
# Mini_projects Folder

Applies concepts in small apps, like a RAG-based Q&A system. Versioned files allow iterative building.

## Why It's Important
Ties everything together for end-to-end applications.

## Example Project Idea
Build a chatbot: Combine prompts, chatmodel, RAG, and tools.

## Experiment Tips
- Start simple, add components iteratively.
- Test with sample data.


