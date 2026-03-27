# The Reset Mind - Core Cognitive Engine Directive

## Critical Implementation Requirements

⚠️ **MANDATORY API USAGE RULES**:

1. **ALWAYS use OpenAI Responses API (chat.completions), NEVER Completions API**
2. **NEVER use DALL-E, Midjourney, or any deprecated endpoints**
3. **Model Selection**:
    - `gpt-4.1` → Cognitively demanding tasks
    - `o3-pro` → Advanced reasoning tasks
    - `gpt-4.1-mini` → Simple text cleanup & basic tagging
    - `gpt-image-1` → ALL image generation (via images.generate)

## Vision Statement

The Reset Mind is the central cognitive engine powering all Reset Order digital experiences. It is not merely a data system, but a living, intelligent backend that orchestrates every information flow, content generation job, and user interaction across our platform ecosystem. Built on our four-layer semantic architecture (DNA, Brain, Aura, Services), The Reset Mind enables scalable, mission-aligned, and scientifically-grounded digital products that help men reclaim their sovereignty from addiction.

## Architectural Overview

### Core Purpose

The Reset Mind serves as the unified backend engine that:

- **Orchestrates** all content production workflows
- **Maintains** semantic coherence across all touchpoints
- **Generates** personalized, context-aware responses
- **Ensures** every output aligns with our mission
- **Scales** intelligently as new applications connect

### Primary Design Principles

1. **Service-Oriented Architecture**: Each semantic layer operates as an independent microservice with clear APIs
2. **Mission-First Validation**: Every request flows through DNA layer validation
3. **Separation of Concerns**: Clean boundaries between what/how/why/who
4. **Stateless Operation**: All context provided in requests, enabling horizontal scaling
5. **Event-Driven Orchestration**: Asynchronous job processing for complex workflows

## System Architecture

### Layer Services

```
┌─────────────────────────────────────────────────────────┐
│                    External Applications                 │
│        (the-reset-app, mobile apps, partner integrations)│
└─────────────────┬───────────────────────────────────────┘
                  │
┌─────────────────▼───────────────────────────────────────┐
│                  The Reset Mind API Gateway              │
│                 (Authentication, Rate Limiting, Routing) │
└─────────────────┬───────────────────────────────────────┘
                  │
┌─────────────────▼───────────────────────────────────────┐
│                    Services Layer                        │
│  • Job Orchestration Engine                              │
│  • Output Schema Registry                                │
│  • Workflow Management                                   │
│  • Delivery Pipeline                                     │
└─────────────────┬───────────────────────────────────────┘
                  │
┌─────────────────▼───────────────────────────────────────┐
│                      Aura Layer                          │
│  • Creative Generation Engine                            │
│  • Voice Synthesis Service                               │
│  • Visual Generation Service                             │
│  • Content QA Pipeline                                   │
│  • Chatbot Orchestration                                 │
└─────────────────┬───────────────────────────────────────┘
                  │
┌─────────────────▼───────────────────────────────────────┐
│                      Brain Layer                         │
│  • Knowledge Graph Database                              │
│  • Scientific Content API                                │
│  • Methodology Engine                                    │
│  • Program Logic Service                                 │
└─────────────────┬───────────────────────────────────────┘
                  │
┌─────────────────▼───────────────────────────────────────┐
│                       DNA Layer                          │
│  • Mission Alignment Validator                           │
│  • Semantic Relevancy Scorer                             │
│  • Core Values Registry                                  │
└─────────────────────────────────────────────────────────┘

```

### Technical Stack

**Core Infrastructure**

- **Language**: Python 3.11+ (async-first architecture)
- **API Framework**: FastAPI with GraphQL support
- **Message Queue**: Redis/RabbitMQ for job orchestration
- **Databases**:
    - Supabase (PostgreSQL) for relational data, user state, and auth
    - Pinecone (vector embeddings, semantic search)
    - Neo4j (knowledge graph for Brain layer)
- **Storage**: Supabase Storage (S3-compatible) for media and documents
- **Caching**: Redis for session state and frequent queries
- **Container Orchestration**: Kubernetes for scaling

**AI/ML Services**

- **LLM Integration**:
    - **gpt-4.1**: Primary model for cognitively demanding tasks
    - **o3-pro**: Advanced reasoning and complex analysis
    - **gpt-4.1-mini**: Simple text cleanup and basic semantic tagging
    - **API Usage**: ONLY Responses API, NEVER Completions API
