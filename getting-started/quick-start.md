# Quick Start: 5 Minutes to Your First API Call

Get WhizAI working in your application in 5 minutes. This guide follows **Golden Path #1: Direct API Calls** - the simplest integration approach.

## What You'll Build

In 5 minutes, you'll:
1. Get your API key
2. Install the SDK
3. Make your first API call
4. See real results

**Time required:** 5 minutes  
**Prerequisites:** Node.js 18+ or Python 3.8+

---

## Step 1: Get Your API Key (1 minute)

1. Visit [WhizAI Dashboard](https://dashboard.whizur.ai)
2. Sign up (or log in)
3. Go to **API Keys** → **Create New API Key**
4. Copy your key (starts with `cw_dev_`)

**💡 Tip:** Keep this key secure. Never commit it to version control.

---

## Step 2: Install the SDK (1 minute)

### TypeScript/JavaScript

```bash
npm install @whizur/sdk
```

### Python

```bash
pip install whizur-sdk
```

---

## Step 3: Make Your First Call (2 minutes)

### TypeScript/JavaScript

Create a file `test.js`:

```javascript
import { WhizAIClient } from '@whizur/sdk';

const client = new WhizAIClient({
  apiKey: process.env.WHIZAI_API_KEY || 'cw_dev_your_key_here',
  baseUrl: 'https://api.whizur.ai',
});

async function main() {
  try {
    // Generate content
    const response = await client.generate({
      prompt: 'Write a short product description for wireless headphones',
      maxTokens: 100,
    });

    console.log('✅ Success!');
    console.log('Generated:', response.content);
    console.log('Model used:', response.model);
    console.log('Tokens:', response.usage.totalTokens);
  } catch (error) {
    console.error('❌ Error:', error.message);
  }
}

main();
```

Run it:

```bash
# Set your API key
export WHIZAI_API_KEY="cw_dev_your_key_here"

# Run
node test.js
```

### Python

Create a file `test.py`:

```python
import os
from whizur import WhizAIClient

client = WhizAIClient(
    api_key=os.getenv('WHIZAI_API_KEY', 'cw_dev_your_key_here'),
    base_url='https://api.whizur.ai'
)

try:
    # Generate content
    response = client.generate(
        prompt='Write a short product description for wireless headphones',
        max_tokens=100
    )
    
    print('✅ Success!')
    print('Generated:', response.content)
    print('Model used:', response.model)
    print('Tokens:', response.usage.total_tokens)
except Exception as error:
    print('❌ Error:', str(error))
```

Run it:

```bash
# Set your API key
export WHIZAI_API_KEY="cw_dev_your_key_here"

# Run
python test.py
```

### cURL (No SDK Required)

```bash
curl -X POST https://api.whizur.ai/v1/generate \
  -H "X-API-Key: cw_dev_your_key_here" \
  -H "Content-Type: application/json" \
  -d '{
    "prompt": "Write a short product description for wireless headphones",
    "maxTokens": 100
  }'
```

**Expected Response:**

```json
{
  "success": true,
  "data": {
    "content": "Experience premium sound quality with our wireless headphones...",
    "model": "gpt-4o-mini",
    "usage": {
      "promptTokens": 12,
      "completionTokens": 45,
      "totalTokens": 57
    }
  }
}
```

---

## Step 4: Try Another Capability (1 minute)

Now that generation works, try enrichment:

```javascript
// Enrich the generated content
const enriched = await client.enrich({
  content: response.content,
  type: 'text',
  options: {
    includeSummary: true,
    includeTags: true,
    includeSentiment: true,
  },
});

console.log('Summary:', enriched.summary);
console.log('Tags:', enriched.tags);
console.log('Sentiment:', enriched.sentiment);
```

---

## ✅ You're Done!

You've successfully:
- ✅ Set up WhizAI
- ✅ Made your first API call
- ✅ Generated content
- ✅ Enriched content

**Estimated cost:** ~$0.0001 (less than 1 cent)

---

## What's Next?

### Immediate Next Steps

1. **Read the [Core Concepts](../concepts/core-concepts.md)** - Understand Apps, Capabilities, Workflows
2. **Explore [Golden Paths](../concepts/golden-paths.md)** - Choose your integration approach
3. **Check the [API Reference](../api/README.md)** - See all available endpoints

### Common Next Steps

- **Build a real feature** - Use generation in your app
- **Add error handling** - Handle rate limits and errors gracefully
- **Track usage** - Monitor costs in the dashboard
- **Try workflows** - Chain multiple operations together

### When You're Ready

- **[Workflows Guide](../guides/workflows/introduction.md)** - Chain multiple operations
- **[Cost Optimization](../guides/usage/optimization.md)** - Reduce costs
- **[Troubleshooting](../troubleshooting/common-issues.md)** - Solve common problems

---

## Troubleshooting

### "Invalid API key"

- ✅ Check you copied the full key (starts with `cw_dev_`)
- ✅ Verify the key is active in your dashboard
- ✅ Make sure you're using the correct API endpoint for your environment

### "Rate limit exceeded"

- ✅ Check your plan limits in the dashboard
- ✅ Implement exponential backoff (see [Error Handling](../api/errors.md))
- ✅ Consider upgrading your plan

### "Network error"

- ✅ Check your internet connection
- ✅ Verify the API URL: `https://api.whizur.ai`
- ✅ Check firewall/proxy settings

**Still stuck?** [Contact support](mailto:support@whizur.ai) or [join Discord](https://discord.gg/whizur).

---

## Understanding What Just Happened

1. **You called the Generate capability** - WhizAI's text generation service
2. **Model routing selected the best model** - Automatically chose GPT-4o-mini for cost/quality balance
3. **Usage was tracked** - Your request, tokens, and cost were recorded
4. **You got immediate results** - Synchronous response with generated content

This is **Golden Path #1: Direct API Calls** - the simplest way to use WhizAI.

**Want to learn more?** Read about [all three Golden Paths](../concepts/golden-paths.md) to choose the right approach for your needs.

---

**Ready to build?** [Explore the API Reference](../api/README.md) or [read the Core Concepts](../concepts/core-concepts.md).
