# Reset Order Knowledge Forge – Schema Design

To structure **Reset Order’s knowledge content** across different layers (e.g. foundational DNA/Brain layers, Aura/Services layers, and raw content), we propose three JSON Schema designs. Each schema aligns with a *Notion-style content model* and includes **semantic tagging** for richer context. Below we detail each schema:

## 1. Enhanced Raw Book Text Schema (Content Retrieval)

This schema represents linear content (e.g. a book or document) as an array of **content blocks**. It closely mirrors Notion’s content retrieval format, with each block containing its type, content, and semantic annotation. We’ve **nested semantic tags inside a `semantic_tags` object** within each block for clarity and alignment with standard content models:

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://reset-order.ai/schemas/raw-book-json.v2.json",
  "title": "Reset Order · Enhanced Raw Book Text",
  "type": "object",
  "required": ["document_id", "title", "introduction", "blocks", "content_metadata"],
  "additionalProperties": false,
  "properties": {
    "document_id": { "type": "string", "description": "UUID v4" },
    "title": { "type": "string" },
    "introduction": {
      "type": "array",
      "description": "Paragraphs before the first H2 heading",
      "items": { "type": "string" }
    },
    "blocks": {
      "type": "array",
      "description": "Linear stream of content blocks in reading order",
      "items": {
        "type": "object",
        "required": ["type"],
        "oneOf": [
          {
            "properties": {
              "type":    { "const": "heading" },
              "level":   { "type": "integer", "enum": [2,3,4] },
              "text":    { "type": "string" },
              "semantic_tags": {
                "type": "object",
                "properties": {
                  "role": {
                    "type": "string",
                    "description": "Semantic role of this heading (e.g., 'chapter', 'principle')"
                  }
                },
                "required": ["role"],
                "additionalProperties": false
              }
            },
            "required": ["type", "level", "text", "semantic_tags"]
          },
          {
            "properties": {
              "type":  { "const": "paragraph" },
              "text":  { "type": "string" },
              "semantic_tags": {
                "type": "object",
                "properties": {
                  "type": {
                    "type": "string",
                    "enum": ["narrative", "technical", "example", "definition", "insight", "data"],
                    "description": "Semantic category of this paragraph"
                  }
                },
                "required": ["type"],
                "additionalProperties": false
              }
            },
            "required": ["type", "text", "semantic_tags"]
          },
          {
            "properties": {
              "type":    { "const": "list" },
              "ordered": { "type": "boolean" },
              "items":   { "type": "array", "items": { "type": "string" } },
              "semantic_tags": {
                "type": "object",
                "properties": {
                  "purpose": {
                    "type": "string",
                    "enum": ["steps", "features", "examples", "options", "requirements", "data_points"],
                    "description": "Purpose or kind of items in this list"
                  }
                },
                "required": ["purpose"],
                "additionalProperties": false
              }
            },
            "required": ["type", "ordered", "items", "semantic_tags"]
          },
          {
            "properties": {
              "type": { "const": "blockquote" },
              "text": { "type": "string" },
              "semantic_tags": {
                "type": "object",
                "properties": {
                  "quote_type": {
                    "type": "string",
                    "enum": ["testimonial", "excerpt", "principle", "warning", "insight"],
                    "description": "The nature of this quote"
                  }
                },
                "required": ["quote_type"],
                "additionalProperties": false
              }
            },
            "required": ["type", "text", "semantic_tags"]
          },
          {
            "properties": {
              "type":     { "const": "code" },
              "language": { "type": "string" },
              "content":  { "type": "string" }
              // (Code blocks have no semantic_tags in this schema)
            },
            "required": ["type", "language", "content"]
          },
          {
            "properties": {
              "type":    { "const": "table" },
              "headers": { "type": "array", "items": { "type": "string" } },
              "rows":    { "type": "array", "items": { "type": "array", "items": { "type": "string" } } }
              // (Tables have no semantic_tags in this schema)
            },
            "required": ["type", "headers", "rows"]
          }
        ]
      }
    },
    "content_metadata": {
      "type": "object",
      "required": ["knowledge_layer", "content_genre", "semantic_attributes"],
      "properties": {
        "knowledge_layer": {
          "type": "string",
          "enum": ["dna", "strategy", "voice", "content", "user_context", "telemetry"]
        },
        "content_genre": {
          "type": "string",
          "enum": ["narrative", "technical", "reference", "visual", "analytical", "procedural"]
        },
        "semantic_attributes": {
          "type": "object",
          "properties": {
            "formality_level":    { "type": "string", "enum": ["casual", "professional", "academic", "technical"] },
            "emotional_intensity":{ "type": "string", "enum": ["none", "low", "moderate", "high", "extreme"] },
            "narrative_potential":{ "type": "integer", "minimum": 1, "maximum": 10 },
            "information_density":{ "type": "string", "enum": ["sparse", "moderate", "dense"] },
            "temporal_nature":    { "type": "string", "enum": ["timeless", "evolving", "ephemeral"] }
          }
        },
        "detected_themes": {
          "type": "array",
          "description": "Key themes or topics detected in the content",
          "items": { "type": "string" }
        },
        "suggested_processing": {
          "type": "string",
          "enum": ["full_narrative", "flexible_narrative", "minimal_narrative", "data_focused"]
        },
        "special_elements": {
          "type": "array",
          "description": "Notable elements requiring special handling (formulas, diagrams, etc.)",
          "items": {
            "type": "object",
            "properties": {
              "type":        { "type": "string" },
              "description": { "type": "string" }
            }
          }
        }
      }
    },
    "notes": {
      "type": "array",
      "description": "Footnotes or end-of-chapter notes (if any)",
      "items": { "type": "string" }
    }
  }
}

