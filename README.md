# AI PDF Chatbot - RAG Document Search

An intelligent PDF chatbot that uses RAG (Retrieval-Augmented Generation) to answer questions about your uploaded documents. Built with LangChain, LangGraph, Next.js, and Supabase.

## Author

**Developed by:** [Your Name]

---

## Tech Stack

| Component | Technology |
| --------- | ---------- |
| **Frontend** | Next.js 14, React, Tailwind CSS |
| **Backend** | Node.js, TypeScript, LangGraph |
| **AI/LLM** | OpenAI GPT, LangChain |
| **Vector Store** | Supabase (PostgreSQL + pgvector) |
| **Build Tool** | Turborepo, Yarn |

---

## Features

- **PDF Document Ingestion** - Upload and process PDF files, extract text, and store vector embeddings
- **Semantic Search** - Retrieve relevant document chunks using vector similarity search
- **AI-Powered Chat** - Get accurate answers based on your document context using OpenAI
- **Real-time Streaming** - Responses stream in real-time for better UX
- **Source References** - View which parts of your documents were used to generate answers

---

## Project Structure

```text
backend/                 # LangGraph backend service
  src/
    ingestion_graph/     # PDF processing & embedding
    retrieval_graph/     # Question answering logic
    shared/              # Shared utilities & config
  langgraph.json
frontend/                # Next.js web application
  app/                   # App router pages & API routes
  components/            # React UI components
  lib/                   # Utility functions
package.json             # Monorepo configuration
```

---

## Prerequisites

- **Node.js** v18+ (v20 recommended)
- **Yarn** package manager
- **Supabase** account with vector store configured
- **OpenAI** API key

---

## Installation

1. **Install dependencies:**

   ```bash
   yarn install
   ```

2. **Configure Backend environment** - Create `backend/.env`:

   ```env
   OPENAI_API_KEY=your-openai-api-key
   SUPABASE_URL=your-supabase-url
   SUPABASE_SERVICE_ROLE_KEY=your-supabase-key
   ```

3. **Configure Frontend environment** - Create `frontend/.env`:

   ```env
   NEXT_PUBLIC_LANGGRAPH_API_URL=http://localhost:2024
   LANGGRAPH_INGESTION_ASSISTANT_ID=ingestion_graph
   LANGGRAPH_RETRIEVAL_ASSISTANT_ID=retrieval_graph
   ```

---

## How to Run

### Step 1: Start the Backend

```bash
cd backend
yarn langgraph:dev
```

This starts the LangGraph server on `http://localhost:2024`

### Step 2: Start the Frontend

```bash
cd frontend
yarn dev
```

This starts the Next.js app on `http://localhost:3000`

### Step 3: Use the Application

1. Open `http://localhost:3000` in your browser
2. Upload a PDF file using the paperclip icon
3. Wait for the document to be processed
4. Ask questions about your document in the chat

---

## Available Scripts

| Command | Description |
| ------- | ----------- |
| `yarn install` | Install all dependencies |
| `yarn build` | Build both frontend and backend |
| `yarn lint` | Run linting on all packages |

### Backend Scripts

| Command | Description |
| ------- | ----------- |
| `yarn langgraph:dev` | Start LangGraph dev server |
| `yarn build` | Compile TypeScript |
| `yarn test` | Run tests |

### Frontend Scripts

| Command | Description |
| ------- | ----------- |
| `yarn dev` | Start Next.js dev server |
| `yarn build` | Build for production |
| `yarn start` | Start production server |

---

## License

MIT License
