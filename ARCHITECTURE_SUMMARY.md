# Sarthi Shiksha - Free Architecture Summary

## Complete Free Tech Stack

### 🎯 100% Free for MVP (0-10K users)

```
┌─────────────────────────────────────────────────────────────────┐
│                     USER INTERFACE                              │
│                                                                 │
│  📱 Telegram Bot API (FREE)    🌐 Streamlit Web (FREE)         │
│     - Voice messages              - Voice recording            │
│     - Text chat                   - Text input                 │
│     - Unlimited users             - Visual results             │
│     - No phone verification       - Citation links             │
└─────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│                     BACKEND SERVER                              │
│                                                                 │
│  🚀 FastAPI on Railway.app/Render.com (FREE)                   │
│     - 500 hours/month                                          │
│     - Auto-deploy from GitHub                                  │
│     - Built-in SSL/HTTPS                                       │
│     - Webhook endpoints                                        │
└─────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│                     AI SERVICES                                 │
│                                                                 │
│  🗣️ Bhashini API (FREE - Govt of India)                        │
│     - Hindi Speech-to-Text                                     │
│     - Hindi Text-to-Speech                                     │
│     - MP dialect support                                       │
│     - Unlimited usage                                          │
│                                                                 │
│  🤖 Groq API (FREE)                                            │
│     - Llama 3.1 70B / Mixtral 8x7B                            │
│     - 14,400 requests/day                                      │
│     - 750 tokens/sec (fastest!)                                │
│     - Conversational AI                                        │
│                                                                 │
│  🔤 HuggingFace API (FREE)                                     │
│     - Multilingual embeddings                                  │
│     - 30,000 requests/month                                    │
│     - Or run locally (unlimited)                               │
└─────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│                     DATA LAYER                                  │
│                                                                 │
│  🔍 Qdrant Cloud (FREE)                                        │
│     - 1GB vector storage                                       │
│     - 1M vectors (768-dim)                                     │
│     - Unlimited queries                                        │
│     - Semantic search                                          │
│                                                                 │
│  💾 MongoDB Atlas (FREE)                                       │
│     - 512MB storage                                            │
│     - User sessions                                            │
│     - Conversation history                                     │
│     - Auto backups (2 days)                                    │
│                                                                 │
│  📁 GitHub Repository (FREE)                                   │
│     - Scheme documents                                         │
│     - Version control                                          │
│     - Unlimited storage                                        │
└─────────────────────────────────────────────────────────────────┘
```

## Data Flow: Voice Query to Response

```
1️⃣  User sends voice message in Hindi via Telegram
    ↓
2️⃣  Telegram Bot API receives and forwards to FastAPI webhook
    ↓
3️⃣  FastAPI downloads audio and calls Bhashini STT
    ↓
4️⃣  Bhashini converts Hindi voice → Text
    ↓
5️⃣  Generate text embedding using HuggingFace API
    ↓
6️⃣  Search Qdrant Cloud for relevant scholarship schemes
    ↓
7️⃣  Retrieve top 5 matching schemes with metadata
    ↓
8️⃣  Build RAG context with schemes + user query
    ↓
9️⃣  Send to Groq API (Llama 3.1) for response generation
    ↓
🔟  Validate response for citations and hallucinations
    ↓
1️⃣1️⃣  Convert Hindi text response → Voice using Bhashini TTS
    ↓
1️⃣2️⃣  Send voice message back to user via Telegram
    ↓
1️⃣3️⃣  Save conversation state to MongoDB
    ↓
✅  User receives accurate, cited response in <8 seconds
```

## Free Tier Limits

| Service | Free Tier Limit | Sufficient For |
|---------|----------------|----------------|
| **Telegram Bot API** | Unlimited | ✅ Any scale |
| **Railway.app** | 500 hours/month | ✅ 10K users |
| **Groq API** | 14,400 req/day | ✅ 10K users |
| **HuggingFace API** | 30K req/month | ✅ 5K users |
| **Qdrant Cloud** | 1GB / 1M vectors | ✅ 50K schemes |
| **MongoDB Atlas** | 512MB storage | ✅ 10K users |
| **Bhashini API** | Unlimited | ✅ Any scale |
| **Streamlit Cloud** | 1 app | ✅ MVP |
| **GitHub** | Unlimited | ✅ Any scale |

## Cost Breakdown

### MVP Phase (0-10K users/month)
```
Telegram Bot API:        $0
Railway.app:             $0 (free tier)
Groq API:                $0 (free tier)
HuggingFace API:         $0 (free tier)
Qdrant Cloud:            $0 (free tier)
MongoDB Atlas:           $0 (free tier)
Bhashini API:            $0 (free)
Streamlit Cloud:         $0 (free tier)
GitHub:                  $0 (free)
─────────────────────────────
TOTAL:                   $0/month
```

