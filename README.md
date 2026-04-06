# 🤖 SuperAgent

> **Enterprise-Grade AI Chat Application with Retrieval-Augmented Generation & External Tool Integration**

<div align="center">

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Node.js](https://img.shields.io/badge/Node.js-20+-green.svg)](https://nodejs.org/)
[![Python](https://img.shields.io/badge/Python-3.9+-blue.svg)](https://www.python.org/)
[![Next.js](https://img.shields.io/badge/Next.js-16.1+-black.svg)](https://nextjs.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.110+-green.svg)](https://fastapi.tiangolo.com/)
[![Status](https://img.shields.io/badge/Status-Active%20Development-brightgreen.svg)](#)

</div>

---

## 📋 Table of Contents

- [Overview](#overview)
- [✨ Key Features](#-key-features)
- [🏗️ Architecture](#-architecture)
- [🛠️ Tech Stack](#-tech-stack)
- [📦 Project Structure](#-project-structure)
- [🚀 Quick Start](#-quick-start)
- [⚙️ Configuration](#-configuration)
- [📚 Usage](#-usage)
- [🔌 API Documentation](#-api-documentation)
- [🤝 Contributing](#-contributing)
- [📄 License](#-license)

---

## Overview

**SuperAgent** is a sophisticated AI-powered chat application that combines the power of Large Language Models with Retrieval-Augmented Generation (RAG) and external tool integration. It provides a seamless interface for users to interact with AI while leveraging custom knowledge bases and executing external tools through Composio integration.

### 🎯 Use Cases
- 📄 **Document Intelligence** - Process and query PDFs with AI
- 🔍 **Knowledge Retrieval** - RAG-powered semantic search
- 🛠️ **Tool Orchestration** - Integrate external APIs and services
- 💬 **Multi-turn Conversations** - Maintain context across sessions
- 🎯 **Smart Assistance** - Context-aware AI responses

---

## ✨ Key Features

| Feature | Description |
|---------|-------------|
| 🧠 **Multi-LLM Support** | Seamless integration with multiple LLM providers (Google Gemini, OpenAI, etc.) |
| 📄 **PDF Processing** | Upload, parse, and semantically search PDF documents |
| 🔗 **RAG Capabilities** | Retrieve relevant context using ChromaDB vector embeddings |
| 🛠️ **Tool Integration** | Execute external tools and APIs via Composio |
| 💾 **Persistent Storage** | Conversation history and context management |
| 🌐 **Real-time Communication** | WebSocket support for live chat updates |
| 🎨 **Modern UI** | Responsive, intuitive interface built with React & Tailwind CSS |
| 📊 **RAG Analytics** | Monitor and optimize RAG performance metrics |
| 🔐 **Session Management** | Secure user sessions with unique IDs |
| ⚡ **Production-Ready** | Built with industry best practices and scalability in mind |

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    Frontend (Next.js)                       │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │  Chat UI     │  │ RAG Search   │  │ PDF Upload   │      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
└─────────────────┬───────────────────────────────────────────┘
                  │ WebSocket / HTTP
┌─────────────────▼───────────────────────────────────────────┐
│                 Backend (FastAPI)                           │
│  ┌───────────┐  ┌──────────────┐  ┌──────────────┐         │
│  │  Chat API │  │  RAG Engine  │  │  Composio    │         │
│  └─────┬─────┘  └──────┬───────┘  │  Integration │         │
│        │                │          └──────────────┘         │
│  ┌─────▼────────────────▼──────────────────────────┐        │
│  │        Service Layer                           │        │
│  │  ├─ LLM Service      ├─ RAG Service            │        │
│  │  ├─ PDF Service     ├─ Conversation Service    │        │
│  │  └─ Embeddings      └─ Tool Executor          │        │
│  └────────────┬──────────────────────────────────┘        │
└───────────────┼──────────────────────────────────────────────┘
                │
        ┌───────┴──────────┬──────────────┬───────────────┐
        │                  │              │               │
  ┌─────▼──┐        ┌─────▼──┐    ┌─────▼──┐      ┌────▼────┐
  │ LLM    │        │ChromaDB│    │ Composio│     │ Storage │
  │Provider│        │(Vector)│    │(Tools)  │     │(Conv)   │
  └────────┘        └────────┘    └─────────┘     └─────────┘
```

---

## 🛠️ Tech Stack

### Frontend
```
├─ Framework:       Next.js 16.1.6
├─ UI Library:      React 19.2.3
├─ Language:        TypeScript 5
├─ Styling:         Tailwind CSS 4 + Postprocessing
├─ Icons:           Lucide React
├─ State:           Native React Hooks + WebSocket
└─ Build Tool:      Next.js (Webpack/Turbopack)
```

### Backend
```
├─ Framework:       FastAPI 0.110+
├─ Runtime:         Python 3.9+
├─ ASGI Server:     Uvicorn
├─ Vector DB:       ChromaDB 1.0+
├─ LLM Routing:     LiteLLM 1.30+
├─ LLM Provider:    Google GenAI 1.0+
├─ Tool Platform:   Composio 0.7+
├─ Data Validation: Pydantic 2.0+
├─ PDF Processing:  Unstructured
├─ Embeddings:      LangChain + ChromaDB
└─ Async Support:   aiohttp, asyncio
```

### Database & Storage
```
├─ Vector Store:    ChromaDB (embeddings for RAG)
├─ Conversation:    Persistent storage (configurable backend)
└─ PDF Documents:   File-based storage
```

---

## 📦 Project Structure

```
SuperAgent/
│
├── superagent/                          # Frontend (Next.js)
│   ├── app/
│   │   ├── layout.tsx                   # Root layout
│   │   ├── page.tsx                     # Main chat page
│   │   ├── globals.css                  # Global styles
│   │   └── rag/
│   │       └── page.tsx                 # RAG management page
│   │
│   ├── components/
│   │   ├── chat/
│   │   │   ├── chat-layout.tsx          # Main chat layout
│   │   │   ├── chat-header.tsx          # Header component
│   │   │   ├── chat-input.tsx           # Message input
│   │   │   ├── chat-area.tsx            # Chat display area
│   │   │   ├── message-list.tsx         # Message rendering
│   │   │   ├── message-bubble.tsx       # Individual messages
│   │   │   ├── tool-activity.tsx        # Tool execution display
│   │   │   ├── pdf-upload-dialog.tsx    # PDF upload UI
│   │   │   ├── user-id-dialog.tsx       # User identification
│   │   │   └── welcome-screen.tsx       # Welcome UI
│   │   │
│   │   └── rag/
│   │       ├── PdfList.tsx              # PDF document list
│   │       ├── RagSearch.tsx            # RAG search interface
│   │       ├── RagIngest.tsx            # Document ingestion
│   │       ├── RagStats.tsx             # Statistics display
│   │       ├── RagHealth.tsx            # System health
│   │       └── constants.ts             # Local constants
│   │
│   ├── hooks/
│   │   └── use-websocket.ts             # WebSocket hook
│   │
│   ├── lib/
│   │   ├── constants.ts                 # App constants
│   │   ├── utils.ts                     # Utility functions
│   │   └── rag-api.ts                   # RAG API client
│   │
│   ├── types/
│   │   ├── chat.ts                      # Chat type definitions
│   │   └── rag.ts                       # RAG type definitions
│   │
│   ├── public/                          # Static assets
│   ├── package.json                     # Frontend dependencies
│   ├── tsconfig.json                    # TypeScript config
│   ├── next.config.ts                   # Next.js config
│   ├── tailwind.config.js               # Tailwind config
│   └── eslint.config.mjs                # ESLint config
│
└── superagent-backend/                  # Backend (FastAPI)
    ├── app/
    │   ├── config/
    │   │   ├── settings.py              # Configuration management
    │   │   └── __init__.py
    │   │
    │   ├── models/
    │   │   ├── chat.py                  # Chat data models
    │   │   ├── conversation.py          # Conversation models
    │   │   ├── rag.py                   # RAG models
    │   │   ├── composio.py              # Composio integration models
    │   │   └── __init__.py
    │   │
    │   ├── routes/
    │   │   ├── chat.py                  # Chat endpoints
    │   │   ├── rag.py                   # RAG endpoints
    │   │   ├── composio.py              # Tool execution endpoints
    │   │   ├── health.py                # Health check endpoints
    │   │   └── __init__.py
    │   │
    │   ├── services/
    │   │   ├── base/
    │   │   │   ├── base_service.py      # Base service class
    │   │   │   ├── base_llm_service.py  # LLM service base
    │   │   │   └── base_tool_service.py # Tool service base
    │   │   │
    │   │   ├── llm_service.py           # LLM provider routing
    │   │   ├── embedding_service.py     # Text embeddings
    │   │   ├── gemini_embedding_service.py # Google Gemini embeddings
    │   │   ├── chromadb_service.py      # Vector database operations
    │   │   ├── pdf_service.py           # PDF processing
    │   │   ├── conversation_service.py  # Conversation management
    │   │   ├── composio_service.py      # Tool integration
    │   │   ├── superagent_service.py    # Core orchestration
    │   │   ├── tool_executor.py         # Tool execution logic
    │   │   └── __init__.py
    │   │
    │   ├── telemetries/
    │   │   ├── logger.py                # Logging configuration
    │   │   └── __init__.py
    │   │
    │   └── __init__.py
    │
    ├── main.py                          # FastAPI application entry
    ├── requirements.txt                 # Python dependencies
    ├── run.bat                          # Windows run script
    └── readme.md                        # Backend documentation
```

---

## 🚀 Quick Start

### Prerequisites

- **Node.js** 18+ and npm/yarn
- **Python** 3.9+
- **pip** package manager
- **Git** for version control

### Frontend Setup

```bash
cd superagent

# Install dependencies
npm install

# Set up environment variables
cp .env.example .env.local
# Edit .env.local with your configuration

# Start development server
npm run dev

# Build for production
npm run build

# Run production server
npm start
```

The frontend will be available at `http://localhost:3000`

### Backend Setup

```bash
cd superagent-backend

# Create a virtual environment (recommended)
python -m venv venv

# Activate virtual environment
# On Windows:
venv\Scripts\activate
# On macOS/Linux:
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Set up environment variables
cp .env.example .env
# Edit .env with your configuration (API keys, model IDs, etc.)

# Run the backend server
python main.py

# Or use the provided script (Windows)
run.bat
```

The backend API will be available at `http://localhost:8000`

### Full Stack Development

```bash
# Terminal 1: Start Frontend
cd superagent
npm run dev

# Terminal 2: Start Backend
cd superagent-backend
python main.py
```

---

## ⚙️ Configuration

### Environment Variables

#### Backend (.env)
```env
# LLM Configuration
LLM_PROVIDER=google              # or openai, anthropic, etc.
LLM_API_KEY=your_api_key
LLM_MODEL=gemini-2.0-flash

# Embeddings
EMBEDDINGS_MODEL=gemini
EMBEDDINGS_API_KEY=your_api_key

# ChromaDB
CHROMA_HOST=localhost
CHROMA_PORT=8000
CHROMA_PERSIST_DIR=./chroma_db

# Composio (Tool Integration)
COMPOSIO_API_KEY=your_composio_key

# Server
HOST=0.0.0.0
PORT=8000
DEBUG=false

# CORS
ALLOWED_ORIGINS=http://localhost:3000
```

#### Frontend (.env.local)
```env
NEXT_PUBLIC_API_URL=http://localhost:8000
NEXT_PUBLIC_WS_URL=ws://localhost:8000
```

---

## 📚 Usage

### Chat Workflow

1. **Start Conversation** - Enter your unique user ID or generate one
2. **Send Message** - Type your query or context
3. **View Response** - AI responds with context-aware answers
4. **Export/Share** - Save or share conversation context

### RAG Workflow

1. **Upload PDF** - Navigate to RAG section and upload documents
2. **Automatic Ingestion** - System extracts text and creates embeddings
3. **Semantic Search** - Query documents using natural language
4. **Context Integration** - Retrieved context enhances AI responses

### Tool Integration

1. **Connect Tools** - Configure Composio tool integrations
2. **Execute Tools** - AI can invoke tools during conversations
3. **Monitor Activity** - Track tool execution and results
4. **Manage Permissions** - Control which tools are available

---

## 🔌 API Documentation

### Chat API

```
POST /api/chat/send
├─ Parameters:
│  ├─ user_id: string (unique identifier)
│  ├─ message: string (user message)
│  ├─ conversation_id: string (optional)
│  └─ include_context: boolean
└─ Response: { response: string, context: object, tools_used: array }

GET /api/chat/history/:conversation_id
├─ Parameters: conversation_id
└─ Response: { messages: array, metadata: object }

POST /api/chat/conversations
├─ Parameters: user_id, title, description
└─ Response: { conversation_id: string }
```

### RAG API

```
POST /api/rag/ingest
├─ Parameters:
│  ├─ file: FormData (PDF file)
│  └─ collection_name: string
└─ Response: { document_id: string, chunks: number }

POST /api/rag/search
├─ Parameters:
│  ├─ query: string
│  ├─ collection_name: string
│  └─ limit: integer (default: 5)
└─ Response: { results: array, scores: array }

GET /api/rag/collections
└─ Response: { collections: array }

DELETE /api/rag/documents/:doc_id
└─ Response: { status: string }
```

### Health API

```
GET /health
└─ Response: { status: string, services: object }

GET /api/health/rag
└─ Response: { vectordb_status: string, documents: number }
```

---

## 🤖 Core Services

### LLM Service
Abstracts multiple LLM providers using LiteLLM. Supports:
- Google Gemini
- OpenAI GPT
- Anthropic Claude
- And more...

### Embedding Service
Generates vector embeddings for documents and queries using:
- Google Gemini Embeddings API
- LangChain embeddings
- Configurable pooling strategies

### RAG Service
Retrieval-Augmented Generation engine using ChromaDB:
- Vector similarity search
- Chunk management
- Context ranking
- Document metadata indexing

### Composio Integration
External tool orchestration:
- Dynamic tool discovery
- Parameter mapping
- Result formatting
- Error handling

---

## 🧪 Testing

```bash
# Run backend tests
cd superagent-backend
pytest tests/

# Run frontend tests
cd superagent
npm test

# E2E testing
npm run test:e2e
```

---

## 📊 Performance Monitoring

The application includes built-in telemetry:

- **Request Logging** - Track API performance
- **RAG Metrics** - Monitor embedding and search performance
- **Tool Execution Tracking** - Track tool usage patterns
- **Error Logs** - Comprehensive error tracking

Access logs via: `app/telemetries/logger.py`

---

## 🔒 Security Considerations

- ✅ API key management via environment variables
- ✅ CORS configuration for cross-origin requests
- ✅ Input validation with Pydantic
- ✅ Session-based user isolation
- ✅ Rate limiting ready (implement per your needs)

---

## 🐳 Docker Support (Optional)

```dockerfile
# Frontend
docker build -f Dockerfile.frontend -t superagent-frontend .
docker run -p 3000:3000 superagent-frontend

# Backend
docker build -f Dockerfile.backend -t superagent-backend .
docker run -p 8000:8000 superagent-backend
```

---

## 📈 Roadmap

- [ ] Multi-modal document support (images, videos)
- [ ] Advanced conversation branching
- [ ] Custom embedding models
- [ ] Performance optimization & caching layer
- [ ] Advanced analytics dashboard
- [ ] User authentication & RBAC
- [ ] Mobile app support
- [ ] Conversation export (PDF, Markdown)

---

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

### Code Style
- Frontend: Follow ESLint & Prettier configuration
- Backend: Follow PEP 8 with pre-commit hooks

---

## 📞 Support & Community

- 📧 **Email**: support@superagent.dev
- 💬 **Discord**: [Join our community](https://discord.gg/superagent)
- 🐛 **Issues**: [GitHub Issues](https://github.com/yourusername/superagent/issues)
- 📖 **Documentation**: [Full Docs](https://docs.superagent.dev)

---

## 📄 License

This project is licensed under the **MIT License** - See [LICENSE](LICENSE) file for details.

---

<div align="center">

### Made with ❤️ by the SuperAgent Team

**[⬆ Back to Top](#-superagent)**

</div>
