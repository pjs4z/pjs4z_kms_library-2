# Integrated Hierarchical Content Schema Design

## Content Hierarchy Overview

We envision a **hierarchical content pipeline** where each content piece can spawn more refined or repurposed content. For example, an **Idea Blurb** (a short idea with a user objective) can lead to a **Concept Outline**, which can then be expanded into an **Essay-Form Story**, and finally adapted into a **30-second TikTok Video** or other formats. These are not isolated assets but rather linked stages of content development. We need a schema that captures this parent-child relationship among content pieces while storing each piece’s full details.

- **Idea Blurb:** A raw idea or pitch, including the intended user objective or goal. *(Root of the hierarchy; no parent.)*
- **Concept Outline:** An ordered outline or treatment expanding the idea. *(Derived from an Idea Blurb.)*
- **Essay-Form Story:** A full narrative or article version based on the outline. *(Derived from a Concept Outline.)*
- **Short Video (TikTok) Script:** A condensed script or storyboard for a 30-second video, derived from the essay. *(Derived from the Essay Story; could also be other formats like a Tweet thread, carousel, etc.)*

Each level uses the previous as a foundation. The schema should allow tracing this lineage and handling multiple branches (e.g. one story spawning both a video and a social post).

## Unified Schema for All Content Objects

All content pieces — whether an initial idea or a final video script — are stored in a single **Content** collection (using our existing `content_v1` schema). This unified approach ensures consistency and easy retrieval across all content types. Key fields of this schema include:

- **`content_id`** (e.g. `cp_ab12cd34`): Unique ID for the content piece.
- **`content_type`**: A label for the format or genre of the content. We will extend this enum to cover the new stages (e.g. `"idea_blurb"`, `"concept_outline"`, `"essay_story"`, `"short_video"`), alongside existing types like `"essay"`, `"video_script"`, `"social_media"`, etc. This field identifies what kind of content piece it is (idea, outline, article, video, etc.).
- **`title` & `abstract`**: A title and short summary of the piece. Even an idea blurb can have a brief title and a one-paragraph synopsis to contextualize the idea.
- **`blocks`**: An array of content blocks holding the actual text (or transcript) of the piece. Each block contains a chunk of text (paragraph, list item, etc.) and its type. This allows storing the full content for search and processing. For instance, an outline’s blocks might be bullet points; an essay’s blocks would be its paragraphs; a video script’s blocks could be script lines or scene descriptions.
- **`primary_tags` & `signature`**: Semantic metadata (tone, voice, format, etc.) for the content. Notably, the **format** tag can indicate things like `"short_video"`, `"script"`, `"storyboard"`, etc., which helps classify derivative formats.
- **`metadata`**: Additional attributes like word count, reading time, voice persona, etc., as defined in the schema. We can include an **`objective`** field here for idea blurbs – capturing the user’s goal or the content’s purpose (e.g. *“Motivate newcomers to start the program”*). This ensures the *stated user objective* of an Idea Blurb is recorded as part of its content metadata for reference throughout the derivation chain.

By using one schema, all content objects — from raw idea to finished product — share these fields. This uniformity lets us manage them in one collection/table (`Content`), simplifying queries and ensuring every piece has a title, summary, content blocks, and tags for consistency.

## Capturing Parent-Child Relationships

To represent the hierarchical derivation, we introduce a **parent reference** in the schema:

- **`parent_content_id`** (or e.g. `derived_from_id`): *Optional.* Points to the `content_id` of the immediate parent piece from which this content was derived. If a piece is original (like an Idea Blurb created from scratch), this field is null/absent. If it’s a derivative, this field stores the parent’s ID.

Using `parent_content_id` links content objects into a tree. For example, an Essay Story would have `parent_content_id` referencing the Outline it expanded. The Outline in turn has its `parent_content_id` set to the Idea Blurb. The TikTok Video script would list the Essay’s ID as its parent, and so on. This **one-to-many relationship** (one parent, many children) naturally models our content pipeline:

