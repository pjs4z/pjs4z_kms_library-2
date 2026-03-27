# The Reset Mind - Database Schema Design

## Overview

This schema design implements the 4-layer semantic architecture (DNA, Brain, Aura, Services) in PostgreSQL for Supabase.

## Core Schema Structure

### 1. DNA Layer Schema

```sql
-- Core mission and values documents
CREATE TABLE dna_documents (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    doc_type VARCHAR(50) NOT NULL, -- 'mission', 'problem_definition', 'values', 'positioning'
    title VARCHAR(255) NOT NULL,
    content TEXT NOT NULL,
    metadata JSONB DEFAULT '{}',
    version INTEGER DEFAULT 1,
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Mission alignment validations
CREATE TABLE dna_alignments (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    source_id UUID NOT NULL, -- ID from any other table
    source_type VARCHAR(50) NOT NULL, -- 'content', 'strategy', 'feature', etc.
    alignment_score DECIMAL(3,2) CHECK (alignment_score >= 0 AND alignment_score <= 1),
    alignment_rationale TEXT,
    validated_by VARCHAR(50) DEFAULT 'system', -- 'system', 'human', 'hybrid'
    created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Indexes
CREATE INDEX idx_dna_documents_type ON dna_documents(doc_type);
CREATE INDEX idx_dna_alignments_source ON dna_alignments(source_id, source_type);

```

### 2. Brain Layer Schema

```sql
-- Scientific knowledge and methodologies
CREATE TABLE brain_knowledge (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    knowledge_type VARCHAR(50) NOT NULL, -- 'dopamine_model', 'addiction_framework', 'recovery_method'
    title VARCHAR(255) NOT NULL,
    content TEXT NOT NULL,
    scientific_evidence JSONB DEFAULT '{}', -- references, studies, data
    confidence_score DECIMAL(3,2) DEFAULT 0.5,
    tags TEXT[] DEFAULT '{}',
    version INTEGER DEFAULT 1,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Program methodologies and blueprints
CREATE TABLE brain_methodologies (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    method_name VARCHAR(100) NOT NULL UNIQUE,
    description TEXT,
    steps JSONB NOT NULL, -- structured methodology steps
    prerequisites TEXT[] DEFAULT '{}',
    outcomes TEXT[] DEFAULT '{}',
    evidence_base UUID[] DEFAULT '{}', -- references to brain_knowledge
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Knowledge relationships and dependencies
CREATE TABLE brain_relationships (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    source_id UUID NOT NULL,
    target_id UUID NOT NULL,
    relationship_type VARCHAR(50) NOT NULL, -- 'requires', 'supports', 'contradicts', 'extends'
    strength DECIMAL(3,2) DEFAULT 0.5,
    metadata JSONB DEFAULT '{}',
    created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Indexes
CREATE INDEX idx_brain_knowledge_type ON brain_knowledge(knowledge_type);
CREATE INDEX idx_brain_knowledge_tags ON brain_knowledge USING GIN(tags);
CREATE INDEX idx_brain_relationships_source ON brain_relationships(source_id);

```

### 3. Aura Layer Schema

```sql
-- Voice personas and character definitions
CREATE TABLE aura_voices (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    voice_name VARCHAR(50) NOT NULL UNIQUE, -- 'coach_bear', 'founder', 'brother'
    character_bible JSONB NOT NULL, -- detailed character definition
    tone_attributes TEXT[] DEFAULT '{}',
    language_patterns JSONB DEFAULT '{}',
    emotional_range JSONB DEFAULT '{}',
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Visual design system
CREATE TABLE aura_visuals (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    visual_type VARCHAR(50) NOT NULL, -- 'color_palette', 'typography', 'imagery_style'
    name VARCHAR(100) NOT NULL,
    definition JSONB NOT NULL, -- color codes, font specs, style guides
    usage_contexts TEXT[] DEFAULT '{}',
    examples JSONB DEFAULT '{}',
    created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Content templates and patterns
CREATE TABLE aura_templates (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    template_type VARCHAR(50) NOT NULL, -- 'email', 'blog_post', 'social_media', 'video_script'
    name VARCHAR(100) NOT NULL,
    structure JSONB NOT NULL, -- template structure and variables
    voice_id UUID REFERENCES aura_voices(id),
    visual_guidelines JSONB DEFAULT '{}',
    quality_criteria JSONB DEFAULT '{}',
    created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Generated creative outputs
CREATE TABLE aura_outputs (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    job_id UUID NOT NULL, -- references services_jobs
    output_type VARCHAR(50) NOT NULL, -- 'copy', 'image_prompt', 'outline'
    content TEXT NOT NULL,
    voice_id UUID REFERENCES aura_voices(id),
    template_id UUID REFERENCES aura_templates(id),
    quality_scores JSONB DEFAULT '{}',
    metadata JSONB DEFAULT '{}',
    created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Indexes
CREATE INDEX idx_aura_outputs_job ON aura_outputs(job_id);
CREATE INDEX idx_aura_templates_type ON aura_templates(template_type);

```

