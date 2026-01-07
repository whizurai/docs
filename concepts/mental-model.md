# Mental Model: How WhizAI Works

This page explains how all the pieces of WhizAI fit together. Understanding this mental model will help you make better decisions about how to use WhizAI.

## The Hierarchy

Everything in WhizAI follows this hierarchy:

```
Organization
  └── App
      └── Capability
          └── Workflow (optional)
              └── Run
```

### Organization

Your **Organization** is your account. It contains:
- Billing and subscription
- Usage limits and quotas
- Team members and access control

**You typically don't interact with Organizations directly** - they're managed through the dashboard.

### App

An **App** represents your application or service that uses WhizAI. Each app:
- Is isolated from other apps (data and usage are separate)
- Owns its own API keys
- Has its own workflows and configurations
- Tracks its own usage and costs

**When you create an API key, it's scoped to an App.**

### Capability

A **Capability** is an AI-powered service you can use. WhizAI provides:

- **Generation** - Create text and images from prompts
- **Enrichment** - Analyze and enhance content
- **Search** - Semantic search across your content
- **Moderation** - Content safety checks
- **Recommendations** - Personalized recommendations

**Capabilities are always available** - you don't need to configure them. Just call the API.

### Workflow (Optional)

A **Workflow** chains multiple capabilities together into a multi-step process. Workflows:
- Define a sequence of steps
- Handle orchestration automatically
- Provide retry logic and error handling
- Support webhooks for async completion

**You don't need workflows for simple operations** - use direct API calls instead.

### Run

A **Run** is a single execution of a workflow. Each run:
- Has a unique ID you can track
- Maintains execution state (pending, running, completed, failed)
- Stores input, context, and results
- Can be polled or tracked via webhooks

**Runs only exist for workflows** - direct API calls don't create runs.

### Artifacts

**Artifacts** are inputs, outputs, and intermediate data produced during workflow execution. Artifacts:

- Store inputs to workflow steps
- Store outputs from workflow steps
- Maintain lineage (tracks how data flows through steps)
- Are automatically created and stored with Runs
- Can be accessed via the Run API

**Artifacts maintain lineage** - you can trace how data flows from one step to the next, making it easy to debug workflows and understand what data was passed between steps.

