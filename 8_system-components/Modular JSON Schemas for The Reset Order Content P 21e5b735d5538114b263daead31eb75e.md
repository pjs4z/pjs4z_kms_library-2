# Modular JSON Schemas for The Reset Order Content Publishing

Each content schema below is a **self-contained JSON object** representing one piece of content for a given medium. The structures are **modular** – breaking the story into nested blocks (frames, sections, slides, etc.) for scalability. **Voice tone** and **music** fields are included for TikTok and YouTube to guide narration style and audio. The dummy content in each schema reflects The Reset Order’s storytelling principles, following a **mythic hero’s journey** arc and a **no-shame, high-agency** ethos (empowering voice that frames recovery as a heroic quest rather than a shameful retreat  ). These JSON examples are designed to be fed into an AI content generation pipeline, with all necessary copy, prompts, and metadata included.

## **TikTok Story (Graphical with Voiceover & Music)**

This schema represents a TikTok-style story told through sequential **frames** with images and voiceover. It includes a title for internal reference, a voice_tone for the narrator’s style, and an audio_theme to suggest background music. Each frame is a nested object containing the voiceover script (voiceover_text) and a visual description or prompt (visual_prompt). The content follows a heroic narrative in line with The Reset Order’s mythic arc and **no-shame** tone (e.g. the protagonist faces challenges without shame and rises to reclaim his “throne”). All copy and prompts needed to create the video (visuals + audio) are present within the JSON object.

```json
{
  "title": "The Call to Adventure",
  "voice_tone": "Inspirational and mythic",
  "audio_theme": "Epic orchestral background music",
  "frames": [
    {
      "frame": 1,
      "voiceover_text": "In every man's life, there comes a call to adventure - a moment that tests his spirit.",
      "visual_prompt": "A lone warrior standing at the edge of a dark forest at dawn."
    },
    {
      "frame": 2,
      "voiceover_text": "He faces his demons not with shame, but with the courage of a hero rising from a fall.",
      "visual_prompt": "The warrior stepping forward, a faint glow of light guiding his way."
    },
    {
      "frame": 3,
      "voiceover_text": "Through trials and support, he discovers the power to reclaim his throne and purpose.",
      "visual_prompt": "The warrior in a triumphant pose atop a mountain, sunrise behind him."
    }
  ]
}
```

## **YouTube Video (Graphical + Narration)**

The YouTube video schema is structured as an array of **sections** that together form the video narrative. It has a title and also includes voice_tone and audio_theme to set the narrator’s delivery style and background music mood. Each section object contains a section_title, the narrated script (narration), and a visual_description for the imagery or footage to show. The sections progress through a story arc (introduction, turning point, trials, transformation) reflecting the **hero’s journey**. The dummy content emphasizes empowerment and transformation without moral judgment (e.g. finding a brotherhood “instead of shame”, viewing trials as growth), aligning with The Reset Order’s values. All necessary narrative and visual cue information is included for generation.

```json
{
  "title": "From Darkness to Sovereignty",
  "voice_tone": "Empowering and brotherly",
  "audio_theme": "Steady, motivational background score",
  "sections": [
    {
      "section_title": "Introduction",
      "narration": "John was a man who had lost his way in the darkness of addiction. This video follows his heroic comeback journey.",
      "visual_description": "John sitting alone in a dimly lit room, surrounded by empty bottles."
    },
    {
      "section_title": "Turning Point",
      "narration": "At his lowest point, John realized his struggle was not a curse, but a call to adventure. He sought help and found a brotherhood instead of shame.",
      "visual_description": "John reaching out for help, another man clasping his hand firmly."
    },
    {
      "section_title": "Trials and Growth",
      "narration": "Through disciplined training and compassionate mentorship, John faced his inner demons. Each trial taught him that discipline is self-respect and that he is stronger than his setbacks.",
      "visual_description": "Montage of John training (running at dawn, meditating, attending a group session)."
    },
    {
      "section_title": "Transformation",
      "narration": "Emerging transformed, John reclaimed his sovereignty. He returned to his life as a new man - empowered, purposeful, and ready to guide others on the path.",
      "visual_description": "John standing tall with a confident smile, surrounded by friends who pat him on the back."
    }
  ]
}
```

## **Blog Post / Substack (Longform Essay with Images)**

This JSON schema models a long-form **blog post or Substack article**. It contains standard metadata like title, an optional subtitle, and author. The content is broken into **sections**, each with a heading and a list of paragraphs. Each section can also include an image_prompt describing an image to embed alongside that section. The modular structure allows easy reordering or expansion of sections. The dummy text follows a mythic recovery narrative (call to adventure, trials, return with sovereignty) and maintains a tone of compassion and empowerment (e.g. treating setbacks as lessons and avoiding shame). All copy for the article and descriptions for imagery are contained in the object, ready for an AI to generate the essay and accompanying graphics.

