# Updated Foundation Schema for DNA & Brain Layers (Core Knowledge)

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "reset_order_foundation.v1.1.schema.json",
  "title": "Reset Order – DNA & Brain Foundational Knowledge",
  "type": "object",
  "required": ["dna", "brains"],
  "properties": {
    "dna": {
      "type": "object",
      "description": "Layer 01: Our mission, the pain point, and why we care (the soul of the brand).",
      "required": ["mission", "pain_description", "target_customers", "hypothesis", "why_we_give_a_fuck"],
      "properties": {
        "mission": {
          "type": "string",
          "description": "Our 10-year objective – the ultimate change we're aiming for."
        },
        "pain_description": {
          "type": "string",
          "description": "The deep pain in the world we are addressing (in visceral terms)."
        },
        "target_customers": {
          "type": "string",
          "description": "Who feels this pain most acutely? (High-level description, e.g. 'Ambitious professionals secretly struggling with addiction')."
        },
        "hypothesis": {
          "type": "object",
          "description": "Our core hypothesis about the problem and market.",
          "properties": {
            "why_existing_solutions_fail": {
              "type": "string",
              "description": "Why current solutions (rehabs, programs) aren't fixing the problem at scale."
            },
            "unique_insight":             {
              "type": "string",
              "description": "The unique insight we have – the angle others have missed (our contrarian thesis)."
            },
            "balls_by_the_fist_index":    {
              "type": "integer",
              "minimum": 1, "maximum": 10,
              "description": "How bold and game-changing our approach is (1 = timid, 10 = grabbing the problem by the throat)."
            }
          }
        },
        "why_we_give_a_fuck": {
          "type": "string",
          "description": "Our personal motivation: why this mission matters on a gut level (the founder's story, passion, 'personal why')."
        }
      }
    },
    "brains": {
      "type": "object",
      "description": "Layer 02: Our solution hypothesis, target user archetypes, and strategy (the intellect of the brand).",
      "required": ["target_customers", "hypothesis", "solution_proposal", "why_existing_solutions_fail"],
      "properties": {
        "target_customers": {
          "type": "array",
          "description": "Key archetypes of people suffering this pain, each as a mini-story with vulnerabilities and antagonists.",
          "items": {
            "type": "object",
            "required": ["name", "achilles_heel", "shadow", "charybdis"],
            "properties": {
              "name": {
                "type": "string",
                "description": "Archetype label (e.g., 'The Overworked Golden Boy')."
              },
              "achilles_heel": {
                "type": "object",
                "description": "Their greatest vulnerability or wound.",
                "properties": {
                  "name":        { "type": "string", "description": "Short name (e.g. 'Crippling Perfectionism')" },
                  "description": { "type": "string", "description": "Details of why this is their weak spot." },
                  "balls_by_the_fist_index": {
                    "type": "integer", "minimum": 1, "maximum": 10,
                    "description": "Severity of this vulnerability in their life."
                  }
                }
              },
              "shadow": {
                "type": "object",
                "description": "Their darkest fear about themselves (what they worry they truly are).",
                "properties": {
                  "name":        { "type": "string", "description": "Short name (e.g. 'Fraud')" },
                  "description": { "type": "string", "description": "How this fear manifests or where it comes from." },
                  "balls_by_the_fist_index": {
                    "type": "integer", "minimum": 1, "maximum": 10,
                    "description": "How intensely this fear haunts them."
                  }
                }
              },
              "charybdis": {
                "type": "string",
                "description": "The destructive vice or 'whirlpool' that pulls them under when they lose control (their drug of choice).",
                "enum": ["adderall", "alcohol", "cocaine", "benzos", "other"]
              },
              "charybdis_balls_by_the_fist_index": {
                "type": "integer",
                "minimum": 1, "maximum": 10,
                "description": "How powerful that vice’s grip is on them."
                /* Note: Not required; if missing, assume moderate 5 as default in analysis. */
              },
              "prometheus": {
                "type": "object",
                "description": "A person whose well-meaning help actually causes them pain (Prometheus gave fire, but at a cost).",
                "properties": {
                  "name":        { "type": "string" },
                  "description": { "type": "string" },
                  "balls_by_the_fist_index": {
                    "type": "integer", "minimum": 1, "maximum": 10,
                    "description": "How badly this help backfires or hurts (as perceived by the user)."
                  }
                }
              },
              "medusa": {
                "type": "object",
                "description": "A person whose influence or gaze turns them to stone – someone whose expectations or presence harms them, even if unintended.",
                "properties": {
                  "name":        { "type": "string" },
                  "description": { "type": "string" },
                  "balls_by_the_fist_index": {
                    "type": "integer", "minimum": 1, "maximum": 10
                  }
                }
              }
            }
          }
        },
        "hypothesis": {
          "type": "string",
          "description": "Our core hypothesis of what will actually help these people (the one-sentence big idea of our solution)."
        },
        "solution_proposal": {
          "type": "string",
          "description": "How we plan to implement that hypothesis in practice (the product/service/approach in plain terms)."
        },
        "psychological_roots_of_addiction": {
          "type": "array",
          "description": "Underlying psychological causes of the addictive behavior we address (to inform our content and approach).",
          "items": {
            "type": "object",
            "properties": {
              "name": { "type": "string" },
              "description": { "type": "string" },
              "root_type": { "type": "string", "description": "Category of root (trauma, conditioning, neurochemical, etc.)" }
            }
          }
        },
        "gravitational_pull_of_addiction": {
          "type": "object",
          "description": "Forces that pull users back into addiction, and our plan to counter them.",
          "properties": {
            "dopamine_dysregulation": {
              "type": "object",
              "description": "Imbalance in the brain's reward system that we need to fix.",
              "properties": {
                "balls_by_the_fist_index": {
                  "type": "integer", "minimum": 1, "maximum": 10,
                  "description": "How severe this imbalance typically is in our users."
                },
                "dopamine_fitness_score": {
                  "type": "integer", "minimum": 1, "maximum": 10,
                  "description": "A notional measure of someone's 'dopamine health' (our program will aim to raise this)."
                },
                "agency_momentum_vector": {
                  "type": "object",
                  "description": "Trajectory of personal agency (gaining or losing control over life).",
                  "properties": {
                    "name":        { "type": "string", "description": "Direction/trend (e.g., 'declining', 'building resilience')" },
                    "description": { "type": "string" },
                    "balls_by_the_fist_index_first_derivative": {
                      "type": "number",
                      "description": "Rate of change of agency (positive means improving control, negative losing it)."
                    }
                  }
                }
              }
            }
            // Future: we can add more factors like "social_isoation", "shame_cycle", etc. as needed.
          }
        },
        "why_existing_solutions_fail": {
          "type": "object",
          "description": "A summary of why alternatives don't work and a breakdown by each major alternative solution.",
          "required": ["alternatives", "reasons"],
          "properties": {
            "alternatives": {
              "type": "array",
              "description": "Specific alternatives (competitors or common approaches) and why each fails for our archetypes.",
              "items": {
                "type": "object",
                "required": ["name", "why_it_fails"],
                "properties": {
                  "name": { "type": "string", "description": "Name of the alternative (e.g., 'Traditional Rehab', 'AA Meetings', 'Self-help Books')." },
                  "why_it_fails": { "type": "string", "description": "Why this approach doesn't solve the core pain (our critique of it)." },
                  "how_our_user_feels": {
                    "type": "string",
                    "enum": ["hopeful", "skeptical", "burned", "indifferent"],
                    "description": "The sentiment our target user has toward this alternative (e.g. many are 'burned' by rehab experiences)."
                  }
                }
              }
            },
            "reasons": {
              "type": "array",
              "description": "General reasons (across all alternatives) for failure – high-level bullets we believe in.",
              "items": { "type": "string" }
            }
          }
        }
      }
    }
  }
}

```