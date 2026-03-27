# knowledge-quantum-schema

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "knowledge_quantum_v1.1.schema.json",
  "title": "Reset Order Knowledge Quantum (Story-Centric Blueprint)",
  "type": "object",
  "required": [
    "quantum_id", "layer_type", "title", "slug", "abstract", "genre",
    "target_audience", "word_count", "brand_voice", "overall_narrative",
    "content_blocks", "emotional_goals", /* "coverage_report", "global_style" -> made optional */
    "layer_metadata"
  ],
  "properties": {
    "quantum_id": {
      "type": "string",
      "pattern": "^[a-z]+[_]?[a-f0-9]{8}$",
      "description": "Unique ID prefixed by layer (e.g., dna_XXXXXXXX, aura_XXXXXXXX, etc.)"
    },
    "layer_type": {
      "type": "string",
      "enum": [
        "dna", "strategy", "voice", "content", "user_context", "telemetry",
        "aura", "services"
      ],
      "description": "Knowledge layer this piece belongs to (incl. new 'aura' for brand voice narratives, and 'services' for product/service stories)."
    },
    "title": { "type": "string", "minLength": 5, "maxLength": 200 },
    "slug":  { "type": "string", "pattern": "^[a-z0-9]+(?:-[a-z0-9]+)*$" },
    "abstract": {
      "type": "string",
      "description": "2–5 sentence summary capturing the essence of this piece."
    },
    "genre": {
      "type": "string",
      "description": "Subtype or format of content (e.g., 'brand_bible', 'strategy_framework', 'voice_pattern', 'essay', 'video_script')."
    },
    "target_audience": {
      "type": "string",
      "description": "Who this piece is aimed at (could be an internal role or end-user persona)."
    },
    "word_count": { "type": "integer", "minimum": 50 },
    "estimated_read_time": { "type": "integer", "minimum": 1 },
    "brand_voice": {
      "type": "string",
      "enum": ["founder_voice", "coach_bear_voice", "community_voice", "system_voice"],
      "description": "Persona/voice to narrate this content (ensures tonal consistency)."
    },
    "visual_identity": {
      "type": "string",
      "enum": ["heros_journey", "memoir", "community", "data_story", "system_narrative"],
      "description": "Visual or narrative style theme (for Aura or content pieces with a design element)."
    },
    "program_methodology": {
      "type": "string",
      "enum": [
        "hero_journey_stages", "dopamine_fitness", "core_loops",
        "roots_of_addiction", "brotherhood", "knowledge_synthesis"
      ],
      "description": "Which of our program methodologies or models this content taps into."
    },
    "narrative_frameworks": {
      "type": "string",
      "enum": [
        "storylines", "character_archetypes", "metaphors",
        "data_narratives", "system_stories"
      ],
      "description": "Narrative devices emphasized (e.g., use of archetypal characters, heavy metaphors, data-driven storytelling, etc.)."
    },
    "overall_narrative": {
      "type": "object",
      "description": "High-level story arc and key structural elements of this piece.",
      "required": ["mythic_structure", "stakes", "contrarian_insight", "plot_outline", "emotional_trajectory"],
      "properties": {
        "mythic_structure": {
          "type": "string",
          "description": "Archetypal story pattern used (e.g., 'hero_journey', 'rebirth', 'outlaw', etc., or 'custom' for unique structures)."
        },
        "stakes": { "type": "string", "description": "What is at risk or on the line if the ideas in this piece are not embraced." },
        "contrarian_insight": { "type": "string", "description": "The unconventional truth or 'sacred cow' this piece challenges." },
        "plot_outline": {
          "type": "array",
          "description": "Sequence of major beats or sections in the story.",
          "items": {
            "type": "object",
            "required": ["label", "summary", "block_ids"],
            "properties": {
              "label":   { "type": "string", "description": "Short name of this story phase (e.g., 'Call to Adventure', 'Rock Bottom')." },
              "summary": { "type": "string", "description": "What happens in this phase, in brief." },
              "block_ids": {
                "type": "array",
                "items": { "type": "string" },
                "description": "List of content_block IDs that fall under this phase."
              }
            }
          }
        },
        "emotional_trajectory": {
          "type": "array",
          "description": "Planned emotional flow (major emotions and intensity from start (0.0) to end (1.0) of piece).",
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
          "description": "Key turning points where the emotional momentum changes sharply (often tension-release points).",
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
      "description": "The major sections or beats of the content, each with its text and meta-data.",
      "items": {
        "type": "object",
        "required": ["content_block_id", "title", "cognitive_bites"],
        "properties": {
          "content_block_id": { "type": "string", "description": "Unique ID for this content block (e.g. 'sec1', 'sec2' or GUID)." },
          "title": { "type": "string", "description": "Heading or internal label for this section." },
          "context": {
            "type": "object",
            "description": "Narrative intent and context tags for this section.",
            "properties": {
              "narrative_role": {
                "type": "string",
                "description": "Role of this section in the story (e.g. 'setup', 'rising_conflict', 'climax', 'resolution', 'aside')."
              },
              "emotional_tone": {
                "type": "string",
                "description": "Overall emotional tone intended (e.g. 'tense', 'hopeful', 'heartbreaking', 'comic relief')."
              },
              "directive": {
                "type": "string",
                "description": "What this section needs to accomplish (e.g., 'Introduce protagonist's problem and false hope', 'Deliver a gut-punch reality check')."
              }
            },
            "additionalProperties": false
          },
          "introduction": {
            "type": "object",
            "description": "Optional introduction or setup before the main text of this section (could be a lead-in paragraph or narrative bridge).",
            "properties": {
              "text":     { "type": "string" },
              "analysis": { "type": "string", "description": "Commentary on how this intro sets the stage (optional)." }
            }
          },
          "cognitive_bites": {
            "type": "array",
            "description": "Fine-grained segments (paragraphs or sentences) of the section, each annotated with its micro-effect.",
            "items": {
              "type": "object",
              "required": ["sequence_id", "full_text"],
              "properties": {
                "sequence_id": { "type": "integer", "description": "Position of this bite within the section (starting from 1)." },
                "full_text":   { "type": "string", "description": "The actual content of this segment." },
                "bite_glue_explanation": {
                  "type": "string",
                  "description": "Why this segment follows from the previous; how it maintains attention or flow."
                },
                "devices": {
                  "type": "array",
                  "items": { "type": "string" },
                  "description": "Literary/rhetorical devices used (e.g. 'metaphor', 'foreshadowing', 'question', 'humor')."
                },
                "emotion": {
                  "type": "string",
                  "description": "The primary emotion evoked by this segment (as intended by its content)."
                },
                "emotion_intensity": {
                  "type": "integer", "minimum": 1, "maximum": 10,
                  "description": "Intensity of the emotion (1-10 scale)."
                },
                "tension_level": {
                  "type": "integer", "minimum": 1, "maximum": 10,
                  "description": "Tension level at this point (how tight or suspenseful the narrative is)."
                },
                "gives_release": {
                  "type": "boolean",
                  "description": "Whether this segment provides a cathartic release or relief of tension built up earlier."
                },
                "subversion": {
                  "type": "string",
                  "description": "If present, how this segment subverts expectations or a previous narrative thread."
                },
                "technical_gem": {
                  "type": "string",
                  "description": "Any important technical insight or fact delivered here (mostly for technical/strategy content)."
                },
                "pull_quotes": {
                  "type": "array",
                  "items": { "type": "string" },
                  "description": "Notable lines that could serve as pull quotes or highlights."
                }
              }
            }
          },
          "style_assessment": {
            "type": "string",
            "description": "Post-generation style critique or summary of this section (e.g., 'needs more humor', 'voice is spot-on')."
          },
          "reference_library": {
            "type": "object",
            "description": "Reference snippets from our repository that influenced this section or were used verbatim.",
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
      "description": "Which emotional tones/goals this piece aims to hit (on/off flags, drawn from brand DNA).",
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
      "description": "Counts of how many times each emotional goal was actually realized in the content (auto-calculated post-draft).",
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
      "description": "Meta-level style and quality info for the piece.",
      "properties": {
        "voice_signature":       { "type": "string", "description": "A tagline for the voice/style (often same as input voice_signature from DNA profile)." },
        "legendary_potential":   { "type": "boolean", "description": "Whether this piece has potential to be a standout, iconic artifact for us." },
        "distinctiveness_score": { "type": "integer", "minimum": 1, "maximum": 10, "description": "How unique and on-brand the piece is (1 = generic, 10 = unmistakably ours)." },
        "creative_undercurrents":{ "type": "string", "description": "Underlying creative themes or motifs running through the piece (e.g., specific metaphors like 'the throne', or tonal undercurrents)." }
      }
    },
    "layer_metadata": {
      "type": "object",
      "description": "Layer-specific metadata providing context depending on layer_type.",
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
            "generation_context": {
              "type": "object",
              "description": "Info about how this content was generated or will be used. For example, {\"format\": \"video_script\", \"length_seconds\": 90} or {\"platform\": \"twitter_thread\"}."
            },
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
          "description": "Additional metadata specific to Aura layer (brand/voice docs)",
          "properties": {
            // e.g., a field highlighting which brand pillar or value this piece reinforces, if needed
            "brand_pillar": { "type": "string" },
            "style_inspirations": { "type": "array", "items": { "type": "string" } }
          }
        },
        "service_attributes": {
          "type": "object",
          "description": "Additional metadata for Services layer pieces (product/service narratives)",
          "properties": {
            // e.g., which service or product feature this content is tied to
            "service_name": { "type": "string" },
            "service_stage": { "type": "string", "description": "e.g., 'MVP', 'beta', 'v2'" }
          }
        }
      }
    },
    "semantic_signature": {
      "type": "string",
      "pattern": "^\\[.*\\].*$",
      "description": "Compound semantic signature for cross-layer matching (automatically generated)."
    },
    "cross_layer_references": {
      "type": "array",
      "description": "Links to related knowledge quanta in other layers (for context or further reading)",
      "items": {
        "type": "object",
        "properties": {
          "layer":        { "type": "string" },
          "quantum_id":   { "type": "string" },
          "relationship_type": { "type": "string", "description": "How this piece relates (e.g., elaborates, contradicts, builds_on)" }
        }
      }
    },
    "insights": {
      "type": "array",
      "description": "Key insights extracted from this content for reuse (summaries, quotes, etc.)",
      "items": {
        "type": "object",
        "required": ["text"],
        "properties": {
          "text":           { "type": "string" },
          "tags":           { "type": "array", "items": { "type": "string" } },
          "function":       { "type": "string", "description": "How this insight might be used (e.g. 'hook_quote', 'lesson_learned')." },
          "origin_block_id":{ "type": "string" }
        }
      }
    },
    "created_at": { "type": "string", "format": "date-time" },
    "updated_at": { "type": "string", "format": "date-time" },
    "quantum_metadata": {
      "type": "object",
      "description": "System metadata for processing and versioning",
      "properties": {
        "processing_version": { "type": "string" },
        "source_hash":        { "type": "string" },
        "processing_timestamp": { "type": "string", "format": "date-time" },
        "quality_score": {
          "type": "number", "minimum": 0, "maximum": 1,
          "description": "Quality assessment score (0-1) from automated review."
        }
      },
      "required": ["processing_version", "processing_timestamp"]
    },
    "narrative_structure": {
      "type": "object",
      "description": "Additional structural context (if needed for specific uses)",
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
      }
      // narrative_structure is optional and can be extended; it's a finer breakdown that may not be needed if overall_narrative covers it.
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