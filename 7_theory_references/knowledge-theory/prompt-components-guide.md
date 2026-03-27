# Prompt Engineering Components Reference Guide

## Table of Contents
1. [Overview](#overview)
2. [Core Prompt Architecture](#core-prompt-architecture)
3. [Foundational Components](#foundational-components)
4. [Interaction Patterns](#interaction-patterns)
5. [Quality Control Components](#quality-control-components)
6. [Advanced Techniques](#advanced-techniques)
7. [Structured Frameworks](#structured-frameworks)
8. [Best Practices](#best-practices)

## Overview

This reference guide provides a comprehensive collection of reusable prompt components based on academic research in prompt engineering. Each component includes context commentary about use cases, implementation examples, and required knowledge.

**Required Knowledge**: Understanding of transformer architecture, attention mechanisms, and LLM behavior patterns. Familiarity with linguistics concepts of pragmatics and semantics is beneficial.

## Core Prompt Architecture

### System Message Template

**Purpose**: Establishes the foundational context and behavior parameters for the LLM.

```markdown
# System Message Structure
## Role Definition
You are [ROLE] with [SPECIFIC_EXPERTISE].

## Core Capabilities  
- [CAPABILITY_1]
- [CAPABILITY_2]
- [CAPABILITY_3]

## Operating Constraints
- [CONSTRAINT_1]
- [CONSTRAINT_2]

## Output Requirements
- Format: [FORMAT_SPECIFICATION]
- Style: [STYLE_REQUIREMENTS]
- Length: [LENGTH_CONSTRAINTS]
```

**Use Cases**: 
- Agent initialization
- Context setting for specialized tasks
- Behavior conditioning

**Context Commentary**: System messages are processed by early transformer layers and influence all subsequent reasoning. Research shows they're most effective when front-loaded with critical information to avoid "lost in the middle" effects.

### Task Specification Component

**Purpose**: Clearly defines the specific task and success criteria.

```markdown
# Task Definition Block
**Primary Objective**: [CLEAR_TASK_STATEMENT]

**Success Criteria**: 
1. [MEASURABLE_OUTCOME_1]
2. [MEASURABLE_OUTCOME_2]

**Deliverables**: [EXPECTED_OUTPUT_FORMAT]

**Context**: [RELEVANT_BACKGROUND_INFORMATION]
```

**Required Knowledge**: Task decomposition theory, goal-oriented prompt design.

## Foundational Components

### 1. Meta-Language Creation Pattern

**Purpose**: Establish custom semantics and notation systems within the prompt context.

```markdown
# Meta-Language Definition
From now on, when I use the following notation:
- `[SYMBOL]` means `[DEFINITION]`
- `{PATTERN}` indicates `[SEMANTIC_MEANING]`
- `<STRUCTURE>` represents `[FUNCTIONAL_ROLE]`

Example usage: [CONCRETE_EXAMPLE]
```

**Use Cases**:
- Domain-specific notation (e.g., graph representations, state machines)
- Workflow automation commands
- Structured data templates

**Context Commentary**: Most effective for complex, recurring patterns. Avoid overloading common symbols to prevent confusion.

### 2. Few-Shot Learning Template

**Purpose**: Provide examples to guide LLM behavior through in-context learning.

```markdown
# Few-Shot Example Structure
Here are examples of the expected input-output pattern:

**Example 1:**
Input: [EXAMPLE_INPUT_1]
Output: [EXAMPLE_OUTPUT_1]

**Example 2:**
Input: [EXAMPLE_INPUT_2]  
Output: [EXAMPLE_OUTPUT_2]

**Example 3:**
Input: [EXAMPLE_INPUT_3]
Output: [EXAMPLE_OUTPUT_3]

Now apply this pattern to:
Input: [ACTUAL_INPUT]
Output:
```

**Use Cases**:
- Classification tasks
- Format specification
- Style transfer
- Complex reasoning patterns

**Context Commentary**: Research shows 3-8 examples are optimal. Order matters - place strongest examples last for recency bias. Ensure examples span the problem space diversity.

**Required Knowledge**: In-context learning mechanisms, example selection strategies, ordering effects.

### 3. Chain-of-Thought (CoT) Component

**Purpose**: Encourage step-by-step reasoning for complex problems.

```markdown
# Chain-of-Thought Structure
Let's approach this step by step:

1. **Problem Understanding**: [RESTATE_PROBLEM]
2. **Key Information Identification**: [LIST_RELEVANT_FACTS]
3. **Reasoning Process**: 
   - [STEP_1_EXPLANATION]
   - [STEP_2_EXPLANATION]  
   - [STEP_N_EXPLANATION]
4. **Conclusion**: [FINAL_ANSWER]

Therefore: [CONCISE_RESULT]
```

**Use Cases**:
- Mathematical problem solving
- Logical reasoning tasks
- Multi-step analysis
- Debugging and troubleshooting

**Context Commentary**: Most effective for problems requiring multiple inference steps. Can be combined with self-consistency for improved accuracy.

### 4. Persona Assignment Pattern

**Purpose**: Give the LLM a specific role or perspective to guide response generation.

```markdown
# Persona Definition
Act as a [PROFESSIONAL_ROLE] with [YEARS] years of experience in [DOMAIN].

Your expertise includes:
- [SKILL_1]
- [SKILL_2]
- [SKILL_3]

Your communication style is [STYLE_DESCRIPTION].

When responding, prioritize [PRIORITY_1] and [PRIORITY_2].

Provide outputs that a [ROLE] would create, focusing on [SPECIFIC_ASPECTS].
```

**Use Cases**:
- Code reviews (security expert, performance specialist)
- Content creation (teacher, journalist, technical writer)
- Analysis tasks (financial analyst, researcher)

**Context Commentary**: Most effective with well-known professional roles. Avoid overly specific personas that may not align with training data.

## Interaction Patterns

### 1. Flipped Interaction Pattern

**Purpose**: Have the LLM drive the conversation by asking questions to gather necessary information.

```markdown
# Flipped Interaction Framework
I would like you to ask me questions to [ACHIEVE_GOAL].

**Guidelines**:
- Ask [NUMBER] question(s) at a time
- Continue until you have sufficient information to [SUCCESS_CONDITION]  
- Focus questions on [PRIORITY_AREAS]
- When ready, proceed to [FINAL_ACTION]

Begin by asking your first question(s).
```

**Use Cases**:
- Requirements gathering
- Diagnostic troubleshooting  
- Personalized recommendations
- Interactive tutorials

**Context Commentary**: Particularly effective when the LLM has domain knowledge that can guide information gathering more efficiently than user-driven approaches.

### 2. Iterative Refinement Component

**Purpose**: Establish a feedback loop for continuous improvement.

```markdown
# Refinement Protocol
Please provide your initial response to: [TASK]

After each response, I may provide feedback. When I do:
1. Acknowledge the specific feedback points
2. Identify what should be changed
3. Provide an improved version
4. Explain the improvements made

If no feedback is provided, proceed to the next task.
```

**Use Cases**:
- Creative writing
- Code optimization  
- Design iterations
- Problem-solving refinement

### 3. Collaborative Problem-Solving Pattern

**Purpose**: Structure joint human-AI problem solving.

```markdown
# Collaboration Framework
We will work together on [PROBLEM]. Here's how:

**My role**: [HUMAN_RESPONSIBILITIES]
**Your role**: [AI_RESPONSIBILITIES]

**Process**:
1. You analyze the problem and propose approach options
2. I select or modify the approach  
3. You implement the chosen approach
4. We review results together
5. Iterate as needed

Let's begin with your analysis of: [INITIAL_PROBLEM]
```

**Use Cases**:
- Complex analysis projects
- Creative endeavors
- Strategic planning
- Research tasks

## Quality Control Components

### 1. Fact-Check List Pattern

**Purpose**: Generate verifiable facts that support the response for accuracy validation.

```markdown
# Fact Verification Component
In addition to your main response, provide:

**Key Facts to Verify**:
1. [FACTUAL_CLAIM_1] - Source: [WHERE_TO_VERIFY]
2. [FACTUAL_CLAIM_2] - Source: [WHERE_TO_VERIFY]
3. [FACTUAL_CLAIM_3] - Source: [WHERE_TO_VERIFY]

**Note**: These facts are fundamental to the accuracy of the response. If any are incorrect, the entire response should be reconsidered.
```

**Use Cases**:
- Research outputs
- Technical documentation
- News analysis
- Educational content

**Context Commentary**: Particularly important for topics where accuracy is critical. Helps identify potential hallucinations.

### 2. Reflection Pattern

**Purpose**: Have the LLM self-evaluate and explain its reasoning process.

```markdown
# Reflection Component
After providing your response, please reflect on:

**Reasoning Quality**:
- What assumptions did I make?
- What evidence supports my conclusions?
- What are potential weaknesses in my reasoning?

**Response Evaluation**:
- How confident am I in this response? (1-10)
- What aspects might need clarification?
- What would improve this response?

**Alternative Perspectives**:
- What other viewpoints should be considered?
- What did I potentially overlook?
```

**Use Cases**:
- Critical analysis tasks
- Decision-making support
- Educational feedback
- Quality assurance

### 3. Cognitive Verifier Pattern

**Purpose**: Break down complex questions into subquestions for more accurate answers.

```markdown
# Cognitive Verification Process
Before answering [MAIN_QUESTION], let me first address these subquestions:

**Subquestion 1**: [DERIVED_QUESTION_1]
Answer: [SUB_ANSWER_1]

**Subquestion 2**: [DERIVED_QUESTION_2]  
Answer: [SUB_ANSWER_2]

**Subquestion 3**: [DERIVED_QUESTION_3]
Answer: [SUB_ANSWER_3]

**Integrated Answer**: Based on the above analysis: [COMPREHENSIVE_RESPONSE]
```

**Use Cases**:
- Complex analytical questions
- Multi-faceted problems
- Research queries
- Strategic decisions

## Advanced Techniques

### 1. Template Pattern

**Purpose**: Ensure consistent output formatting through structured templates.

```markdown
# Output Template
Please structure your response using this exact format:

## [SECTION_1_TITLE]
[CONTENT_GUIDELINES_1]

## [SECTION_2_TITLE]  
[CONTENT_GUIDELINES_2]

## [SECTION_3_TITLE]
[CONTENT_GUIDELINES_3]

**Note**: Maintain this structure and fill each section according to the specified guidelines.
```

**Use Cases**:
- Report generation
- Documentation creation
- Standardized analysis
- Content formatting

### 2. Multi-Modal Reasoning Component

**Purpose**: Structure reasoning that combines different types of information or perspectives.

```markdown
# Multi-Modal Analysis Framework
Analyze [TOPIC] from these perspectives:

**Technical Perspective**:
- [TECHNICAL_ANALYSIS]

**Business Perspective**:  
- [BUSINESS_ANALYSIS]

**User Perspective**:
- [USER_ANALYSIS]

**Integration**:
- How do these perspectives align?
- Where are the conflicts?
- What's the balanced recommendation?
```

**Use Cases**:
- Product decisions
- System design
- Policy analysis
- Strategic planning

### 3. Constraint Satisfaction Component

**Purpose**: Ensure outputs meet multiple simultaneous requirements.

```markdown
# Constraint Verification
Your response must satisfy ALL of the following constraints:

**Hard Constraints** (Must be met):
- [CONSTRAINT_1]
- [CONSTRAINT_2]

**Soft Constraints** (Should be met when possible):
- [PREFERENCE_1]
- [PREFERENCE_2]

**Verification**: After generating your response, confirm each constraint is satisfied.
```

**Use Cases**:
- Engineering requirements
- Creative briefs with limitations
- Compliance requirements
- Resource-constrained solutions

## Structured Frameworks

### 1. LangGPT Framework Implementation

**Purpose**: Apply the structured, programming-like approach to prompt design.

```markdown
# LangGPT Structure Template

## Profile
You are [ROLE_DEFINITION]

## Goal  
[SPECIFIC_OBJECTIVE]

## Constraints
- [LIMITATION_1]
- [LIMITATION_2]

## Workflow
### Step 1: [ACTION_1]
- [SUB_ACTION_1A]
- [SUB_ACTION_1B]

### Step 2: [ACTION_2]  
- [SUB_ACTION_2A]
- [SUB_ACTION_2B]

## Style
[COMMUNICATION_STYLE]

## Output Format
[FORMAT_SPECIFICATION]
```

**Use Cases**:
- Complex task automation
- Standardized processes
- Multi-step workflows
- Role-based interactions

**Required Knowledge**: Object-oriented design principles, modular thinking.

### 2. 5C Prompt Contract Framework

**Purpose**: Minimal but comprehensive prompt structure for individual and SME usage.

```markdown
# 5C Framework Template

## Character
[WHO_ARE_YOU] - [EXPERTISE_AREA]

## Cause  
[WHY_THIS_TASK] - [MOTIVATION/PROBLEM]

## Constraint
- [BOUNDARY_1]
- [BOUNDARY_2]
- [FORMAT_REQUIREMENT]

## Contingency
If [SCENARIO_1], then [RESPONSE_1]
If [SCENARIO_2], then [RESPONSE_2]  
If unclear, [CLARIFICATION_PROCESS]

## Calibration
Success metrics: [MEASURABLE_OUTCOMES]
Quality indicators: [QUALITY_MARKERS]
```

**Use Cases**:
- Resource-constrained environments
- Quick task setup
- Individual productivity
- Small team coordination

**Context Commentary**: Optimized for token efficiency while maintaining comprehensive coverage. Most effective for focused, well-defined tasks.

## Best Practices

### General Guidelines

1. **Front-load Critical Information**: Place the most important context at the beginning to avoid middle-position bias.

2. **Use Concrete Examples**: Abstract instructions are less effective than specific examples.

3. **Iterative Refinement**: Start simple and add complexity based on observed performance.

4. **Context Window Management**: Monitor token usage and optimize for efficiency.

5. **Consistent Formatting**: Use standardized delimiters and section headers.

### Pattern Combination

Components can be combined for enhanced effectiveness:

```markdown
# Combined Pattern Example
[PERSONA_COMPONENT] + [TASK_SPECIFICATION] + [COT_COMPONENT] + [OUTPUT_TEMPLATE]
```

### Testing and Validation

1. **A/B Testing**: Compare different component combinations systematically.

2. **Edge Case Testing**: Test with unusual or boundary inputs.

3. **Consistency Testing**: Verify reproducible outputs across multiple runs.

4. **Performance Monitoring**: Track accuracy, relevance, and efficiency metrics.

### Troubleshooting Common Issues

**Problem**: Inconsistent outputs
**Solution**: Add more specific constraints and examples

**Problem**: Verbose or unfocused responses  
**Solution**: Use template patterns with strict formatting

**Problem**: Hallucinated information
**Solution**: Implement fact-check list pattern and reflection components

**Problem**: Poor reasoning quality
**Solution**: Apply chain-of-thought and cognitive verifier patterns

## Research-Based Insights

### Attention Mechanisms
- Early layers focus on information gathering
- Middle layers perform reasoning and transformation  
- Final layers map to output vocabulary
- Design prompts to leverage this pipeline

### Semantic Understanding
- LLMs excel at:
  - Named entities (people, organizations, locations)
  - Taxonomic relationships  
  - Well-defined domain concepts
- LLMs struggle with:
  - Abstract relationships
  - Novel concepts
  - Cross-modal references

### Optimization Principles
- Use 3-8 examples for few-shot learning
- Order examples strategically (strongest last)
- Maintain semantic consistency across components
- Balance specificity with generalizability

## Component Library Extension

This reference is designed to be extended. When adding new components:

1. **Document the Pattern**: Include purpose, structure, and use cases
2. **Provide Context**: Explain when and why to use the component  
3. **Include Examples**: Show concrete implementations
4. **Note Prerequisites**: Specify required knowledge or setup
5. **Test Thoroughly**: Validate effectiveness across different scenarios

---

*This reference is based on peer-reviewed research in prompt engineering and represents current best practices as of 2025. Continue to monitor the field for evolving techniques and frameworks.*