### Growth Phase (10K-50K users/month)
```
Telegram Bot API:        $0 (still free!)
Railway.app Pro:         $20
Groq API:                $0 (still within limits)
Qdrant Cloud 5GB:        $25
MongoDB Atlas M10:       $57
Better Stack Logs:       $10
─────────────────────────────
TOTAL:                   $112/month
```

### Scale Phase (50K-100K users/month)
```
Telegram Bot API:        $0 (still free!)
Railway.app Team:        $50
Groq API Pro:            $50 (if needed)
Qdrant Cloud 20GB:       $95
MongoDB Atlas M30:       $250
Better Stack:            $20
─────────────────────────────
TOTAL:                   $465/month
```

## Key Features

### ✅ What You Get for FREE

- **Voice-first interface** via Telegram
- **Hindi language support** (STT + TTS)
- **AI-powered conversations** with Llama 3.1
- **RAG-based retrieval** for accurate scheme info
- **Vector search** for semantic matching
- **Citation transparency** (no hallucinations)
- **Multi-turn conversations** with context
- **Web portal** for visual interface
- **Auto-deployment** from GitHub
- **SSL/HTTPS** included
- **Monitoring** and logging
- **Database backups** (2-day retention)

### ⚠️ Free Tier Limitations

- **Rate limits** on API calls (sufficient for MVP)
- **Storage limits** (1GB vector DB, 512MB MongoDB)
- **Shared resources** (potential latency variance)
- **Auto-sleep** on Render.com after 15 min inactivity
- **No multi-region** deployment
- **Limited backups** (2-day retention)

## When to Upgrade

Upgrade when you hit these thresholds:

- ⚠️ **>10K users/month** → Upgrade Railway.app ($20/month)
- ⚠️ **>50K users/month** → Upgrade all services (~$465/month)
- ⚠️ **Need 99.9% uptime** → Consider paid hosting
- ⚠️ **Need multi-region** → Move to cloud providers
- ⚠️ **Compliance requirements** → Enterprise solutions

## Quick Start

### 1. Create Accounts (All Free)
```bash
✅ Telegram: Create bot via @BotFather
✅ Railway.app: Sign up with GitHub
✅ Groq: Get API key from console.groq.com
✅ HuggingFace: Sign up at huggingface.co
✅ Qdrant: Create cluster at cloud.qdrant.io
✅ MongoDB: Create cluster at mongodb.com/atlas
✅ Bhashini: Register at bhashini.gov.in
```

### 2. Set Environment Variables
```bash
TELEGRAM_BOT_TOKEN=your_token
GROQ_API_KEY=your_key
HUGGINGFACE_API_KEY=your_key
QDRANT_URL=your_url
QDRANT_API_KEY=your_key
MONGODB_URI=your_uri
BHASHINI_API_KEY=your_key
```

### 3. Deploy
```bash
git push origin main
# Railway.app auto-deploys!
```

### 4. Test
```bash
# Send message to your Telegram bot
# "मुझे छात्रवृत्ति चाहिए" (I need scholarship)
```

## Architecture Benefits

### 💰 Cost Efficiency
- **$0 for MVP** vs $1,255/month on AWS
- **98% cost savings** at scale
- No credit card required to start

### 🚀 Performance
- **<8 second responses** (meets requirements)
- **750 tokens/sec** from Groq (fastest LLM API)
- **Low latency** vector search with Qdrant

### 🔒 Security
- **HTTPS/TLS** encryption included
- **No PII storage** (privacy-first)
- **Government-backed** Bhashini API

### 📈 Scalability
- **Horizontal scaling** with Railway.app
- **Auto-scaling** databases
- **Easy upgrade path** when needed

### 🛠️ Developer Experience
- **Auto-deploy** from GitHub
- **No infrastructure management**
- **Built-in monitoring**
- **Fast iteration** cycles

## Comparison: AWS vs Free Architecture

| Aspect | AWS Architecture | Free Architecture |
|--------|-----------------|-------------------|
| **Monthly Cost (MVP)** | $1,255 | $0 |
| **Monthly Cost (100K users)** | $5,000+ | $465 |
| **Setup Time** | 2-3 weeks | 2-3 days |
| **Complexity** | High (10+ services) | Low (6 services) |
| **Credit Card Required** | Yes | No |
| **Vendor Lock-in** | High | Low |
| **Learning Curve** | Steep | Gentle |
| **Time to First Deploy** | Days | Minutes |

## Success Metrics (Same as Requirements)

- ✅ Response latency: <8 seconds
- ✅ Accuracy: >95%
- ✅ Citation coverage: 100%
- ✅ Zero hallucinations
- ✅ Hindi language support
- ✅ Voice-first interface
- ✅ Multi-turn conversations
- ✅ Government data retrieval

---

**🎉 Result: Enterprise-grade AI assistant at $0/month!**

**📚 See also:**
- `design.md` - Detailed technical design
- `requirements.md` - Functional requirements
- `FREE_ALTERNATIVES.md` - Service comparison
