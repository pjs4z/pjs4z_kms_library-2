# The Reset Order Onboarding Flow and User Profile Schema

**Overview:** The Reset Order’s onboarding is designed as a mythic journey from the very first interaction. New users are guided to **“author their own myth”** – sharing their story, struggles, and aspirations – which the system transcribes, analyzes, and codifies into a rich user profile. This profile (in JSON form) maps the user’s life to a Hero’s Journey framework and tracks key dopamine-related factors, enabling highly personalized coaching and content delivery.

## Onboarding UX Flow (Narrative-Focused)

1. **Mythic Invitation – Call to Adventure:** The user is welcomed as the **hero of their story**, with an introduction that frames the program as an epic journey. They receive a prompt (via an embedded Typeform on the site) inviting them to *“begin your origin story.”* This sets a narrative tone, encouraging authenticity and excitement. The language emphasizes that by joining *The Reset Order*, they are answering a **call to adventure** in their life.
2. **Video Story Submission – Authoring the Myth:** Through the Typeform, the user records a **video response** (or uploads one) where they speak about themselves and their journey. Guiding prompts ensure they cover mythic narrative elements:
    - *Origin Story:* “Tell us about yourself and what led you here (your background and the spark for change).”
    - *Inner Demons:* “Describe your biggest challenges or vices – the ‘dragons’ or addictions you struggle with.”
    - *Golden Self Vision:* “Who do you aspire to become once these challenges are overcome (your ideal ‘golden’ self)?”
    - *Mentors & Inspirations:* “Mention any mentors, heroes, or influences (real or fictional) that guide or inspire you.”
    - *Turning Points:* “Share any big turning points or decisions in your journey so far.”
    
    By speaking in story terms, the **user effectively authors their own myth** – a powerful psychological step that invests them in the journey. The Typeform may also include a few direct questions (e.g. checkboxes or short answers) about **medication, supplements, or habits** to ensure those facts are captured if not mentioned in the narrative.
    
3. **Transcription & Semantic Analysis:** Once submitted, the video is **automatically transcribed** (using an AI transcription service). The system then performs **semantic analysis** on the transcript:
    - It identifies key **biographical facts** (age, occupation, location, etc.), and any mention of **medications or supplements** (e.g. “I take Adderall for ADHD”).
    - It extracts **dopamine-related variables**: if the user mentioned sleep quality, focus/attention issues, cravings, etc., these are noted. Even if not explicitly rated, the system can infer qualitative levels (e.g. “I can hardly focus without gaming” implies poor attention quality).
    - It recognizes **narrative elements** in the story. For example, references to struggles are tagged as possible “inner_demons,” statements of aspiration as “golden_self,” and significant events as “turning_points.” The mention of any guiding figures might be mapped to **mentor archetypes** (e.g. a wise teacher figure vs. a brotherhood support).
    - Using the Hero’s Journey framework, the **current stage** of the user is assessed. For instance, a newcomer seeking change might be classified in a *“Call to Adventure”* or just crossing the *“Threshold”*, whereas someone describing active struggle is in the *“Ordeal”* stage. This stage will later align with content tagging.
    - The user’s emotional tone and motivational style are also inferred (does the user respond to tough love or empathy? are they data-driven or story-driven?). These feed into initial **preference** settings.
