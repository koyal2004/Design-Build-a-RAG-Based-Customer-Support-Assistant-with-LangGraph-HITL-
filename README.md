# RAG Customer Support Assistant
### LangGraph + ChromaDB + HITL — Complete Implementation

---

## Project Structure

```
rag_customer_support/
├── document_processor.py   # PDF loading + chunking
├── embedder.py             # sentence-transformers wrapper
├── vector_store.py         # ChromaDB read/write
├── retriever.py            # embed query + search + confidence
├── llm_client.py           # OpenAI / Ollama LLM calls
├── hitl.py                 # Human-in-the-Loop escalation queue
├── graph.py                # LangGraph workflow (all nodes + edges)
├── ingest.py               # CLI: ingest PDFs into knowledge base
├── api.py                  # FastAPI REST server
├── cli.py                  # Interactive terminal chat
├── requirements.txt
└── .env.example
```

---

## Setup

### 1. Clone & install dependencies

```bash
git clone <your-repo>
cd rag_customer_support

python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate

pip install -r requirements.txt
```

### 2. Configure environment

```bash
cp .env.example .env
# Edit .env and set your OPENAI_API_KEY
```

**Using Ollama instead of OpenAI (free, local)?**
```bash
# Install Ollama: https://ollama.ai
ollama pull llama3
# In .env set:
# LLM_PROVIDER=ollama
```

---

## Quick Start

### Step 1 — Ingest your PDF knowledge base

```bash
python ingest.py path/to/your_support_document.pdf

# Multiple PDFs:
python ingest.py docs/faq.pdf docs/policy.pdf docs/manual.pdf

# Clear and re-ingest:
python ingest.py --clear docs/faq.pdf
```

Output:
```
✓  faq.pdf                                  47 chunks (3.2s)
✓  policy.pdf                               31 chunks (1.8s)

  Total chunks in knowledge base: 78
```

### Step 2A — Chat via CLI

```bash
python cli.py
```

```
╔══════════════════════════════════════════════════════╗
║     RAG Customer Support Assistant  v1.0             ║
╚══════════════════════════════════════════════════════╝

You: What is the return policy?

✓ Answer:
  You may return items within 30 days of purchase with original receipt.
  Electronics must be unopened. For defective items, contact support within 7 days.

  Sources:
    • policy.pdf — Page 4 (score: 0.91)

  [confidence=0.87 | intent=factual | route=answer]

You: I am furious, your product broke after 2 days and I want a refund NOW

⚠  Escalated to Human Agent
  Ticket ID : a3f8b2c1-...
  Reason    : intent=complaint, confidence=0.72
```

### Step 2B — Run the REST API

```bash
python api.py
# API docs: http://localhost:8000/docs
```

#### Ingest via API
```bash
curl -X POST http://localhost:8000/api/ingest \
  -F "file=@docs/faq.pdf"
```

#### Query via API
```bash
curl -X POST http://localhost:8000/api/query \
  -H "Content-Type: application/json" \
  -d '{"query": "What is the return policy?"}'
```

Response:
```json
{
  "query_id": "qry_abc123",
  "session_id": "sess_xyz",
  "question": "What is the return policy?",
  "answer": "Items can be returned within 30 days...",
  "route": "answer",
  "confidence": 0.87,
  "intent": "factual",
  "sources": [{"source": "policy.pdf", "page": 4, "score": 0.91}],
  "escalation_id": null
}
```

#### View HITL queue
```bash
curl http://localhost:8000/api/hitl/queue
```

#### Agent resolves a ticket
```bash
curl -X POST http://localhost:8000/api/hitl/TICKET_ID/respond \
  -H "Content-Type: application/json" \
  -d '{
    "agent_id": "agent_007",
    "response": "I sincerely apologize. Your refund of $49.99 has been processed and will appear in 3-5 business days.",
    "notes": "Defective product escalation — expedited refund approved."
  }'
```

---

## How It Works

### LangGraph Workflow

```
input_node
    ↓
retrieve_node   ← queries ChromaDB with embedded question
    ↓
classify_node   ← detects: factual | complaint | complex | urgent
    ↓
generate_node   ← builds RAG prompt → calls LLM
    ↓
route_node      ← evaluates confidence + intent + LLM response
    ↓
  [answer]──────────→ respond_node → final answer ✓
  [escalate]→ escalate_node → [GRAPH PAUSES]
                  ↓
              human_node  ← agent submits response via API
                  ↓
              respond_node → agent-verified answer ✓
```

### Routing Rules (route_node)

| Condition | Route |
|-----------|-------|
| confidence < 0.70 | ESCALATE |
| No chunks retrieved | ESCALATE |
| intent == complaint or urgent | ESCALATE |
| LLM says "INSUFFICIENT_CONTEXT" | ESCALATE |
| Complex keywords in query | ESCALATE |
| Everything passes | ANSWER |

---

## Configuration Reference

| Variable | Default | Description |
|----------|---------|-------------|
| `LLM_PROVIDER` | `openai` | `openai` or `ollama` |
| `OPENAI_MODEL` | `gpt-4o` | OpenAI model name |
| `EMBEDDING_MODEL` | `all-MiniLM-L6-v2` | sentence-transformers model |
| `CHUNK_SIZE` | `512` | Characters per chunk |
| `CHUNK_OVERLAP` | `64` | Overlap between chunks |
| `RETRIEVAL_K` | `5` | Top-k chunks to retrieve |
| `CONFIDENCE_THRESHOLD` | `0.70` | Below this → escalate |
| `HITL_BACKEND` | `file` | `file` or `redis` |

---

## Testing

```bash
# Run a quick smoke test (no API key needed — uses mock LLM)
python -c "
from document_processor import DocumentProcessor
p = DocumentProcessor()
# Create a test PDF first, then:
# chunks = p.process('test.pdf')
# print(f'Chunks: {len(chunks)}')
print('DocumentProcessor loaded OK')

from embedder import Embedder
e = Embedder()
vec = e.embed_query('test query')
print(f'Embedding dim: {len(vec)}')

from vector_store import VectorStore
vs = VectorStore()
print(f'ChromaDB count: {vs.count()}')
print('All components OK!')
"
```
