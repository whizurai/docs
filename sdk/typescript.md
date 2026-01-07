# TypeScript/JavaScript SDK

The official TypeScript/JavaScript SDK for the Whizurai AI Platform provides a simple, type-safe interface for developers to interact with all platform services.

## Features

- 🚀 **Type-Safe**: Full TypeScript support with comprehensive type definitions
- 🔄 **Retry Logic**: Automatic retry with exponential backoff for failed requests
- ✅ **Validation**: Built-in request validation with detailed error messages
- 🌐 **Browser & Node.js**: Works in both browser and Node.js environments
- 📦 **Tree-Shakable**: ES modules support for optimal bundle sizes
- 🛡️ **Error Handling**: Custom error types with status codes and response data
- 🔧 **Configurable**: Flexible configuration options for different environments

## Installation

```bash
# npm
npm install @whizurai/sdk

# yarn
yarn add @whizurai/sdk

# pnpm
pnpm add @whizurai/sdk
```

## Quick Start

```typescript
import { WhizuraiClient } from '@whizurai/sdk';

// Create a client instance
const client = new WhizuraiClient({
  apiKey: 'sk_test_your_api_key_here',
  baseUrl: 'https://api.whizurai.com',
});

// Generate content
const response = await client.generate({
  prompt: 'Write a haiku about AI',
  maxTokens: 50,
});

console.log(response.content);
```

## Configuration

### Basic Configuration

```typescript
import { WhizuraiClient, ClientConfig } from '@whizurai/sdk';

const config: ClientConfig = {
  apiKey: 'sk_test_your_api_key_here', // Required
  baseUrl: 'https://api.whizurai.com', // Optional, defaults to localhost
  timeout: 30000, // Optional, 30 seconds
  retries: 3, // Optional, 3 retries
  retryDelay: 1000, // Optional, 1 second initial delay
};

const client = new WhizuraiClient(config);
```

### Advanced Configuration

```typescript
import { WhizuraiClient, ClientConfig } from '@whizurai/sdk';

const config: ClientConfig = {
  apiKey: process.env.CHEDDARWHIZZY_API_KEY!,
  baseUrl: process.env.CHEDDARWHIZZY_BASE_URL || 'https://api.whizurai.com',
  timeout: 60000, // 60 seconds
  retries: 5, // 5 retries
  retryDelay: 2000, // 2 second initial delay
  maxRetryDelay: 10000, // 10 second max delay
  retryMultiplier: 2, // Exponential backoff multiplier
  retryCondition: (error) => {
    // Custom retry condition
    return error.statusCode >= 500 || error.code === 'NETWORK_ERROR';
  },
  headers: {
    // Custom headers
    'User-Agent': 'MyApp/1.0.0',
    'X-Custom-Header': 'value',
  },
  logger: {
    // Custom logger
    debug: (message) => console.debug(message),
    info: (message) => console.info(message),
    warn: (message) => console.warn(message),
    error: (message) => console.error(message),
  },
};

const client = new WhizuraiClient(config);
```

### Environment Variables

```bash
# .env
CHEDDARWHIZZY_API_KEY=sk_test_your_api_key_here
CHEDDARWHIZZY_BASE_URL=https://api.whizurai.com
CHEDDARWHIZZY_TIMEOUT=30000
CHEDDARWHIZZY_RETRIES=3
```

```typescript
import { config } from 'dotenv';
config();

const client = new WhizuraiClient({
  apiKey: process.env.CHEDDARWHIZZY_API_KEY!,
  baseUrl: process.env.CHEDDARWHIZZY_BASE_URL,
  timeout: parseInt(process.env.CHEDDARWHIZZY_TIMEOUT || '30000'),
  retries: parseInt(process.env.CHEDDARWHIZZY_RETRIES || '3'),
});
```

## API Reference

### AI Generation

#### Generate Content

