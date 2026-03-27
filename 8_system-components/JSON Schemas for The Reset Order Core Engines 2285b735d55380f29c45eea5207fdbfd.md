# JSON Schemas for The Reset Order Core Engines

Each of the following schemas is written in **JSON Schema 2020-12** format. They are designed for modular extensibility and clarity, differentiating **hard-coded (static)** fields from **AI-generated or dynamic** fields (noted in descriptions). The schemas align with *The Reset Order*’s **eight-layer semantic knowledge architecture**, enabling integration with the system’s **vector database** (via content and embedding fields) and **knowledge graph** (via unique IDs and cross-references).

## Reset Recovery Engine Schema

This schema defines the structure for the **Reset Recovery Engine**, which manages a user’s recovery journey in a deterministic, directive-first manner. Key elements include:

- **User Profile:** Psychological, neurobiological, and environmental dimensions of the user’s diagnosis/profile.
- **Real-Time State:** Dynamic tracking of dopamine fitness, motivation readiness, and relapse risk.
- **Intervention Directives:** Prescriptive actions, rituals, and boundaries assigned to the user (with unique IDs and statuses).
- **Doctrine References:** Links to hard-coded recovery doctrine principles (from the knowledge base) that inform interventions.

These data points are **structured (non-narrative)** and can be linked into the knowledge graph (e.g., each directive’s `relatedDoctrineId` connects to a doctrine node with a semantic layer) and logged for analysis. (The unique IDs and structured descriptions could also be vectorized if needed for pattern analysis.)

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://example.com/schemas/resetRecoveryEngine.schema.json",
  "title": "ResetRecoveryEngine",
  "description": "Schema for the Reset Recovery Engine data, capturing a user's recovery journey state and plan in a directive-first (prescriptive) format.",
  "type": "object",
  "properties": {
    "userProfile": {
      "type": "object",
      "description": "User diagnosis profile including psychological, neurobiological, and environmental dimensions.",
      "properties": {
        "psychological": {
          "type": "object",
          "description": "Psychological profile (mental health diagnoses, cognitive traits, etc.). [Mostly static user data]",
          "properties": {
            "diagnoses": {
              "type": "array",
              "description": "List of known psychological diagnoses or conditions (e.g., ADHD, anxiety).",
              "items": { "type": "string" }
            },
            "primaryPersonalityTraits": {
              "type": "array",
              "description": "Key personality/behavioral traits influencing recovery (e.g., impulsivity, perfectionism).",
              "items": { "type": "string" }
            }
          },
          "additionalProperties": true
        },
        "neurobiological": {
          "type": "object",
          "description": "Neurobiological profile (neurochemical state, relevant medications, etc.). [Mostly static user data]",
          "properties": {
            "dopamineBaselineLevel": {
              "type": "number",
              "description": "Baseline dopamine function or similar metric (e.g., scale 1-10)."
            },
            "medications": {
              "type": "array",
              "description": "List of neuroactive medications or supplements the user is taking (if any).",
              "items": { "type": "string" }
            }
          },
          "additionalProperties": true
        },
        "environmental": {
          "type": "object",
          "description": "Environmental context (lifestyle, triggers, support system). [Mostly static user data]",
          "properties": {
            "livingSituation": {
              "type": "string",
              "description": "User's living environment (e.g., lives alone, with family, etc.)."
            },
            "identifiedTriggers": {
              "type": "array",
              "description": "Known environmental or situational triggers (e.g., 'gaming PC at home', 'stressful job deadlines').",
              "items": { "type": "string" }
            },
            "supportNetwork": {
              "type": "string",
              "description": "Description of user's support network (e.g., strong family support, part of peer group, etc.)."
            }
          },
          "additionalProperties": true
        }
      },
      "required": ["psychological", "neurobiological", "environmental"],
      "additionalProperties": false
    },
    "realTimeState": {
      "type": "object",
      "description": "Real-time state tracking metrics (dynamically updated). [Dynamic system-generated]",
      "properties": {
        "dopamineFitness": {
          "type": "number",
          "description": "Current dopamine fitness level or score (e.g., 0-100 indicating dopamine system health). [Dynamic]"
        },
        "motivationReadiness": {
          "type": "number",
          "description": "Current motivation/readiness level (e.g., 0-10 or stage indicator of user's readiness to act). [Dynamic]"
        },
        "relapseRisk": {
          "type": "string",
          "description": "Estimated relapse risk level. [Dynamic]",
          "enum": ["low", "moderate", "high"]
        }
      },
      "required": ["dopamineFitness", "motivationReadiness", "relapseRisk"],
      "additionalProperties": false
    },
    "directives": {
      "type": "array",
      "description": "Active intervention directives for the user (assigned actions, rituals, boundaries). [Dynamic outputs, prescriptive]",
      "items": {
        "type": "object",
        "properties": {
          "id": {
            "type": "string",
            "description": "Unique identifier for this directive instance."
          },
          "type": {
            "type": "string",
            "description": "Type of directive (e.g., actionable task, habit ritual, or boundary to enforce). [Hard-coded category]",
            "enum": ["action", "ritual", "boundary"]
          },
          "description": {
            "type": "string",
            "description": "Detailed description of the directive (what the user should do). [Deterministic content, not narrative]"
          },
          "frequency": {
            "type": "string",
            "description": "How often or when this directive should be executed (e.g., 'daily morning', 'on trigger')."
          },
          "status": {
            "type": "string",
            "description": "Current status of the directive for the user. [Dynamic]",
            "enum": ["pending", "in-progress", "completed", "skipped"]
          },
          "relatedDoctrineId": {
            "type": "string",
            "description": "Reference ID linking this directive to a doctrine principle/knowledge (see doctrineReferences). [Hard-coded link]"
          }
        },
        "required": ["type", "description"],
        "additionalProperties": false
      }
    },
    "doctrineReferences": {
      "type": "array",
      "description": "List of referenced core doctrine principles or knowledge items underpinning the plan (static knowledge base references).",
      "items": {
        "type": "object",
        "properties": {
          "id": {
            "type": "string",
            "description": "Identifier of the doctrine concept in the knowledge base."
          },
          "name": {
            "type": "string",
            "description": "Short name or title of the doctrine principle."
          },
          "layer": {
            "type": "string",
            "description": "Semantic knowledge layer category of this doctrine (e.g., 'DNA', 'Brain', 'Aura', etc.)."
          }
        },
        "required": ["id"],
        "additionalProperties": false
      }
    }
  },
  "required": ["userProfile", "realTimeState", "directives"],
  "additionalProperties": false
}