```

**Key features of this schema:**

- **Content Blocks with Types:** Each entry in `blocks` is a structured object with a `type` (heading, paragraph, list, etc.) and relevant fields. This mirrors Notion’s approach of dividing content into block types.
- **Nested `semantic_tags`:** Instead of separate fields like `semantic_role` or `semantic_type`, we group semantic annotations under a `semantic_tags` object within each block. For example, a heading block now contains `semantic_tags.role` (e.g. “chapter”), and a paragraph block contains `semantic_tags.type` (e.g. “narrative” or “insight”). This nesting improves clarity and future extensibility.
- **Content Metadata:** The `content_metadata` object captures high-level attributes about the whole document (knowledge layer, genre, style attributes, etc.), which can inform how the content is processed or displayed.

## 2. Knowledge Quantum Schema for **Aura** & **Services** Layers

For higher-level knowledge layers like *Aura* and *Services*, we use a **story-centric schema** (inspired by the provided **Knowledge Quantum v1** schema). This schema captures narrative structure, emotional trajectory, and detailed content blocks for those layers. We will reuse the general format of the Knowledge Quantum schema with slight adjustments for the Aura and Services context.

**Proposed adjustments for Aura/Services:**

- **Layer Types:** Extend the `layer_type` enum to include `"aura"` and `"services"` (in addition to `"dna"`, `"strategy"`, `"voice"`, etc.). These new types represent the Aura layer (brand voice/identity narratives) and Services layer (product/service narratives).
- **Layer Metadata:** Add corresponding metadata fields for these layers. For example, define `aura_attributes` (if Aura has special metadata beyond voice) and `service_attributes` for Services-specific data. These would be nested under `layer_metadata` and required when `layer_type` is `"aura"` or `"services"`.
- **Reuse Narrative Structure:** The Aura/Services content will have titles, abstracts, target audiences, etc., just like other knowledge quanta. We will leverage fields such as `overall_narrative` (mythic structure, stakes, plot outline, emotional trajectory) to structure the story of the brand’s aura or the services’ value proposition.
- **Semantic Signature:** Retain the `semantic_signature` field for cross-layer alignment, ensuring Aura and Services pieces can be linked semantically with related DNA/Brain/content pieces.

Below is an **outline** of the Knowledge Quantum schema with modifications for the Aura and Services layers (for brevity, we show key sections and highlight Aura/Services additions):

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "knowledge_quantum_v1.schema.json",
  "title": "Reset Order Knowledge Quantum",
  "description": "Unified story-centric schema for all knowledge layers",
  "type": "object",
  "required": [
    "quantum_id", "layer_type", "title", "slug", "abstract", "genre",
    "target_audience", "word_count", "brand_voice", "overall_narrative",
    "content_blocks", "emotional_goals", "coverage_report", "global_style",
    "layer_metadata"
  ],
  "properties": {
    "quantum_id": {
      "type": "string",
      "pattern": "^[a-z]+[_]?[a-f0-9]{8}$",
      "description": "Unique ID prefixed by layer (e.g., dna_, aura_, svc_ + 8 hex chars)"
    },
    "layer_type": {
      "type": "string",
      "enum": [
        "dna", "strategy", "voice", "content", "user_context", "telemetry",
        "aura", "services"
      ],
      "description": "Which knowledge layer this quantum belongs to"
    },
    "title": { "type": "string", "minLength": 5, "maxLength": 200 },
    "slug":  { "type": "string", "pattern": "^[a-z0-9]+(?:-[a-z0-9]+)*$" },
    "abstract": {
      "type": "string",
      "description": "2-5 sentence summary of this knowledge quantum"
    },
    "genre": {
      "type": "string",
      "description": "Content subtype (e.g., 'brand_bible', 'strategy_framework', 'voice_pattern')"
    },
    "target_audience": { "type": "string", "description": "Who this knowledge is for" },
    "word_count": { "type": "integer", "minimum": 50 },
    "estimated_read_time": { "type": "integer", "minimum": 1 },
    "brand_voice": {
      "type": "string",
      "enum": ["founder_voice", "coach_bear_voice", "community_voice", "system_voice"],
      "description": "Narrative voice persona used in this content"
    },
    "visual_identity": {
      "type": "string",
      "enum": ["heros_journey", "memoir", "community", "data_story", "system_narrative"],
      "description": "Visual/narrative style identity"
    },
    "program_methodology": {
      "type": "string",
      "enum": [
        "hero_journey_stages", "dopamine_fitness", "core_loops",
        "roots_of_addiction", "brotherhood", "knowledge_synthesis"
      ]
    },
    "narrative_frameworks": {
      "type": "string",
      "enum": [
        "storylines", "character_archetypes", "metaphors",
        "data_narratives", "system_stories"
      ]
    },
    "overall_narrative": {
      "type": "object",
      "description": "The high-level story arc of this knowledge piece",
      "required": ["mythic_structure", "stakes", "plot_outline", "emotional_trajectory"],
      "properties": {
        "mythic_structure": {
          "type": "string",
          "enum": ["hero_journey", "rebirth", "outlaw", "martyr", "creator", "system_evolution", "data_revelation", "custom"]
        },
        "stakes": { "type": "string", "description": "What is at risk if this knowledge isn’t applied?" },
        "contrarian_insight": { "type": "string", "description": "The unconventional truth revealed" },
        "plot_outline": {
          "type": "array",
          "description": "Key plot points or sections in order",
          "items": {
            "type": "object",
            "required": ["label", "summary", "block_ids"],
            "properties": {
              "label":   { "type": "string" },
              "summary": { "type": "string" },
              "block_ids": {
                "type": "array",
                "items": { "type": "string" }
              }
            }
          }
        },
        "emotional_trajectory": {
          "type": "array",
          "description": "Emotional highs and lows throughout the piece",
          "items": {
            "type": "object",
            "required": ["emotion", "intensity", "position"],
            "properties": {
              "emotion":   { "type": "string" },
              "intensity": { "type": "integer", "minimum": 1, "maximum": 10 },
              "position":  { "type": "number", "minimum": 0, "maximum": 1 }
            }
          }
        },
        "momentum_shifts": {
          "type": "array",
          "description": "Notable shifts in emotional momentum",
          "items": {
            "type": "object",
            "required": ["position", "from_emotion", "to_emotion", "intensity_drop"],
            "properties": {
              "position":      { "type": "number", "minimum": 0, "maximum": 1 },
              "from_emotion":  { "type": "string" },
              "to_emotion":    { "type": "string" },
              "intensity_drop":{ "type": "integer", "minimum": 1, "maximum": 10 }
            }
          }
        }
      }
    },
    "content_blocks": {
      "type": "array",
      "minItems": 1,
      "items": {
        "type": "object",
        "required": ["content_block_id", "title", "introduction", "cognitive_bites", "style_assessment", "reference_library"],
        "properties": {
          "content_block_id": { "type": "string" },
          "title": { "type": "string" },
          "introduction": {
            "type": "object",
            "properties": {
              "text":     { "type": "string" },
              "analysis": { "type": "string" }
            }
          },
          "cognitive_bites": {
            "type": "array",
            "description": "Fine-grained segments of the content and their effects",
            "items": {
              "type": "object",
              "required": ["sequence_id", "full_text", "bite_glue_explanation", "devices", "emotion", "emotion_intensity"],
              "properties": {
                "sequence_id":          { "type": "integer" },
                "full_text":            { "type": "string" },
                "bite_glue_explanation":{ "type": "string", "description": "Why this segment holds attention / transitions" },
                "devices": {
                  "type": "array",
                  "items": { "type": "string" },
                  "description": "Writing devices or techniques used (e.g., metaphor, question, shock)"
                },
                "emotion":           { "type": "string" },
                "emotion_intensity": { "type": "integer", "minimum": 1, "maximum": 10 },
                "tension_level":     { "type": "integer", "minimum": 1, "maximum": 10 },
                "gives_release":     { "type": "boolean" },
                "subversion":        { "type": "string" },
                "technical_gem":     { "type": "string" },
                "pull_quotes": {
                  "type": "array",
                  "items": { "type": "string" }
                }
              }
            }
          },
          "style_assessment": { "type": "string" },
          "reference_library": {
            "type": "object",
            "properties": {
              "word_choice_examples": { "type": "array", "items": { "type": "object" } },
              "sentence_examples":    { "type": "array", "items": { "type": "object" } },
              "paragraph_examples":   { "type": "array", "items": { "type": "object" } },
              "section_examples":     { "type": "array", "items": { "type": "object" } },
              "narrative_templates":  { "type": "array", "items": { "type": "object" } }
            }
          }
        }
      }
    },
    "emotional_goals": {
      "type": "object",
      "description": "Target emotional responses in the reader",
      "required": ["humor", "intellect", "empathy", "painful_intimacy", "inspiration", "brotherhood"],
      "properties": {
        "humor":            { "type": "boolean" },
        "intellect":        { "type": "boolean" },
        "empathy":          { "type": "boolean" },
        "painful_intimacy": { "type": "boolean" },
        "inspiration":      { "type": "boolean" },
        "brotherhood":      { "type": "boolean" }
      }
    },
    "coverage_report": {
      "type": "object",
      "description": "Count of content pieces achieving each emotional goal",
      "required": ["humor_bites", "intellect_gems", "empathy_bites", "whiplash_moments", "inspiration_bites", "brotherhood_ctas"],
      "properties": {
        "humor_bites":      { "type": "integer", "minimum": 0 },
        "intellect_gems":   { "type": "integer", "minimum": 0 },
        "empathy_bites":    { "type": "integer", "minimum": 0 },
        "whiplash_moments": { "type": "integer", "minimum": 0 },
        "inspiration_bites":{ "type": "integer", "minimum": 0 },
        "brotherhood_ctas": { "type": "integer", "minimum": 0 }
      }
    },
    "global_style": {
      "type": "object",
      "required": ["voice_signature", "legendary_potential", "distinctiveness_score"],
      "properties": {
        "voice_signature":       { "type": "string" },
        "legendary_potential":   { "type": "boolean" },
        "distinctiveness_score": { "type": "integer", "minimum": 1, "maximum": 10 },
        "creative_undercurrents":{ "type": "string" }
      }
    },
    "layer_metadata": {
      "type": "object",
      "description": "Layer-specific metadata extending the story",
      "properties": {
        "dna_attributes": {
          "type": "object",
          "properties": {
            "authority_level": {
              "type": "string",
              "enum": ["canonical", "reference", "draft"]
            },
            "immutability_hash": { "type": "string" },
            "foundational_principles": {
              "type": "array",
              "items": { "type": "string" }
            }
          }
        },
        "strategy_attributes": {
          "type": "object",
          "properties": {
            "strategy_type": { "type": "string" },
            "context_applicability": {
              "type": "array", "items": { "type": "string" }
            },
            "effectiveness_score": {
              "type": "number", "minimum": 0, "maximum": 1
            }
          }
        },
        "voice_attributes": {
          "type": "object",
          "properties": {
            "voice_type": { "type": "string" },
            "tone_characteristics": { "type": "object" },
            "consistency_score": {
              "type": "number", "minimum": 0, "maximum": 1
            }
          }
        },
        "content_attributes": {
          "type": "object",
          "properties": {
            "content_type": { "type": "string" },
            "generation_context": { "type": "object" },
            "quality_metrics":    { "type": "object" }
          }
        },
        "user_attributes": {
          "type": "object",
          "properties": {
            "user_id":    { "type": "string" },
            "preferences":{ "type": "object" },
            "interaction_score": {
              "type": "number", "minimum": 0, "maximum": 1
            }
          }
        },
        "telemetry_attributes": {
          "type": "object",
          "properties": {
            "event_type":    { "type": "string" },
            "metrics":       { "type": "object" },
            "severity":      { "type": "string" },
            "correlation_id":{ "type": "string" }
          }
        },
        "aura_attributes": {
          "type": "object",
          "description": "Additional metadata specific to Aura layer (brand identity)",
          "properties": {
            <!-- You can define Aura-specific fields here as needed -->
          }
        },
        "service_attributes": {
          "type": "object",
          "description": "Additional metadata for Services layer",
          "properties": {
            <!-- Define Services-specific fields here, e.g. service_category, etc. -->
          }
        }
      }
    },
    "semantic_signature": {
      "type": "string",
      "pattern": "^\\[.*\\].*$",
      "description": "Compound semantic signature for cross-layer matching"
    },
    "cross_layer_references": {
      "type": "array",
      "description": "References to related knowledge quanta in other layers",
      "items": {
        "type": "object",
        "properties": {
          "layer":        { "type": "string" },
          "quantum_id":   { "type": "string" },
          "relationship_type": { "type": "string" }
        }
      }
    },
    "insights": {
      "type": "array",
      "description": "Key insights extracted from this content",
      "items": {
        "type": "object",
        "required": ["text", "function", "origin_block_id"],
        "properties": {
          "text":           { "type": "string" },
          "tags":           { "type": "array", "items": { "type": "string" } },
          "function":       { "type": "string", "description": "How this insight is used or why it's notable" },
          "origin_block_id":{ "type": "string" }
        }
      }
    },
    "created_at": { "type": "string", "format": "date-time" },
    "updated_at": { "type": "string", "format": "date-time" },
    "quantum_metadata": {
      "type": "object",
      "description": "System metadata for processing",
      "properties": {
        "processing_version": { "type": "string" },
        "source_hash":        { "type": "string" },
        "processing_timestamp": { "type": "string", "format": "date-time" },
        "quality_score": {
          "type": "number", "minimum": 0, "maximum": 1,
          "description": "Quality assessment score 0-1"
        }
      },
      "required": ["processing_version", "processing_timestamp"]
    },
    "narrative_structure": {
      "type": "object",
      "description": "Structural context of the narrative",
      "properties": {
        "story_arc": {
          "type": "string",
          "enum": ["setup", "conflict", "resolution", "transformation"]
        },
        "narrative_voice": {
          "type": "string",
          "enum": ["first_person", "second_person", "third_person", "omniscient"]
        },
        "pacing": {
          "type": "string",
          "enum": ["slow_build", "moderate", "fast_paced", "urgent"]
        },
        "tension_level": {
          "type": "integer", "minimum": 1, "maximum": 10
        }
      },
      "required": ["story_arc", "narrative_voice"]
    }
  },
  "allOf": [
    { "if": { "properties": { "layer_type": { "const": "dna" } } },
      "then": { "properties": { "layer_metadata": { "required": ["dna_attributes"] } } } },
    { "if": { "properties": { "layer_type": { "const": "strategy" } } },
      "then": { "properties": { "layer_metadata": { "required": ["strategy_attributes"] } } } },
    { "if": { "properties": { "layer_type": { "const": "voice" } } },
      "then": { "properties": { "layer_metadata": { "required": ["voice_attributes"] } } } },
    { "if": { "properties": { "layer_type": { "const": "content" } } },
      "then": { "properties": { "layer_metadata": { "required": ["content_attributes"] } } } },
    { "if": { "properties": { "layer_type": { "const": "user_context" } } },
      "then": { "properties": { "layer_metadata": { "required": ["user_attributes"] } } } },
    { "if": { "properties": { "layer_type": { "const": "telemetry" } } },
      "then": { "properties": { "layer_metadata": { "required": ["telemetry_attributes"] } } } },
    { "if": { "properties": { "layer_type": { "const": "aura" } } },
      "then": { "properties": { "layer_metadata": { "required": ["aura_attributes"] } } } },
    { "if": { "properties": { "layer_type": { "const": "services" } } },
      "then": { "properties": { "layer_metadata": { "required": ["service_attributes"] } } } }
  ]
}

```

