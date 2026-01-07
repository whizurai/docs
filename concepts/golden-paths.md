# Golden Paths: Integration Approaches

WhizAI offers three officially supported integration paths. Choose the path that matches your needs, then follow the step-by-step guide.

## Overview

Each Golden Path represents a different level of complexity and control:

1. **Direct API Calls** - Simplest, synchronous, immediate results
2. **Capability-First** - Recommended for most, async orchestration built-in
3. **Workflow-Based** - Advanced, full control over multi-step pipelines

## Golden Path 1: Direct API Calls

**Best for:** Single-step operations, simple integrations, testing, rapid prototyping

### When to Use

✅ You need immediate, synchronous results  
✅ Your operations are single-step (generate, enrich, moderate)  
✅ You're building a simple integration or prototype  
✅ You want minimal setup and complexity  
✅ You can handle errors and retries in your code  

### What You Get

- **Immediate results** - Synchronous API responses
- **Minimal setup** - Just an API key and HTTP client
- **Simple code** - Direct function calls, no orchestration
- **Full control** - You handle retries, errors, and state

### What You Trade Off

- **No orchestration** - Can't chain multiple steps automatically
- **Manual error handling** - You implement retries and backoff
- **No execution history** - No built-in logging or audit trail
- **No webhooks** - Must poll for async operations

### Getting Started

```typescript
import { WhizAIClient } from '@whizur/sdk';

const client = new WhizAIClient({
  apiKey: process.env.WHIZAI_API_KEY,
  baseUrl: 'https://api.whizur.ai',
});

// Single-step generation
const result = await client.generate({
  prompt: 'Create a product description',
  maxTokens: 200,
});

console.log(result.content);
```

**Next Steps:**
- [Quick Start Guide](../getting-started/quick-start.md) - 5-minute setup
- [API Reference](../api/README.md) - Complete endpoint documentation
- [Error Handling](../api/errors.md) - Handle errors gracefully

### Common Patterns

**Pattern: Generate and Enrich**
```typescript
// Step 1: Generate
const generated = await client.generate({ prompt: '...' });

// Step 2: Enrich (separate call)
const enriched = await client.enrich({
  content: generated.content,
  type: 'text',
});
```

**Pattern: Generate with Error Handling**
```typescript
async function generateWithRetry(prompt: string, maxRetries = 3) {
  for (let i = 0; i < maxRetries; i++) {
    try {
      return await client.generate({ prompt });
    } catch (error) {
      if (i === maxRetries - 1) throw error;
      await new Promise(resolve => setTimeout(resolve, 1000 * (i + 1)));
    }
  }
}
```

### Migration Path

When you need orchestration, retry logic, or execution history, migrate to **Capability-First**.

---

## Golden Path 2: Capability-First

**Best for:** Multi-step operations, production workloads, when you need orchestration

### When to Use

✅ You need to chain multiple AI operations  
✅ You want automatic retry logic and error handling  
✅ You need execution history and audit trails  
✅ You're building production features  
✅ You want webhook notifications for async operations  

### What You Get

- **Automatic orchestration** - Chain multiple capabilities seamlessly
- **Built-in retry logic** - Automatic retries with exponential backoff
- **Webhook support** - Real-time notifications when operations complete
- **Execution history** - Full audit trail of all operations
- **Error handling** - Automatic error recovery and dead-letter queues

### What You Trade Off

- **Async execution** - Must poll or use webhooks (not synchronous)
- **Slightly more setup** - Need to configure webhooks or polling
- **Less direct control** - Orchestration is handled for you

### Getting Started

```typescript
// Create a capability workflow
const workflow = await client.workflows.create({
  name: 'content-generation-pipeline',
  steps: [
    {
      type: 'generate',
      config: { prompt: '{{input.prompt}}' },
    },
    {
      type: 'enrich',
      config: { content: '{{steps.generate.content}}' },
    },
    {
      type: 'moderate',
      config: { content: '{{steps.enrich.content}}' },
    },
  ],
});

// Execute the workflow
const run = await client.workflows.execute(workflow.id, {
  prompt: 'Create product description',
});

// Poll for completion or set up webhook
const result = await client.workflows.waitForCompletion(run.id);
```

**Next Steps:**
- [Workflows Guide](../guides/workflows/introduction.md) - Building workflows
- [Webhooks Guide](../guides/workflows/webhooks.md) - Setting up webhooks
- [Workflow Patterns](../guides/workflows/patterns.md) - Common patterns

### Common Patterns

**Pattern: Generate → Enrich → Store**
```typescript
const workflow = {
  steps: [
    { type: 'generate', config: { prompt: '{{input.prompt}}' } },
    { type: 'enrich', config: { content: '{{steps.generate.content}}' } },
    { type: 'store', config: { content: '{{steps.enrich.content}}' } },
  ],
};
```