### 4. Services Layer Schema

```sql
-- Job orchestration
CREATE TABLE services_jobs (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    job_type VARCHAR(50) NOT NULL, -- 'content_creation', 'coaching_session', 'analysis'
    status VARCHAR(20) NOT NULL DEFAULT 'pending', -- 'pending', 'processing', 'completed', 'failed'
    priority INTEGER DEFAULT 5,
    requested_by UUID, -- user_id from auth system
    input_params JSONB NOT NULL,
    output_schema JSONB NOT NULL, -- expected output structure
    created_at TIMESTAMPTZ DEFAULT NOW(),
    started_at TIMESTAMPTZ,
    completed_at TIMESTAMPTZ
);

-- Output schemas registry
CREATE TABLE services_schemas (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    schema_name VARCHAR(100) NOT NULL UNIQUE,
    version VARCHAR(20) NOT NULL,
    schema_definition JSONB NOT NULL, -- JSON Schema
    output_type VARCHAR(50) NOT NULL, -- 'blog_post', 'email', 'coaching_response'
    validation_rules JSONB DEFAULT '{}',
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Job execution steps
CREATE TABLE services_executions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    job_id UUID NOT NULL REFERENCES services_jobs(id),
    step_name VARCHAR(100) NOT NULL,
    layer VARCHAR(20) NOT NULL, -- 'aura', 'brain', 'dna'
    status VARCHAR(20) NOT NULL DEFAULT 'pending',
    input_data JSONB DEFAULT '{}',
    output_data JSONB DEFAULT '{}',
    error_details JSONB,
    started_at TIMESTAMPTZ DEFAULT NOW(),
    completed_at TIMESTAMPTZ
);

-- Final outputs
CREATE TABLE services_outputs (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    job_id UUID NOT NULL REFERENCES services_jobs(id),
    schema_id UUID REFERENCES services_schemas(id),
    output_data JSONB NOT NULL,
    quality_scores JSONB DEFAULT '{}',
    dna_alignment_score DECIMAL(3,2),
    metadata JSONB DEFAULT '{}',
    created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Indexes
CREATE INDEX idx_services_jobs_status ON services_jobs(status);
CREATE INDEX idx_services_jobs_type ON services_jobs(job_type);
CREATE INDEX idx_services_executions_job ON services_executions(job_id);

```

### 5. Cross-Layer Integration Tables

```sql
-- Content lineage tracking
CREATE TABLE content_lineage (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    content_id UUID NOT NULL,
    content_type VARCHAR(50) NOT NULL, -- 'aura_output', 'services_output', etc.
    parent_id UUID,
    parent_type VARCHAR(50),
    relationship VARCHAR(50) NOT NULL, -- 'derived_from', 'inspired_by', 'validates'
    created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Semantic tags across all layers
CREATE TABLE semantic_tags (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    entity_id UUID NOT NULL,
    entity_type VARCHAR(50) NOT NULL, -- table name
    layer VARCHAR(20) NOT NULL, -- 'dna', 'brain', 'aura', 'services'
    tag_category VARCHAR(50) NOT NULL,
    tag_value VARCHAR(100) NOT NULL,
    confidence DECIMAL(3,2) DEFAULT 1.0,
    created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Usage analytics
CREATE TABLE usage_analytics (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    entity_id UUID NOT NULL,
    entity_type VARCHAR(50) NOT NULL,
    action VARCHAR(50) NOT NULL, -- 'viewed', 'generated', 'edited', 'approved'
    user_id UUID,
    metadata JSONB DEFAULT '{}',
    created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Indexes
CREATE INDEX idx_semantic_tags_entity ON semantic_tags(entity_id, entity_type);
CREATE INDEX idx_semantic_tags_layer ON semantic_tags(layer, tag_category);
CREATE INDEX idx_content_lineage_content ON content_lineage(content_id, content_type);

```