```typescript
import { GenerateRequest, GenerateResponse } from '@whizurai/sdk';

const request: GenerateRequest = {
  prompt: 'Write a story about a robot',
  model: 'gpt-3.5-turbo', // Optional
  maxTokens: 1000, // Optional, 1-4000
  temperature: 0.7, // Optional, 0-2
  topP: 0.9, // Optional, nucleus sampling
  frequencyPenalty: 0.1, // Optional, frequency penalty
  presencePenalty: 0.1, // Optional, presence penalty
  stop: ['END'], // Optional, stop sequences
  stream: false, // Optional, streaming response
};

const response: GenerateResponse = await client.generate(request);

console.log(response.content); // Generated content
console.log(response.model); // Model used
console.log(response.usage); // Token usage
console.log(response.finishReason); // Finish reason
```

#### Stream Generation

```typescript
const request: GenerateRequest = {
  prompt: 'Write a long story about space exploration',
  maxTokens: 2000,
  stream: true,
};

const stream = await client.generateStream(request);

for await (const chunk of stream) {
  if (chunk.type === 'content') {
    process.stdout.write(chunk.content);
  } else if (chunk.type === 'done') {
    console.log('\n\nGeneration complete!');
    console.log('Usage:', chunk.usage);
  }
}
```

### Content Enrichment

#### Enrich Text

```typescript
import { EnrichRequest, EnrichResponse } from '@whizurai/sdk';

const request: EnrichRequest = {
  content: 'This is a great product!',
  type: 'text',
  options: {
    includeSummary: true,
    includeTags: true,
    includeSentiment: true,
    includeEntities: false,
  },
};

const response: EnrichResponse = await client.enrich(request);

console.log(response.summary); // 'Positive product review'
console.log(response.tags); // ['product', 'positive', 'review']
console.log(response.sentiment); // { label: 'positive', score: 0.95 }
console.log(response.confidence); // 0.92
```

#### Enrich Image

```typescript
const request: EnrichRequest = {
  content: 'https://example.com/image.jpg',
  type: 'image',
  options: {
    includeCaption: true,
    includeTags: true,
    includeObjects: true,
  },
};

const response: EnrichResponse = await client.enrich(request);

console.log(response.caption); // 'A beautiful sunset over mountains'
console.log(response.tags); // ['nature', 'sunset', 'mountains']
console.log(response.objects); // ['sky', 'mountain', 'sun']
```

### Semantic Search

#### Search Content

```typescript
import { SearchRequest, SearchResponse } from '@whizurai/sdk';

const request: SearchRequest = {
  query: 'machine learning algorithms',
  limit: 10, // Optional, 1-100
  offset: 0, // Optional, pagination
  filters: {
    // Optional, search filters
    type: 'article',
    category: 'technology',
  },
  minScore: 0.8, // Optional, minimum similarity score
  includeMetadata: true, // Optional, include metadata
};

const response: SearchResponse = await client.search(request);

console.log(response.total); // Total number of results
response.results.forEach((result) => {
  console.log(result.content); // Search result content
  console.log(result.score); // Similarity score
  console.log(result.metadata); // Result metadata
});
```

#### Advanced Search

```typescript
const request: SearchRequest = {
  query: 'artificial intelligence',
  limit: 20,
  filters: {
    dateRange: {
      from: '2024-01-01',
      to: '2024-12-31',
    },
    language: 'en',
    category: ['technology', 'science'],
  },
  sortBy: 'relevance', // 'relevance', 'date', 'score'
  sortOrder: 'desc', // 'asc', 'desc'
};

const response: SearchResponse = await client.search(request);
```

### Recommendations

#### Get Recommendations

```typescript
import { RecommendRequest, RecommendResponse } from '@whizurai/sdk';

const request: RecommendRequest = {
  userId: 'user123',
  itemId: 'item456', // Optional, reference item
  limit: 10, // Optional, 1-50
  includeReasons: true, // Optional, include recommendation reasons
  filters: {
    // Optional, recommendation filters
    category: 'books',
    priceRange: { min: 10, max: 50 },
  },
  algorithm: 'collaborative', // Optional, 'collaborative', 'content-based', 'hybrid'
};

const response: RecommendResponse = await client.recommend(request);

console.log(response.userId);
response.recommendations.forEach((rec) => {
  console.log(rec.id); // Item ID
  console.log(rec.score); // Recommendation score
  console.log(rec.reason); // Why this was recommended
});
```

