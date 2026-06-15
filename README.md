# Graph-RAG-System-for-Multi-Score-Intelligence-Root-Cause-Mapping
A local, fully offline Graph RAG pipeline that transforms unstructured mechanical and robotics specifications into a searchable knowledge graph. Built with LangChain, Neo4j, and Ollama for multi-hop reasoning without external API dependencies.

Graph-RAG is an advanced Retrieval-Augmented Generation system that moves beyond standard vector similarity search. By extracting deterministic entities and relationships from dense, unstructured technical documents (e.g., hardware specs, robotics manuals, system logs), it constructs a dynamic Knowledge Graph. This allows the system to perform complex "multi-hop" reasoning to answer intricate engineering queries with high accuracy.

The entire pipeline is designed to run entirely locally, ensuring zero data leakage for sensitive proprietary blueprints and specifications.

## ✨ Features
* **Fully Offline Execution:** Utilizes local LLMs via Ollama (Llama 3 / Mistral) and local HuggingFace embeddings, ensuring strict data privacy.
* **Knowledge Graph Construction:** Automatically parses text into JSON-structured triplets `(Node)->[EDGE]->(Node)` and injects them into a local Neo4j database.
* **Multi-Hop Reasoning:** Bypasses the "lost in the middle" problem of standard RAG by traversing semantic graph edges to connect disparate technical facts.
* **Modular, Non-Destructive Architecture:** Developed cell-by-cell in Jupyter Notebooks to ensure transparent data ingestion, easy debugging, and safe iteration without destructive code overwrites.

## 🛠️ Tech Stack
* **Language:** Python 3.12
* **Graph Database:** Neo4j (Desktop version)
* **Orchestration:** LangChain & LangGraph
* **Local Inference:** Ollama 
* **Environment:** Optimized for Windows 11 execution

## 🚀 Installation & Setup

Ensure you have [Ollama](https://ollama.com/) and [Neo4j Desktop](https://neo4j.com/download/) installed and running locally. 

**1. Clone the repository**
```bash
git clone [https://github.com/YourUsername/MechGraph-RAG.git](https://github.com/YourUsername/MechGraph-RAG.git)
cd MechGraph-RAG

```

**2. Set up the virtual environment**
Using PowerShell on Windows:

```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1

```

**3. Install dependencies**

```bash
pip install -r requirements.txt

```

*(Dependencies include `langchain`, `langchain-community`, `langchain-openai`, `langchain-experimental`, `neo4j`, `jupyter`, and `tiktoken`)*

**4. Configure Neo4j Credentials**
Create a `.env` file in the root directory and add your local Neo4j desktop connection details:

```env
NEO4J_URI=bolt://localhost:7687
NEO4J_USERNAME=neo4j
NEO4J_PASSWORD=your_secure_password

```

## 🧠 Usage & Pipeline Execution

The system is split into modular Jupyter Notebooks to allow step-by-step execution and verification:

1. **`01_environment_and_db_test.ipynb`**: Initializes the Neo4j connection and verifies the local Ollama inference status.
2. **`02_ingestion_and_extraction.ipynb`**: Reads raw engineering text files, utilizes LangChain few-shot prompting to extract entity-relationship triplets, and structures them into valid JSON.
3. **`03_graph_construction.ipynb`**: Dynamically generates Cypher queries to inject the extracted JSON triplets into the Neo4j graph without duplicating nodes.
4. **`04_retrieval_and_generation.ipynb`**: The chat interface. Takes a natural language query, extracts focal nodes, traverses the graph via LangChain, and feeds the specific sub-graph context into the local LLM for a synthesized answer.

## 🤝 Contributing

Contributions are welcome! Please ensure any pull requests adhere to the non-destructive development philosophy—extend functionality without breaking the core local extraction logic.

## 📄 License

[MIT License](https://www.google.com/search?q=LICENSE)

```

```