4. **Profile Construction & Canonical Storage:** All extracted insights are compiled into the user’s **profile** in structured form. This profile is a JSON object (see schema below) containing:
    - **Biographical data** (age, occupation, goals, etc.) and join date.
    - **Narrative identity** elements (origin story summary, inner demons, golden self, turning points, mentor archetype references) distilled from the video.
    - **Dopaminergic profile:** any **medications, supplements, or other dopamine-related inputs** (like caffeine, nicotine, etc.) explicitly tracked in their own fields for easy reference. It also includes a **dopamine state** snapshot (e.g. current craving intensity, attention quality, sleep quality on a 1–10 scale).
    - **Journey stage** and progress metrics (current Hero’s Journey stage in the program, days in this stage, days sober or other habit streaks).
    - **Preferences** for content tone and style (e.g. prefers an **incendiary** “kick in the pants” tone or a compassionate tone, likes humor or not, prefers weekly check-ins, etc.).
    - The full **onboarding transcript** text is attached to preserve the user’s exact words. This not only provides rich context to the AI, but also reinforces that the user’s *own voice and story* are now part of the system’s knowledge.
    - A **semantic signature** string is generated for the profile, combining key tags like journey_stage, program, and voice. For example, a user in *Ordeal* stage might get a signature like `[voice:coach_bear] [journey_stage:ordeal] [program:dopamine_fitness] …`. This signature is stored with the profile for fast semantic search and filtering across the Reset Brain.
    
    The profile is then saved to the **Reset Brain** knowledge base in the **User Context (`user_ctx`) layer**. Structurally, it’s stored in both:
    
    - A **vector index** (Pinecone) with the transcript and narrative text embedded, enabling semantic search and retrieval (so the user’s story can be pulled into context when generating advice or content).
    - A **relational/JSON database** (Postgres or similar) for easy querying of profile fields (for example, to filter users by stage or trigger events when `days_sober` hits a milestone).
        
        This canonical storage ensures the user’s data becomes a first-class part of the “Reset Brain” – ready to inform personalized content generation.
        
5. **Personalized Journey Kick-off:** With the profile in place, the onboarding flow transitions into the user’s first personalized interaction. The system (often in the persona of **Coach Bear**) might present a **“Hero’s Profile”** summary back to the user – reinforcing their narrative. For example: *“Welcome, Warrior! You’ve stepped across the threshold. We see your origin in tech, your struggle with the **‘inner demon’ of procrastination**, and your vision of a confident, focused self. This journey won’t be easy, but you’re not alone – we’ll be your guide.”* This shows the user that their story was truly heard and sets the stage for coaching.
    
    From here, the **Reset Order** platform uses the profile to drive deep personalization. The first content or challenge delivered is tailored to the user’s journey stage and issues. For instance, someone whose profile shows *social media addiction* and *high craving intensity* might immediately get a *“Digital Detox Starter Kit”* content piece and a motivational message that speaks to their specific inner demon. The **narrative continuity** is maintained: future exercises and communications will keep referencing the user’s mythic elements (e.g. *“remember the **Golden Self** you described…”*). In essence, the user’s onboarding story becomes the backbone of an ongoing, personalized coaching narrative.
    

## Proposed User Profile Schema (JSON Format)

Below is a **JSON-compatible schema** for the user profile that meets the requirements. It captures all relevant information from the onboarding and supports ongoing updates. This schema aligns with the storytelling engine’s content taxonomy (e.g. Hero’s Journey stages, tone tags) so that user data can be cross-referenced with content metadata.

