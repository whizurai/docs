# Decision Tree: When to Use What

Use this guide to choose the right WhizAI approach for your use case. Start at the top and follow the questions to your answer.

## Quick Decision Tree

```
Start Here
│
├─ Do you need immediate, synchronous results?
│  │
│  ├─ YES → Use Direct API Calls
│  │         (Golden Path #1)
│  │
│  └─ NO → Continue...
│
├─ Do you need to chain multiple operations?
│  │
│  ├─ NO → Use Direct API Calls
│  │         (Golden Path #1)
│  │
│  └─ YES → Continue...
│
├─ Do you need custom step definitions or complex branching?
│  │
│  ├─ NO → Use Capability-First Workflows
│  │         (Golden Path #2)
│  │
│  └─ YES → Use Workflow-Based Orchestration
│            (Golden Path #3)
```

## Detailed Decision Guide

### Question 1: What's your execution model?

**A) I need immediate, synchronous results**
- ✅ **Answer: Direct API Calls**
- Your operation completes and returns results immediately
- You handle errors and retries in your code
- Best for: Single-step operations, testing, simple integrations

**B) I can work with async execution (polling or webhooks)**
- → Continue to Question 2

---

### Question 2: How many operations do you need?

**A) Single operation (generate, enrich, moderate, search)**
- ✅ **Answer: Direct API Calls**
- One capability, one call, immediate result
- Best for: Content generation, moderation checks, single searches

**B) Multiple operations that need to be chained**
- → Continue to Question 3

---

### Question 3: What kind of orchestration do you need?

**A) Simple sequential steps (A → B → C)**
- ✅ **Answer: Capability-First Workflows**
- Chain capabilities with automatic orchestration
- Built-in retry logic and error handling
- Best for: Generate → Enrich → Moderate, Content pipelines

**B) Complex logic (conditionals, loops, parallel execution, custom steps)**
- ✅ **Answer: Workflow-Based Orchestration**
- Full control over execution flow
- Custom step definitions and branching
- Best for: Enterprise integrations, complex pipelines, compliance workflows

---

## Decision Matrix

| Your Need | Recommended Path | Why |
|-----------|-----------------|-----|
| **Single API call, immediate result** | Direct API Calls | Simplest, synchronous, no setup |
| **Test or prototype quickly** | Direct API Calls | Fastest way to get started |
| **Chain 2-3 capabilities** | Capability-First | Automatic orchestration, built-in retries |
| **Production content pipeline** | Capability-First | Reliable, webhooks, execution history |
| **Custom step logic** | Workflow-Based | Full control, custom handlers |
| **Enterprise compliance** | Workflow-Based | Audit trails, custom validation |
| **Complex branching** | Workflow-Based | If/then/else, loops, parallel execution |

## Common Use Cases

### Use Case: Content Generation


**Decision:** Direct API Calls
- Single operation (generate)
- Need immediate results
- Simple integration

**Example:**
```typescript
const description = await client.generate({
  prompt: 'Product description for wireless headphones',
  maxTokens: 150,
});
```

---

### Use Case: Content Pipeline

**Scenario:** Generate content, enrich it, moderate it, then store it

**Decision:** Capability-First Workflows
- Multiple operations (4 steps)
- Need orchestration and retry logic
- Production workload

**Example:**
```typescript
const workflow = await client.workflows.create({
  steps: [
    { type: 'generate', config: { prompt: '{{input.prompt}}' } },
    { type: 'enrich', config: { content: '{{steps.generate.content}}' } },
    { type: 'moderate', config: { content: '{{steps.enrich.content}}' } },
    { type: 'store', config: { content: '{{steps.moderate.content}}' } },
  ],
});
```

---

### Use Case: Enterprise Content Approval

**Scenario:** Generate content, validate against compliance rules, route to different teams based on content type, track approvals

**Decision:** Workflow-Based Orchestration
- Complex branching logic
- Custom validation steps
- Enterprise requirements

**Example:**
```typescript
const workflow = {
  steps: [
    { type: 'generate', config: { prompt: '{{input.prompt}}' } },
    {
      type: 'custom',
      handler: 'complianceCheck',
      config: { rules: 'enterprise-policy-v2' },
    },
    {
      type: 'conditional',
      condition: '{{steps.complianceCheck.approved}}',
      then: { type: 'route', config: { team: 'marketing' } },
      else: { type: 'route', config: { team: 'legal' } },
    },
  ],
};
```

---

## Migration Paths

### Start Simple, Scale Up

**Phase 1: Direct API Calls**
- Get started quickly
- Understand the capabilities
- Build simple features

**Phase 2: Capability-First (When Needed)**
- Add orchestration when you need to chain operations
- Get retry logic and webhooks
- Track execution history

**Phase 3: Workflow-Based (Advanced)**
- Add custom logic when you need it
- Build enterprise features
- Handle complex requirements

**Most developers start with Direct API Calls and migrate to Capability-First as their needs grow.**

---

## Still Not Sure?

### Start Here

1. **Always start with Direct API Calls** - It's the fastest way to get started
2. **Move to Capability-First when you need orchestration** - When you're chaining operations
3. **Move to Workflow-Based when you need custom logic** - When you have complex requirements

### Ask Yourself

- **"Can I do this with a single API call?"** → Direct API Calls
- **"Do I need to chain multiple operations?"** → Capability-First
- **"Do I need custom logic or branching?"** → Workflow-Based

### Get Help

- **Read the [Golden Paths](./golden-paths.md)** - Detailed guides for each approach
- **Check the [Mental Model](./mental-model.md)** - Understand how everything fits together
- **Contact Support** - [support@whizur.ai](mailto:support@whizur.ai) or [Discord](https://discord.gg/whizur)

---

## Quick Reference

| Path | Complexity | Setup Time | Best For |
|------|-----------|------------|----------|
| **Direct API Calls** | ⭐ Simple | 5 minutes | Single operations, testing |
| **Capability-First** | ⭐⭐ Moderate | 30 minutes | Production pipelines |
| **Workflow-Based** | ⭐⭐⭐ Complex | 2+ hours | Enterprise, custom logic |

---

**Next Steps:**
- [Golden Paths](./golden-paths.md) - Step-by-step guides for each path
- [Mental Model](./mental-model.md) - Understand the concepts
- [Quick Start](../getting-started/quick-start.md) - Get started in 5 minutes