#### Batch Recommendations

```typescript
const userIds = ['user1', 'user2', 'user3'];
const requests = userIds.map((userId) => ({
  userId,
  limit: 5,
}));

const responses = await Promise.all(requests.map((request) => client.recommend(request)));

responses.forEach((response, index) => {
  console.log(`Recommendations for ${userIds[index]}:`, response.recommendations);
});
```

### Content Moderation

#### Moderate Content

```typescript
import { ModerateRequest, ModerateResponse } from '@whizurai/sdk';

const request: ModerateRequest = {
  content: 'User-generated content to check',
  type: 'text',
  strictMode: false, // Optional, use strict moderation
  includeExplanation: true, // Optional, include explanation
  includeCategories: true, // Optional, include category breakdown
};

const response: ModerateResponse = await client.moderate(request);

console.log(response.safe); // true/false
console.log(response.confidence); // 0.95
console.log(response.categories); // ['safe', 'appropriate']
console.log(response.explanation); // 'Content appears safe and appropriate'
```

#### Batch Moderation

```typescript
const contents = [
  'This is a great product!',
  'I hate this so much',
  'Please help me with this issue',
];

const requests = contents.map((content) => ({
  content,
  type: 'text' as const,
}));

const responses = await Promise.all(requests.map((request) => client.moderate(request)));

responses.forEach((response, index) => {
  console.log(`Content ${index + 1}:`, {
    content: contents[index],
    safe: response.safe,
    confidence: response.confidence,
  });
});
```

### File Management

#### Upload File

```typescript
import { UploadRequest, FileResponse } from '@whizurai/sdk';

// Browser
const fileInput = document.getElementById('file') as HTMLInputElement;
const file = fileInput.files?.[0];

if (file) {
  const request: UploadRequest = {
    file,
    category: 'documents', // Optional
    metadata: {
      // Optional
      name: file.name,
      description: 'Important document',
    },
    generateVariants: true, // Optional, generate image variants
    compress: true, // Optional, compress file
  };

  const response: FileResponse = await client.uploadFile(request);

  console.log(response.id); // File ID
  console.log(response.url); // File URL
  console.log(response.size); // File size in bytes
  console.log(response.type); // MIME type
}
```

#### Get File Information

```typescript
const fileId = 'file_1234567890';
const fileInfo = await client.getFile(fileId);

console.log(fileInfo.id);
console.log(fileInfo.url);
console.log(fileInfo.size);
console.log(fileInfo.type);
console.log(fileInfo.createdAt);
console.log(fileInfo.metadata);
```

#### Process File

```typescript
const fileId = 'file_1234567890';
const result = await client.processFile(fileId, {
  action: 'generate_thumbnails',
  options: {
    sizes: ['small', 'medium', 'large'],
    quality: 80,
  },
});

console.log(result.status); // 'processing', 'completed', 'failed'
console.log(result.result); // Processing result
```

### Job Management

#### Check Job Status

```typescript
const jobId = 'job_1234567890';
const job = await client.getJob(jobId);

console.log(job.status); // 'pending', 'processing', 'completed', 'failed'
console.log(job.progress); // 0-100

if (job.status === 'completed') {
  console.log(job.result); // Job result
} else if (job.status === 'failed') {
  console.log(job.error); // Error message
}
```

#### Wait for Job Completion

```typescript
const jobId = 'job_1234567890';
const job = await client.waitForJob(jobId, {
  timeout: 300000, // 5 minutes
  pollInterval: 1000, // 1 second
});

console.log('Job completed:', job.result);
```

### Commerce

#### Create Checkout Session