**Pattern: Conditional Branching**
```typescript
const workflow = {
  steps: [
    { type: 'generate', config: { prompt: '{{input.prompt}}' } },
    {
      type: 'conditional',
      condition: '{{steps.generate.sentiment}} === "positive"',
      then: { type: 'publish', config: { content: '{{steps.generate.content}}' } },
      else: { type: 'review', config: { content: '{{steps.generate.content}}' } },
    },
  ],
};
```

### Migration Path

When you need custom step definitions, complex branching, or enterprise integrations, migrate to **Workflow-Based**.

---

## Golden Path 3: Workflow-Based Orchestration

**Best for:** Complex multi-step pipelines, custom logic, enterprise integrations

### When to Use

✅ You need custom step definitions  
✅ You have complex branching logic  
✅ You're building enterprise integrations  
✅ You need full control over execution flow  
✅ You have specific compliance or audit requirements  

### What You Get

- **Full control** - Define every step and decision point
- **Custom step definitions** - Build your own step types
- **Complex branching** - If/then/else, loops, parallel execution
- **Enterprise features** - Advanced security, compliance, audit trails

### What You Trade Off

- **More complexity** - Requires workflow definition knowledge
- **More maintenance** - You own the workflow logic
- **Steeper learning curve** - Need to understand workflow DSL

### Getting Started

```typescript
// Define a custom workflow
const workflowDefinition = {
  name: 'enterprise-content-pipeline',
  version: '1.0',
  steps: [
    {
      id: 'validate-input',
      type: 'custom',
      handler: 'validateInput',
      config: { schema: 'content-schema-v1' },
    },
    {
      id: 'generate-content',
      type: 'generate',
      dependsOn: ['validate-input'],
      config: { prompt: '{{input.prompt}}', model: 'gpt-4' },
    },
    {
      id: 'enrich-content',
      type: 'enrich',
      dependsOn: ['generate-content'],
      config: { content: '{{steps.generate-content.content}}' },
    },
    {
      id: 'compliance-check',
      type: 'custom',
      handler: 'complianceCheck',
      dependsOn: ['enrich-content'],
      config: { rules: 'enterprise-policy-v2' },
    },
  ],
};

const workflow = await client.workflows.create(workflowDefinition);
```

**Next Steps:**
- [Advanced Workflows](../guides/workflows/advanced.md) - Custom step definitions
- [Workflow DSL Reference](../guides/workflows/dsl.md) - Complete syntax
- [Enterprise Patterns](../guides/workflows/enterprise.md) - Enterprise use cases

### Common Patterns

**Pattern: Parallel Execution**
```typescript
{
  steps: [
    { id: 'step1', type: 'generate', config: { prompt: '...' } },
    { id: 'step2', type: 'generate', config: { prompt: '...' } },
    {
      id: 'merge',
      type: 'merge',
      dependsOn: ['step1', 'step2'],
      config: { strategy: 'concat' },
    },
  ],
}
```

**Pattern: Retry with Custom Logic**
```typescript
{
  steps: [
    {
      id: 'generate',
      type: 'generate',
      retry: {
        maxAttempts: 5,
        backoff: 'exponential',
        onFailure: 'custom-handler',
      },
    },
  ],
}
```

---

## Decision Guide

**Still not sure which path to choose?**

1. **Start with Direct API Calls** - Always the fastest way to get started
2. **Move to Capability-First** - When you need orchestration or retry logic
3. **Move to Workflow-Based** - When you need custom logic or enterprise features

**Most developers start with Direct API Calls and migrate to Capability-First as their needs grow.**

## Comparison Table

| Feature | Direct API | Capability-First | Workflow-Based |
|---------|------------|------------------|----------------|
| **Setup Complexity** | ⭐ Simple | ⭐⭐ Moderate | ⭐⭐⭐ Complex |
| **Execution Model** | Synchronous | Async (poll/webhook) | Async (poll/webhook) |
| **Orchestration** | Manual | Automatic | Full Control |
| **Retry Logic** | Manual | Automatic | Customizable |
| **Execution History** | None | Built-in | Built-in |
| **Webhooks** | No | Yes | Yes |
| **Custom Logic** | No | Limited | Full |
| **Best For** | Prototyping | Production | Enterprise |

## Next Steps

- [Quick Start](../getting-started/quick-start.md) - Get started in 5 minutes
- [Decision Tree](./decision-tree.md) - Detailed decision guide
- [Mental Model](./mental-model.md) - Understand how everything fits together

---

**Questions?** [Contact support](mailto:support@whizur.ai) or [join our Discord](https://discord.gg/whizur).