```

## Reset Stories Engine Schema

This schema defines the **Reset Stories Engine**, which generates long-form, emotionally resonant content (letters, scripts, etc.) tailored to the user. It includes fields for:

- **Content Type:** The format or context of the content (daily letter, video script, story arc, rally call, etc.).
- **Voice Signature:** The persona or voice delivering the content (e.g. Coach Bear, Founder).
- **Narrative Template:** The story framework and phase (e.g. using *Hero’s Journey* stages) guiding the narrative structure.
- **Emotional Trajectory:** The intended emotional arc (start to end emotions and key beats) of the story.
- **Recent Recovery Context:** Data from the user’s recent recovery journey (progress metrics, events, emotional state) to personalize the narrative.
- **Content:** The actual generated narrative text (AI-generated output).

These fields ensure that each story is grounded in the user’s context and a consistent narrative style. The **voice**, **template**, and **content type** are chosen from predefined sets (ensuring consistent style, which could be represented in the knowledge base as known entities), while the **content** itself is dynamic. The output content can be stored or even vector-indexed for future semantic searches if needed (though primarily it’s delivered to the user).

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://example.com/schemas/resetStoriesEngine.schema.json",
  "title": "ResetStoriesEngine",
  "description": "Schema for the Reset Stories Engine output, defining structure for generated narrative content in the platform.",
  "type": "object",
  "properties": {
    "contentType": {
      "type": "string",
      "description": "Type of content to generate (format/audience). [Hard-coded category]",
      "enum": ["daily_letter", "video_script", "story_arc", "community_rally_call"]
    },
    "voice": {
      "type": "string",
      "description": "Voice persona or signature for narration. [Hard-coded category]",
      "enum": ["CoachBear", "Founder", "Other"]
    },
    "narrativeTemplate": {
      "type": "object",
      "description": "Reference to narrative framework/template guiding the story structure.",
      "properties": {
        "framework": {
          "type": "string",
          "description": "Name of the narrative framework (e.g., \\\"Hero's Journey\\\"). [Hard-coded reference]"
        },
        "phase": {
          "type": "string",
          "description": "Specific phase/stage of the narrative framework (e.g., 'Return with the Elixir')."
        }
      },
      "required": ["framework", "phase"],
      "additionalProperties": false
    },
    "emotionalTrajectory": {
      "type": "object",
      "description": "Planned emotional trajectory of the story content.",
      "properties": {
        "startEmotion": {
          "type": "string",
          "description": "Emotional tone at the beginning of the story (e.g., 'despair')."
        },
        "endEmotion": {
          "type": "string",
          "description": "Emotional tone at the end of the story (e.g., 'hopeful')."
        },
        "curve": {
          "type": "string",
          "description": "Overall emotional progression shape (e.g., 'rising', 'falling', 'volatile')."
        },
        "keyEmotions": {
          "type": "array",
          "description": "Ordered key emotional beats to hit throughout the narrative (e.g., ['doubt', 'struggle', 'insight', 'triumph']).",
          "items": { "type": "string" }
        }
      },
      "required": ["startEmotion", "endEmotion"],
      "additionalProperties": false
    },
    "recentRecoveryContext": {
      "type": "object",
      "description": "Key elements from the user's recent recovery context to ground the story. [Dynamic, derived from user data]",
      "properties": {
        "recentMetrics": {
          "type": "object",
          "description": "Recent progress metrics of the user (e.g., days clean, current streaks).",
          "properties": {
            "daysClean": {
              "type": "integer",
              "description": "Number of days the user has stayed off the addictive behavior."
            },
            "currentStreakDays": {
              "type": "integer",
              "description": "Current streak length in days for a target habit or abstinence."
            }
          },
          "additionalProperties": true
        },
        "recentEvents": {
          "type": "array",
          "description": "Significant recent events or milestones in the user's journey (e.g., completed a week challenge, overcame a trigger yesterday).",
          "items": { "type": "string" }
        },
        "emotionalState": {
          "type": "string",
          "description": "The user's current or recent emotional state as recorded (e.g., 'anxious but determined')."
        }
      },
      "additionalProperties": true
    },
    "content": {
      "type": "string",
      "description": "The generated narrative content output (text of the letter, script, story, etc.). [AI-generated dynamic content]"
    }
  },
  "required": ["contentType", "voice", "narrativeTemplate", "emotionalTrajectory", "recentRecoveryContext", "content"],
  "additionalProperties": false
}

```