```typescript
import { CheckoutRequest, CheckoutResponse } from '@whizurai/sdk';

const request: CheckoutRequest = {
  items: [
    {
      id: 'item1',
      quantity: 1,
      price: 2999, // Price in cents
    },
    {
      id: 'item2',
      quantity: 2,
      price: 1500,
    },
  ],
  currency: 'usd', // Optional, defaults to 'usd'
  customerId: 'customer123', // Optional
  successUrl: 'https://example.com/success', // Optional
  cancelUrl: 'https://example.com/cancel', // Optional
  metadata: {
    // Optional
    orderId: 'order_12345',
  },
};

const response: CheckoutResponse = await client.createCheckout(request);

console.log(response.orderId); // Order ID
console.log(response.status); // Order status
console.log(response.total); // Total amount in cents
console.log(response.paymentUrl); // Payment URL
```

#### Get Usage Statistics

```typescript
const usage = await client.getUsage('month'); // 'day', 'week', 'month', 'year'

console.log(usage.period); // 'month'
console.log(usage.totalRequests); // Total API requests
console.log(usage.totalTokens); // Total tokens used
console.log(usage.totalCost); // Total cost
console.log(usage.breakdown); // Breakdown by service
```

### Model Management

#### Get Available Models

```typescript
const models = await client.getModels();

models.forEach((model) => {
  console.log(model.id); // Model ID
  console.log(model.name); // Model name
  console.log(model.provider); // Provider (openai, anthropic, etc.)
  console.log(model.type); // Type (text, image, audio, video)
  console.log(model.capabilities); // Capabilities array
  console.log(model.costPerToken); // Cost per token
  console.log(model.available); // Availability
});
```

#### Get Model Recommendation

```typescript
import { RouteRequest, RouteResponse } from '@whizurai/sdk';

const request: RouteRequest = {
  prompt: 'Generate creative content',
  type: 'generation',
  preferences: {
    // Optional
    provider: 'openai',
  },
  costLimit: 0.01, // Optional, cost limit
  qualityRequirement: 'high', // Optional, 'low', 'medium', 'high'
};

const response: RouteResponse = await client.routeModel(request);

console.log(response.model); // Recommended model
console.log(response.provider); // Provider
console.log(response.reason); // Recommendation reason
console.log(response.estimatedCost); // Estimated cost
```

### Health and Status

#### Health Check

```typescript
const health = await client.healthCheck();

console.log(health.status); // 'healthy' | 'unhealthy'
console.log(health.uptime); // Uptime in seconds
console.log(health.version); // API version
console.log(health.services); // Service health status
```

#### API Status

```typescript
const status = await client.getStatus();

console.log(status.status); // 'operational' | 'degraded' | 'maintenance'
console.log(status.features); // Available features
console.log(status.limits); // Rate limits
```

#### Ping

```typescript
const isOnline = await client.ping();
console.log('Platform is online:', isOnline);
```

## Error Handling

### Error Types

```typescript
import {
  WhizuraiError,
  AuthenticationError,
  RateLimitError,
  ValidationError,
  APIError,
  NetworkError,
  TimeoutError,
} from '@whizurai/sdk';

try {
  await client.generate({ prompt: 'test' });
} catch (error) {
  if (error instanceof AuthenticationError) {
    console.log('Authentication failed:', error.message);
  } else if (error instanceof RateLimitError) {
    console.log('Rate limit exceeded:', error.message);
    console.log('Retry after:', error.retryAfter);
  } else if (error instanceof ValidationError) {
    console.log('Validation error:', error.message);
    console.log('Details:', error.details);
  } else if (error instanceof APIError) {
    console.log('API error:', error.statusCode, error.message);
    console.log('Response:', error.response);
  } else if (error instanceof NetworkError) {
    console.log('Network error:', error.message);
  } else if (error instanceof TimeoutError) {
    console.log('Request timeout:', error.message);
  } else if (error instanceof WhizuraiError) {
    console.log('SDK error:', error.message);
  }
}
```

### Retry Logic