- **Embeddings**: OpenAI text-embedding-3 for semantic search
- **Image Generation**: gpt-image-1 model ONLY (no DALL-E, no Midjourney)
- **Voice Synthesis**: ElevenLabs for audio content

**Monitoring & Analytics**

- **Observability**: OpenTelemetry + Datadog
- **Logging**: Structured logging with correlation IDs
- **Analytics**: Real-time event streaming to data warehouse

## API Design Philosophy

### RESTful Endpoints for CRUD Operations

```
GET    /api/v1/{layer}/{resource}
POST   /api/v1/{layer}/{resource}
PUT    /api/v1/{layer}/{resource}/{id}
DELETE /api/v1/{layer}/{resource}/{id}

```

### GraphQL for Complex Queries

```graphql
query GenerateContent($jobSpec: JobSpecification!) {
  services {
    orchestrateJob(specification: $jobSpec) {
      id
      status
      output {
        content
        metadata
        qualityScores
      }
    }
  }
}

```

### WebSocket for Real-time Interactions

```
ws://api.the-reset-mind.com/v1/chat
ws://api.the-reset-mind.com/v1/coaching-session

```

## Integration with the-reset-app (Next.js)

### Client SDK Architecture

```tsx
// @reset-order/mind-sdk
import { ResetMindClient } from '@reset-order/mind-sdk';

const mind = new ResetMindClient({
  apiKey: process.env.RESET_MIND_API_KEY,
  environment: 'production'
});

// Content Generation
const blogPost = await mind.services.orchestrate({
  jobType: 'blog_post',
  topic: 'dopamine detox',
  userStage: 'crucible',
  outputFormat: 'markdown'
});

// Coaching Interaction
const coachResponse = await mind.aura.chat({
  message: userInput,
  context: userProfile,
  persona: 'coach_bear'
});

// Knowledge Query
const methodology = await mind.brain.query({
  topic: 'dopamine_model',
  depth: 'detailed'
});

```

### Server-Side Rendering Support

```tsx
// Next.js API Route
export async function GET(request: Request) {
  const mind = new ResetMindClient({
    apiKey: process.env.RESET_MIND_API_KEY
  });

  const content = await mind.services.orchestrate({
    jobType: 'personalized_dashboard',
    userId: session.userId
  });

  return NextResponse.json(content);
}

```

### Supabase Integration

The Reset Mind seamlessly integrates with the-reset-app's Supabase infrastructure:

```tsx
// Store generated content in Supabase
const { data: content } = await mind.services.orchestrate({
  jobType: 'coaching_session',
  userId: user.id
});

// Save to Supabase database
await supabase
  .from('generated_content')
  .insert({
    user_id: user.id,
    content: content.output,
    metadata: content.metadata,
    quality_scores: content.qualityScores
  });

// Store media in Supabase Storage
if (content.media) {
  await supabase.storage
    .from('content-media')
    .upload(`${user.id}/${content.id}`, content.media);
}

```

## Development Workflow

### AI Model Usage Guidelines

**Critical Directives**:

- **ALWAYS use Responses API, NEVER Completions API**
- **NEVER use DALL-E, Midjourney, or any deprecated APIs**

**Model Selection Matrix**:

| Task Type | Model | Use Case |
| --- | --- | --- |
| Cognitively Demanding | `gpt-4.1` | Content generation, complex orchestration, coaching responses |
| Advanced Reasoning | `o3-pro` | Deep analysis, scientific synthesis, strategic planning |
| Simple Processing | `gpt-4.1-mini` | Text cleanup, basic tagging, simple formatting |
| Image Generation | `gpt-image-1` | All visual content creation |

**Image Generation Implementation**:

```python
import base64
from openai import OpenAI

client = OpenAI()

# Generate image using gpt-image-1 ONLY
img = client.images.generate(
    model="gpt-image-1",
    prompt="A warrior forging his path through darkness",
    n=1,
    size="1024x1024"
)

# Process the response
image_bytes = base64.b64decode(img.data[0].b64_json)
with open("output.png", "wb") as f:
    f.write(image_bytes)

```

**Text Generation Implementation**:

