# Design Document: Socioveil

## Overview

Socioveil is a serverless, event-driven AI platform built on AWS that orchestrates autonomous content creation and publication across social media platforms. The architecture leverages Amazon Bedrock for AI capabilities, LangGraph for multi-agent orchestration, and a suite of AWS services for scalable, secure execution.

The system operates as a collection of specialized agents coordinated through state machines, with human oversight checkpoints and comprehensive safety guardrails. Content flows through generation, filtering, review, and publication stages, with each stage implemented as serverless functions that scale independently.

### Key Design Principles

1. **Serverless-First**: All compute workloads run on AWS Lambda for automatic scaling and cost efficiency
2. **Agent-Based Architecture**: Specialized agents handle distinct responsibilities (content generation, trend monitoring, publishing)
3. **Safety by Design**: Multi-layer filtering with Bedrock Guardrails before any content reaches publication
4. **Event-Driven**: EventBridge schedules and triggers coordinate asynchronous workflows
5. **Stateful Orchestration**: LangGraph manages complex multi-step workflows with persistence
6. **Human Oversight**: Configurable review checkpoints maintain brand control

## Architecture

### System Components

```mermaid
graph TB
    subgraph "Frontend Layer"
        MC[Mission Control Dashboard<br/>Next.js + Amplify]
    end
    
    subgraph "API Layer"
        APIGW[API Gateway<br/>REST + WebSocket]
    end
    
    subgraph "Orchestration Layer"
        LG[LangGraph State Machine<br/>Agent Coordinator]
        EB[EventBridge<br/>Scheduled Triggers]
    end
    
    subgraph "Agent Layer"
        CG[Content Generator Agent<br/>Lambda]
        TJ[Trend Jacking Agent<br/>Lambda]
        AT[Atomization Agent<br/>Lambda]
        PUB[Publishing Agent<br/>Lambda]
    end
    
    subgraph "AI Services"
        BR[Amazon Bedrock<br/>Claude + SDXL]
        BRG[Bedrock Guardrails<br/>Veil Layer]
        BRKB[Bedrock Knowledge Base<br/>RAG]
    end
    
    subgraph "Data Layer"
        AUR[(Aurora Serverless<br/>PostgreSQL)]
        S3[(S3<br/>Assets + Logs)]
    end
    
    subgraph "External Services"
        TAV[Tavily AI<br/>Search API]
        AYR[Ayrshare<br/>Publishing API]
    end
    
    MC --> APIGW
    APIGW --> LG
    EB --> TJ
    LG --> CG
    LG --> AT
    LG --> PUB
    TJ --> LG
    CG --> BR
    CG --> BRG
    CG --> BRKB
    AT --> BR
    PUB --> AYR
    TJ --> TAV
    CG --> AUR
    AT --> AUR
    PUB --> AUR
    CG --> S3
    AT --> S3
    PUB --> S3
```


### Component Responsibilities

**Mission Control Dashboard**
- User interface for system monitoring and content management
- Real-time agent status display via WebSocket connections
- Content review queue with approve/reject workflows
- Brand guidelines editor with validation
- Analytics dashboard querying Aurora for engagement metrics

**API Gateway**
- REST endpoints for CRUD operations on brand guidelines, content, and user preferences
- WebSocket endpoint for real-time agent status updates
- Authentication via AWS Cognito integration
- Rate limiting and request throttling
- Request/response transformation and validation

**LangGraph State Machine**
- Orchestrates multi-agent workflows with defined state transitions
- Maintains execution context across agent invocations
- Implements retry logic and error handling policies
- Persists workflow state to Aurora for recovery and auditing
- Supports conditional branching based on agent outputs

**Content Generator Agent**
- Invokes Claude 3.5 Sonnet via Bedrock for text generation
- Invokes Stability AI SDXL via Bedrock for image generation
- Integrates with third-party APIs for video and audio generation
- Queries Bedrock Knowledge Base for RAG-enhanced generation
- Validates output against brand guidelines stored in Aurora
- Passes all content through Veil Layer before returning

**Trend Jacking Agent**
- Triggered every 30 minutes by EventBridge scheduled rule
- Queries Tavily AI API for trending topics in configured categories
- Evaluates trend relevance using Claude via Bedrock
- Generates content ideas and initiates Content Generator workflows
- Stores trend analysis results in Aurora for analytics

**Atomization Agent**
- Receives long-form content as input
- Uses Claude via Bedrock to identify key segments
- Generates platform-specific variants (Twitter, LinkedIn, Instagram, etc.)
- Respects character limits and formatting conventions per platform
- Outputs array of atomized posts with platform tags

**Publishing Agent**
- Receives approved content with scheduling metadata
- Queries Aurora for optimal posting times based on historical engagement
- Invokes Ayrshare API to publish to configured platforms
- Implements retry logic with exponential backoff for failed publications
- Records publication results and post IDs in Aurora

**Veil Layer (Bedrock Guardrails)**
- Scans content for PII using Bedrock Guardrails PII detection
- Evaluates content against hate speech, violence, and inappropriate content policies
- Applies digital watermarking to identify AI-generated content
- Logs all filter results and violations to S3
- Returns filtered content or rejection with violation reasons

