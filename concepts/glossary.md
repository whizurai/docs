# Glossary: Core Platform Concepts

This glossary provides canonical definitions for all core WhizAI platform concepts. These definitions are the single source of truth and should be referenced consistently across all documentation.

## Organization

**Definition:** Your WhizAI account that contains billing, subscription, usage limits, quotas, and team members.

**Key Characteristics:**
- Top-level entity in the platform hierarchy
- Manages billing and subscription
- Contains one or more Apps
- Provides usage limits and quotas
- Manages team members and access control

**Usage:** You typically don't interact with Organizations directly - they're managed through the dashboard.

**See Also:** [Mental Model](./mental-model.md#organization)

---

## App

**Definition:** An application or service that uses WhizAI. Each App is isolated from other Apps and owns its own API keys, workflows, configurations, and usage tracking.

**Key Characteristics:**
- Isolated from other Apps (data and usage are separate)
- Owns its own API keys
- Has its own workflows and configurations
- Tracks its own usage and costs
- Scopes API keys (when you create an API key, it's scoped to an App)

**Usage:** Create an App for each distinct application or service that uses WhizAI. This allows you to isolate usage, costs, and data between different products or environments.

**See Also:** [Mental Model](./mental-model.md#app)

---

## Capability

**Definition:** An AI-powered service provided by WhizAI. Capabilities are always available and don't require configuration - you can call them directly via the API.

**Available Capabilities:**
- **Generation** - Create text and images from prompts
- **Enrichment** - Analyze and enhance content (summarization, tagging, sentiment, entities)
- **Search** - Semantic search across your content
- **Moderation** - Content safety checks
- **Recommendations** - Personalized recommendations

**Key Characteristics:**
- Always available (no configuration needed)
- Can be called directly via API
- Can be chained together in Workflows
- Each capability has specific endpoints

**Usage:** Use capabilities directly for single operations, or chain them together in workflows for multi-step processes.

**See Also:** [Mental Model](./mental-model.md#capability)

---

## Workflow

**Definition:** An optional orchestration layer that chains multiple capabilities together into a multi-step process. Workflows handle orchestration automatically, provide retry logic and error handling, and support webhooks for async completion.

**Key Characteristics:**
- Chains multiple capabilities together
- Handles orchestration automatically
- Provides retry logic and error handling
- Supports webhooks for async completion
- Creates Runs when executed

**Usage:** Use workflows when you need to chain multiple operations (e.g., generate → enrich → moderate → store). For simple single-step operations, use direct API calls to capabilities instead.

**See Also:** [Mental Model](./mental-model.md#workflow-optional), [Workflows Documentation](../workflows/README.md)

---

## Run

**Definition:** A single execution of a workflow. Each run has a unique ID, maintains execution state (pending, running, completed, failed), stores input, context, and results, and can be polled or tracked via webhooks.

**Key Characteristics:**
- Unique ID for tracking
- Execution state (pending, running, completed, failed)
- Stores input, context, and results
- Can be polled or tracked via webhooks
- Only exists for workflows (direct API calls don't create runs)

**Usage:** When you execute a workflow, you get a Run ID immediately. Poll the Run status or use webhooks to track completion.

**See Also:** [Mental Model](./mental-model.md#run)

---

## Provider Job

**Definition:** A job executed by an AI provider (e.g., OpenAI, Anthropic) as part of a workflow step. Provider Jobs are internal implementation details that execute capabilities.

**Key Characteristics:**
- Internal to workflow execution
- Executes a capability (e.g., generation, enrichment)
- Managed by the workflow system
- May be retried on failure

**Relationship to Runs:** A Run may contain multiple Provider Jobs (one per workflow step). Provider Jobs are the mechanism by which capabilities are executed within workflows.

**Usage:** You typically don't interact with Provider Jobs directly - they're managed by the workflow system. Use Runs to track workflow execution.

**See Also:** [Mental Model](./mental-model.md), [Workflows Documentation](../workflows/README.md)

---

## Artifact

**Definition:** Inputs, outputs, and intermediate data produced during workflow execution. Artifacts maintain lineage, allowing you to trace how data flows through workflow steps.

**Key Characteristics:**
- Inputs to workflow steps
- Outputs from workflow steps
- Intermediate data between steps
- Maintains lineage (tracks data flow)
- Stored with Runs

**Usage:** Artifacts are automatically created and stored with Runs. You can access them via the Run API to see what data was passed between workflow steps.

**See Also:** [Mental Model](./mental-model.md#artifacts), [Workflows Documentation](../workflows/README.md)

---

## Webhook

**Definition:** An HTTP callback that notifies your application when an async operation (like a workflow run) completes. Webhooks provide real-time notifications without requiring polling.

**Key Characteristics:**
- HTTP POST to your configured URL
- Sent when async operations complete
- Includes operation status and results
- Configurable per workflow or globally
- Retries on delivery failure

**Usage:** Configure webhooks to receive notifications when workflow runs complete, eliminating the need to poll for status.

**See Also:** [Mental Model](./mental-model.md#webhooks), [Workflows Documentation](../workflows/README.md)

---

## Related Concepts

### Direct API Call

A synchronous API request to a capability that returns results immediately. Direct API calls don't create Runs.

**Contrast with:** Workflow Runs (async, create Runs)

### Async Execution

Operations that execute in the background and return immediately with a status URL or Run ID. You must poll or use webhooks to get results.

**Contrast with:** Direct API calls (synchronous, return results immediately)

### Model Routing

Automatic selection of the best AI model for each request based on cost, latency, and quality requirements. Model routing is handled automatically by WhizAI.

**See Also:** [Mental Model](./mental-model.md#models-vs-capabilities)

---

## Reference Links

- [Mental Model](./mental-model.md) - Detailed explanation of how concepts relate
- [Decision Tree](./decision-tree.md) - When to use what
- [Golden Paths](./golden-paths.md) - Step-by-step integration guides
- [API Reference](/api-docs) - Technical endpoint documentation