## Reset Knowledge Engine Schema

This schema defines the **Reset Knowledge Engine**, which ingests unstructured documents and breaks them into structured knowledge “quanta” for the system’s knowledge base. It includes:

- **Document Metadata:** Source information for the document (source, author, date, tags).
- **Chunking Details:** How the document was split (method, chunk size, overlap) into discrete pieces.
- **Knowledge Quanta:** An array of extracted knowledge pieces (chunks of content). Each quantum has:
    - A unique **ID** (for linking in the knowledge graph and indexing in the vector DB).
    - The chunk **text** content.
    - A **layer** assignment (one of the eight semantic layers, e.g. DNA, Brain, Aura, etc.) indicating where it fits in the knowledge architecture.
    - **Cross-references** to related knowledge items in other layers (creating inter-layer links in the graph).
    - A **status** flag (draft/approved/deprecated) for canonization in the knowledge base.
    - An optional **vector embedding** (the numeric embedding of the text for similarity search in the vector database).

This schema ensures each knowledge block is **self-contained with metadata** for integration: the `id` and `layer` enable linking nodes in the knowledge graph (layer tags align with the eight-layer model), and the `vectorEmbedding` (or the text itself) enables storage/retrieval in a vector index. The `crossReferences` create explicit edges between knowledge items across different layers, preserving semantic connections.

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://example.com/schemas/resetKnowledgeEngine.schema.json",
  "title": "ResetKnowledgeEngine",
  "description": "Schema for the Reset Knowledge Engine, representing ingestion of a document into discrete knowledge quanta.",
  "type": "object",
  "properties": {
    "documentMetadata": {
      "type": "object",
      "description": "Metadata about the source document being ingested. [Static attributes]",
      "properties": {
        "source": {
          "type": "string",
          "description": "Source of the document (e.g., filename, URL, or origin description)."
        },
        "author": {
          "type": "string",
          "description": "Author of the document or content."
        },
        "date": {
          "type": "string",
          "description": "Publication or creation date of the document (ISO 8601 date)."
        },
        "tags": {
          "type": "array",
          "description": "Tags or keywords associated with the document.",
          "items": { "type": "string" }
        }
      },
      "required": ["source"],
      "additionalProperties": false
    },
    "chunking": {
      "type": "object",
      "description": "Details of the chunking logic used to split the document into knowledge quanta. [Static configuration]",
      "properties": {
        "method": {
          "type": "string",
          "description": "Chunking method applied (e.g., 'by_paragraph', 'by_sentence', 'semantic_segmentation', 'fixed_window')."
        },
        "chunkSize": {
          "type": "integer",
          "description": "Target chunk size (e.g., number of sentences or tokens per chunk, if applicable)."
        },
        "overlap": {
          "type": "integer",
          "description": "Overlap size between consecutive chunks (if sliding window chunking is used)."
        }
      },
      "additionalProperties": false
    },
    "knowledgeQuanta": {
      "type": "array",
      "description": "Extracted knowledge quanta (discrete chunks of knowledge) from the document.",
      "items": {
        "type": "object",
        "properties": {
          "id": {
            "type": "string",
            "description": "Unique identifier for this knowledge quantum (used for linking in knowledge graph and vector DB)."
          },
          "text": {
            "type": "string",
            "description": "The content of this knowledge piece (e.g., a concise chunk or summary of the document text)."
          },
          "layer": {
            "type": "string",
            "description": "Semantic layer classification of this knowledge item (one of the eight layers, e.g., 'DNA', 'Brain', 'Aura', etc.). [Hard-coded domain]"
          },
          "crossReferences": {
            "type": "array",
            "description": "References to related knowledge items in other layers (cross-layer links).",
            "items": {
              "type": "object",
              "properties": {
                "id": {
                  "type": "string",
                  "description": "ID of a related knowledge item (in a different layer)."
                },
                "layer": {
                  "type": "string",
                  "description": "Layer of the related knowledge item (for context)."
                }
              },
              "required": ["id"],
              "additionalProperties": false
            }
          },
          "status": {
            "type": "string",
            "description": "Canonization status of this knowledge quantum in the knowledge base. [Dynamic moderation state]",
            "enum": ["draft", "approved", "deprecated"]
          },
          "vectorEmbedding": {
            "type": "array",
            "description": "Vector embedding of the knowledge content for similarity search in vector database. [Dynamic, optional]",
            "items": { "type": "number" }
          }
        },
        "required": ["id", "text", "layer", "status"],
        "additionalProperties": false
      }
    }
  },
  "required": ["documentMetadata", "knowledgeQuanta"],
  "additionalProperties": false
}

```