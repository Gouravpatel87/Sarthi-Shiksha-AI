# Sarthi Shiksha - System Design Document

## Architecture Overview

Sarthi Shiksha employs a free-tier and open-source architecture designed for cost-efficiency, accessibility, and low-latency responses. The system integrates free API services and open-source tools to deliver a voice-first AI assistant for rural scholarship access.

## High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        Interface Layer                          │
│  ┌──────────────────────┐      ┌──────────────────────┐        │
│  │   Telegram Bot API   │      │   Streamlit Web      │        │
│  │      (Free)          │      │      Portal          │        │
│  └──────────────────────┘      └──────────────────────┘        │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                      Orchestration Layer                        │
│                    FastAPI (Python)                             │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐         │
│  │   Webhook    │  │  Conversation│  │   Response   │         │
│  │   Handler    │  │  Orchestrator│  │   Generator  │         │
│  └──────────────┘  └──────────────┘  └──────────────┘         │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                          AI Layer                               │
│  ┌──────────────────────┐      ┌──────────────────────┐        │
│  │   Groq API (Free)    │      │   Bhashini API       │        │
│  │  - Llama 3.1 (LLM)   │      │  - Hindi STT/TTS     │        │
│  │  - Mixtral 8x7B      │      │  - MP Dialect        │        │
│  └──────────────────────┘      └──────────────────────┘        │
│  ┌──────────────────────┐                                      │
│  │ HuggingFace API      │                                      │
│  │ - Embeddings (Free)  │                                      │
│  └──────────────────────┘                                      │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                      Data Retrieval Layer                       │
│  ┌──────────────────────┐      ┌──────────────────────┐        │
│  │   Qdrant Cloud       │      │   Local File         │        │
│  │  (Free 1GB Tier)     │      │   System / GitHub    │        │
│  │  (Vector Database)   │      │  (Document Store)    │        │
│  └──────────────────────┘      └──────────────────────┘        │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                        Storage Layer                            │
│  ┌──────────────────────┐      ┌──────────────────────┐        │
│  │   MongoDB Atlas      │      │   Local Files        │        │
│  │  (Free 512MB Tier)   │      │  (Logs & Analytics)  │        │
│  └──────────────────────┘      └──────────────────────┘        │
└─────────────────────────────────────────────────────────────────┘
```

## Component Details

### 1. Interface Layer

#### 1.1 Telegram Bot API (Free)
- Primary interface for rural users with smartphone access
- Voice message support for hands-free interaction
- Text fallback for areas with poor voice quality
- Media sharing for document requirements and instructions
- Session management via Telegram user ID
- Delivery receipts and read confirmations
- 100% free with no usage limits

**Integration Points**:
- Telegram Bot API (completely free)
- Webhook endpoint: FastAPI server
- Bot creation via @BotFather on Telegram
- No phone number verification required for users

#### 1.2 Streamlit Web Portal
- Secondary interface for users with internet access
- Voice recording via browser microphone API
- Text input alternative
- Visual display of scheme cards and eligibility results
- Citation links to government sources
- Responsive design for mobile browsers

**Hosting**:
- Streamlit Community Cloud (free hosting)
- Railway.app or Render.com (free tier alternatives)
- GitHub Pages for static assets

### 2. Orchestration Layer (FastAPI Backend)

#### 2.1 FastAPI Application
**Hosting**: Railway.app / Render.com (Free Tier)
**Runtime**: Python 3.11
**Framework**: FastAPI with async support

**Endpoints**:
- `POST /webhook/telegram` - Telegram bot webhook
- `POST /api/query` - Web portal API
- `GET /api/schemes` - Scheme listing
- `GET /health` - Health check

#### 2.2 Webhook Handler Module
**Responsibilities**:
- Validate incoming webhook signatures from Telegram
- Extract voice/text message from Telegram payload
- Retrieve or create user session from MongoDB
- Route to appropriate processing pipeline
- Return immediate acknowledgment to Telegram

#### 2.3 Voice Processing Module
**Responsibilities**:
- Download voice file from Telegram servers
- Call Bhashini API for Hindi Speech-to-Text
- Handle dialect variations (MP-specific)
- Error handling for poor audio quality
- Pass transcribed text to Conversation Orchestrator

#### 2.4 Conversation Orchestrator Module
**Responsibilities**:
- Load conversation context from MongoDB
- Construct prompt for Groq API with system instructions
- Invoke RAG pipeline for relevant scheme retrieval
- Call Groq API (Llama 3.1) for response generation
- Implement hallucination detection logic
- Extract and validate citations
- Update conversation state in MongoDB

#### 2.5 RAG Pipeline Module
**Responsibilities**:
- Generate query embeddings using HuggingFace API
- Search Qdrant Cloud for relevant documents
- Retrieve top-k scheme documents (k=5)
- Rerank results based on relevance
- Return formatted context with source metadata

#### 2.6 Response Generator Module
**Responsibilities**:
- Format response for Telegram/Web interface
- Call Bhashini API for Text-to-Speech (Hindi)
- Store voice response temporarily
- Generate Telegram-compatible response payload
- Send response via Telegram Bot API
- Log interaction for analytics

### 3. AI Layer

#### 3.1 Groq API (Free Tier)
**Model**: Llama 3.1 70B or Mixtral 8x7B
**Use Case**: Conversational reasoning and response generation
**Free Tier**: 14,400 requests/day, 30 requests/minute

**Configuration**:
- Temperature: 0.3 (low for factual accuracy)
- Max tokens: 1024
- System prompt: Includes instructions for Hindi responses, citation requirements, and hallucination prevention

**Prompt Structure**:
```
System: You are Sarthi Shiksha, an AI assistant helping rural students in MP...
Context: [RAG-retrieved scheme documents]
Conversation History: [Last 5 turns]
User Query: [Transcribed Hindi text]
Instructions: Always cite sources, never hallucinate, respond in simple Hindi
```

**Why Groq**:
- Fastest inference speed (up to 750 tokens/sec)
- Free tier sufficient for MVP
- Excellent Hindi language support via Llama 3.1

#### 3.2 HuggingFace Inference API (Free)
**Model**: sentence-transformers/paraphrase-multilingual-mpnet-base-v2
**Use Case**: Generate vector embeddings for semantic search
**Free Tier**: 30,000 requests/month

**Configuration**:
- Input: Hindi text (user queries and scheme documents)
- Output: 768-dimensional vectors
- Batch processing for document ingestion
- Supports 50+ languages including Hindi

**Alternative**: 
- Local embedding with `sentence-transformers` library (completely free)
- Model: `ai4bharat/indic-bert` for better Hindi support

#### 3.3 Bhashini API Integration (Free)
**Service**: Government of India's Bhashini platform
**Capabilities**:
- Speech-to-Text (Hindi + MP dialect)
- Text-to-Speech (Hindi, natural voice)
- 100% free for Indian developers

**API Endpoints**:
- STT: `https://dhruva-api.bhashini.gov.in/services/inference/asr`
- TTS: `https://dhruva-api.bhashini.gov.in/services/inference/tts`

