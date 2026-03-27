# The Reset Mind - Schema Design Approach

## Canonized Directory Structure

```
the-reset-mind/
├── dna/                          # Mission alignment layer
│   ├── documents/                # Raw mission/values docs
│   ├── validators/               # Alignment checking functions
│   └── schemas/                  # DNA data structures
│
├── brain/                        # Cognitive backend
│   ├── knowledge/                # Scientific knowledge base
│   │   ├── dopamine_model/
│   │   ├── addiction_psychology/
│   │   └── recovery_methods/
│   ├── services/                 # API endpoints for Brain
│   └── schemas/                  # Knowledge schemas
│
├── aura/                         # Creative engine
│   ├── voices/                   # Voice personas
│   │   ├── coach_bear/
│   │   ├── founder/
│   │   └── brother/
│   ├── visuals/                  # Design system
│   ├── generators/               # Content generation
│   │   ├── copy/
│   │   ├── images/
│   │   └── outlines/
│   ├── orchestrators/            # Job orchestration
│   └── schemas/                  # Creative schemas
│
├── services/                     # Master orchestrator
│   ├── jobs/                     # Job definitions
│   ├── workflows/                # Orchestration logic
│   ├── outputs/                  # Output schemas
│   └── api/                      # External API
│
└── shared/                       # Cross-layer utilities
    ├── auth/
    ├── storage/
    └── monitoring/

```

## Schema Design Philosophy

### Core Principles

1. **Pipeline-First Design**: Schemas should optimize for the three primary data flows
2. **Minimal Coupling**: Each layer's schema should be self-contained with clear interfaces
3. **Query Optimization**: Design for the questions being asked, not just data storage
4. **Evolution-Ready**: Schemas should accommodate growth without breaking changes

## Layer-Specific Schema Approaches

### 1. DNA Layer Schemas - Mission Alignment Interface

**Design Focus**: Fast, binary alignment checking for any input

```python
# Core schema pattern
class DNAAlignmentRequest:
    content: str | dict          # What we're checking
    content_type: str            # 'idea', 'output', 'strategy'
    context: dict                # Additional context for alignment

class DNAAlignmentResponse:
    aligned: bool                # Binary decision
    score: float                 # 0-1 alignment score
    rationale: str              # Why it aligns (or doesn't)
    suggestions: list[str]       # How to improve alignment

```

**Key Design Decisions**:

- **Stateless validation** - DNA doesn't store content, just validates it
- **Structured rationales** - Machine-readable alignment explanations
- **Cached mission embeddings** - Pre-compute mission vector embeddings for fast comparison
- **Alignment rules engine** - Declarative rules that can be updated without code changes

**Why This Works**: Every layer can quickly check alignment without complex queries. The binary decision with explanation pattern makes it easy to gate content production.

### 2. Brain Layer Schemas - Knowledge Service API

**Design Focus**: Structured knowledge retrieval for Aura's creative needs

```python
# Query schema pattern
class BrainKnowledgeQuery:
    topic: str                   # 'dopamine_detox', 'withdrawal_symptoms'
    depth: str                   # 'summary', 'detailed', 'scientific'
    context: dict                # User stage, specific concerns
    format: str                  # 'facts', 'methodology', 'evidence'

class BrainKnowledgeResponse:
    content: dict                # Structured knowledge
    confidence: float            # How certain we are
    sources: list[str]           # Scientific backing
    related_topics: list[str]    # For expanded queries
    metadata: dict               # Version, last_updated, etc.

```

**Key Design Decisions**:

- **Topic-based indexing** - Fast retrieval by concept, not keywords
- **Depth levels** - Same topic can return different detail levels
- **Structured responses** - Not just text, but organized knowledge
- **Built-in citations** - Every fact comes with its evidence

**Why This Works**: Aura can request exactly what it needs without parsing through documents. The structured format means Aura can easily incorporate facts into creative output.

### 3. Aura Layer Schemas - Creative Job Specifications

**Design Focus**: Clear creative briefs that combine Brain knowledge with voice/style