- *Idea Blurb:* `parent_content_id: null` (no parent).
- *Concept Outline:* `parent_content_id: <Idea Blurb’s ID>`
- *Essay-Form Story:* `parent_content_id: <Concept Outline’s ID>`
- *TikTok Video Script:* `parent_content_id: <Essay Story’s ID>`

We do **not** need a dedicated array of children in each parent; instead, children content can be found by querying for items whose `parent_content_id` matches a given piece’s ID. This keeps each content entry self-contained and avoids needing to update parent records when new derivatives are created. The schema remains clean and **hierarchical links are explicit** via the parent ID on each child.

**Multiple Derivations:** This design supports branching. Any content piece can have **multiple child derivatives** simply by having several other pieces point to it as their parent. For instance, one Concept Outline (parent) could lead to two different Essay variants (two child content records, each with `parent_content_id` = that outline’s ID). Likewise, a single Essay Story might spawn a short video script, an email newsletter, and a tweet thread in parallel – all three would reference the same Essay’s ID as their parent. There is no strict limit to the number of derivations a piece can have, enabling flexible content repurposing.

To maintain clarity, we might also store a field like **`derivation_type`** or rely on `content_type` to indicate the nature of the relationship. In practice, `content_type` already hints at this (e.g. a piece with `content_type = "video_script"` derived from a `"essay"` implies a repurposing from long-form to video format). We may enforce logical rules (e.g. an `"outline"` should have a parent that is an `"idea_blurb"`, not something random) at the application level, but the schema itself remains general.

## Storing Full Content for Each Piece

Every content object in this schema contains its **full content** independently, rather than storing just diffs or references to the parent’s text. This means the **complete text** (or media) of each stage is preserved within that object’s `blocks`. For example, the Concept Outline entry will include all the outline bullets in its own `blocks` array, even if many ideas came from the blurb. The Essay Story will have all its paragraphs in its `blocks`, even if it reuses points from the outline. We do this because:

- **Independence:** Each piece can be read, displayed, or used on its own without assembling content from its ancestors.
- **Versioning:** Derivative content often involves adaptation (expanding, rephrasing, adding new material). By storing full content, the child can evolve separately from the parent. The original idea text remains in the blurb; the story can diverge in wording or detail.
- **Search & Analytics:** We can index and perform NLP or vector embedding on each piece’s text separately. (Our block schema even allows storing embedding vectors per block for semantic search.) This way, a search query could directly find a relevant paragraph in the video script without needing to traverse back to the essay.
- **Resilience:** If a parent piece is edited or removed, the child still retains the content it had at creation. There’s no accidental “ripple effect” where changing an outline automatically alters the story content – any updates would be deliberate, managed operations.

Storing full content does imply some duplication (e.g. the essay might contain text that originated in the outline’s bullets), but this is an acceptable trade-off for clarity and decoupling. Each piece stands on its own, and the parent link is only used for reference or traceability, not for inheriting content at runtime.

## Content Types and Metadata Considerations

To implement this hierarchy cleanly, we will ensure our schema can distinguish the different **stages/formats** of content. As noted, extending the `content_type` (or a similar **genre/format** field) is key. Our existing system already recognizes a variety of formats – e.g., *essay, script, video_script, social_post, etc.* – in both content schema and tagging taxonomy. We will add new identifiers for the idea and outline stages if they don’t already exist. For example:

- `content_type: "idea_blurb"` – denotes an initial idea write-up.
- `content_type: "concept_outline"` – denotes an outline structure of a concept.
- (We might also use `content_type: "essay"` for the long-form story – this one already exists in the enum – and `content_type: "video_script"` for the TikTok script format, which also exists.)

Additionally, in the **`metadata`** or tags we can capture contextual info. An idea blurb’s metadata might include a **`user_objective`** (the goal of creating that content) and perhaps target audience or program theme (some of these like `target_audience` and `program_methodology` are already in our schema). Downstream pieces will naturally inherit the high-level purpose (implicitly via the parent link), but they can also have their own metadata (e.g. an essay might have a reading time, a video might have a runtime or a link in `media_refs`, etc.). The **`primary_tags`** (tone, voice, journey stage, etc.) may remain consistent through derivations or be adjusted by stage – the schema allows each piece to have its own tag profile. For instance, the essay and the video might both carry the tone "provocative" if that was set in the outline’s idea, but it’s stored with each piece so we can tweak if needed.