**Configuration**:
- Language: Hindi (hi)
- Dialect: Madhya Pradesh variant
- Audio format: WAV/MP3 (16kHz, mono)
- Free tier: Unlimited usage for non-commercial projects

**Registration**: 
- Sign up at bhashini.gov.in
- Get free API key via Bhashini portal

### 4. Data Retrieval Layer

#### 4.1 Qdrant Cloud (Free Tier)
**Service**: Managed vector database
**Free Tier**: 1GB storage, 1M vectors
**Index Configuration**:
- Dimensions: 768 (matching HuggingFace embeddings)
- Similarity metric: Cosine similarity
- Approximate k-NN algorithm: HNSW

**Document Schema**:
```json
{
  "id": "string",
  "vector": [768 dimensions],
  "payload": {
    "scheme_id": "string",
    "scheme_name": "string",
    "scheme_name_hindi": "string",
    "description": "string",
    "description_hindi": "string",
    "eligibility_criteria": "object",
    "benefits": "string",
    "application_process": "string",
    "source_url": "string",
    "last_updated": "timestamp",
    "metadata": "object"
  }
}
```

**Search Strategy**:
- Vector similarity search with filters
- Filters: Location (MP), active status, deadline
- Reranking based on user profile match
- Scroll API for batch retrieval

**Alternative**: 
- ChromaDB (self-hosted, completely free)
- Weaviate Cloud (free tier: 1GB)

#### 4.2 Document Storage
**Primary**: GitHub Repository
- `data/schemes-raw/`: Original PDFs and HTML from government portals
- `data/schemes-processed/`: Cleaned and chunked text documents
- Version control for scheme updates

**Secondary**: Local File System
- Voice files: Temporary storage, auto-delete after 24 hours
- Logs: Local JSON files with rotation

**Alternative**: 
- Cloudflare R2 (10GB free storage)
- Supabase Storage (1GB free)

### 5. Storage Layer