**See Also:** [Glossary](./glossary.md#artifact) for detailed definition.

### Webhooks

**Webhooks** are HTTP callbacks that notify your application when async operations (like workflow runs) complete. Webhooks:

- Send HTTP POST to your configured URL
- Include operation status and results
- Eliminate the need for polling
- Can be configured per workflow or globally
- Retry on delivery failure

**Use webhooks** when you want real-time notifications without polling. Configure a webhook URL, and WhizAI will POST to it when your workflow completes.

**See Also:** [Glossary](./glossary.md#webhook) for detailed definition, [Workflows Documentation](../workflows/README.md) for setup instructions.

### Provider Jobs

**Provider Jobs** are internal jobs executed by AI providers (e.g., OpenAI, Anthropic) as part of workflow steps. Provider Jobs:

- Execute capabilities (generation, enrichment, etc.)
- Are managed by the workflow system
- May be retried on failure
- Are internal implementation details

**You typically don't interact with Provider Jobs directly** - they're managed by the workflow system. A Run may contain multiple Provider Jobs (one per workflow step).

**Relationship to Runs:** Provider Jobs are the mechanism by which capabilities are executed within workflows. Use Runs to track workflow execution, not Provider Jobs.

**See Also:** [Glossary](./glossary.md#provider-job) for detailed definition.

## Visual Diagram

```mermaid
graph TB
    Org[Organization<br/>Billing, Team, Limits]
    App1[App 1<br/>Your Product]
    App2[App 2<br/>Internal Tools]
    
    Org --> App1
    Org --> App2
    
    App1 --> Key1[API Key 1<br/>Read/Write]
    App1 --> Key2[API Key 2<br/>Read Only]
    App1 --> Workflow1[Workflow<br/>Content Pipeline]
    
    Workflow1 --> Cap1[Capability: Generate]
    Workflow1 --> Cap2[Capability: Enrich]
    Workflow1 --> Cap3[Capability: Moderate]
    
    Workflow1 --> Run1[Run 1<br/>Status: Completed]
    Workflow1 --> Run2[Run 2<br/>Status: Running]
    
    Key1 --> DirectAPI[Direct API Call<br/>Synchronous]
    DirectAPI --> Cap4[Capability: Generate]
    
    style Org fill:#3b82f6,color:#fff
    style App1 fill:#10b981,color:#fff
    style App2 fill:#10b981,color:#fff
    style Workflow1 fill:#8b5cf6,color:#fff
    style Run1 fill:#f59e0b,color:#fff
    style Run2 fill:#f59e0b,color:#fff
    style Cap1 fill:#ec4899,color:#fff
    style Cap2 fill:#ec4899,color:#fff
    style Cap3 fill:#ec4899,color:#fff
    style Cap4 fill:#ec4899,color:#fff
```

## Request Flow

Here's what happens when you make a request:

### Direct API Call Flow

```mermaid
sequenceDiagram
    participant You
    participant API as API Gateway
    participant Router as AI Models
    participant Service as AI Service
    participant Provider as AI Provider
    
    You->>API: POST /v1/generate<br/>{prompt: "..."}
    API->>API: Authenticate API Key
    API->>API: Validate Request
    API->>Router: Route to best model
    Router->>Router: Check cost, latency, availability
    Router->>Service: Generate with model X
    Service->>Provider: Call provider API
    Provider-->>Service: Generated content
    Service-->>Router: Result
    Router-->>API: Response
    API->>API: Track usage & cost
    API-->>You: {content: "...", usage: {...}}
```

### Workflow Execution Flow

```mermaid
sequenceDiagram
    participant You
    participant API as API Gateway
    participant Queue as Workflow Queue
    participant Worker as Workflow Worker
    participant Service as AI Services
    
    You->>API: POST /v1/workflows/execute<br/>{workflowId: "...", input: {...}}
    API->>API: Create WorkflowRun
    API->>Queue: Enqueue first step
    API-->>You: {runId: "...", status: "pending"}
    
    Queue->>Worker: Process step 1
    Worker->>Service: Execute capability
    Service-->>Worker: Result
    Worker->>API: Update step status
    Worker->>Queue: Enqueue step 2 (if needed)
    
    Queue->>Worker: Process step 2
    Worker->>Service: Execute capability
    Service-->>Worker: Result
    Worker->>API: Mark workflow complete
    
    You->>API: GET /v1/workflows/runs/{runId}
    API-->>You: {status: "completed", result: {...}}
```

## How Concepts Relate

### Capabilities vs Workflows

**Capabilities** are the building blocks - individual AI operations you can perform.

**Workflows** are the orchestration layer - they chain capabilities together.

- **Use Capabilities directly** when you need a single operation (generate text, moderate content)
- **Use Workflows** when you need to chain operations (generate → enrich → moderate → store)

### Models vs Capabilities

**Models** are the AI models from providers (GPT-4, Claude, etc.).

**Capabilities** are the operations you perform (generate, enrich, search).

- **You typically don't choose models directly** - WhizAI automatically selects the best model for your request
- **You choose capabilities** - "I want to generate text" not "I want to use GPT-4"

### Runs vs API Calls

**Runs** are executions of workflows - they track multi-step processes.

**API Calls** are direct requests to capabilities - they're synchronous and immediate.

- **Direct API calls** return results immediately (synchronous)
- **Workflow runs** execute asynchronously and must be polled or use webhooks

## Cost and Usage Flow

```mermaid
graph LR
    Request[API Request] --> Track[Usage Tracking]
    Track --> Cost[Cost Calculation]
    Cost --> Model[Model Used]
    Cost --> Tokens[Tokens Consumed]
    Cost --> Time[Processing Time]
    Cost --> Bill[Billable Amount]
    Bill --> Dashboard[Usage Dashboard]
    Bill --> Alerts[Cost Alerts]
```

**Every API call:**
1. Tracks usage (requests, tokens, processing time)
2. Calculates cost based on model and usage
3. Records in your usage dashboard
4. Triggers alerts if limits are exceeded

## When to Use What

### Use Direct API Calls When:

- ✅ You need immediate, synchronous results
- ✅ Your operation is single-step
- ✅ You're prototyping or testing
- ✅ You can handle errors in your code

### Use Workflows When:

- ✅ You need to chain multiple operations
- ✅ You want automatic retry logic
- ✅ You need execution history
- ✅ You're building production features
- ✅ You want webhook notifications

### Use Model Routing When:

- ✅ You want cost optimization (automatic)
- ✅ You need reliability (automatic failover)
- ✅ You want the best model for each request (automatic)

**For 90% of use cases, automatic model routing is best.** Only override when you have specific requirements.

## Next Steps

- [Core Concepts](./core-concepts.md) - Detailed explanation of each concept
- [Decision Tree](./decision-tree.md) - Choose the right approach
- [Golden Paths](./golden-paths.md) - Step-by-step integration guides
- [Quick Start](../getting-started/quick-start.md) - Get started in 5 minutes

---

**Still confused?** This mental model takes time to internalize. Start with [Direct API Calls](../getting-started/quick-start.md) and you'll naturally understand when you need workflows.

