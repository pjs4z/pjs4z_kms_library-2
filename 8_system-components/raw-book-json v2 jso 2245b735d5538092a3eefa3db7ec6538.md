# raw-book-json.v2.jso

This schema represents linear content (e.g. a book or document) as an array of **content blocks**. It closely mirrors Notion’s content retrieval format, with each block containing its type, content, and semantic annotation. We’ve **nested semantic tags inside a `semantic_tags` object** within each block for clarity and alignment with standard content models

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