#### 5.1 MongoDB Atlas (Free Tier)
**Free Tier**: 512MB storage, shared cluster
**Collections**:

**conversation_sessions**:
- Index: `user_id` (Telegram user ID)
- Fields: session_id, conversation_history, user_profile, current_state, created_at
- TTL: 24 hours for inactive sessions

**user_profiles**:
- Index: `user_id` (unique)
- Fields: age, location, education, income_bracket, preferences, created_at
- Encryption: At rest (included in free tier)

**scheme_metadata**:
- Index: `scheme_id` (unique)
- Fields: name, category, state, last_synced, version, active
- Compound index: state + category for filtering

**Alternative**:
- PostgreSQL on Supabase (500MB free)
- CockroachDB Serverless (5GB free)

#### 5.2 Analytics Storage
**Primary**: Local JSON files
- Structured logging with rotation
- Daily aggregation scripts

**Alternative**:
- Google Sheets API (free, 10M cells)
- Supabase (PostgreSQL with free tier)
- Plausible Analytics (self-hosted, free)

### 6. Supporting Services

#### 6.1 FastAPI Built-in Features
- REST API endpoints for Telegram webhooks
- HTTP endpoints for Streamlit backend
- Request validation with Pydantic
- Rate limiting with slowapi middleware
- CORS handling

#### 6.2 Background Tasks
**Tool**: APScheduler (Python library)
**Use Case**: Scheduled tasks and workflows
- Daily scheme data refresh (Cron: 0 2 * * *)
- Weekly data quality checks
- Cleanup of old voice files
- Database backup

**Alternative**:
- GitHub Actions (free for public repos)
- Render.com Cron Jobs (free tier)

#### 6.3 Monitoring & Logging
**Tool**: Python logging + Loguru
- Structured JSON logging
- File rotation (daily, 7-day retention)
- Console output for debugging

**Metrics**:
- Response latency tracking
- Error rate monitoring
- API usage statistics

**Alternative**:
- Better Stack (free tier: 1GB/month)
- Sentry (free tier: 5K events/month)
- Grafana Cloud (free tier)

#### 6.4 Secrets Management
**Tool**: Environment variables + python-dotenv
- `.env` file for local development
- Railway/Render environment variables for production
- Never commit secrets to Git

**Alternative**:
- Doppler (free tier: 5 users)
- Infisical (open-source, self-hosted)

## Data Flow

### End-to-End Voice Query Flow

```
1. User sends voice message via Telegram
   ↓
2. Telegram servers store audio, send webhook to FastAPI
   ↓
3. Telegram webhook → FastAPI /webhook/telegram endpoint
   ↓
4. FastAPI downloads audio from Telegram, calls Bhashini STT API
   ↓
5. Hindi voice → Text transcription
   ↓
6. Conversation Orchestrator module invoked
   ↓
7. Load user session and conversation history from MongoDB
   ↓
8. Generate query embedding using HuggingFace API
   ↓
9. Search Qdrant Cloud for relevant schemes
   ↓
10. Retrieve top 5 matching scheme documents
   ↓
11. Construct prompt with context + user query
   ↓
12. Call Groq API (Llama 3.1) for response generation
   ↓
13. Validate response for hallucinations and citations
   ↓
14. Extract Hindi response text
   ↓
15. Call Bhashini TTS API for voice synthesis
   ↓
16. Store voice response temporarily (local/temp storage)
   ↓
17. Send response via Telegram Bot API
   ↓
18. Update conversation state in MongoDB
   ↓
19. Log interaction to local JSON files
   ↓
20. User receives voice/text response on Telegram
```

### Detailed Data Flow Diagram