```json
{
  "title": "Return of the King: A Journey to Sovereignty",
  "subtitle": "How reclaiming your throne in recovery transforms your life",
  "author": "The Reset Order",
  "sections": [
    {
      "heading": "The Call to Adventure",
      "paragraphs": [
        "Every hero's journey begins with a call to adventure. In recovery, this is the moment a man decides to rise above addiction and chart a new path.",
        "In The Reset Order, we frame this not as a shameful admission of defeat, but as the courageous first step of a noble quest."
      ],
      "image_prompt": "A man standing at a crossroads at dawn, looking towards the rising sun."
    },
    {
      "heading": "Trials and Triumphs",
      "paragraphs": [
        "On the path, challenges appear as dragons to slay. From resisting old temptations to building new habits, each trial forges greater strength and self-respect.",
        "Crucially, setbacks aren't failures here - they are teachings. In our brotherhood, no man is judged for stumbling; instead, we ask what wisdom the fall revealed."
      ],
      "image_prompt": "The man battles a shadowy dragon, with faint images of friends behind him offering support."
    },
    {
      "heading": "Return with Sovereignty",
      "paragraphs": [
        "Ultimately, the journey leads back home. The man returns to his life not as who he was, but as a sovereign individual - a king reclaiming his throne.",
        "Armed with hard-won wisdom and a purpose-driven heart, he now helps others along the path. This is the heroic comeback: a return to sovereignty and service."
      ],
      "image_prompt": "The man wearing a crown standing tall among a group of men, all celebrating under a bright sky."
    }
  ]
}
```

## **Instagram Carousel (Image-First Storytelling)**

This schema outlines an Instagram carousel post, which is a sequence of **images (slides)** that together tell a story. The object includes a title for internal use and an array of slides. Each slide has an image_prompt (description of the visual to generate) and a slide_text which represents the text or message for that image (this could be text overlaid on the image or a short caption for that slide in the carousel). Additionally, there is a post_caption providing the full caption for the Instagram post. The carousel’s narrative is **image-driven**, with each slide depicting a part of the journey (e.g. a knight’s quest as a metaphor for recovery). The text emphasizes key points of the story (answering the call, facing trials without shame, reclaiming sovereignty with support) in a concise, inspirational way. All slides and caption content are included, making the carousel post generation-ready.

```json
{
  "title": "Heroic Journey Carousel",
  "slides": [
    {
      "image_prompt": "A lone knight at dawn, starting a journey on a path through a forest.",
      "slide_text": "Slide 1: Every journey to recovery begins with answering the call to adventure."
    },
    {
      "image_prompt": "The knight facing a fierce dragon in a dark cave.",
      "slide_text": "Slide 2: Trials will come. Each challenge is a lesson, not a shameful defeat."
    },
    {
      "image_prompt": "The knight standing with allies, victorious in sunlight.",
      "slide_text": "Slide 3: With courage and brotherhood, he reclaims his throne and returns stronger."
    }
  ],
  "post_caption": "Addiction is not a life sentence; it's a call to adventure. Follow this hero's journey from darkness to sovereignty. Each slide in this carousel tells a part of the story - a story of courage, growth, and the return of a man to his true, sovereign self. #HeroicJourney #NoShame #Sovereignty"
}
```

## **Website Content (Conversion-Focused Storytelling Blocks)**

This JSON schema represents a **web page** with conversion-focused storytelling sections. The top-level has a page_title, and an array of sections which act as content blocks on the page. Each section has an section_id (for unique reference or anchor), a heading, and a body text. Some sections include a subheading or an image_prompt for visuals that reinforce the message. The final section is a call-to-action (cta) with a button (button_text and button_url) to convert readers. The content is arranged to guide the visitor through a story: a heroic **Hero** section to capture interest, a **Problem** section addressing pain points compassionately (framing addiction without shame), a **Solution/Path** section presenting the program as the heroic path forward, a **Transformation** section highlighting the positive outcome (return to sovereignty), and a **CTA** inviting action. Each block is self-contained, and together they create a narrative-driven landing page aligned with The Reset Order’s empowering and mythic tone.

```json
{
  "page_title": "Reclaim Your Throne - Program Overview",
  "sections": [
    {
      "section_id": "hero",
      "heading": "Reclaim Your Throne",
      "subheading": "A Journey from Addiction to Sovereignty",
      "text": "Are you ready to begin your heroic comeback journey? The Reset Order welcomes you to a brotherhood where recovery is a quest, not a punishment. Take up the call to adventure and reclaim the throne of your life.",
      "image_prompt": "A determined man in modern armor standing before a throne, bathed in morning light."
    },
    {
      "section_id": "problem",
      "heading": "From Bondage to Freedom",
      "text": "Addiction isn't a moral failing - it's a strategy you once used to survive. We get it. Now, it's time to break free. In our no-shame environment, we explore the roots of your struggle with compassion, not judgment, so you can leave guilt behind.",
      "image_prompt": "Broken chains falling away from a man's hands, light bursting forth."
    },
    {
      "section_id": "solution",
      "heading": "A Heroic Path",
      "text": "Guided by the mythic hero's journey, our program gives you the tools and brotherhood to transform. With disciplined action and high-agency mentorship, you'll face challenges as trials that make you stronger. Step by step, you'll rise toward sovereignty.",
      "image_prompt": "A path climbing up a mountain, lined with torches, where silhouettes of men help each other upward."
    },
    {
      "section_id": "transformation",
      "heading": "Return of the King",
      "text": "Every quest has its triumph. As you progress, you'll feel the change - a return to your authentic, sovereign self. Confidence, purpose, and integrity become your new defaults. Like a king returning home, you carry the boon of wisdom to share with your world.",
      "image_prompt": "A man standing tall on a hill at sunrise, wearing a subtle crown of light, overlooking a valley."
    },
    {
      "section_id": "cta",
      "heading": "Answer the Call",
      "text": "The call to adventure is ringing. Will you answer it? Join The Reset Order and start your journey to sovereignty today.",
      "button_text": "Join Now",
      "button_url": "https://theresetorder.com/join"
    }
  ]
}
```