### 6. Vector Storage Integration

```sql
-- Vector embeddings reference (actual vectors in Pinecone)
CREATE TABLE vector_embeddings (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    source_id UUID NOT NULL,
    source_type VARCHAR(50) NOT NULL,
    source_layer VARCHAR(20) NOT NULL,
    pinecone_id VARCHAR(255) NOT NULL UNIQUE, -- ID in Pinecone
    embedding_model VARCHAR(50) NOT NULL DEFAULT 'text-embedding-3-small',
    metadata JSONB DEFAULT '{}',
    created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Semantic search cache
CREATE TABLE search_cache (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    query_hash VARCHAR(64) NOT NULL, -- SHA256 of query
    query_text TEXT NOT NULL,
    results JSONB NOT NULL, -- cached results from Pinecone
    expires_at TIMESTAMPTZ NOT NULL,
    created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Indexes
CREATE INDEX idx_vector_embeddings_source ON vector_embeddings(source_id, source_type);
CREATE INDEX idx_search_cache_hash ON search_cache(query_hash);
CREATE INDEX idx_search_cache_expires ON search_cache(expires_at);

```

## Supabase-Specific Features

### Row Level Security (RLS) Examples

```sql
-- Enable RLS on sensitive tables
ALTER TABLE services_jobs ENABLE ROW LEVEL SECURITY;
ALTER TABLE services_outputs ENABLE ROW LEVEL SECURITY;

-- Policy for job creators to see their own jobs
CREATE POLICY "Users can view own jobs" ON services_jobs
    FOR SELECT USING (auth.uid() = requested_by);

-- Policy for admins to see all jobs
CREATE POLICY "Admins can view all jobs" ON services_jobs
    FOR ALL USING (auth.jwt() ->> 'role' = 'admin');

```

### Realtime Subscriptions

```sql
-- Enable realtime for job status updates
ALTER PUBLICATION supabase_realtime ADD TABLE services_jobs;
ALTER PUBLICATION supabase_realtime ADD TABLE services_executions;

```

### Database Functions

```sql
-- Function to validate DNA alignment
CREATE OR REPLACE FUNCTION validate_dna_alignment(
    p_content JSONB,
    p_content_type VARCHAR
) RETURNS DECIMAL AS $$
DECLARE
    v_score DECIMAL;
BEGIN
    -- Alignment logic here
    -- This is a placeholder for the actual implementation
    v_score := 0.85;

    RETURN v_score;
END;
$$ LANGUAGE plpgsql;

-- Function to orchestrate job execution
CREATE OR REPLACE FUNCTION orchestrate_job(
    p_job_id UUID
) RETURNS VOID AS $$
BEGIN
    -- Update job status
    UPDATE services_jobs
    SET status = 'processing', started_at = NOW()
    WHERE id = p_job_id;

    -- Create execution steps
    -- This would be expanded with actual orchestration logic
    INSERT INTO services_executions (job_id, step_name, layer, status)
    VALUES
        (p_job_id, 'brain_query', 'brain', 'pending'),
        (p_job_id, 'aura_generation', 'aura', 'pending'),
        (p_job_id, 'dna_validation', 'dna', 'pending');
END;
$$ LANGUAGE plpgsql;

```

## Migration Notes

1. **Start with core tables**: DNA, Brain, Aura, Services layers
2. **Add integration tables**: After core tables are stable
3. **Enable RLS**: Before going to production
4. **Set up triggers**: For updated_at timestamps and cascading updates
5. **Create indexes**: After initial data load for better performance

## Next Steps

1. Review and adjust data types based on actual content
2. Add specific constraints for your business logic
3. Define detailed RLS policies for multi-tenancy
4. Create database functions for complex operations
5. Set up automated backups and monitoring