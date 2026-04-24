# O.T.T.O - Smart Society Assistant Chatbot 🤖

An intelligent chatbot assistant for Smart Society management, powered by **RAG (Retrieval Augmented Generation)** technology. O.T.T.O helps residents get instant answers about society rules, facilities, services, and procedures.

![Python](https://img.shields.io/badge/Python-3.11-blue)
![FastAPI](https://img.shields.io/badge/FastAPI-Latest-green)
![LangChain](https://img.shields.io/badge/LangChain-AI-orange)

---

## 🌟 Features

- **🔍 Intelligent Search**: Uses ChromaDB vector database for semantic document retrieval
- **🧠 AI-Powered Responses**: Leverages Groq's Llama 3.3 70B model for natural language understanding
- **⚡ Fast API**: Built with FastAPI for high-performance async operations
- **🎨 Modern UI**: Clean, responsive chat interface with glassmorphism design
- **📚 Knowledge Base**: Comprehensive information about society operations, facilities, and policies
- **💬 Natural Conversations**: Supports greetings, follow-ups, and context-aware responses

---

## 🏗️ Architecture

```
┌─────────────┐      ┌──────────────┐      ┌─────────────┐
│   Web UI    │ ──>  │  FastAPI     │ ──>  │  RAG Engine │
│ (index.html)│ <──  │  Backend     │ <──  │             │
└─────────────┘      └──────────────┘      └─────────────┘
                            │                      │
                            │                      ▼
                            │              ┌─────────────┐
                            │              │  ChromaDB   │
                            │              │  (Vectors)  │
                            │              └─────────────┘
                            ▼                      │
                     ┌──────────────┐              │
                     │  Groq LLM    │ <────────────┘
                     │  (Llama 3.3) │
                     └──────────────┘
```

**Flow:**
1. User sends a question via web interface
2. FastAPI receives the request at `/ask` endpoint
3. RAG Engine retrieves relevant documents from ChromaDB
4. Context + Query sent to Groq LLM
5. AI-generated response returned to user

For detailed architecture, see [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)

---

## 🚀 Quick Start

### Prerequisites
- Python 3.11+
- UV package manager (recommended) or pip
- Groq API key

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd ChatBot
   ```

2. **Install dependencies**
   ```bash
   # Using UV (recommended)
   uv sync
   
   # Or using pip
   pip install -r requirements.txt
   ```

3. **Set up API key**
   
   Update the `GROQ_API_KEY` in `main.py` (line 23) with your key from [Groq Console](https://console.groq.com)

4. **Run the backend**
   ```bash
   python main.py
   ```
   Server starts at `http://127.0.0.1:8000`

5. **Open the frontend**
   
   Open `index.html` in your browser or serve it with:
   ```bash
   python -m http.server 3000
   ```

For detailed setup instructions, see [docs/SETUP.md](docs/SETUP.md)

---

## 📁 Project Structure

```
ChatBot/
├── main.py                 # FastAPI backend with RAG engine
├── index.html              # Web chat interface
├── requirements.txt        # Python dependencies
├── pyproject.toml          # UV project configuration
│
├── Data/                   # Knowledge base and vector database
│   ├── md/                 # Markdown documents (society info)
│   └── vectorstore/        # ChromaDB vector database
│
├── notebook/               # Development notebooks
│   ├── brain.ipynb         # RAG engine development
│   └── ingest.ipynb        # Data ingestion pipeline
│
└── docs/                   # Documentation (generated)
    ├── ARCHITECTURE.md
    ├── SETUP.md
    ├── MAIN_PY.md
    └── ...
```

---

## 🛠️ Technology Stack

| Component | Technology | Purpose |
|-----------|-----------|---------|
| **Backend** | FastAPI | High-performance async API |
| **AI/LLM** | Groq (Llama 3.3 70B) | Natural language generation |
| **Vector DB** | ChromaDB | Semantic document search |
| **Embeddings** | HuggingFace (all-MiniLM-L6-v2) | Text vectorization |
| **Framework** | LangChain | RAG orchestration |
| **Frontend** | HTML/CSS/JS | Chat interface |
| **Package Manager** | UV | Fast dependency management |

---

## 📖 Documentation

- **[Architecture Guide](docs/ARCHITECTURE.md)** - System design and data flow
- **[Setup Guide](docs/SETUP.md)** - Detailed installation and configuration
- **[Backend Documentation](docs/MAIN_PY.md)** - `main.py` code walkthrough
- **[Frontend Documentation](docs/INDEX_HTML.md)** - UI components and styling
- **[API Reference](docs/API_REFERENCE.md)** - Endpoint specifications
- **[Developer Guide](docs/DEVELOPER_GUIDE.md)** - Contributing and development workflow
- **[Notebooks Guide](notebook/README.md)** - Jupyter notebooks overview

---

## 🔌 API Usage

### POST /ask

Send a question to O.T.T.O

**Request:**
```json
{
  "prompt": "What are the swimming pool timings?"
}
```

**Response:**
```json
{
  "answer": "The swimming pool is open from 6:00 AM to 10:00 PM daily...",
  "status": "success"
}
```

See [docs/API_REFERENCE.md](docs/API_REFERENCE.md) for complete API documentation.

---

## 🎯 Use Cases

- **Residents**: Get instant answers about society rules, amenities, and services
- **Security**: Quick access to visitor policies and emergency procedures
- **Management**: Automated responses to common queries
- **New Residents**: Onboarding information and facility details

---

## 🧪 Development

### Running Notebooks

The `notebook/` directory contains development notebooks:

```bash
# Start Jupyter
jupyter notebook

# Open notebooks
# - brain.ipynb: RAG engine testing
# - ingest.ipynb: Data ingestion workflow
```

### Adding New Documents

1. Add markdown files to `Data/md/`
2. Run `ingest.ipynb` to update vector database
3. Restart `main.py` to load new data

---

## 🤝 Contributing

We welcome contributions! Please see [docs/DEVELOPER_GUIDE.md](docs/DEVELOPER_GUIDE.md) for:
- Code style guidelines
- Development workflow
- Testing procedures
- Pull request process

---

## 📝 License

This project is part of a Final Year Project (FYP) at DSU.

---

## 🙋 Support

For questions or issues:
- Check the [documentation](docs/)
- Review existing issues
- Contact the development team

---

## 🔮 Future Enhancements

- Multi-language support (Urdu, English)
- Voice input/output
- Image understanding
- Sentiment analysis
- Analytics dashboard
- Mobile app integration

---