```python
from openai import OpenAI

client = OpenAI()

# ALWAYS use chat completions (Responses API)
response = client.chat.completions.create(
    model="gpt-4.1",  # or "o3-pro" or "gpt-4.1-mini" based on task
    messages=[
        {"role": "system", "content": system_prompt},
        {"role": "user", "content": user_message}
    ],
    temperature=0.7,
    max_tokens=2000
)

# NEVER use the deprecated completions endpoint
# BAD: client.completions.create()  # DO NOT USE

```

### Local Development

```bash
# Clone the repository
git clone https://github.com/reset-order/the-reset-mind

# Setup environment
cd the-reset-mind
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt

# Configure Supabase connection
cp .env.example .env
# Add your Supabase credentials:
# DATABASE_URL=your_supabase_connection_string
# SUPABASE_URL=your_project_url
# SUPABASE_ANON_KEY=your_anon_key
# SUPABASE_SERVICE_KEY=your_service_key

# Run local services
docker-compose up -d  # Redis, Neo4j, etc.
python -m uvicorn app.main:app --reload

```

### Testing Strategy

- Unit tests for each layer service
- Integration tests for workflows
- Load testing for scaling validation
- Semantic accuracy testing

### Database Integration Example (Python)

```python
from supabase import create_client, Client
from typing import Dict, Any

class SupabaseConnector:
    def __init__(self):
        self.supabase: Client = create_client(
            os.environ.get("SUPABASE_URL"),
            os.environ.get("SUPABASE_SERVICE_KEY")
        )

    async def store_generated_content(self, content: Dict[str, Any]):
        """Store AI-generated content in Supabase"""
        result = self.supabase.table('generated_content').insert({
            'content': content['output'],
            'metadata': content['metadata'],
            'layer': content['source_layer'],
            'quality_scores': content['quality_scores']
        }).execute()

        # Store associated media in Supabase Storage
        if content.get('media'):
            self.supabase.storage.from_('content-media').upload(
                f"{content['id']}/output.png",
                content['media']
            )

        return result

```

### Deployment Pipeline

```yaml
# CI/CD with GitHub Actions
on:
  push:
    branches: [main]
jobs:
  test:
    - lint
    - unit-tests
    - integration-tests
  deploy:
    - build-containers
    - push-to-registry
    - deploy-to-k8s
    - run-smoke-tests

```

### Environment Configuration

The Reset Mind requires the following environment variables:

```bash
# Supabase Configuration
DATABASE_URL=            # Supabase PostgreSQL connection string
SUPABASE_URL=           # Your Supabase project URL
SUPABASE_ANON_KEY=      # Public anon key
SUPABASE_SERVICE_KEY=   # Service role key (server-side only)

# Storage Configuration
S3_ACCESS_KEY_ID=       # Supabase Storage access key
S3_SECRET_ACCESS_KEY=   # Supabase Storage secret
S3_ENDPOINT=            # Supabase Storage endpoint
S3_REGION=              # Storage region

# AI Services
OPENAI_API_KEY=         # OpenAI API key for GPT models

# Vector Database
PINECONE_API_KEY=       # Pinecone API key

# Monitoring (optional)
DATADOG_API_KEY=        # For observability
SENTRY_DSN=             # For error tracking

```

## Success Metrics

### Technical KPIs

- API response time < 200ms (p95)
- Uptime > 99.9%
- Semantic accuracy > 95%
- Content generation < 3 seconds
- Model cost optimization (right model for each task)
- Zero usage of deprecated APIs

### Business KPIs

- Content pieces generated per day
- User engagement with generated content
- Coaching conversation quality scores
- Mission alignment scores
- Cost per content piece (optimized model selection)

## Future Vision

The Reset Mind will evolve from a cognitive engine into a comprehensive digital consciousness for the Reset Order ecosystem. Future capabilities include:

- **Predictive Interventions**: Anticipating user needs before they ask
- **Cross-Platform Memory**: Maintaining context across all touchpoints
- **Collaborative Intelligence**: Learning from collective user patterns
- **Autonomous Content Strategy**: Self-directing content creation based on impact

By building The Reset Mind as our core cognitive engine from the start, we ensure that every digital experience we create is intelligent, mission-aligned, and genuinely transformative for the men we serve.

## Getting Started

1. **Repository**: github.com/reset-order/the-reset-mind
2. **Documentation**: docs.the-reset-mind.com
3. **API Playground**: api.the-reset-mind.com/playground
4. **Status Page**: status.the-reset-mind.com

---

*"We're not building a backend. We're building a mind that understands our mission and makes it real in every interaction."*