```json
{
  "user_journey": {
    "type": "object",
    "required": ["version", "stages", "progression_logic"],
    "properties": {
      "version": {
        "type": "string",
        "const": "1.0.0",
        "description": "SemVer for the journey schema itself."
      },
      "stages": {
        "type": "array",
        "minItems": 5,
        "description": "Ordered list of canonical stages the user passes through.",
        "items": {
          "type": "object",
          "required": [
            "id",
            "name",
            "codename",
            "alignment_pillar",
            "objective",
            "root_cause_targeted",
            "emotional_state",
            "narrative_prompt_template",
            "interventions",
            "metrics",
            "greatness_vector",
            "mission_alignment_index"
          ],
          "properties": {
            "id": { "type": "integer", "minimum": 1 },
            "name": { "type": "string", "description": "Human‑readable stage label." },
            "codename": {
              "type": "string",
              "description": "Short mythic alias (e.g. 'The Crucible')."
            },
            "alignment_pillar": {
              "type": "string",
              "enum": ["mind", "spirit", "mission", "action"],
              "description": "Which pillar of greatness the stage primarily trains."
            },
            "objective": {
              "type": "string",
              "description": "One‑sentence statement of what ‘winning’ this stage looks like."
            },
            "root_cause_targeted": {
              "type": "array",
              "description": "Which biopsychosocial roots of addiction this stage attacks.",
              "items": {
                "type": "string",
                "enum": [
                  "dopamine_dysregulation",
                  "reward_sensitivity_deficit",
                  "boredom_intolerance",
                  "stimulus_dependency",
                  "executive_function_fatigue",
                  "social_isolation"
                ]
              }
            },
            "emotional_state": {
              "type": "object",
              "required": ["baseline", "target"],
              "properties": {
                "baseline": { "type": "string", "description": "Typical feelings on entry." },
                "target": { "type": "string", "description": "Desired emotional north‑star on exit." }
              }
            },
            "narrative_prompt_template": {
              "type": "string",
              "description": "Mad‑lib style prompt the Aura layer plugs into personalised storytelling (e.g. 'You stand before the <shadow_dragon>…')."
            },
            "interventions": {
              "type": "array",
              "description": "Library of concrete plays Coach Bear can call.",
              "items": {
                "type": "object",
                "required": ["type", "description", "timing", "expected_effect"],
                "properties": {
                  "type": {
                    "type": "string",
                    "enum": [
                      "breathwork",
                      "cold_exposure",
                      "structured_exercise",
                      "dopamine_budget_planner",
                      "social_accountability_push",
                      "sleep_reset",
                      "supplement_protocol",
                      "story_reflection"
                    ]
                  },
                  "description": { "type": "string" },
                  "timing": {
                    "type": "string",
                    "description": "When in the day/week the play should fire (cron‑style or prose)."
                  },
                  "expected_effect": { "type": "string" }
                }
              }
            },
            "metrics": {
              "type": "array",
              "description": "Stage‑gated KPIs that unlock promotion.",
              "minItems": 1,
              "items": {
                "type": "object",
                "required": ["name", "kpi_definition", "success_threshold"],
                "properties": {
                  "name": { "type": "string" },
                  "kpi_definition": { "type": "string" },
                  "success_threshold": {
                    "type": ["number", "integer", "string"],
                    "description": "Value or rule that constitutes ‘pass’."
                  }
                }
              }
            },
            "greatness_vector": {
              "type": "integer",
              "minimum": 1,
              "maximum": 10,
              "description": "How epic this stage feels (1 = mundane grind; 10 = cinematic montage)."
            },
            "mission_alignment_index": {
              "type": "integer",
              "minimum": 1,
              "maximum": 10,
              "description": "How perfectly mind / spirit / mission / action must align before graduate to next stage."
            }
          }
        }
      },
      "progression_logic": {
        "type": "object",
        "description": "Rules that determine advancement through stages.",
        "required": ["promotion_rule", "relapse_rule"],
        "properties": {
          "promotion_rule": {
            "type": "string",
            "description": "Boolean logic (pseudo‑code) that checks stage metrics & alignment indices to approve promotion."
          },
          "relapse_rule": {
            "type": "string",
            "description": "Criteria that trigger an automatic fallback to an earlier stage (e.g. stimulant misuse, DRS < 40 for 3 days)."
          }
        }
      }
    }
  }
}

```

**Schema Highlights:**

