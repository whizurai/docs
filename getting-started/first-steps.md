# First Steps with Whizurai

Welcome to the Whizurai AI Platform! This guide will walk you through your first API calls and help you get started building with AI.

## Table of Contents

- [Prerequisites](#prerequisites)
- [Getting Your API Key](#getting-your-api-key)
- [Setting Up Your Environment](#setting-up-your-environment)
- [Your First API Call](#your-first-api-call)
- [Exploring AI Capabilities](#exploring-ai-capabilities)
- [Building Your First App](#building-your-first-app)
- [Next Steps](#next-steps)

## Prerequisites

Before you begin, make sure you have:

- **API Key**: Get one from the [dashboard](https://dashboard.whizurai.com)
- **Development Environment**: Node.js 18+ or Python 3.8+
- **Code Editor**: VS Code, PyCharm, or your preferred editor
- **Basic Knowledge**: Familiarity with REST APIs and JSON

## Getting Your API Key

### 1. Create an Account

1. Visit [Whizurai Dashboard](https://dashboard.whizurai.com)
2. Click **Sign Up** and create your account
3. Verify your email address

### 2. Generate API Key

1. Log in to your dashboard
2. Navigate to **API Keys** in the sidebar
3. Click **Create New API Key**
4. Choose **Test** environment for development
5. Copy your API key (starts with `sk_test_`)

**Important**: Keep your API key secure and never commit it to version control!

## Setting Up Your Environment

### Option A: TypeScript/JavaScript

```bash
# Create a new project
mkdir my-whizurai-app
cd my-whizurai-app

# Initialize Node.js project
npm init -y

# Install the SDK
npm install @whizurai/sdk

# Install TypeScript (optional)
npm install -D typescript @types/node
npx tsc --init
```

### Option B: Python

```bash
# Create a new project
mkdir my-whizurai-app
cd my-whizurai-app

# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install the SDK
pip install whizurai-sdk
```

### Environment Configuration

Create a `.env` file in your project root:

```bash
# .env
CHEDDARWHIZZY_API_KEY=sk_test_your_api_key_here
CHEDDARWHIZZY_BASE_URL=https://api.whizurai.com
```

**Security Note**: Add `.env` to your `.gitignore` file to prevent committing secrets.

## Your First API Call

### TypeScript/JavaScript Example

Create `index.js`:

```javascript
import { WhizuraiClient } from '@whizurai/sdk';
import dotenv from 'dotenv';

// Load environment variables
dotenv.config();

// Create client
const client = new WhizuraiClient({
  apiKey: process.env.CHEDDARWHIZZY_API_KEY,
  baseUrl: process.env.CHEDDARWHIZZY_BASE_URL,
});

async function main() {
  try {
    // Make your first API call
    const response = await client.generate({
      prompt: 'Write a haiku about programming',
      maxTokens: 50,
    });

    console.log('Generated content:', response.content);
    console.log('Model used:', response.model);
    console.log('Tokens used:', response.usage.totalTokens);
  } catch (error) {
    console.error('Error:', error.message);
  }
}

main();
```

Run your first program:

```bash
node index.js
```

### Python Example

Create `main.py`:

```python
import asyncio
import os
from whizurai import WhizuraiClient, GenerateRequest
from dotenv import load_dotenv

# Load environment variables
load_dotenv()

async def main():
    # Create client
    client = WhizuraiClient(
        api_key=os.getenv('CHEDDARWHIZZY_API_KEY'),
        base_url=os.getenv('CHEDDARWHIZZY_BASE_URL')
    )

    try:
        # Make your first API call
        request = GenerateRequest(
            prompt='Write a haiku about programming',
            max_tokens=50
        )

        response = await client.generate(request)

        print('Generated content:', response.content)
        print('Model used:', response.model)
        print('Tokens used:', response.usage.total_tokens)

    except Exception as error:
        print('Error:', str(error))

# Run the program
asyncio.run(main())
```

Run your first program:

```bash
python main.py
```

## Exploring AI Capabilities

Now let's explore the different AI capabilities available in the platform.

### 1. Content Generation

Generate different types of content:

```typescript
// Generate a story
const story = await client.generate({
  prompt: 'Write a short story about a robot learning to paint',
  maxTokens: 200,
  temperature: 0.8,
});

// Generate code
const code = await client.generate({
  prompt: 'Write a Python function to calculate fibonacci numbers',
  maxTokens: 150,
  temperature: 0.3,
});

// Generate a poem
const poem = await client.generate({
  prompt: 'Write a poem about the future of AI',
  maxTokens: 100,
  temperature: 0.9,
});
```

### 2. Content Enrichment

Analyze and enrich your content:

```typescript
// Enrich text content
const enriched = await client.enrich({
  content: 'This is an amazing product! I love it so much.',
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

### 3. Semantic Search

Search through your content:

```typescript
// Search for content
const searchResults = await client.search({
  query: 'artificial intelligence machine learning',
  limit: 5,
});

console.log(`Found ${searchResults.total} results`);
searchResults.results.forEach((result, index) => {
  console.log(`${index + 1}. ${result.content} (score: ${result.score})`);
});
```

### 4. Recommendations

Get personalized recommendations:

```typescript
// Get recommendations
const recommendations = await client.recommend({
  userId: 'user123',
  limit: 5,
  includeReasons: true,
});

console.log('Recommendations:');
recommendations.recommendations.forEach((rec, index) => {
  console.log(`${index + 1}. ${rec.id} (score: ${rec.score}) - ${rec.reason}`);
});
```

### 5. Content Moderation

Moderate content for safety:

```typescript
// Moderate content
const moderation = await client.moderate({
  content: 'User-generated content to check',
  type: 'text',
  includeExplanation: true,
});

console.log('Safe:', moderation.safe);
console.log('Confidence:', moderation.confidence);
console.log('Explanation:', moderation.explanation);
```

## Building Your First App

Let's build a simple content generation app that demonstrates multiple platform features.

### Project Structure

```
my-whizurai-app/
├── src/
│   ├── app.js
│   ├── content-generator.js
│   └── content-analyzer.js
├── package.json
├── .env
└── README.md
```

### Content Generator

Create `src/content-generator.js`:

```javascript
import { WhizuraiClient } from '@whizurai/sdk';

export class ContentGenerator {
  constructor(apiKey) {
    this.client = new WhizuraiClient({ apiKey });
  }

  async generateBlogPost(topic, style = 'informative') {
    const prompt = `Write a blog post about ${topic} in a ${style} style. Include an introduction, main points, and conclusion.`;

    const response = await this.client.generate({
      prompt,
      maxTokens: 500,
      temperature: 0.7,
    });

    return response.content;
  }

  async generateSocialMediaPost(content, platform = 'twitter') {
    const prompt = `Create a ${platform} post about: ${content}. Keep it engaging and platform-appropriate.`;

    const response = await this.client.generate({
      prompt,
      maxTokens: 100,
      temperature: 0.8,
    });

    return response.content;
  }

  async generateProductDescription(productName, features) {
    const prompt = `Write a compelling product description for ${productName} with these features: ${features.join(', ')}.`;

    const response = await this.client.generate({
      prompt,
      maxTokens: 200,
      temperature: 0.6,
    });

    return response.content;
  }
}
```

### Content Analyzer

Create `src/content-analyzer.js`:

```javascript
import { WhizuraiClient } from '@whizurai/sdk';

export class ContentAnalyzer {
  constructor(apiKey) {
    this.client = new WhizuraiClient({ apiKey });
  }

  async analyzeContent(content) {
    const enriched = await this.client.enrich({
      content,
      type: 'text',
      options: {
        includeSummary: true,
        includeTags: true,
        includeSentiment: true,
        includeEntities: true,
      },
    });

    return {
      summary: enriched.summary,
      tags: enriched.tags,
      sentiment: enriched.sentiment,
      entities: enriched.entities,
      confidence: enriched.confidence,
    };
  }

  async findSimilarContent(query, limit = 5) {
    const searchResults = await this.client.search({
      query,
      limit,
      includeMetadata: true,
    });

    return searchResults.results;
  }

  async moderateContent(content) {
    const moderation = await this.client.moderate({
      content,
      type: 'text',
      includeExplanation: true,
    });

    return {
      safe: moderation.safe,
      confidence: moderation.confidence,
      categories: moderation.categories,
      explanation: moderation.explanation,
    };
  }
}
```

### Main Application

Create `src/app.js`:

```javascript
import { ContentGenerator } from './content-generator.js';
import { ContentAnalyzer } from './content-analyzer.js';
import dotenv from 'dotenv';

dotenv.config();

class ContentApp {
  constructor() {
    this.generator = new ContentGenerator(process.env.CHEDDARWHIZZY_API_KEY);
    this.analyzer = new ContentAnalyzer(process.env.CHEDDARWHIZZY_API_KEY);
  }

  async generateAndAnalyze(topic) {
    try {
      console.log(`\n🎯 Generating content about: ${topic}\n`);

      // Generate blog post
      const blogPost = await this.generator.generateBlogPost(topic);
      console.log('📝 Blog Post Generated:');
      console.log(blogPost);

      // Generate social media post
      const socialPost = await this.generator.generateSocialMediaPost(blogPost, 'twitter');
      console.log('\n🐦 Twitter Post:');
      console.log(socialPost);

      // Analyze the content
      console.log('\n🔍 Analyzing content...');
      const analysis = await this.analyzer.analyzeContent(blogPost);

      console.log('\n📊 Analysis Results:');
      console.log('Summary:', analysis.summary);
      console.log('Tags:', analysis.tags.join(', '));
      console.log('Sentiment:', analysis.sentiment.label, `(${analysis.sentiment.score})`);
      console.log('Confidence:', analysis.confidence);

      // Moderate content
      console.log('\n🛡️ Content Moderation:');
      const moderation = await this.analyzer.moderateContent(blogPost);
      console.log('Safe:', moderation.safe ? '✅' : '❌');
      console.log('Confidence:', moderation.confidence);
      console.log('Explanation:', moderation.explanation);

      // Find similar content
      console.log('\n🔍 Finding similar content...');
      const similar = await this.analyzer.findSimilarContent(topic, 3);
      if (similar.length > 0) {
        console.log('Similar content found:');
        similar.forEach((item, index) => {
          console.log(`${index + 1}. ${item.content.substring(0, 100)}...`);
        });
      }
    } catch (error) {
      console.error('❌ Error:', error.message);
    }
  }

  async interactiveMode() {
    const readline = require('readline');
    const rl = readline.createInterface({
      input: process.stdin,
      output: process.stdout,
    });

    console.log('🚀 Welcome to Whizurai Content App!');
    console.log('Enter a topic to generate and analyze content (or "quit" to exit)\n');

    const askQuestion = () => {
      rl.question('Topic: ', async (topic) => {
        if (topic.toLowerCase() === 'quit') {
          console.log('👋 Goodbye!');
          rl.close();
          return;
        }

        await this.generateAndAnalyze(topic);
        askQuestion();
      });
    };

    askQuestion();
  }
}

// Run the app
const app = new ContentApp();
app.interactiveMode();
```

### Package Configuration

Update `package.json`:

```json
{
  "name": "my-whizurai-app",
  "version": "1.0.0",
  "type": "module",
  "scripts": {
    "start": "node src/app.js",
    "dev": "node --watch src/app.js"
  },
  "dependencies": {
    "@whizurai/sdk": "^0.2.0",
    "dotenv": "^16.0.0"
  }
}
```

### Run Your App

```bash
# Install dependencies
npm install

# Run the app
npm start
```

## Next Steps

Now that you've built your first app, here are some next steps to explore:

### 1. Explore More Features

- **File Upload**: Upload and process images, documents
- **Job Management**: Handle long-running tasks
- **Commerce**: Integrate payment processing
- **Advanced Search**: Use filters and complex queries

### 2. Build Real Applications

- **Content Management System**: Generate and manage content
- **Social Media Tool**: Automated post generation and scheduling
- **Customer Support**: AI-powered chat and ticket classification

### 3. Learn Advanced Concepts

- **Streaming**: Real-time content generation
- **Batch Processing**: Handle multiple requests efficiently
- **Caching**: Optimize performance and reduce costs
- **Error Handling**: Build robust applications

### 4. Join the Community

- **Discord**: [Join our community](https://discord.gg/whizurai)
- **GitHub**: [Star our repository](https://github.com/whizurai/ai-labs)
- **Documentation**: [Read the full docs](../README.md)
- **Examples**: [Browse code examples](https://github.com/whizurai/ai-labs/tree/main/examples)

### 5. Production Deployment

- **Environment Setup**: Configure production environment
- **Security**: Implement proper authentication and authorization
- **Monitoring**: Set up logging and alerting
- **Scaling**: Handle increased traffic and usage

## Common Patterns

### Error Handling

```typescript
try {
  const response = await client.generate(request);
  // Handle success
} catch (error) {
  if (error instanceof RateLimitError) {
    // Handle rate limiting
    console.log('Rate limited, retrying...');
  } else if (error instanceof ValidationError) {
    // Handle validation errors
    console.log('Invalid request:', error.details);
  } else {
    // Handle other errors
    console.error('Unexpected error:', error.message);
  }
}
```

### Retry Logic

```typescript
const client = new WhizuraiClient({
  apiKey: 'your-api-key',
  retries: 3,
  retryDelay: 1000,
  retryCondition: (error) => {
    return error.statusCode >= 500;
  },
});
```

### Caching

```typescript
const cache = new Map();

async function generateWithCache(request) {
  const key = JSON.stringify(request);

  if (cache.has(key)) {
    return cache.get(key);
  }

  const response = await client.generate(request);
  cache.set(key, response);
  return response;
}
```

## Troubleshooting

### Common Issues

1. **Authentication Error**
   - Check your API key format
   - Verify the key is correct
   - Ensure you're using the right environment

2. **Rate Limit Exceeded**
   - Implement exponential backoff
   - Check your usage limits
   - Consider upgrading your plan

3. **Network Errors**
   - Check your internet connection
   - Verify the API endpoint URL
   - Check for firewall restrictions

### Getting Help

- 📧 **Email**: [support@whizurai.com](mailto:support@whizurai.com)
- 💬 **Discord**: [Join our community](https://discord.gg/whizurai)
- 🐛 **Issues**: [GitHub Issues](https://github.com/whizurai/ai-labs/issues)
- 📚 **Documentation**: [Full Documentation](../README.md)

## Conclusion

Congratulations! You've successfully:

- ✅ Set up your development environment
- ✅ Made your first API call
- ✅ Explored different AI capabilities
- ✅ Built a complete application
- ✅ Learned best practices

You're now ready to build amazing AI-powered applications with the Whizurai platform. Keep exploring, building, and learning!

**Happy coding! 🚀**
