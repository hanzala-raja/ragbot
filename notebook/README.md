# Jupyter Notebooks Guide

This folder contains Jupyter notebooks used for development, testing, and data ingestion for the O.T.T.O ChatBot project.

---

##📚 Notebooks Overview

| Notebook | Purpose | Description |
|----------|---------|-------------|
| **brain.ipynb** | RAG Development | Complete RAG pipeline with custom embeddings and ChromaDB integration |
| **ingest.ipynb** | Data Ingestion | Load markdown files and create vector database |

---

## 📓 brain.ipynb

**Purpose:** Full RAG system development and testing with custom classes

###Key Components

**1. Document Loading**
- Processes all markdown files in `Data/md/` folder
- Uses `UnstructuredMarkdownLoader`
- Loads 33 documents about Smart Society

**2. Text Splitting**
- Chunks documents for better retrieval
- Chunk size: 3000 characters
- Overlap: 500 characters

**3. Embedding Manager**
- Model: `all-MiniLM-L6-v2`
- Generates 384-dimensional embeddings
- Uses sentence-transformers

**4. Vector Store (ChromaDB)**
- Persistent storage in `Data/vectorstore/`
- Stores document embeddings
- Enables similarity search

**5. RAG Retrieval**
- Query-based document retrieval
- Returns top-k relevant documents
- Cosine similarity scoring

**6. LLM Integration**
- Uses Groq API (Llama 3.3 70B)
- Combines retrieved context with query
- Generates answers

### Usage

```bash
# Open notebook
jupyter notebook notebook/brain.ipynb

# Run all cells sequentially
# Cell 1: Import dependencies
# Cell 2: Load all markdown documents
# Cell 3: Define splitting function
# Cell 4: Split documents into chunks
# Cell 5-7: Setup embedding manager and vector store
# Cell 8: Process and store embeddings
# Cell 9: Define RAG retrieval class
# Cell 10-11: Test RAG pipeline
```

### Example Query

```python
answer = rag_simple(
    "What are the waste management rules?",
    rag_retriever,
    llm
)
print(answer)
```

---

## 📓 ingest.ipynb

**Purpose:** Simplified data ingestion workflow for updating the vector database

### Key Components

**1. Document Loading**
- Uses `DirectoryLoader` for batch processing
- Loads all `.md` files from `Data/md/`
- Preserves metadata

**2. Vector Database Creation**
- Uses LangChain's Chroma integration
- Simpler than brain.ipynb approach
- One-step database creation

### Usage

```bash
# Open notebook
jupyter notebook notebook/ingest.ipynb

# Run cells:
# Cell 1: Import Document class
# Cell 2: Create sample document (example)
# Cell 3: Load all markdown documents
# Cell 4: Create and persist vector database
```

### When to Use

Run `ingest.ipynb` when you:
- Add new markdown files to `Data/md/`
- Update existing documents
- Need to recreate the vector database
- Initial project setup

---

## 🔄 Workflow Comparison

### brain.ipynb (Advanced)
- ✅ Custom classes for each component
- ✅ Detailed control over pipeline
- ✅ Useful for experimentation
- ✅ Batch processing with memory management
- ⚠️ More complex

### ingest.ipynb (Simple)
- ✅ Quick database creation
- ✅ Minimal code
- ✅ LangChain's built-in methods
- ✅ Recommended for routine updates
- ⚠️ Less control

---

## 💻 Prerequisites

### Install Jupyter

```bash
pip install jupyter notebook ipykernel
```

### Install Dependencies

All required packages are in `requirements.txt`:
- langchain-community
- langchain-chroma
- langchain-huggingface
- langchain-groq
- sentence-transformers
- chromadb

---

## 🚀 Quick Start

### First Time Setup

```bash
# 1. Install Jupyter
pip install jupyter

# 2. Start Jupyter
jupyter notebook

# 3. Navigate to notebook/ folder

# 4. Open ingest.ipynb

# 5. Run all cells (Cell > Run All)

# 6. Wait for "✅ Database successfully saved" message
```

### Adding New Documents

```bash
# 1. Add .md files to Data/md/

# 2. Open ingest.ipynb

# 3. Run all cells to update vector database

# 4. Restart main.py to load new data
```

---

## 📊 Data Flow

```
Markdown Files (Data/md/)
    ↓
DirectoryLoader / UnstructuredMarkdownLoader
    ↓
LangChain Documents (with metadata)
    ↓
Text Splitting (optional - brain.ipynb)
    ↓
HuggingFace Embeddings (all-MiniLM-L6-v2)
    ↓
ChromaDB Vector Store (Data/vectorstore/)
    ↓
Used by main.py RAGEngine
```

---

## 🐛 Troubleshooting

### Issue: Kernel not found
**Solution:**
```bash
python -m ipykernel install --user --name=.venv
```

### Issue: Import errors
**Solution:**
```bash
# Make sure virtual environment is activated
.venv\Scripts\activate  # Windows
source .venv/bin/activate  # macOS/Linux

pip install -r requirements.txt
```

### Issue: ChromaDB errors
**Solution:**
- Delete `Data/vectorstore/` folder
- Run ingest.ipynb again

### Issue: Out of memory (brain.ipynb)
**Solution:**
- Reduce `batch_size` (line 582 in brain.ipynb)
- Process fewer documents at a time

---

## 📝 Customization

### Change Embedding Model

```python
# In both notebooks
embeddings = HuggingFaceEmbeddings(
    model_name="sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2"
)
```

### Adjust Chunk Size

```python
# In brain.ipynb
def split_docs(docs, chunk_size=2000, chunk_overlap=300):
    ...
```

### Change LLM Model

```python
# In brain.ipynb
llm = ChatGroq(
    groq_api_key=groq_api_key,
    model_name="mixtral-8x7b-32768",  # Faster option
    temperature=0.1,
    max_tokens=512
)
```

---

## 📚 Next Steps

After running the notebooks:
1. Verify vector database exists: `Data/vectorstore/`
2. Check database size: Should contain 33+ documents
3. Test with `main.py`: Run the backend
4. Ask questions via `index.html` frontend

---

## 🔗 Related Documentation

- [Main Backend (main.py)](../docs/MAIN_PY.md)
- [Data Directory Structure](../Data/README.md)
- [Setup Guide](../docs/SETUP.md)
- [Architecture Overview](../docs/ARCHITECTURE.md)

---

**For detailed notebook walkthroughs, see:**
- [Brain Notebook Guide](../docs/BRAIN_NOTEBOOK.md)
- [Ingest Notebook Guide](../docs/INGEST_NOTEBOOK.md)