By using one schema for all content objects, we ensure that **every piece, regardless of type, has a common structure**. This makes it easy to store and retrieve hierarchical content. We simply need to make slight schema extensions (new `content_type` values and the `parent_content_id` field, plus an optional `objective` field for ideas) to support the full pipeline.

## Supporting Multiple Derivations and Examples

The design inherently supports multiple derivations from one parent. Because child records just point to their parent’s ID, you can have any number of children referencing the same parent content. For example, consider an idea blurb that is very rich – you might create two different outlines from it (perhaps exploring two angles of that idea). Those two Outline entries would both have `parent_content_id = <IdeaBlurbID>`. From one of those outlines, you could create three distinct essays (maybe tailored to different audiences); all three essays would list that one outline’s ID as parent. Later, one of those essays could spawn a short video script *and* an email newsletter; both child pieces reference the essay’s ID. This **branching tree** of content is easily represented by our schema. There’s no need for special cases – any content piece can serve as a parent for others, as long as you supply its ID in the child records.

**Example:**

- **cp_1 (Idea Blurb):** *"Overcoming Procrastination"* – a brief description of the idea and its objective (e.g. to help users build better habits). `content_type: "idea_blurb"`. No parent (root idea).
- **cp_2 (Concept Outline):** *"Procrastination Outline"* – bullet points outlining key story beats or arguments. `content_type: "concept_outline"`. `parent_content_id: cp_1` (derived from the idea).
- **cp_3 (Essay Story):** *"Why We Procrastinate and How to Stop"* – a full article built on the outline. `content_type: "essay"` (long-form). `parent_content_id: cp_2`. Contains multiple paragraph blocks with detailed content.
- **cp_4 (TikTok Script):** *"30s Motivational Video on Beating Procrastination"* – a script or narrative for a short video. `content_type: "video_script"` (short_video format). `parent_content_id: cp_3`. Its content blocks might be a few lines of punchy, spoken-style text.
- **cp_5 (Twitter Thread):** *"Thread: 5 Tips to Stop Procrastinating"* – a series of tweets distilled from the essay. `content_type: "social_media"` (perhaps specifically marked as a tweet_thread). `parent_content_id: cp_3`. Each block could correspond to one tweet in the thread.

All of these reside in the **Content** collection together. We can query any piece and see its full content and metadata. We can also traverse upward or downward: e.g., given cp_4 we see `parent_content_id = cp_3` and know it came from that essay; given cp_3 we could find all children (cp_4, cp_5, etc.) by searching content where `parent_content_id = cp_3`. This **integrated view** lets us track the creative lineage and also manage updates (for instance, if the idea’s objective changes, we might decide to update the descendants accordingly – we can find them via the links).

## Conclusion

In summary, the hierarchical content schema is **integrated and extensible**: all content objects from initial concept to final deliverable share the same schema structure and live in one database collection. We incorporate a `parent_content_id` field to establish parent-child links, enabling a clear hierarchy of derivations. Each content piece stores its **full content** (text blocks, etc.) and key metadata, so it is self-contained and can be utilized independently. This design supports one-to-many derivations (branching) naturally, as multiple child pieces can reference the same parent. By leveraging and slightly extending our existing `content_v1` schema (adding new content types and a parent reference), we achieve a flexible yet cohesive content model. It will handle an idea-to-video workflow (and beyond) in a consistent way, making it easy to trace content evolution and repurpose material across formats. This unified hierarchical schema provides a strong foundation for dynamic content creation, storage, and retrieval across all stages of the creative process.

**Sources:** The schema design builds upon our existing content schema definition and tagging taxonomy, ensuring all content types (essays, scripts, videos, etc.) and their inter-relations are represented in one system.