**Aurora Serverless Database**
- Stores user profiles, authentication data, and role assignments
- Stores brand guidelines with versioning
- Stores content metadata, publication history, and engagement metrics
- Stores workflow execution history and state snapshots
- Stores trend analysis results and content ideas
- Auto-scales compute capacity based on load

**S3 Storage**
- Stores generated images, videos, and audio files
- Stores raw content before and after filtering
- Stores audit logs for compliance and traceability
- Implements lifecycle policies for cost optimization
- Serves assets via CloudFront CDN for Mission Control

**Bedrock Knowledge Base**
- Stores vector embeddings of successful posts
- Supports semantic search for RAG-enhanced content generation
- Automatically updates with high-performing content
- Integrates with Content Generator for context retrieval

## Components and Interfaces

### Content Generator Agent

**Interface:**
```typescript
interface ContentGenerationRequest {
  contentType: 'text' | 'image' | 'video' | 'audio';
  prompt: string;
  brandGuidelinesId: string;
  locale?: string;
  ragContext?: boolean;
}

interface ContentGenerationResponse {
  content: string | Buffer;
  contentUrl?: string;
  metadata: {
    modelUsed: string;
    generationTime: number;
    veilLayerPassed: boolean;
    violations?: string[];
  };
  watermark: string;
}
```

**Implementation Details:**
- Lambda function with 3GB memory, 5-minute timeout
- Retrieves brand guidelines from Aurora using brandGuidelinesId
- If ragContext is true, queries Bedrock Knowledge Base for similar successful posts
- Constructs prompt with brand guidelines and RAG context
- Invokes appropriate Bedrock model (Claude for text, SDXL for images)
- Passes generated content through Veil Layer
- If violations detected, regenerates up to 3 times with adjusted prompt
- Stores final content in S3 and returns URL
- Logs generation metadata to Aurora


### Atomization Agent

**Interface:**
```typescript
interface AtomizationRequest {
  longFormContent: string;
  contentType: 'webinar' | 'article' | 'video' | 'podcast';
  targetPlatforms: Platform[];
  brandGuidelinesId: string;
  minimumPosts: number;
}

interface Platform {
  name: 'twitter' | 'linkedin' | 'instagram' | 'facebook' | 'tiktok';
  characterLimit?: number;
  formatPreferences?: Record<string, any>;
}

interface AtomizationResponse {
  posts: AtomizedPost[];
  sourceContentId: string;
}

interface AtomizedPost {
  platform: string;
  content: string;
  mediaUrls?: string[];
  hashtags: string[];
  estimatedEngagement?: number;
}
```

**Implementation Details:**
- Lambda function with 2GB memory, 3-minute timeout
- Uses Claude via Bedrock to analyze long-form content structure
- Identifies key quotes, statistics, insights, and visual moments
- Generates platform-specific variants respecting character limits
- For each platform, applies formatting conventions (hashtags, mentions, emojis)
- Validates each post against brand guidelines
- Returns array of posts with platform tags and metadata

### Publishing Agent

**Interface:**
```typescript
interface PublishingRequest {
  posts: PublishingPost[];
  scheduleMode: 'immediate' | 'optimal' | 'scheduled';
  scheduledTime?: Date;
}

interface PublishingPost {
  content: string;
  platforms: string[];
  mediaUrls?: string[];
  brandGuidelinesId: string;
}

interface PublishingResponse {
  results: PublicationResult[];
  overallSuccess: boolean;
}

interface PublicationResult {
  platform: string;
  success: boolean;
  postId?: string;
  postUrl?: string;
  error?: string;
  publishedAt: Date;
}
```

**Implementation Details:**
- Lambda function with 1GB memory, 2-minute timeout
- If scheduleMode is 'optimal', queries Aurora for best posting times based on historical engagement
- If scheduleMode is 'scheduled', validates scheduledTime is in future
- For immediate or when scheduled time arrives, invokes Ayrshare API
- Ayrshare API call includes platform array, content, and media URLs
- Implements retry logic: 3 attempts with exponential backoff (1s, 2s, 4s)
- Records each publication attempt in Aurora with timestamp and result
- Returns aggregated results with success/failure per platform

### Trend Jacking Agent

**Interface:**
```typescript
interface TrendJackingExecution {
  categories: string[];
  brandGuidelinesId: string;
  maxTrends: number;
}

interface TrendJackingResult {
  trends: IdentifiedTrend[];
  contentIdeas: ContentIdea[];
  executionTime: number;
}

interface IdentifiedTrend {
  topic: string;
  relevanceScore: number;
  sources: string[];
  trendingPlatforms: string[];
}

interface ContentIdea {
  trendTopic: string;
  ideaDescription: string;
  suggestedPlatforms: string[];
  urgency: 'high' | 'medium' | 'low';
}
```

