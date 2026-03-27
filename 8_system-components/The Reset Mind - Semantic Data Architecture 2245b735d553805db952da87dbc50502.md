# The Reset Mind - Semantic Data Architecture

## Semantic Layer Functions

### DNA Layer - Mission Alignment Engine

**Function**: Validates that every action serves the mission of helping men escape dopamine dysregulation and reclaim sovereignty.

**Key Question**: "How the fuck does this align with our mission?"

**Data Types**:

- Mission statements and core values
- Problem definitions and differentiated insights
- Target archetype definitions
- Solution hypotheses
- Anti-patterns (why AA fails, why traditional rehab fails)

### Brain Layer - Cognitive Backend Service

**Function**: Provides the scientific "what to say" when called by other layers. Owns all knowledge about dopamine science, addiction psychology, and recovery methodologies.

**Key Services**:

- Dopamine model queries
- Addiction framework lookups
- Recovery methodology selection
- Scientific fact validation
- Program component retrieval

### Aura Layer - Creative Execution Engine

**Function**: Owns all "how to say it" production. Orchestrates creative jobs by calling Brain for content, then wrapping it in voice, visuals, and emotion.

**Key Jobs**:

- Copywriting with voice synthesis
- Image prompt generation
- Content outline creation
- Chatbot conversation orchestration
- Quality assurance for brand consistency

### Services Layer - Master Orchestrator

**Function**: Defines and owns output schemas. Orchestrates end-to-end job execution by calling Aura (which calls Brain) and ensuring outputs meet specifications.

**Key Responsibilities**:

- Job definition and routing
- Output schema enforcement
- Workflow orchestration
- Delivery pipeline management

## Three Directory Structure Options

### Option 1: Layer-Centric Architecture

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