**Notes on Aura/Services Schema:** The above schema is **layer-agnostic**; it can represent any knowledge quantum. For Aura and Services, we primarily ensure the `layer_type` is set appropriately and include any special metadata needed for those layers (e.g., Aura might use `voice_attributes` or its own `aura_attributes` to capture brand identity specifics, and Services might include details on product/service contexts via `service_attributes`). In practice, an Aura knowledge quantum might have `genre: "brand_bible"` and use the **voice persona** fields heavily, whereas a Services quantum might have `genre: "service_playbook"` (for example) and detail how different components (app, community, retreats) fit into the story. The rich narrative structure (mythic structure, emotional goals, etc.) ensures these layers are presented as compelling stories rather than dry facts.

## 3. Foundation Schema for **DNA** and **Brain** Layers

The **DNA** layer (mission and values) and **Brain** layer (solution hypothesis and strategy) form the foundational knowledge of The Reset Order. We design a schema that captures these as structured data (more Q&A style, less narrative) since they represent core principles and hypotheses.

Unlike the story-driven schema above, this schema lists the key questions and answers defining the mission, problem, solution, and target customer insights. We can combine DNA and Brain into a single JSON object with clearly separated sections, or treat them as separate objects. Here, we present a unified schema with two top-level sections: `"dna"` and `"brains"` (analogous to *Layer 01* and *Layer 02* in the prompt):

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "reset_order_foundation.v1.schema.json",
  "title": "Reset Order – DNA & Brain (Foundation Layers)",
  "description": "Schema for mission, values, and solution hypothesis",
  "type": "object",
  "required": ["dna", "brains"],
  "properties": {
    "dna": {
      "type": "object",
      "description": "Our mission and core values (Layer 01: DNA)",
      "required": ["mission", "pain_description", "target_customers", "hypothesis", "why_we_give_a_fuck"],
      "properties": {
        "mission": {
          "type": "string",
          "description": "What is our objective for the next 10 years?"
        },
        "pain_description": {
          "type": "string",
          "description": "What pain are we solving?"
        },
        "target_customers": {
          "type": "string",
          "description": "Who suffers this pain? (General description of target audience)"
        },
        "hypothesis": {
          "type": "object",
          "description": "Our hypothesis about the problem/market",
          "properties": {
            "why_existing_solutions_fail": { "type": "string", "description": "Why current solutions don’t solve the pain" },
            "unique_insight":             { "type": "string", "description": "Our unique insight into the problem" },
            "balls_by_the_fist_index":    { "type": "integer", "description": "Boldness metric (1-10) for our insight/approach" }
          }
        },
        "why_we_give_a_fuck": {
          "type": "string",
          "description": "Why are we dedicating our lives to solving this problem? (Founders’ passion/motivation)"
        }
      }
    },
    "brains": {
      "type": "object",
      "description": "Solution hypothesis and strategy (Layer 02: Brains)",
      "required": ["target_customers", "hypothesis", "solution_proposal", "psychological_roots_of_addiction", "gravitational_pull_of_addiction", "why_existing_solutions_fail"],
      "properties": {
        "target_customers": {
          "type": "array",
          "description": "Key archetypes of people who suffer this pain, with deep insights for each",
          "items": {
            "type": "object",
            "required": ["name", "achilles_heel", "shadow", "charybdis", "charybdis_balls_by_the_fist_index", "prometheus", "medusa"],
            "properties": {
              "name": {
                "type": "string",
                "description": "Archetype name (e.g., 'The Overworked Exec')"
              },
              "achilles_heel": {
                "type": "object",
                "description": "Greatest emotional vulnerability of this archetype",
                "required": ["name", "description", "balls_by_the_fist_index"],
                "properties": {
                  "name":        { "type": "string" },
                  "description": { "type": "string" },
                  "balls_by_the_fist_index": {
                    "type": "integer",
                    "description": "Severity of this vulnerability (1-10)"
                  }
                }
              },
              "shadow": {
                "type": "object",
                "description": "This person’s worst fear about themselves (their 'shadow')",
                "required": ["name", "description", "balls_by_the_fist_index"],
                "properties": {
                  "name":        { "type": "string" },
                  "description": { "type": "string" },
                  "balls_by_the_fist_index": {
                    "type": "integer",
                    "description": "Severity of this fear (1-10)"
                  }
                }
              },
              "charybdis": {
                "type": "string",
                "description": "The 'drug' (vice) that makes them lose control",
                "enum": ["adderall", "alcohol", "cocaine", "benzos"]
              },
              "charybdis_balls_by_the_fist_index": {
                "type": "integer",
                "description": "How powerful that vice’s grip is (1-10)"
              },
              "prometheus": {
                "type": "object",
                "description": "A person in their life who unintentionally causes them pain ('Prometheus')",
                "required": ["name", "description", "balls_by_the_fist_index"],
                "properties": {
                  "name":        { "type": "string" },
                  "description": { "type": "string" },
                  "balls_by_the_fist_index": {
                    "type": "integer",
                    "description": "Pain intensity caused (1-10)"
                  }
                }
              },
              "medusa": {
                "type": "object",
                "description": "A person in their life who causes pain through well-intentioned actions ('Medusa')",
                "required": ["name", "description", "balls_by_the_fist_index"],
                "properties": {
                  "name":        { "type": "string" },
                  "description": { "type": "string" },
                  "balls_by_the_fist_index": {
                    "type": "integer",
                    "description": "Pain intensity caused (1-10)"
                  }
                }
              }
            }
          }
        },
        "hypothesis": {
          "type": "string",
          "description": "What we think will work (our core hypothesis for solving the pain)"
        },
        "solution_proposal": {
          "type": "string",
          "description": "The proposed solution (how we intend to solve the problem in practice)"
        },
        "psychological_roots_of_addiction": {
          "type": "array",
          "description": "Underlying psychological causes of the addictive behavior we address",
          "items": { "type": "object" }
          // (Details of each root can be defined in the future; for now, an object placeholder)
        },
        "gravitational_pull_of_addiction": {
          "type": "object",
          "description": "Factors that pull users back into addiction (and how we counteract them)",
          "properties": {
            "dopamine_dysregulation": {
              "type": "object",
              "description": "Imbalance in dopamine system and its effects",
              "required": ["balls_by_the_fist_index", "dopamine_fitness_score", "agency_momentum_vector"],
              "properties": {
                "balls_by_the_fist_index": {
                  "type": "integer",
                  "description": "Degree of dopamine dysregulation (1-10)"
                },
                "dopamine_fitness_score": {
                  "type": "integer",
                  "description": "Current 'dopamine fitness' level (1-10)"
                },
                "agency_momentum_vector": {
                  "type": "object",
                  "description": "Trajectory of personal agency (improving or declining)",
                  "required": ["name", "description", "balls_by_the_fist_index_first_derivative"],
                  "properties": {
                    "name":        { "type": "string", "description": "Direction of change (e.g., 'gaining agency')" },
                    "description": { "type": "string", "description": "Narrative description of this momentum" },
                    "balls_by_the_fist_index_first_derivative": {
                      "type": "number",
                      "description": "Rate of change of agency (positive/negative, mapped to 1-10 scale)"
                    }
                  }
                }
              }
            }
          }
        },
        "why_existing_solutions_fail": {
          "type": "object",
          "description": "Analysis of why current alternatives don’t solve the problem",
          "required": ["alternatives", "reasons"],
          "properties": {
            "alternatives": {
              "type": "array",
              "description": "Key alternative solutions and why they fall short",
              "items": {
                "type": "object",
                "required": ["name", "why_it_fails", "how_this_person_feels_about_it"],
                "properties": {
                  "name": { "type": "string", "description": "Name of the alternative solution (e.g., rehab, 12-step, etc.)" },
                  "why_it_fails": { "type": "string", "description": "Brief explanation of why this alternative fails" },
                  "how_this_person_feels_about_it": {
                    "type": "string",
                    "enum": ["positive", "negative", "neutral"],
                    "description": "How our target person perceives this alternative"
                  }
                }
              }
            },
            "reasons": {
              "type": "array",
              "description": "High-level reasons that existing solutions fail (general bullet points)",
              "items": { "type": "string" }
            }
          }
        }
      }
    }
  }
}