```python
# Creative job schema pattern
class AuraCreativeJob:
    job_type: str                # 'blog_post', 'email', 'chat_response'
    voice_persona: str           # 'coach_bear', 'founder'
    brain_content: dict          # Knowledge from Brain layer
    constraints: dict            # Length, format, style rules
    quality_targets: dict        # Metrics to hit

class AuraCreativeOutput:
    content: str | dict          # The actual creative output
    voice_consistency: float     # How well it matches persona
    quality_scores: dict         # Various quality metrics
    brain_citations: list        # Which facts were used
    generation_metadata: dict    # Model, prompts, iterations

```

**Key Design Decisions**:

- **Separation of brief and output** - Clean input/output contract
- **Voice as first-class citizen** - Not an afterthought but core parameter
- **Quality metrics built-in** - Every output is scored
- **Traceable knowledge use** - Know which Brain facts made it into output

**Why This Works**: Services can specify exactly what creative output it needs, and Aura has a clear contract for what to deliver. The built-in quality scoring enables continuous improvement.

### 4. Services Layer Schemas - Output Specifications

**Design Focus**: End-to-end job orchestration with strict output requirements

```python
# Job orchestration schema pattern
class ServiceJob:
    id: str
    output_spec: OutputSchema    # What the final result must look like
    workflow: list[Step]         # Steps to execute
    context: UserContext         # Who this is for
    constraints: dict            # Time, cost, quality limits

class OutputSchema:
    format: str                  # 'markdown', 'json', 'html'
    required_sections: list      # Must-have parts
    quality_thresholds: dict     # Minimum acceptable scores
    validation_rules: list       # Business logic checks

class JobResult:
    job_id: str
    output: dict                 # Matches OutputSchema
    execution_path: list         # What actually happened
    quality_report: dict         # How well we did
    dna_alignment: dict          # Mission alignment proof

```

**Key Design Decisions**:

- **Output-first design** - Start with what you want, work backwards
- **Workflow as data** - Orchestration logic is configurable, not hardcoded
- **Full execution transparency** - Can trace every decision made
- **Built-in validation** - Output must pass all checks before delivery

**Why This Works**: Services owns the contract with the external world. By defining outputs first, all other layers know exactly what they're working towards.

## Cross-Layer Schema Patterns

### 1. Request/Response Contracts

Every inter-layer call should have clearly typed requests and responses:

```python
# Consistent pattern across all layers
@dataclass
class LayerRequest:
    request_id: str
    timestamp: datetime
    caller: str
    payload: dict

@dataclass
class LayerResponse:
    request_id: str
    success: bool
    data: dict
    errors: list[str]
    metadata: dict

```

### 2. Event Schemas for Async Flows

When layers need to communicate asynchronously:

```python
@dataclass
class LayerEvent:
    event_type: str              # 'job.started', 'content.generated'
    source_layer: str
    target_layer: str | None     # None for broadcast
    payload: dict
    timestamp: datetime

```

### 3. Shared Value Objects

Certain concepts appear across layers and should be consistently typed:

```python
# Shared across all layers
UserStage = Enum('UserStage', ['STRUGGLING', 'CRUCIBLE', 'REBOOT', 'FORGE', 'SOVEREIGN'])
ContentFormat = Enum('ContentFormat', ['BLOG', 'EMAIL', 'VIDEO_SCRIPT', 'SOCIAL'])
QualityScore = float  # Always 0.0 to 1.0

```

## Schema Evolution Strategy

1. **Version Everything**: Each schema includes version numbers
2. **Backward Compatibility**: New fields are optional with defaults
3. **Deprecation Warnings**: Mark old fields before removing
4. **Schema Registry**: Central place to discover all schemas
5. **Validation Middleware**: Enforce schema compliance at boundaries

## Implementation Recommendations

### Start Simple

1. Begin with the Services → Aura pipeline (most user-facing)
2. Add Aura → Brain knowledge queries
3. Implement DNA alignment checking
4. Iterate based on actual usage patterns

### Measure What Matters

- **Pipeline latency**: How fast does Services → Aura → Brain → DNA flow?
- **Schema violations**: Where are contracts being broken?
- **Evolution frequency**: Which schemas change most often?

### Tools to Consider

- **Pydantic**: For Python schema validation
- **Protocol Buffers**: For high-performance inter-service communication
- **JSON Schema**: For output validation
- **GraphQL**: For flexible client queries

The key insight is that your schemas should mirror your semantic architecture - each layer has a clear purpose, and the schemas should make fulfilling that purpose as efficient as possible.