```
┌─────────────┐
│   User      │
│ (Telegram)  │
└──────┬──────┘
       │ Voice Message (Hindi)
       ▼
┌─────────────────────┐
│  Telegram Bot API   │
│     (Free)          │
└──────┬──────────────┘
       │ Webhook POST
       ▼
┌─────────────────────┐
│   FastAPI Server    │
│  /webhook/telegram  │
└──────┬──────────────┘
       │
       ▼
┌─────────────────────┐
│ Webhook Handler     │
│ - Validate request  │
│ - Get session       │
└──────┬──────────────┘
       │
       ▼
┌─────────────────────┐
│  Bhashini API       │
│  (Speech-to-Text)   │
└──────┬──────────────┘
       │ Transcribed Text (Hindi)
       ▼
┌─────────────────────────────────────┐
│   Conversation Orchestrator         │
│                                     │
│   ┌─────────────────────────────┐  │
│   │ 1. Load Context (MongoDB)   │  │
│   └─────────────────────────────┘  │
│              │                      │
│              ▼                      │
│   ┌─────────────────────────────┐  │
│   │ 2. Generate Embedding       │  │
│   │    (HuggingFace API)        │  │
│   └─────────────────────────────┘  │
│              │                      │
│              ▼                      │
│   ┌─────────────────────────────┐  │
│   │ 3. Vector Search            │  │
│   │    (Qdrant Cloud)           │  │
│   └─────────────────────────────┘  │
│              │                      │
│              ▼                      │
│   ┌─────────────────────────────┐  │
│   │ 4. Retrieve Documents       │  │
│   │    (from Qdrant payload)    │  │
│   └─────────────────────────────┘  │
│              │                      │
│              ▼                      │
│   ┌─────────────────────────────┐  │
│   │ 5. Build RAG Context        │  │
│   └─────────────────────────────┘  │
│              │                      │
│              ▼                      │
│   ┌─────────────────────────────┐  │
│   │ 6. Call Groq API            │  │
│   │    (Llama 3.1)              │  │
│   └─────────────────────────────┘  │
│              │                      │
│              ▼                      │
│   ┌─────────────────────────────┐  │
│   │ 7. Validate Citations       │  │
│   │    & Check Hallucinations   │  │
│   └─────────────────────────────┘  │
│              │                      │
└──────────────┼──────────────────────┘
               │ Response Text (Hindi)
               ▼
┌─────────────────────┐
│ Response Generator  │
│ - Format response   │
│ - Generate voice    │
└──────┬──────────────┘
       │
       ▼
┌─────────────────────┐
│  Bhashini API       │
│  (Text-to-Speech)   │
└──────┬──────────────┘
       │ Voice File
       ▼
┌─────────────────────┐
│   Temp Storage      │
│ (Local/Memory)      │
└──────┬──────────────┘
       │ Voice Data
       ▼
┌─────────────────────┐
│  Telegram Bot API   │
│  (Send Voice)       │
└──────┬──────────────┘
       │ Voice Message
       ▼
┌─────────────┐
│   User      │
│ (Telegram)  │
└─────────────┘
```

## RAG Pipeline Details

### Document Ingestion Pipeline

```
Government Portal (myScheme.gov.in)
         ↓
   Web Scraper (Python Script - Scheduled via GitHub Actions)
         ↓
   Raw HTML/PDF → GitHub Repository
         ↓
   Document Processor (Python)
   - Extract text (PyPDF2, BeautifulSoup)
   - Clean formatting
   - Chunk documents (LangChain)
         ↓
   Processed Text → JSON files
         ↓
   Embedding Generator (Local or HuggingFace API)
   - Generate embeddings (sentence-transformers)
   - Batch process
         ↓
   Qdrant Cloud
   - Index documents
   - Store vectors with payload
```

### Query Processing Pipeline

```
User Query (Hindi text)
         ↓
   Query Embedding (HuggingFace API or local)
         ↓
   Vector Search (Qdrant Cloud)
   - k-NN search (k=20)
   - Cosine similarity
   - Score threshold: 0.7
         ↓
   Candidate Documents
         ↓
   Reranking Logic (Python)
   - User profile match score
   - Recency score (newer schemes prioritized)
   - Relevance threshold filter
         ↓
   Top 5 Documents
         ↓
   Context Assembly
   - Format for Groq API (Llama 3.1)
   - Include metadata and citations
   - Add source URLs
         ↓
   RAG Context → Groq API
```

## Security Architecture

### Authentication & Authorization
- Telegram: Built-in webhook signature validation
- FastAPI: API key middleware for internal endpoints
- MongoDB: Database authentication with username/password
- Qdrant: API key authentication

### Data Protection
- Encryption at rest: MongoDB Atlas (included in free tier)
- Encryption in transit: TLS 1.3 for all API calls
- PII handling: Hash Telegram user IDs, no storage of sensitive data
- Secrets: Environment variables, never committed to Git

### Network Security
- HTTPS only: Railway/Render provide free SSL certificates
- Rate limiting: slowapi middleware (prevent abuse)
- Input validation: Pydantic models for all requests
- CORS: Restricted to Streamlit domain only

## Scalability & Performance

### Auto-Scaling Configuration
- Railway/Render: Auto-scaling based on CPU/memory (free tier limited)
- MongoDB Atlas: Auto-scaling storage (free tier: 512MB fixed)
- Qdrant Cloud: Auto-scaling (free tier: 1GB fixed)
- FastAPI: Async endpoints with uvicorn workers