- **Hero’s Journey Mapping:** The `journey_stage` object situates the user in the program’s Hero’s Journey arc, using standardized stage names (e.g. `"call"`, `"ordeal"`, `"return"`). It also tracks time-in-stage and the specific program track (`current_program`) the user is following. This helps target content to their current phase *and* allows tracking progress (e.g. `"days_sober"` in `progress_metrics` for an addiction reset context).
- **Mythic Narrative Constructs:** The `narrative_identity` section captures story elements derived from the user’s own narrative. This includes the **origin_story** (how they describe their past and catalyst for change), their **inner_demons** (primary struggles or negative patterns named by the user), their **golden_self** (a description of who they want to become), key **turning_points** in their life/journey, and any **mentor_archetypes** that apply (for example, maybe the user identifies with needing a “sage guide” or mentions a supportive community as a “brotherhood”). These fields map the user’s life to mythic archetypes, providing rich context for personalizing the coaching narrative.
- **Dopaminergic Profile & State:** There are explicit fields for **`medications`**, **`supplements`**, and **`other_dopamine_inputs`** (any other substances or habits influencing their dopamine system). For example, if the user takes ADHD medication or herbal supplements, or regularly consumes caffeine/nicotine, it’s listed here for coaches/algorithms to consider. The **`dopamine_state`** sub-object captures dynamic state variables like **craving_intensity**, **attention_quality**, and **sleep_quality** (on a numeric scale or qualitative rating). These reflect the user’s current neuropsychological state. This design makes it easy to see, at a glance or via query, how a user is doing in terms of dopamine-related well-being. Over time, these can be updated as the user reports changes (supporting an evolving log of state). For instance, a user might start with high craving and low sleep quality, and these values improve as they progress – the profile can be updated accordingly.
- **Preferences and Personalization:** The profile stores user **preferences** that tailor the coaching style. For example, `preferred_tone` might be *“incendiary”* if they respond well to a hard-hitting, no-nonsense tone, or *“compassionate”* if they need a gentler touch. `motivation_style` might indicate if they love data-driven arguments vs. inspiring stories. Even how they like to be addressed (`preferred_address`, e.g. *“brother”*) is noted. These preferences ensure the AI **coach persona** (like Coach Bear) speaks to the user in the most resonant way. The schema also includes `communication_frequency` for how often they want to be checked in on, and even a `humor_tolerance` flag for whether the user enjoys playful banter or prefers seriousness.
- **Transcript & Coach Notes:** The raw `onboarding_transcript` text is stored to maintain the user’s exact words. This allows the system to quote the user’s own phrases later (a powerful way to show the **user’s story is driving the narrative**). As coaching progresses, **coach_notes** (with timestamp, author, category) record significant observations or events. For example, notes can mark breakthroughs, struggles, or *relapses*, each categorized for easy filtering. This essentially creates a narrative journal of the user’s journey, written by the AI coach or human coaches. It supports **multiple updates over time** – every coaching session or milestone can append a new note, creating a timeline of how the story unfolds. (If needed, an additional `history` or `check_ins` log could snapshot quantitative state changes at intervals, but in practice many of those are captured in `coach_notes` and `progress_metrics`).
- **Semantic Signature & Cross-Referencing:** The `signature` field is a compact representation of the user’s current state/tags (formatted similarly to content signatures) – for example, it might include `[voice:coach_bear]` (indicating the coaching voice to use), `[journey_stage:ordeal]`, `[program_method:dopamine_fitness]`, etc. This mirrors the tagging scheme used for content pieces. The benefit is that the system can easily **cross-reference** the user’s context with the content library. For instance, when generating or retrieving content, it can match the user’s journey_stage and program to content that has the same tags. The profile’s structure aligns with the storytelling engine’s schemas (e.g. using the same enums for journey stages, tone, method), which enables a seamless lookup of relevant coaching stories, examples, or tips that fit the user’s situation. In short, the user profile is semantically intertwined with the content universe.
- **Support for Evolution:** The schema is designed to be updated. Fields like `updated_at` record the last update timestamp, and many fields (stage, progress metrics, dopamine_state, notes) will change as the user progresses. The structure can accommodate **multiple updates over time** – for example, when the user graduates from *“Ordeal”* to *“Transformation”* stage, the `stage` field is simply updated and `days_in_stage` reset. Key changes (like stage transitions or major milestones) can also be logged via coach_notes or a milestone entry. This ensures that the profile isn’t a static intake form, but a living document of the user’s journey. The system can always refer back to previous states (via notes or added history fields) to maintain narrative continuity (e.g. “Two months ago you were struggling with X, and now look how far you’ve come…”).

## Strategic Rationale: Integration with Reset Brain for Personalization

