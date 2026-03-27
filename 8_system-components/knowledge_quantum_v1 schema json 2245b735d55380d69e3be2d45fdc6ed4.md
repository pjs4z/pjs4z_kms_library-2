# knowledge_quantum_v1.schema.json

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