The SDK automatically retries failed requests with exponential backoff:

```typescript
const client = new WhizuraiClient({
  apiKey: 'your-api-key',
  retries: 3, // Number of retries
  retryDelay: 1000, // Initial delay in ms
  maxRetryDelay: 10000, // Maximum delay in ms
  retryMultiplier: 2, // Exponential backoff multiplier
  retryCondition: (error) => {
    // Custom retry condition
    return error.statusCode >= 500 || error.code === 'NETWORK_ERROR';
  },
});
```

### Custom Error Handling

```typescript
const client = new WhizuraiClient({
  apiKey: 'your-api-key',
  onError: (error, request, attempt) => {
    console.log(`Attempt ${attempt} failed:`, error.message);

    // Custom error handling
    if (error instanceof RateLimitError) {
      // Handle rate limiting
      console.log('Rate limited, backing off...');
    }
  },
});
```

## Browser Usage

### Basic Setup

```html
<!DOCTYPE html>
<html>
  <head>
    <title>Whizurai SDK Example</title>
  </head>
  <body>
    <script type="module">
      import { WhizuraiClient } from 'https://unpkg.com/@whizurai/sdk@latest/dist/index.js';

      const client = new WhizuraiClient({
        apiKey: 'sk_test_your_api_key_here',
        baseUrl: 'https://api.whizurai.com',
      });

      // Use the client
      const response = await client.generate({
        prompt: 'Hello, world!',
        maxTokens: 50,
      });

      console.log(response.content);
    </script>
  </body>
</html>
```

### File Upload in Browser

```typescript
// Browser environment
const fileInput = document.getElementById('file') as HTMLInputElement;
const file = fileInput.files?.[0];

if (file) {
  const response = await client.uploadFile(file, {
    category: 'documents',
  });

  console.log('File uploaded:', response.url);
}
```

### Form Integration

```typescript
// Form submission with file upload
const form = document.getElementById('upload-form') as HTMLFormElement;

form.addEventListener('submit', async (e) => {
  e.preventDefault();

  const formData = new FormData(form);
  const file = formData.get('file') as File;

  if (file) {
    try {
      const response = await client.uploadFile(file);
      console.log('File uploaded successfully:', response.url);
    } catch (error) {
      console.error('Upload failed:', error);
    }
  }
});
```

## Node.js Usage

### Basic Setup

```typescript
// Node.js environment
import { WhizuraiClient } from '@whizurai/sdk';
import fs from 'fs';

const client = new WhizuraiClient({
  apiKey: process.env.CHEDDARWHIZZY_API_KEY!,
  baseUrl: 'https://api.whizurai.com',
});

// Generate content
const response = await client.generate({
  prompt: 'Write a haiku about programming',
  maxTokens: 50,
});

console.log(response.content);
```

### File Upload in Node.js

```typescript
import { WhizuraiClient } from '@whizurai/sdk';
import fs from 'fs';
import { fileURLToPath } from 'url';

// For file uploads in Node.js, you'll need to create a File object
// or use a library like 'form-data'
const client = new WhizuraiClient({
  apiKey: process.env.CHEDDARWHIZZY_API_KEY!,
});

// Read file
const fileBuffer = fs.readFileSync('path/to/file.jpg');
const file = new File([fileBuffer], 'file.jpg', { type: 'image/jpeg' });

// Upload file
const response = await client.uploadFile(file, {
  category: 'images',
});

console.log('File uploaded:', response.url);
```

### Batch Processing

```typescript
// Process multiple items in parallel
const prompts = [
  'Write a story about a robot',
  'Write a poem about nature',
  'Write a recipe for chocolate cake',
];

const responses = await Promise.all(
  prompts.map((prompt) => client.generate({ prompt, maxTokens: 100 }))
);

responses.forEach((response, index) => {
  console.log(`Prompt ${index + 1}:`, response.content);
});
```

## TypeScript Support

### Type Definitions

The SDK provides comprehensive TypeScript definitions:

