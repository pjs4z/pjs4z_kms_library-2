# text-mason-raw-book-ingestion-schema

# Revised Enhanced Raw Book Text Schema (Content Ingestion & Retrieval)

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://reset-order.ai/schemas/raw-book-json.v2.1.json",
  "title": "Reset Order · Enhanced Raw Content (Ingestion)",
  "type": "object",
  "required": ["document_id", "title", "blocks", "content_metadata"],
  "additionalProperties": false,
  "properties": {
    "document_id": { "type": "string", "description": "UUID v4 of the content piece" },
    "title": { "type": "string" },
    "introduction": {
      "type": "array",
      "description": "Introductory paragraphs before the first major heading (if any)",
      "items": { "type": "string" }
    },
    "blocks": {
      "type": "array",
      "description": "Linear sequence of content blocks (headings, paragraphs, lists, etc.) in reading order",
      "items": {
        "type": "object",
        "required": ["type"],
        "oneOf": [
          {
            "properties": {
              "type":  { "const": "heading" },
              "level": { "type": "integer", "enum": [2,3,4] },
              "text":  { "type": "string" },
              "semantic_tags": {
                "type": "object",
                "properties": {
                  "role": {
                    "type": "string",
                    "description": "Semantic role of this heading (e.g. 'chapter', 'principle', 'section')"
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
              "type": { "const": "paragraph" },
              "text": { "type": "string" },
              "semantic_tags": {
                "type": "object",
                "properties": {
                  "type": {
                    "type": "string",
                    "enum": ["narrative", "technical", "example", "definition", "insight", "data", "quote"],
                    "description": "Semantic category of this paragraph's content"
                  }
                  // (We can extend with emotional tone or context here in the future if needed)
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
                    "description": "What the list items represent"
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
                    "description": "Nature or source of this quote"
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
              // Code blocks have no semantic_tags in this schema
            },
            "required": ["type", "language", "content"]
          },
          {
            "properties": {
              "type":    { "const": "table" },
              "headers": { "type": "array", "items": { "type": "string" } },
              "rows":    { "type": "array", "items": { "type": "array", "items": { "type": "string" } } }
              // Tables have no semantic_tags in this schema
            },
            "required": ["type", "headers", "rows"]
          }
        ]
      }
    },
    "content_metadata": {
      "type": "object",
      "description": "High-level metadata about the content (auto-generated as much as possible)",
      "required": ["knowledge_layer", "content_genre", "semantic_attributes"],
      "properties": {
        "knowledge_layer": {
          "type": "string",
          "enum": ["dna", "strategy", "voice", "content", "user_context", "telemetry"],
          "description": "Which knowledge layer this content belongs to (context for retrieval)"
        },
        "content_genre": {
          "type": "string",
          "enum": ["narrative", "technical", "reference", "visual", "analytical", "procedural"],
          "description": "General genre/type of content"
        },
        "semantic_attributes": {
          "type": "object",
          "properties": {
            "formality_level":     { "type": "string", "enum": ["casual", "professional", "academic", "technical"] },
            "emotional_intensity": { "type": "string", "enum": ["none", "low", "moderate", "high", "extreme"] },
            "narrative_potential": { "type": "integer", "minimum": 1, "maximum": 10 },
            "information_density": { "type": "string", "enum": ["sparse", "moderate", "dense"] },
            "temporal_nature":     { "type": "string", "enum": ["timeless", "evolving", "ephemeral"] }
          },
          "description": "Stylistic and semantic attributes of the content (likely inferred via analysis)."
        },
        "detected_themes": {
          "type": "array",
          "description": "Key themes or topics detected in the content (auto-filled via NLP keyword/theme extraction)",
          "items": { "type": "string" }
        },
        "suggested_processing": {
          "type": "string",
          "enum": ["full_narrative", "flexible_narrative", "minimal_narrative", "data_focused"],
          "description": "Suggested handling mode for this content in our pipeline, based on its nature (auto-determined)."
        },
        "special_elements": {
          "type": "array",
          "description": "Notable elements requiring special handling (identified during ingestion, e.g. formulas, images placeholders, etc.)",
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
      "description": "Footnotes or endnotes (if any)",
      "items": { "type": "string" }
    }
  }
}

```