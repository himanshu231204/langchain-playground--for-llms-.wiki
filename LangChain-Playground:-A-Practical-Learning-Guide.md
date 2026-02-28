# LangChain Playground Wiki: A Practical Learning Guide

## Table of Contents
- [Repository Overview](#repository-overview)
- [Setup Instructions](#setup-instructions)
- [Suggested Learning Path](#suggested-learning-path)
- [Repository Structure](#repository-structure)
- [Complementary Files](#complementary-files)
- [Additional Resources](#additional-resources)
- [Contributing](#contributing)
- [In-Depth Conceptual Breakdown](#in-depth-conceptual-breakdown)
- [Detailed Folder Explanations](#detailed-folder-explanations)
  - [Prompts Folder](#prompts-folder)
  - [Messages Folder](#messages-folder)
  - [chatmodel Folder](#chatmodel-folder)
  - [EmbeddingModel Folder](#embeddingmodel-folder)
  - [Output_Parsers Folder](#output_parsers-folder)
  - [Structured Output Folder](#structured-output-folder)
  - [Chain Folder](#chain-folder)
  - [Runnables Folder](#runnables-folder)
  - [chroma_db Folder](#chroma_db-folder)
  - [Rag Components Folder](#rag-components-folder)
  - [Tools Folder](#tools-folder)
  - [Sample Data Folder](#sample-data-folder)
  - [Mini_projects Folder](#mini_projects-folder)
- [Best Practices and Tips](#best-practices-and-tips)

## Repository Overview
This documentation provides enterprise-grade guidance for the `langchain-playground--for-llms-` repository, a structured playground for exploring LangChain—an open-source framework for developing applications powered by large language models (LLMs). The repository organizes code snippets, textual notes (in `.txt` format), and sample datasets into modular folders, enabling efficient learning and experimentation. It is designed for scalability, maintainability, and collaboration, with a focus on practical implementations using tools like Ollama for local LLM execution.

- **Repository Name**: langchain-playground--for-llms-
- **Owner**: himanshu231204
- **Description**: A dedicated learning and development environment for LangChain, incorporating code examples, notes, and mini-projects. Emphasizes local LLM integration with Ollama (e.g., Mistral model) for privacy, offline capabilities, and cost efficiency, alongside core components such as embeddings, chains, and Retrieval-Augmented Generation (RAG).
- **Key Features**:
  - Modular architecture aligned with LangChain's core components (e.g., prompts, chains, tools).
  - Secure code practices: No hardcoded API keys; leverage environment variables or local setups like Ollama.
  - Emphasis on LangChain Expression Language (LCEL) for building composable workflows.
  - Integrated sample data for realistic testing of retrieval and embedding functionalities.
  - Comprehensive notes in `.txt` format for conceptual clarity, troubleshooting, and enterprise best practices.
- **Target Audience**: AI/ML beginners with foundational Python knowledge, extending to intermediate developers and enterprise teams building production-grade LLM applications. Assumes basic familiarity with virtual environments; detailed onboarding provided.
- **Ollama Integration Highlight**: Utilizes Ollama for local LLM execution (e.g., Mistral in `Chain` and `chatmodel` folders), supporting offline development, regulatory compliance (e.g., data privacy), and reduced dependency on cloud services.

This wiki serves as a self-contained, enterprise-ready tutorial, transforming the repository into a scalable knowledge base for onboarding, training, and reference.

## Setup Instructions
Follow this detailed, step-by-step process to configure the repository for enterprise environments. This includes Ollama integration for local LLMs, ensuring compliance with data sovereignty requirements. System prerequisites: Python 3.8+, at least 8GB RAM (GPU with 4GB+ VRAM recommended for Ollama performance).

### 1. Clone the Repository
```
git clone https://github.com/himanshu231204/langchain-playground--for-llms-.git
cd langchain-playground--for-llms-
```

### 2. Create a Virtual Environment
```
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

### 3. Install Python Dependencies
Install from `requirements.txt` and add Ollama-specific packages:
```
pip install -r requirements.txt
pip install langchain-ollama  # LangChain-Ollama integration
pip install ollama  # Optional Python client for Ollama API
```

### 4. Install and Configure Ollama
Ollama enables local LLM execution, critical for enterprise scenarios requiring data isolation. Download from [ollama.com](https://ollama.com).

#### Platform-Specific Installation
- **Windows**: Execute in PowerShell: `irm https://ollama.com/install.ps1 | iex` or download [OllamaSetup.exe](https://ollama.com/download/OllamaSetup.exe). Verify: `ollama --version`.
- **Mac**: Execute: `curl -fsSL https://ollama.com/install.sh | sh` or download [Ollama.dmg](https://ollama.com/download/Ollama.dmg). Verify: `ollama --version`.
- **Linux**: Execute: `curl -fsSL https://ollama.com/install.sh | sh`. For manual setup, refer to [Ollama Linux Docs](https://github.com/ollama/ollama/blob/main/docs/linux.md). Verify: `ollama --version`.
- **Docker (for Containerized Enterprise Deployments)**: Pull: `docker pull ollama/ollama`; Run: `docker run -d -v ollama:/root/.ollama -p 11434:11434 --name ollama ollama/ollama`; Exec: `docker exec -it ollama ollama run mistral`.

### 5. Run Ollama Server and Manage Models
- Start server: `ollama serve` (background process).
- Pull required model (e.g., Mistral): `ollama pull mistral`.
- Interactive test: `ollama run mistral "Test prompt"`.
- Management Commands:
  - List models: `ollama list`
  - Remove model: `ollama rm mistral`
  - Update: `ollama pull mistral:latest`

### 6. Configure Environment Variables
Create `.env` (excluded via `.gitignore`):
```
OPENAI_API_KEY=your_key_here  # Optional for cloud LLMs
OLLAMA_BASE_URL=http://localhost:11434  # Default endpoint
```

### 7. Validate Setup
- Execute root `test.py` to verify output parsers.
- Ollama test in Python:
  ```python
  from langchain_ollama import ChatOllama
  model = ChatOllama(model="mistral")
  print(model.invoke("Hello, world!").content)
  ```
- Use VS Code with `.vscode` configurations for enterprise-grade debugging.

### Troubleshooting
- Ollama startup failure: Verify port 11434; restart system.
- Model download issues: Check connectivity; specify tags (e.g., `ollama pull mistral:7b`).
- LangChain errors: Update packages (`pip install -U langchain-ollama`).
- GPU acceleration: Ensure CUDA/ROCm drivers are installed.

## Suggested Learning Path
This structured path supports enterprise training programs, progressing from fundamentals to advanced integrations. Estimated time: 1-2 hours per basic module, 2-3 hours for advanced.

1. **Basics**: Prompts → Messages → chatmodel (Ollama focus) → EmbeddingModel.
2. **Core Building Blocks**: Output_Parsers → Structured Output.
3. **Workflows**: Chain (Ollama examples) → Runnables.
4. **Advanced Integrations**: chroma_db → Rag Components → Tools.
5. **Applications**: Mini_projects, leveraging Sample Data.

## Repository Structure
The repository features 15 root-level folders, categorized for modularity. The table below maps folders to LangChain components, objectives, files, tips, and pitfalls for enterprise risk assessment.

| Folder Name        | LangChain Component(s)                  | Learning Objective                                                                 | Inferred Files (from Commits)                          | Usage Tips | Common Pitfalls |
|--------------------|-----------------------------------------|------------------------------------------------------------------------------------|-------------------------------------------------------|------------|-----------------|
| `.github`         | CI/CD Workflows                         | Automate testing/deployment.                                                       | `workflows/python-app.yml`.                           | Run Actions. | YAML syntax errors. |
| `.vscode`         | Editor Configurations                   | Optimize debugging.                                                                | `settings.json`, `launch.json`.                       | Open in VS Code. | Extension conflicts. |
| `Chain`           | Chains, LCEL                            | Sequence operations with Ollama.                                                   | `lcel_chains.py`, `ollama_mistral_chain.py`, `notes.txt`. | Build chains. | Model not pulled. |
| `EmbeddingModel`  | Embedding Models                        | Vectorize text.                                                                    | `embedding_setup.py`, `notes.txt`.                    | Hugging Face. | RAM overflow. |
| `Messages`        | Schema (ChatMessages)                   | Handle conversations.                                                              | `message_formats.py`, `notes.txt`.                    | Build histories. | Order mismatches. |
| `Mini_projects`   | Full Applications                       | End-to-end projects with Ollama.                                                   | `project1.py` etc.                                    | Build chatbots. | Dependency misses. |
| `Output_Parsers`  | Output Parsers                          | Structure responses.                                                               | `parser_examples.py`, `notes.txt`.                    | Parse JSON. | Invalid formats. |
| `Prompts`         | Prompts, Templates                      | Craft dynamic prompts.                                                             | `prompt_templates.py`, `example_selectors.py`, `notes.txt`. | Use templates. | Poor engineering. |
| `Rag Components`  | Retrievers, RAG                         | Augment with data.                                                                 | `contextual_compression.py`, `multi_query_retriever.py`, `notes.txt`. | Vector stores. | Irrelevant docs. |
| `Runnables`       | Runnables (Branch, Lambda)              | Composable workflows.                                                              | `runnable_branch.py`, `runnable_lambda.py`, `notes.txt`. | Pipe operators. | Branch logic errors. |
| `Sample Data`     | Documents, Loaders                      | Test data handling.                                                                | PDFs, TXTs, CSVs.                                     | Load with loaders. | Large file crashes. |
| `Structured Output`| Structured Responses                    | Enforce types.                                                                     | `structured_json.py`, `notes.txt`.                    | Pydantic. | Schema mismatches. |
| `Tools`           | Tools, Agents                           | External integrations.                                                             | `tools_calling.py`, `duckduckgo_search.py`, `notes.txt`. | Agent building. | Tool call fails. |
| `chatmodel`       | Chat Models                             | Conversational LLMs with Ollama.                                                   | `chat_lcel.py`, `notes.txt`.                          | Multi-turn chats. | Context loss. |
| `chroma_db`       | Vector Stores (Chroma)                  | Store embeddings.                                                                  | `chroma_setup.py`, `notes.txt`.                       | Persist data. | Index corruption. |

## Complementary Files
- `.gitignore`: Excludes sensitive files (e.g., `venv`, `.env`).
- `README.md`: High-level overview; this wiki provides expanded enterprise documentation.
- `requirements.txt`: Dependency manifest for reproducible builds.
- Sample Assets: `Titanic-Dataset.csv`, `notes.txt`, `sample.pdf`, `sample_data.txt`, `test.py`—for validation and prototyping.

## Additional Resources
- [Official LangChain Documentation](https://python.langchain.com/docs/)
- [Ollama Documentation](https://github.com/ollama/ollama)
- [LangChain + Ollama Tutorials](https://www.youtube.com/results?search_query=langchain+ollama+tutorial)
- Community Forums: [Reddit r/LangChain](https://www.reddit.com/r/LangChain/)

## Contributing
To maintain enterprise standards, fork the repository and submit pull requests for enhancements (e.g., additional Ollama examples, security audits). Follow conventional commit messages and include unit tests where applicable.

## In-Depth Conceptual Breakdown
LangChain abstracts LLM development complexities into modular components, promoting reusability and scalability. This repository exemplifies this through categorization:
- **Basic Interactions**: Prompts and messages for input handling.
- **Data Management**: Embeddings and vector stores for semantic operations.
- **Advanced Features**: RAG and tools for context-aware, action-oriented applications.
- **Ollama's Role**: Facilitates local, compliant LLM deployments, reducing latency and external dependencies.

Folders contain executable `.py` scripts and `.txt` notes for documentation, ensuring knowledge transfer in enterprise teams.

## Detailed Folder Explanations
Each folder is documented with purpose, importance, usage, examples, extensions, pitfalls, and tips for enterprise adoption.

### Prompts Folder
Prompts are foundational for LLM interactions, enabling dynamic input crafting.

**Why It's Important**: Controls response quality; templates ensure consistency across enterprise applications.

**Detailed Usage**: Leverage `PromptTemplate` for parameterization.

**Example Code**:
```python
from langchain.prompts import PromptTemplate

template = PromptTemplate(input_variables=["topic", "style"], template="Explain {topic} in a {style} way.")
prompt = template.format(topic="LangChain", style="humorous")
from langchain_ollama import ChatOllama
model = ChatOllama(model="mistral")
print(model.invoke(prompt).content)
```

**Advanced Extensions**: Few-shot prompting; conditional selectors.

**Common Pitfalls**: Vague prompts causing hallucinations; token overflows.

**Experiment Tips**: Iterate variations; document in `notes.txt`; use Ollama for rapid prototyping.

### Messages Folder
Manages conversational schemas for context preservation.

**Why It's Important**: Ensures coherent, stateful dialogues in enterprise chat systems.

**Detailed Usage**: Construct message arrays.

**Example Code**:
```python
from langchain.schema import SystemMessage, HumanMessage
messages = [SystemMessage(content="You are an expert in AI."), HumanMessage(content="What is Ollama?")]
from langchain_ollama import ChatOllama
model = ChatOllama(model="mistral")
print(model.invoke(messages).content)
```

**Advanced Extensions**: Incorporate AI messages; integrate memory modules.

**Common Pitfalls**: Role mismatches; excessive history leading to token limits.

**Experiment Tips**: Simulate multi-turn scenarios; explore truncation techniques.

### chatmodel Folder
Handles conversational LLMs, with emphasis on Ollama.

**Why It's Important**: Supports interactive applications; Ollama ensures enterprise-grade local execution.

**Detailed Usage**: Instantiate `ChatOllama`.

**Example Code**:
```python
from langchain_ollama import ChatOllama
model = ChatOllama(model="mistral", temperature=0.5)
response = model.invoke("Tell a story about AI.")
print(response.content)
```

**Streaming Example**:
```python
for chunk in model.stream("Continue the story..."):
    print(chunk.content, end="", flush=True)
```

**Async Example**:
```python
import asyncio
async def async_chat():
    response = await model.ainvoke("Async hello!")
    print(response.content)
asyncio.run(async_chat())
```

**Advanced Extensions**: Tool binding; structured outputs.

**Common Pitfalls**: Missing server (`ollama serve`); unp pulled models.

**Experiment Tips**: Tune parameters; benchmark against cloud alternatives.

### EmbeddingModel Folder
Generates vector representations for text.

**Why It's Important**: Underpins semantic search and RAG in enterprise knowledge systems.

**Detailed Usage**: Use Ollama or external providers.

**Example Code**:
```python
from langchain_ollama import OllamaEmbeddings
embeddings = OllamaEmbeddings(model="mistral")
vector = embeddings.embed_query("LangChain with Ollama")
print(vector[:5])
```

**Advanced Extensions**: Hybrid models; dimensionality reduction.

**Common Pitfalls**: Vector size impacting performance; store mismatches.

**Experiment Tips**: Embed datasets; compute cosine similarities.

### Output_Parsers Folder
Structures LLM outputs for usability.

**Why It's Important**: Ensures parsable, reliable responses in enterprise integrations.

**Detailed Usage**: Employ Pydantic-based parsers.

**Example Code**:
```python
from langchain.output_parsers import PydanticOutputParser
from pydantic import BaseModel, Field
class Joke(BaseModel):
    setup: str = Field(description="Joke setup")
    punchline: str = Field(description="Punchline")
parser = PydanticOutputParser(pydantic_object=Joke)
```

**Advanced Extensions**: Custom regex parsers.

**Common Pitfalls**: Format non-adherence; validation failures.

**Experiment Tips**: Validate with `test.py`; refine prompts.

### Structured Output Folder
Enforces schema-compliant outputs.

**Why It's Important**: Critical for API interoperability in enterprise ecosystems.

**Detailed Usage**: Utilize `with_structured_output`.

**Example Code**:
```python
from langchain_ollama import ChatOllama
from pydantic import BaseModel
class Fact(BaseModel):
    fact: str
    source: str
model = ChatOllama(model="mistral").with_structured_output(Fact)
out = model.invoke("A fact about space.")
print(out)
```

**Advanced Extensions**: JSON mode enforcement.

**Common Pitfalls**: Model non-compliance; schema complexity.

**Experiment Tips**: Extract structured data; error handling.

### Chain Folder
Orchestrates sequential components.

**Why It's Important**: Enables multi-step workflows for complex enterprise tasks.

**Detailed Usage**: Compose with LCEL.

**Example Code**:
```python
from langchain_ollama import ChatOllama
from langchain.prompts import PromptTemplate
prompt = PromptTemplate.from_template("Explain {topic}.")
model = ChatOllama(model="mistral")
chain = prompt | model
print(chain.invoke({"topic": "Ollama"}).content)
```

**Advanced Extensions**: Parallel execution; retry mechanisms.

**Common Pitfalls**: Component ordering; token accumulation.

**Experiment Tips**: Profile with Ollama; scale to production.

### Runnables Folder
Supports composable, branched workflows.

**Why It's Important**: Adds conditional logic for adaptive enterprise applications.

**Detailed Usage**: Implement `RunnableBranch`.

**Example Code**:
```python
from langchain_core.runnables import RunnableBranch, RunnableLambda
branch = RunnableBranch(
    (lambda x: "joke" in x, joke_chain),
    default_chain
)
result = branch.invoke("Tell a joke.")
```

**Advanced Extensions**: Custom lambdas.

**Common Pitfalls**: Logic errors; loops.

**Experiment Tips**: Simulate decisions; integrate Ollama.

### chroma_db Folder
Configures vector databases for embeddings.

**Why It's Important**: Provides persistent storage for scalable enterprise search.

**Detailed Usage**: Initialize from documents.

**Example Code**:
```python
from langchain.vectorstores import Chroma
from langchain_ollama import OllamaEmbeddings
embeddings = OllamaEmbeddings(model="mistral")
db = Chroma.from_documents(docs, embeddings)
results = db.similarity_search("Query")
```

**Advanced Extensions**: Persistent directories; hybrid queries.

**Common Pitfalls**: Embedding inconsistencies; storage limits.

**Experiment Tips**: Benchmark queries; use sample data.

### Rag Components Folder
Assembles RAG pipelines.

**Why It's Important**: Enhances LLM accuracy with external data in enterprise knowledge bases.

**Detailed Usage**: Configure retrievers.

**Example Code**:
```python
from langchain.retrievers.multi_query import MultiQueryRetriever
from langchain_ollama import ChatOllama
model = ChatOllama(model="mistral")
retriever = MultiQueryRetriever.from_llm(llm=model, vectorstore=db)
docs = retriever.get_relevant_documents("Query")
```

**Advanced Extensions**: Contextual compression.

**Common Pitfalls**: Retrieval irrelevance; persistent hallucinations.

**Experiment Tips**: Evaluate metrics; refine with chroma.

### Tools Folder
Integrates external APIs and functions.

**Why It's Important**: Empowers agents for real-world actions in enterprise automation.

**Detailed Usage**: Bind tools to models.

**Example Code**:
```python
from langchain.tools import tool
from langchain_ollama import ChatOllama
@tool
def search(query: str) -> str:
    return "Results..."
model = ChatOllama(model="mistral").bind_tools([search])
resp = model.invoke("Search for AI news.")
print(resp.tool_calls)
```

**Advanced Extensions**: Custom toolsets; agent executors.

**Common Pitfalls**: Invocation failures; security vulnerabilities.

**Experiment Tips**: Develop agents; validate with Ollama.

### Sample Data Folder
Supplies datasets for testing.

**Why It's Important**: Enables realistic prototyping in enterprise environments.

**Detailed Usage**: Load via document loaders.

**Example Code**:
```python
from langchain.document_loaders import CSVLoader
loader = CSVLoader("Titanic-Dataset.csv")
docs = loader.load()
```

**Advanced Extensions**: Text splitters for chunking.

**Common Pitfalls**: Encoding errors; oversized files.

**Experiment Tips**: Preprocess; pair with embeddings.

### Mini_projects Folder
Hosts integrated applications.

**Why It's Important**: Demonstrates end-to-end solutions for enterprise proof-of-concepts.

**Detailed Usage**: Combine modules.

**Example Project: Ollama RAG Chatbot**:
```python
chain = prompt | retriever | model
response = chain.invoke("Question")
```

**Advanced Extensions**: UI deployment (e.g., Streamlit).

**Common Pitfalls**: Integration issues; scalability bottlenecks.

**Experiment Tips**: Iterate incrementally; leverage Ollama for testing.

## Best Practices and Tips
- **Security**: Always use `.env` for keys; audit Ollama for compliance.
- **Testing**: Run scripts modularly; integrate CI/CD via `.github`.
- **Debugging**: Utilize `.vscode` for consistent enterprise workflows.
- **Scalability**: Monitor resource usage; consider containerization.
- **Documentation**: Update `notes.txt` for team knowledge sharing.
- **Exploration**: Refer to official docs for production extensions.