```typescript
import {
  WhizuraiClient,
  ClientConfig,
  GenerateRequest,
  GenerateResponse,
  EnrichRequest,
  EnrichResponse,
  SearchRequest,
  SearchResponse,
  RecommendRequest,
  RecommendResponse,
  ModerateRequest,
  ModerateResponse,
  UploadRequest,
  FileResponse,
  CheckoutRequest,
  CheckoutResponse,
  UsageResponse,
  HealthResponse,
  StatusResponse,
  WhizuraiError,
  AuthenticationError,
  RateLimitError,
  ValidationError,
  APIError,
  NetworkError,
  TimeoutError,
} from '@whizurai/sdk';
```

### Generic Types

```typescript
// Custom response types
interface CustomGenerateResponse extends GenerateResponse {
  customField: string;
}

// Type-safe API calls
const response: CustomGenerateResponse = await client.generate({
  prompt: 'test',
  customField: 'value',
} as any);
```

### Strict Type Checking

```typescript
// Enable strict type checking
const client = new WhizuraiClient({
  apiKey: 'your-api-key',
  strictTypes: true, // Enable strict type checking
});

// This will cause a TypeScript error if types don't match
const response = await client.generate({
  prompt: 'test',
  maxTokens: 'invalid', // Error: should be number
});
```

## Examples

### Complete Example

```typescript
import { WhizuraiClient } from '@whizurai/sdk';

async function main() {
  const client = new WhizuraiClient({
    apiKey: 'sk_test_your_api_key_here',
    baseUrl: 'https://api.whizurai.com',
  });

  try {
    // 1. Generate content
    const generated = await client.generate({
      prompt: 'Write a product description for wireless headphones',
      maxTokens: 150,
      temperature: 0.8,
    });

    console.log('Generated:', generated.content);

    // 2. Enrich the generated content
    const enriched = await client.enrich({
      content: generated.content,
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

    // 3. Search for similar content
    const searchResults = await client.search({
      query: 'wireless headphone features',
      limit: 5,
    });

    console.log('Found', searchResults.total, 'results');
    searchResults.results.forEach((result) => {
      console.log('-', result.content, '(score:', result.score, ')');
    });

    // 4. Get recommendations
    const recommendations = await client.recommend({
      userId: 'user123',
      limit: 3,
    });

    console.log('Recommendations:', recommendations.recommendations);
  } catch (error) {
    console.error('Error:', error.message);
  }
}

main();
```

### Error Handling Example

```typescript
import { WhizuraiClient, WhizuraiError } from '@whizurai/sdk';

async function robustExample() {
  const client = new WhizuraiClient({
    apiKey: 'sk_test_your_api_key_here',
    retries: 3,
    retryDelay: 1000,
  });

  try {
    const response = await client.generate({
      prompt: 'Write a story about AI',
      maxTokens: 500,
    });

    console.log('Success:', response.content);
  } catch (error) {
    if (error instanceof WhizuraiError) {
      console.error('SDK Error:', {
        message: error.message,
        code: error.code,
        statusCode: error.statusCode,
        response: error.response,
      });
    } else {
      console.error('Unexpected error:', error);
    }
  }
}

robustExample();
```

## Contributing

We welcome contributions! Please see our [Contributing Guide](https://github.com/whizurai/ai-labs/blob/main/CONTRIBUTING.md) for details.

## License

This project is licensed under the MIT License - see the [LICENSE](https://github.com/whizurai/ai-labs/blob/main/LICENSE) file for details.

## Support

- 📧 **Email**: [support@whizurai.com](mailto:support@whizurai.com)
- 💬 **Discord**: [Join our community](https://discord.gg/whizurai)
- 🐛 **Issues**: [GitHub Issues](https://github.com/whizurai/ai-labs/issues)
- 📚 **Documentation**: [Full Documentation](../README.md)

## Changelog

See [CHANGELOG.md](https://github.com/whizurai/ai-labs/blob/main/CHANGELOG.md) for a list of changes and version history.