Designing the onboarding and profile this way provides a **strategic foundation** for The Reset Order’s personalized coaching engine:

- **Deep Personalization:** By capturing detailed facets of the user (from biographical facts to minute dopamine metrics), the **Reset Brain** can tailor content and coaching with laser precision. The profile resides in the **User Context layer** of the knowledge base, meaning every time the AI needs to deliver content or advice, it has a rich context to draw from. For example, when the user asks a question or a new module is delivered, the system can retrieve the user’s own words and relevant profile fields to shape the response. If the user’s profile says they are on *day 14 of sobriety* and struggling with *attention*, the AI can prioritize tips on focus appropriate for someone two weeks into detox. This level of personalization builds trust and efficacy – the user feels “the system really knows me.”
- **Narrative Continuity:** Because the user essentially **begins a story** during onboarding, all subsequent interactions can reference that story. The profile’s mythic fields and ongoing notes help the AI **“never lose the plot”** of the individual’s journey. The Hero’s Journey framework provides a common thread: the system recognizes what chapter of the journey the user is in and maintains that context. This might manifest as the coach AI reminding the user of their *“origin story”* during moments of doubt, or celebrating the *“return”* when they achieve a goal. The continuity is also literal – the user’s own phrases from the transcript can reappear, creating an effect that the narrative is co-authored by the user. For example, if the user described feeling like “*a lone wolf exiled from my tribe*,” a later coaching message might say “*Remember, even the lone wolf can find a new pack – your brotherhood is here.*” The system leverages the stored narrative to make the user feel seen and to reinforce identity-shifts (from the old narrative to a new empowering one).
- **Coaching Intelligence & Adaptivity:** The comprehensive profile enables a form of AI coaching that is **context-aware and proactive**. The inclusion of dopamine state variables and triggers means the system can detect when intervention is needed. For instance, a `context_trigger` might be set for “if `craving_intensity` stays high for 3 days, then alert Coach Bear to reach out with support” – this is facilitated by the structured data and trigger rules. The **Coach Bear AI** (and human coaches) can also use the profile to identify patterns: coach_notes categorized as “struggle” or “relapse” might show a pattern that every weekend is a danger zone, informing a coach to schedule outreach on Fridays. The structured **progress_metrics** (streaks, milestones) allow the system to congratulate and reward the user at the right times, reinforcing positive behavior. All of this amounts to an intelligent feedback loop: the user profile feeds data into the coaching engine, which in turn updates the profile with new observations – a cycle that continuously personalizes the experience as the user grows.
- **Integration with Content Engine:** The profile schema is intentionally aligned with the content and **knowledge forge** schemas. This means that the same language of tags and IDs is spoken across the system. If a piece of content is tagged for the *“ordeal”* stage and *“dopamine_fitness”* methodology, and the user is in that stage and program, matching that content to the user is straightforward – either via direct tag filtering or by using the profile’s `signature` in a semantic query. Moreover, the profile can serve as a context document for the LLM-based content generator: it can be injected (in part or whole) into prompts so that any new message or content piece is generated **with the user’s story in mind**. This **cross-referencing** capability is key to scaling personalized mythic content – the system can pull in a relevant anecdote from the content library that resonates with the user’s inner demon, or adapt a template story to fit the user’s origin story details. The result is a tight integration where user data and content co-evolve: as the user’s profile updates, different content becomes relevant, and as new content is added (e.g. a new article on “Overcoming Procrastination”), the system knows which users’ profiles indicate they need it.

In summary, the onboarding flow and profile schema work together to turn a user’s personal story into **actionable data** within The Reset Order’s Reset Brain system. By making the user the co-author of their journey narrative from day one, the platform achieves a deeply engaging experience. The structured profile ensures that this narrative (along with crucial psychological and biochemical details) is *remembered* and used at every turn – powering personalization, maintaining narrative continuity, and enabling an intelligent coaching process that adapts to each user’s mythic journey. **This approach not only personalizes the recovery/growth process, but mythologizes it – motivating users to become the heroes of their own lives.**