**Implementation Details:**
- Lambda function with 2GB memory, 5-minute timeout
- Triggered by EventBridge rule every 30 minutes
- Queries Tavily AI API with configured categories (e.g., "technology", "marketing", "business")
- Receives trending topics with metadata (volume, velocity, sources)
- For each trend, uses Claude via Bedrock to evaluate relevance to brand guidelines
- Generates relevance score (0-100) based on brand alignment
- For relevant trends (score > 60), generates 2-3 content ideas
- Stores trends and ideas in Aurora with timestamp
- Initiates Content Generator workflows for high-urgency ideas (score > 80)

### Veil Layer (Bedrock Guardrails)

**Interface:**
```typescript
interface VeilLayerRequest {
  content: string;
  contentType: 'text' | 'image' | 'video' | 'audio';
  guardrailId: string;
}

interface VeilLayerResponse {
  passed: boolean;
  filteredContent?: string;
  violations: Violation[];
  watermark: string;
}

interface Violation {
  type: 'pii' | 'hate_speech' | 'violence' | 'inappropriate' | 'brand_unsafe';
  severity: 'low' | 'medium' | 'high';
  details: string;
  location?: string;
}
```

**Implementation Details:**
- Invoked as part of Content Generator Agent workflow
- Uses Amazon Bedrock Guardrails API with configured guardrail ID
- PII detection scans for email addresses, phone numbers, SSNs, credit cards
- Content policy evaluation checks against hate speech, violence, sexual content
- Custom brand safety rules evaluate against prohibited topics from brand guidelines
- If violations detected, returns detailed violation array
- If passed, applies digital watermark (metadata embedded in content)
- Logs all evaluations to S3 for audit trail
- Processing time: <2s for text, <10s for multimedia


### LangGraph State Machine

**State Definitions:**
```typescript
enum WorkflowState {
  INITIATED = 'initiated',
  GENERATING_CONTENT = 'generating_content',
  FILTERING = 'filtering',
  AWAITING_REVIEW = 'awaiting_review',
  APPROVED = 'approved',
  REJECTED = 'rejected',
  ATOMIZING = 'atomizing',
  SCHEDULING = 'scheduling',
  PUBLISHING = 'publishing',
  COMPLETED = 'completed',
  FAILED = 'failed'
}

interface WorkflowContext {
  executionId: string;
  currentState: WorkflowState;
  contentRequest: ContentGenerationRequest;
  generatedContent?: ContentGenerationResponse;
  veilLayerResult?: VeilLayerResponse;
  reviewDecision?: 'approved' | 'rejected';
  atomizedPosts?: AtomizedPost[];
  publicationResults?: PublicationResult[];
  errors: WorkflowError[];
  retryCount: number;
  createdAt: Date;
  updatedAt: Date;
}
```

**State Transitions:**
```
INITIATED → GENERATING_CONTENT
GENERATING_CONTENT → FILTERING (on success)
GENERATING_CONTENT → FAILED (on max retries)
FILTERING → AWAITING_REVIEW (if human-in-loop enabled and passed)
FILTERING → GENERATING_CONTENT (if violations detected and retries remaining)
FILTERING → FAILED (if violations detected and max retries exceeded)
FILTERING → ATOMIZING (if human-in-loop disabled and atomization requested)
FILTERING → SCHEDULING (if human-in-loop disabled and no atomization)
AWAITING_REVIEW → APPROVED (on user approval)
AWAITING_REVIEW → REJECTED (on user rejection)
APPROVED → ATOMIZING (if atomization requested)
APPROVED → SCHEDULING (if no atomization)
REJECTED → FAILED
ATOMIZING → SCHEDULING (on success)
ATOMIZING → FAILED (on error)
SCHEDULING → PUBLISHING (when scheduled time arrives)
PUBLISHING → COMPLETED (on success)
PUBLISHING → FAILED (on max retries exceeded)
```

**Implementation Details:**
- LangGraph manages workflow state in memory during execution
- State snapshots persisted to Aurora after each transition
- Each agent invocation updates context and triggers state transition
- Error handling: agents return error objects that increment retryCount
- Max retries: 3 for content generation, 3 for publishing
- Workflow timeout: 30 minutes (prevents stuck workflows)
- Recovery: on Lambda cold start, loads latest state from Aurora and resumes

## Data Models

### Database Schema (Aurora PostgreSQL)