### Caching Strategy
- Application-level: Redis-compatible caching (Upstash free tier: 10K requests/day)
- In-memory: LRU cache for frequent scheme queries
- MongoDB: Index optimization for fast lookups
- Qdrant: Payload caching for repeated searches

### Performance Optimization
- FastAPI: Async/await for non-blocking I/O
- Connection pooling: Reuse MongoDB and Qdrant connections
- Batch processing: Group embedding requests
- Lazy loading: Load models only when needed
- Response streaming: Stream Groq API responses

## Monitoring & Observability

### Key Metrics
- Response latency (P50, P95, P99)
- Error rate by endpoint
- Bhashini API success rate
- Groq API invocation count and latency
- Qdrant query performance
- User session duration
- Citation coverage percentage

### Alerting Rules
- Error rate > 5% → Email notification
- Latency P95 > 8 seconds → Telegram alert to admin
- Bhashini API failure → Fallback to text-only mode
- Qdrant unavailable → Use cached results
- MongoDB connection loss → Retry with exponential backoff

### Logging Strategy
- Structured JSON logs with Loguru
- Correlation IDs across async operations
- User journey tracking (anonymized Telegram IDs)
- Daily log rotation (7-day retention)
- Optional: Better Stack integration for centralized logs

### Free Monitoring Tools
- Railway/Render: Built-in metrics dashboard
- Sentry: Error tracking (5K events/month free)
- Better Stack: Log management (1GB/month free)
- Grafana Cloud: Custom dashboards (free tier)
- UptimeRobot: Uptime monitoring (50 monitors free)

## Cost Analysis

### Estimated Monthly Costs (10,000 users)
- Railway.app / Render.com: $0 (free tier: 500 hours/month)
- Groq API: $0 (free tier: 14,400 requests/day = 432K/month)
- HuggingFace API: $0 (free tier: 30K requests/month)
- Qdrant Cloud: $0 (free tier: 1GB storage)
- MongoDB Atlas: $0 (free tier: 512MB)
- Telegram Bot API: $0 (completely free)
- Bhashini API: $0 (free for Indian developers)
- Streamlit Cloud: $0 (free tier: 1 app)
- Total: $0/month for MVP

### Scaling Costs (100,000 users)
- Railway.app Pro: $20/month (8GB RAM, 8 vCPU)
- Groq API: Still free (within limits)
- Qdrant Cloud: $25/month (5GB tier)
- MongoDB Atlas: $57/month (M10 cluster)
- Better Stack Logs: $10/month (10GB)
- Total: ~$112/month

### Cost Optimization Strategies
- Use local embeddings instead of HuggingFace API
- Implement aggressive caching for frequent queries
- Compress voice files before temporary storage
- Use GitHub Actions for scheduled tasks (free)
- Self-host ChromaDB if Qdrant limits reached
- Batch API requests where possible

## Disaster Recovery

### Backup Strategy
- MongoDB Atlas: Automated daily backups (free tier: 2-day retention)
- Qdrant Cloud: Snapshots available on paid tiers
- Code: Version control with GitHub
- Data: Weekly exports to GitHub repository
- Scheme documents: Stored in Git (version controlled)

### Recovery Objectives
- RTO (Recovery Time Objective): 2 hours (redeploy from GitHub)
- RPO (Recovery Point Objective): 24 hours (MongoDB backup)
- Multi-region: Not available in free tier

### Manual Backup Script
- Python script to export MongoDB collections to JSON
- GitHub Actions workflow for weekly backups
- Qdrant snapshot export to local storage

## Deployment Strategy

### CI/CD Pipeline
- Source: GitHub repository
- Build: GitHub Actions (free for public repos)
- Deploy: Railway/Render auto-deploy on git push
- Testing: pytest with GitHub Actions
- Staging: Separate Railway/Render project (free)
- Production: Manual promotion or auto-deploy from main branch

### Infrastructure as Code
- Docker: Dockerfile for containerization
- docker-compose.yml: Local development environment
- requirements.txt: Python dependencies
- .env.example: Environment variable template
- GitHub Actions: .github/workflows/deploy.yml

### Deployment Steps
1. Push code to GitHub
2. GitHub Actions runs tests
3. Railway/Render detects changes
4. Automatic build and deployment
5. Health check endpoint verification
6. Rollback on failure (manual)

---

**Document Version**: 1.0  
**Last Updated**: February 14, 2026  
**Status**: Draft  
**Architecture Review**: Pending