```

**Highlights of DNA/Brain Schema:**

- The top-level has two main sections: `"dna"` for mission/values and `"brains"` for solution strategy.
- **DNA section:** Captures the mission statement, problem description, target audience, a hypothesis summary (including why others fail and our insight), and a personal motivation field (`why_we_give_a_fuck`) to retain the passionate voice.
- **Brains section:** Details the solution hypothesis. It includes:
    - **Target Customers:** An array of archetypes with deep emotional profiles – each has an `achilles_heel`, `shadow`, and mythological references like `charybdis` (an overwhelming vice), `prometheus` (well-meaning source of pain), and `medusa` (well-intentioned cause of harm). These colorful fields ensure we capture the emotional landscape of users.
    - **Hypothesis & Solution Proposal:** Clear statements of our solution approach and what we plan to implement.
    - **Psychological Roots & Gravitational Pull:** Fields to enumerate the root causes of addiction and factors that pull users back, including measures like `dopamine_fitness_score` and `agency_momentum_vector` to quantify progress/regression. These fields allow a data-driven angle to the strategy.
    - **Why Existing Solutions Fail:** A breakdown of alternative solutions (like status quo or competitors) and why they don’t work, plus an array of summary reasons. This solidifies our unique value proposition.

Each field in the DNA/Brain schema is carefully labeled with descriptions, and required fields are set for key information (ensuring that any content conforming to this schema provides all critical answers).

---

**In summary**, we now have a set of complementary schemas for the Reset Knowledge Forge project:

- **Raw Content Schema:** for representing any written content (with headings, paragraphs, lists, etc.) along with semantic tagging for context.
- **Knowledge Quantum Schema:** for representing rich, narrative-driven knowledge pieces in layers like Aura (brand voice/identity stories) and Services (product narratives), ensuring each piece is structured as a cohesive story with measurable emotional impact.
- **Foundation (DNA/Brain) Schema:** for capturing the fundamental mission, vision, and strategy in a structured Q&A form, preserving the deep insights and colorful language that define The Reset Order’s unique approach.

These schemas together ensure that content across all layers – from high-level vision to detailed narrative to raw text – can be stored, retrieved, and processed in a consistent, **semantically rich** format. Each schema uses nested semantic tags or attributes to align with Notion-like retrieval and to facilitate intelligent content processing in the Knowledge Forge pipeline.