**users table:**
```sql
CREATE TABLE users (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  email VARCHAR(255) UNIQUE NOT NULL,
  name VARCHAR(255) NOT NULL,
  role VARCHAR(50) NOT NULL, -- 'admin', 'editor', 'reviewer', 'viewer'
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

**brand_guidelines table:**
```sql
CREATE TABLE brand_guidelines (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID REFERENCES users(id),
  name VARCHAR(255) NOT NULL,
  version INTEGER NOT NULL DEFAULT 1,
  is_active BOOLEAN DEFAULT true,
  tone VARCHAR(100), -- 'professional', 'casual', 'humorous', etc.
  voice_description TEXT,
  prohibited_topics TEXT[], -- array of topics to avoid
  required_hashtags TEXT[],
  color_scheme JSONB, -- {primary: '#hex', secondary: '#hex', ...}
  logo_url VARCHAR(500),
  visual_style_guide TEXT,
  target_audience TEXT,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  UNIQUE(user_id, name, version)
);
```

**content table:**
```sql
CREATE TABLE content (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID REFERENCES users(id),
  brand_guidelines_id UUID REFERENCES brand_guidelines(id),
  content_type VARCHAR(50) NOT NULL, -- 'text', 'image', 'video', 'audio'
  content_text TEXT,
  content_url VARCHAR(500),
  s3_key VARCHAR(500),
  model_used VARCHAR(100),
  generation_time_ms INTEGER,
  veil_layer_passed BOOLEAN,
  violations JSONB,
  watermark VARCHAR(255),
  status VARCHAR(50) DEFAULT 'draft', -- 'draft', 'pending_review', 'approved', 'rejected', 'published'
  reviewed_by UUID REFERENCES users(id),
  reviewed_at TIMESTAMP,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

**posts table:**
```sql
CREATE TABLE posts (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  content_id UUID REFERENCES content(id),
  platform VARCHAR(50) NOT NULL, -- 'twitter', 'linkedin', 'instagram', etc.
  post_text TEXT NOT NULL,
  media_urls TEXT[],
  hashtags TEXT[],
  external_post_id VARCHAR(255), -- ID from Ayrshare/platform
  external_post_url VARCHAR(500),
  scheduled_for TIMESTAMP,
  published_at TIMESTAMP,
  engagement_metrics JSONB, -- {likes: 0, shares: 0, comments: 0, ...}
  status VARCHAR(50) DEFAULT 'scheduled', -- 'scheduled', 'published', 'failed'
  error_message TEXT,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

**workflows table:**
```sql
CREATE TABLE workflows (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  execution_id VARCHAR(255) UNIQUE NOT NULL,
  user_id UUID REFERENCES users(id),
  workflow_type VARCHAR(100) NOT NULL, -- 'content_generation', 'trend_jacking', 'atomization'
  current_state VARCHAR(50) NOT NULL,
  context JSONB NOT NULL,
  retry_count INTEGER DEFAULT 0,
  started_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  completed_at TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

**trends table:**
```sql
CREATE TABLE trends (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  topic VARCHAR(255) NOT NULL,
  category VARCHAR(100),
  relevance_score INTEGER, -- 0-100
  sources TEXT[],
  trending_platforms TEXT[],
  content_ideas JSONB, -- array of ContentIdea objects
  detected_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  expires_at TIMESTAMP
);
```

**audit_logs table:**
```sql
CREATE TABLE audit_logs (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID REFERENCES users(id),
  action VARCHAR(100) NOT NULL, -- 'content_generated', 'content_filtered', 'content_published', etc.
  resource_type VARCHAR(50), -- 'content', 'post', 'brand_guidelines', etc.
  resource_id UUID,
  details JSONB,
  ip_address INET,
  user_agent TEXT,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### S3 Bucket Structure

```
socioveil-assets/
├── content/
│   ├── images/
│   │   └── {content_id}.png
│   ├── videos/
│   │   └── {content_id}.mp4
│   └── audio/
│       └── {content_id}.mp3
├── raw-content/
│   └── {content_id}/
│       ├── original.json
│       └── filtered.json
└── logs/
    ├── veil-layer/
    │   └── {date}/
    │       └── {execution_id}.json
    └── audit/
        └── {date}/
            └── {log_id}.json
```


## Correctness Properties

A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.

### Property 1: Content Type Routing

*For any* content generation request, the Content_Generator should invoke the appropriate AI model based on the content type (Claude for text, SDXL for images, appropriate services for video/audio), and the response metadata should indicate the correct model was used.

**Validates: Requirements 1.1, 1.2, 1.3, 1.4**

### Property 2: Brand Guidelines Validation

*For any* content generation request with associated brand guidelines, the Content_Generator should validate the generated content against those guidelines before returning the content.

**Validates: Requirements 1.5**

### Property 3: Retry on Guideline Violations

*For any* content that violates brand guidelines, the Content_Generator should attempt regeneration up to the maximum retry limit (3 attempts), and should not exceed this limit.

**Validates: Requirements 1.6**

### Property 4: Platform-Specific Atomization

*For any* long-form content and set of target platforms, the Atomization_Engine should generate at least one variant for each configured platform, and each variant should respect that platform's character limits and formatting conventions.

**Validates: Requirements 2.2, 2.3**

### Property 5: Minimum Atomization Output

*For any* long-form content provided to the Atomization_Engine, the output should contain at least 10 distinct posts.

**Validates: Requirements 2.4**

### Property 6: Comprehensive Content Filtering

*For any* generated content, the Veil_Layer should perform both PII detection and content policy evaluation before the content is approved for publication.

**Validates: Requirements 3.1, 3.3**

### Property 7: Violation Handling

*For any* content where the Veil_Layer detects violations (PII or policy), the content should be rejected, and the response should include specific violation details with type and severity.

**Validates: Requirements 3.2, 3.4**

### Property 8: Watermark Application

*For any* content that passes all Veil_Layer filters, a digital watermark should be applied and present in the response metadata.

**Validates: Requirements 3.5**

### Property 9: Human-in-the-Loop Queueing

*For any* content ready for publication when Human_In_The_Loop is enabled and Veil_Layer checks pass, the content should be queued for review and reviewers should be notified.

**Validates: Requirements 4.1, 4.2**

### Property 10: Review Decision Routing

*For any* content in review state, if approved it should proceed to publication workflow, and if rejected it should be archived and not proceed to publication.

**Validates: Requirements 4.3, 4.4**

### Property 11: HITL Bypass

*For any* content when Human_In_The_Loop is disabled, the content should proceed directly from Veil_Layer approval to scheduling/publication without entering review state.

**Validates: Requirements 4.5**

### Property 12: Optimal Scheduling

*For any* content scheduling request in 'optimal' mode, the Publishing_Pipeline should query historical engagement data and schedule the content for a time window identified as optimal based on that data.

**Validates: Requirements 5.1, 5.2**

### Property 13: Scheduled Publication Execution

*For any* content with a scheduled publication time, when that time arrives (or passes), the Publishing_Pipeline should invoke the Ayrshare API to publish to all configured platforms.

**Validates: Requirements 5.3**

### Property 14: Publication Recording

*For any* successful publication, a record should be created in the Aurora database containing post metadata, timestamp, platform, and external post identifiers.

**Validates: Requirements 5.4, 14.3**

### Property 15: Retry with Exponential Backoff

*For any* failed operation (Lambda execution, API call, publication), the system should retry up to 3 times with exponential backoff delays (1s, 2s, 4s or similar progression).

**Validates: Requirements 5.5, 13.4, 15.1**

### Property 16: Failure Alerting

*For any* operation that fails after exhausting all retries, the system should log the error details and create an alert visible in Mission_Control.

**Validates: Requirements 5.6, 15.2**

### Property 17: Trend API Querying

*For any* Trend_Jacking_Agent execution, the agent should query the Tavily AI API with configured categories and receive trending topics.

**Validates: Requirements 6.2**

### Property 18: Trend Relevance Evaluation

*For any* identified trend, the Trend_Jacking_Agent should evaluate its relevance against stored Brand_Guidelines and assign a relevance score.

**Validates: Requirements 6.3**

### Property 19: Content Idea Generation

*For any* trend with relevance score above threshold (>60), the Trend_Jacking_Agent should generate at least one content idea related to that trend.

**Validates: Requirements 6.4**

### Property 20: Idea Queueing

*For any* generated content idea, the Trend_Jacking_Agent should queue it for Content_Generator processing.

**Validates: Requirements 6.5**

### Property 21: Brand Guidelines Versioning

*For any* brand guidelines creation or update, the system should store the guidelines in Aurora with a version number, and updates should create new versions while preserving historical versions.

**Validates: Requirements 7.1, 7.2**

### Property 22: Latest Guidelines Retrieval

*For any* content generation request, the Content_Generator should retrieve and use the latest active version of the associated Brand_Guidelines.

**Validates: Requirements 7.3**

### Property 23: Visual Asset Storage

*For any* brand guidelines containing visual elements (logos, images), the assets should be stored in S3 and the database record should contain references (URLs or S3 keys) to those assets.

**Validates: Requirements 7.5**

### Property 24: Guidelines Display

*For any* user request to view brand guidelines, Mission_Control should return the current active version with all fields populated.

**Validates: Requirements 7.6**

### Property 25: Unique Workflow Execution IDs

*For any* workflow initiation, the system should create a state machine instance with a unique execution ID that is not reused across different workflow instances.

**Validates: Requirements 8.2**

### Property 26: State Transition Compliance

*For any* agent execution within a workflow, the state transitions should follow the defined LangGraph workflow rules (e.g., GENERATING_CONTENT can only transition to FILTERING or FAILED, not directly to PUBLISHING).

**Validates: Requirements 8.3**

### Property 27: State Transition Logging

*For any* state transition in a workflow, an audit log entry should be created containing the transition timestamp, previous state, new state, and agent identifier.

**Validates: Requirements 8.4**

### Property 28: Error State Handling

*For any* error during workflow execution, the system should transition to an appropriate error state and apply the defined retry policy before marking the workflow as FAILED.

**Validates: Requirements 8.5**

### Property 29: Workflow Persistence

*For any* completed workflow (success or failure), the final state and complete execution history should be persisted to the Aurora workflows table.

**Validates: Requirements 8.6**

### Property 30: Content Storage

*For any* published content, both the content itself and its metadata should be stored in S3, and a reference should exist in the Aurora content table.

**Validates: Requirements 9.1**

### Property 31: Engagement Metrics Update

*For any* post with available engagement metrics, the corresponding record in the posts table should be updated with the performance data.

**Validates: Requirements 9.2**

### Property 32: Knowledge Base Indexing

*For any* post that exceeds defined engagement thresholds, the post should be added to the Bedrock Knowledge Base as a vector embedding for future RAG queries.

**Validates: Requirements 9.3**

### Property 33: RAG Context Retrieval

*For any* content generation request with RAG enabled, the Content_Generator should query the Knowledge_Base for similar successful posts and include them in the generation context.

**Validates: Requirements 9.4, 9.5**

### Property 34: Locale Variant Generation

*For any* content generation request with localization enabled, the Content_Generator should produce content variants for each configured locale.

**Validates: Requirements 10.1**

### Property 35: Localized Visual Regeneration

*For any* visual content containing text when localization is enabled, the Content_Generator should regenerate separate images for each locale with localized text overlays.

**Validates: Requirements 10.5**

### Property 36: Regional Guidelines Validation

*For any* localized content variant, the system should validate that variant against the regional Brand_Guidelines for that locale (if regional guidelines exist).

**Validates: Requirements 10.4**

### Property 37: Review Queue Display

*For any* content queued for Human_In_The_Loop review, that content should appear in the Mission_Control review queue data structure with approve/reject action options.

**Validates: Requirements 11.2**

### Property 38: Analytics Data Retrieval

*For any* analytics request from Mission_Control, the system should query Aurora and return engagement metrics, publication history, and trend performance data.

**Validates: Requirements 11.3**

### Property 39: Guidelines Form Validation

*For any* brand guidelines submission through Mission_Control, the system should validate required fields and data formats before accepting the submission.

**Validates: Requirements 11.4**

### Property 40: Error Alert Creation

*For any* system error, an alert should be created and displayed in Mission_Control with error details and suggested actions.

**Validates: Requirements 11.5**

### Property 41: Role-Based Access Control

*For any* sensitive operation request, the system should verify the user's authentication and check their role permissions before allowing the operation to proceed.

**Validates: Requirements 11.6**

### Property 42: Secure Context Passing

*For any* Lambda function invocation, the invocation payload should include necessary context and credentials, and credentials should be retrieved from secure parameter storage (not hardcoded).

**Validates: Requirements 12.2**

### Property 43: Tavily API Integration

*For any* fact-checking or trend search request, the system should query the Tavily AI API with appropriate search terms and receive structured results.

**Validates: Requirements 13.1**

### Property 44: Ayrshare Publishing

*For any* content publication request, the Publishing_Pipeline should invoke the Ayrshare API with the content, target platforms, and media URLs.

**Validates: Requirements 13.2**

### Property 45: API Authentication

*For any* external API call (Tavily, Ayrshare), the request should include authentication credentials retrieved from secure parameter storage.

**Validates: Requirements 13.3**

### Property 46: API Response Validation

*For any* external API response received, the system should validate the response structure matches expected schema before processing the data.

**Validates: Requirements 13.5**

### Property 47: API Response Caching

*For any* cacheable API response (e.g., trend data within time window), subsequent identical requests should return cached data rather than making redundant API calls.

**Validates: Requirements 13.6**

### Property 48: Content Generation Logging

*For any* content generation operation, an audit log entry should be created containing request parameters, model used, generation timestamp, and outcome.

**Validates: Requirements 14.1**

### Property 49: Veil Layer Logging

*For any* Veil_Layer filtering operation, an audit log entry should be created containing filter results, violations detected (if any), and actions taken.

**Validates: Requirements 14.2**

### Property 50: Review Logging

*For any* Human_In_The_Loop review, an audit log entry should be created containing reviewer identity, decision (approved/rejected), and timestamp.

**Validates: Requirements 14.4**

### Property 51: Log Storage

*For any* audit log entry created, the log should be stored in S3 in the appropriate directory structure (logs/{log-type}/{date}/).

**Validates: Requirements 14.5**

### Property 52: Audit Query Filtering

*For any* audit query with filters (date range, content type, agent, outcome), the returned results should only include log entries matching all specified filter criteria.

**Validates: Requirements 14.6**

### Property 53: Database Reconnection

*For any* database connection failure, the system should attempt to reconnect before failing the operation and returning an error.

**Validates: Requirements 15.3**

### Property 54: Rate Limit Queueing

*For any* external API call that returns a rate limit error, the system should queue the request and retry after the rate limit window expires.

**Validates: Requirements 15.4**

### Property 55: Invalid Output Regeneration

*For any* content generation that produces invalid output (fails validation), the Content_Generator should regenerate with adjusted parameters.

**Validates: Requirements 15.5**


## Error Handling

### Error Categories

**Transient Errors** (Retry Eligible):
- Lambda timeout or throttling
- Database connection failures
- External API rate limiting
- Network timeouts
- Temporary service unavailability

**Permanent Errors** (No Retry):
- Invalid input data (malformed requests)
- Authentication/authorization failures
- Resource not found (404 errors)
- Validation failures (content violates policies)
- Quota exceeded errors

### Error Handling Strategies

**Retry with Exponential Backoff:**
```typescript
async function retryWithBackoff<T>(
  operation: () => Promise<T>,
  maxRetries: number = 3,
  baseDelay: number = 1000
): Promise<T> {
  for (let attempt = 0; attempt <= maxRetries; attempt++) {
    try {
      return await operation();
    } catch (error) {
      if (attempt === maxRetries || !isTransientError(error)) {
        throw error;
      }
      const delay = baseDelay * Math.pow(2, attempt);
      await sleep(delay);
    }
  }
}
```

**Circuit Breaker Pattern:**
- Implement circuit breaker for external API calls (Tavily, Ayrshare)
- After 5 consecutive failures, open circuit for 60 seconds
- During open circuit, fail fast without attempting calls
- After timeout, allow one test request (half-open state)
- If test succeeds, close circuit; if fails, reopen

**Graceful Degradation:**
- If Knowledge Base unavailable, proceed with content generation without RAG context
- If trend analysis fails, log error but don't block scheduled content
- If analytics query fails, return cached data or empty state with error message

**Error Logging and Alerting:**
- All errors logged to CloudWatch Logs with structured JSON format
- Critical errors (max retries exceeded, data corruption) trigger SNS notifications
- Mission Control displays error alerts with severity levels (info, warning, error, critical)
- Audit logs in S3 maintain complete error history for compliance

### Workflow Error States

**LangGraph Error Handling:**
- Each workflow state defines error transitions
- Errors during GENERATING_CONTENT → retry up to 3 times → FAILED if exhausted
- Errors during FILTERING → log violation → FAILED (no retry for policy violations)
- Errors during PUBLISHING → retry up to 3 times → FAILED if exhausted
- FAILED state persists error details and notifies operators

**Compensation Actions:**
- If publication succeeds on some platforms but fails on others, record partial success
- Allow manual retry of failed platforms from Mission Control
- If content approved but publication fails, keep in approved state for retry
- If workflow stuck (no state change for 30 minutes), timeout and mark FAILED

## Testing Strategy

### Dual Testing Approach

Socioveil requires both unit testing and property-based testing for comprehensive coverage. Unit tests validate specific examples and edge cases, while property tests verify universal behaviors across all inputs.

### Unit Testing

**Focus Areas:**
- Specific examples demonstrating correct behavior (e.g., "Twitter post respects 280 character limit")
- Edge cases (empty content, maximum length inputs, special characters)
- Error conditions (API failures, invalid responses, missing credentials)
- Integration points between components (Lambda → Bedrock, Lambda → Aurora)
- State machine transitions for specific workflows

**Example Unit Tests:**
```typescript
describe('Content Generator', () => {
  it('should generate text content using Claude for text requests', async () => {
    const request: ContentGenerationRequest = {
      contentType: 'text',
      prompt: 'Write a tweet about AI',
      brandGuidelinesId: 'test-guid-123'
    };
    const response = await contentGenerator.generate(request);
    expect(response.metadata.modelUsed).toBe('claude-3.5-sonnet');
    expect(response.content).toBeDefined();
  });

  it('should reject content with PII', async () => {
    const request: ContentGenerationRequest = {
      contentType: 'text',
      prompt: 'Contact me at john@example.com',
      brandGuidelinesId: 'test-guid-123'
    };
    const response = await contentGenerator.generate(request);
    expect(response.metadata.veilLayerPassed).toBe(false);
    expect(response.metadata.violations).toContainEqual(
      expect.objectContaining({ type: 'pii' })
    );
  });

  it('should handle empty content gracefully', async () => {
    const request: AtomizationRequest = {
      longFormContent: '',
      contentType: 'article',
      targetPlatforms: [{ name: 'twitter' }],
      brandGuidelinesId: 'test-guid-123',
      minimumPosts: 10
    };
    await expect(atomizationAgent.atomize(request)).rejects.toThrow('Content cannot be empty');
  });
});
```

### Property-Based Testing

**Framework Selection:**
- **TypeScript/JavaScript**: fast-check library
- **Python**: Hypothesis library
- **Configuration**: Minimum 100 iterations per property test

**Property Test Structure:**
Each property test must:
1. Reference the design document property number
2. Include a tag comment with feature name and property text
3. Generate random valid inputs using appropriate generators
4. Execute the operation under test
5. Assert the property holds for all generated inputs

**Example Property Tests:**
```typescript
import fc from 'fast-check';

describe('Property Tests: Content Generator', () => {
  /**
   * Feature: socioveil, Property 1: Content Type Routing
   * For any content generation request, the Content_Generator should invoke
   * the appropriate AI model based on the content type.
   */
  it('should route to correct model based on content type', async () => {
    await fc.assert(
      fc.asyncProperty(
        fc.record({
          contentType: fc.constantFrom('text', 'image', 'video', 'audio'),
          prompt: fc.string({ minLength: 10, maxLength: 500 }),
          brandGuidelinesId: fc.uuid()
        }),
        async (request) => {
          const response = await contentGenerator.generate(request);
          
          const expectedModels = {
            text: 'claude-3.5-sonnet',
            image: 'stability-sdxl',
            video: 'video-generator',
            audio: 'audio-generator'
          };
          
          expect(response.metadata.modelUsed).toContain(
            expectedModels[request.contentType]
          );
        }
      ),
      { numRuns: 100 }
    );
  });

  /**
   * Feature: socioveil, Property 8: Watermark Application
   * For any content that passes all Veil_Layer filters, a digital watermark
   * should be applied and present in the response metadata.
   */
  it('should apply watermark to all filtered content', async () => {
    await fc.assert(
      fc.asyncProperty(
        fc.record({
          contentType: fc.constantFrom('text', 'image'),
          prompt: fc.string({ minLength: 10, maxLength: 200 })
            .filter(s => !s.includes('@') && !s.includes('.com')), // avoid PII
          brandGuidelinesId: fc.uuid()
        }),
        async (request) => {
          const response = await contentGenerator.generate(request);
          
          if (response.metadata.veilLayerPassed) {
            expect(response.watermark).toBeDefined();
            expect(response.watermark).toMatch(/^wm_[a-f0-9]{32}$/);
          }
        }
      ),
      { numRuns: 100 }
    );
  });
});

describe('Property Tests: Atomization Engine', () => {
  /**
   * Feature: socioveil, Property 4: Platform-Specific Atomization
   * For any long-form content and set of target platforms, the Atomization_Engine
   * should generate at least one variant for each configured platform.
   */
  it('should generate variants for all target platforms', async () => {
    await fc.assert(
      fc.asyncProperty(
        fc.record({
          longFormContent: fc.lorem({ maxCount: 50 }),
          contentType: fc.constantFrom('webinar', 'article', 'podcast'),
          targetPlatforms: fc.array(
            fc.record({
              name: fc.constantFrom('twitter', 'linkedin', 'instagram'),
              characterLimit: fc.option(fc.integer({ min: 100, max: 5000 }))
            }),
            { minLength: 1, maxLength: 5 }
          ),
          brandGuidelinesId: fc.uuid(),
          minimumPosts: fc.integer({ min: 5, max: 20 })
        }),
        async (request) => {
          const response = await atomizationAgent.atomize(request);
          
          // Check each platform has at least one post
          for (const platform of request.targetPlatforms) {
            const platformPosts = response.posts.filter(
              p => p.platform === platform.name
            );
            expect(platformPosts.length).toBeGreaterThanOrEqual(1);
            
            // Check character limits respected
            if (platform.characterLimit) {
              for (const post of platformPosts) {
                expect(post.content.length).toBeLessThanOrEqual(
                  platform.characterLimit
                );
              }
            }
          }
        }
      ),
      { numRuns: 100 }
    );
  });

  /**
   * Feature: socioveil, Property 5: Minimum Atomization Output
   * For any long-form content, the output should contain at least 10 distinct posts.
   */
  it('should generate minimum number of posts', async () => {
    await fc.assert(
      fc.asyncProperty(
        fc.record({
          longFormContent: fc.lorem({ maxCount: 100 }),
          contentType: fc.constantFrom('webinar', 'article'),
          targetPlatforms: fc.array(
            fc.record({ name: fc.constantFrom('twitter', 'linkedin') }),
            { minLength: 1, maxLength: 3 }
          ),
          brandGuidelinesId: fc.uuid(),
          minimumPosts: fc.constant(10)
        }),
        async (request) => {
          const response = await atomizationAgent.atomize(request);
          expect(response.posts.length).toBeGreaterThanOrEqual(10);
          
          // Verify posts are distinct
          const uniqueContent = new Set(response.posts.map(p => p.content));
          expect(uniqueContent.size).toBe(response.posts.length);
        }
      ),
      { numRuns: 100 }
    );
  });
});
```

### Integration Testing

**Workflow Integration Tests:**
- Test complete workflows from initiation to completion
- Use LocalStack or AWS SAM Local for local AWS service emulation
- Mock external APIs (Tavily, Ayrshare) with realistic responses
- Verify state transitions and data persistence across workflow steps

**API Integration Tests:**
- Test API Gateway endpoints with authentication
- Verify request/response transformations
- Test rate limiting and throttling behavior
- Validate WebSocket connections for real-time updates

### Test Data Management

**Generators for Property Tests:**
- Brand guidelines generator (random tone, topics, hashtags)
- Content generator (text, prompts of varying lengths)
- Platform configuration generator (random platform combinations)
- Workflow context generator (random states and transitions)

**Test Fixtures:**
- Sample brand guidelines for major brands (tech, retail, healthcare)
- Sample long-form content (articles, transcripts)
- Sample API responses from Tavily and Ayrshare
- Sample engagement metrics data

### Performance Testing

While not part of unit/property tests, performance testing should be conducted separately:
- Load testing with Artillery or k6 (simulate 100+ concurrent users)
- Stress testing Lambda functions (measure cold start times, memory usage)
- Database query performance testing (ensure sub-second response times)
- End-to-end workflow timing (target: 95% of requests complete within 30s)

### Test Coverage Goals

- Unit test coverage: >80% of business logic code
- Property test coverage: All 55 correctness properties implemented
- Integration test coverage: All critical workflows (content generation, atomization, publishing)
- Edge case coverage: All error conditions and boundary cases

