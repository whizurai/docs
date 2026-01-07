# API Design Best Practices

This guide covers best practices for designing, implementing, and consuming APIs with the Whizurai AI Platform.

## Table of Contents

- [API Design Principles](#api-design-principles)
- [Request/Response Design](#requestresponse-design)
- [Error Handling](#error-handling)
- [Authentication & Security](#authentication--security)
- [Performance Optimization](#performance-optimization)
- [Rate Limiting](#rate-limiting)
- [Caching Strategies](#caching-strategies)
- [Versioning](#versioning)
- [Documentation](#documentation)
- [Testing](#testing)
- [Monitoring](#monitoring)

## API Design Principles

### 1. RESTful Design

**Use HTTP Methods Correctly**

```http
GET    /v1/models              # Retrieve resources
POST   /v1/generate            # Create new resources
PUT    /v1/files/{id}          # Update entire resource
PATCH  /v1/files/{id}          # Partial update
DELETE /v1/files/{id}          # Delete resource
```

**Use Resource-Based URLs**

```http
# Good
GET /v1/files/{id}
POST /v1/generate
GET /v1/usage

# Avoid
GET /v1/getFile?id=123
POST /v1/doGenerate
GET /v1/getUsageStats
```

**Use HTTP Status Codes Appropriately**

```http
200 OK          # Successful GET, PUT, PATCH
201 Created     # Successful POST
204 No Content  # Successful DELETE
400 Bad Request # Client error
401 Unauthorized # Authentication required
403 Forbidden   # Authorization failed
404 Not Found   # Resource not found
429 Too Many Requests # Rate limit exceeded
500 Internal Server Error # Server error
```

### 2. Consistency

**Consistent Naming Conventions**

```json
{
  "user_id": "user_123", // snake_case for fields
  "created_at": "2024-10-24T12:00:00Z", // ISO 8601 timestamps
  "is_active": true, // boolean prefixes
  "file_size": 1024000 // descriptive names
}
```

**Consistent Response Format**

```json
{
  "success": true,
  "data": {
    // Response data
  },
  "meta": {
    "request_id": "req_1234567890",
    "timestamp": "2024-10-24T12:00:00Z",
    "version": "0.2.0"
  }
}
```

### 3. Predictability

**Consistent Parameter Names**

```http
# All list endpoints use same pagination
GET /v1/files?limit=10&offset=0
GET /v1/models?limit=10&offset=0
GET /v1/usage?limit=10&offset=0
```

**Consistent Error Format**

```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid request parameters",
    "details": {
      "field": "prompt",
      "reason": "Required field is missing"
    }
  }
}
```

## Request/Response Design

### Request Design

**Use Clear, Descriptive Parameters**

```json
{
  "prompt": "Write a story about a robot",
  "max_tokens": 1000,
  "temperature": 0.7,
  "model": "gpt-3.5-turbo"
}
```

**Provide Sensible Defaults**

```json
{
  "prompt": "Hello, world!",
  "max_tokens": 100, // Default: 100
  "temperature": 0.7, // Default: 0.7
  "model": "gpt-3.5-turbo" // Default: gpt-3.5-turbo
}
```

**Use Appropriate Data Types**

```json
{
  "max_tokens": 1000, // integer
  "temperature": 0.7, // float
  "stream": false, // boolean
  "stop": ["END", "STOP"], // array
  "metadata": {
    // object
    "user_id": "user_123"
  }
}
```

**Validate Input Parameters**

```typescript
interface GenerateRequest {
  prompt: string; // Required
  maxTokens?: number; // Optional, 1-4000
  temperature?: number; // Optional, 0-2
  model?: string; // Optional, must be valid model
}
```

### Response Design

**Include Relevant Metadata**

```json
{
  "success": true,
  "data": {
    "content": "Generated content...",
    "model": "gpt-3.5-turbo",
    "usage": {
      "prompt_tokens": 10,
      "completion_tokens": 100,
      "total_tokens": 110
    }
  },
  "meta": {
    "request_id": "req_1234567890",
    "timestamp": "2024-10-24T12:00:00Z",
    "version": "0.2.0",
    "processing_time": 1.23
  }
}
```

**Use Consistent Field Names**

```json
{
  "id": "file_1234567890",
  "url": "https://files.whizurai.com/file_1234567890",
  "size": 1024000,
  "type": "application/pdf",
  "created_at": "2024-10-24T12:00:00Z",
  "updated_at": "2024-10-24T12:05:00Z"
}
```

**Include Pagination Information**

```json
{
  "success": true,
  "data": {
    "results": [...],
    "pagination": {
      "total": 1000,
      "limit": 10,
      "offset": 0,
      "has_more": true
    }
  }
}
```

## Error Handling

### Error Response Format

**Consistent Error Structure**

```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid request parameters",
    "details": {
      "field": "prompt",
      "reason": "Required field is missing",
      "value": null
    }
  },
  "meta": {
    "request_id": "req_1234567890",
    "timestamp": "2024-10-24T12:00:00Z",
    "version": "0.2.0"
  }
}
```

**Error Code Categories**

```json
{
  "AUTHENTICATION_ERROR": "Authentication failed",
  "AUTHORIZATION_ERROR": "Insufficient permissions",
  "VALIDATION_ERROR": "Invalid request parameters",
  "RATE_LIMIT_EXCEEDED": "Rate limit exceeded",
  "NOT_FOUND": "Resource not found",
  "CONFLICT": "Resource conflict",
  "INTERNAL_ERROR": "Internal server error",
  "SERVICE_UNAVAILABLE": "Service temporarily unavailable"
}
```

**Detailed Validation Errors**

```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Multiple validation errors",
    "details": {
      "errors": [
        {
          "field": "prompt",
          "reason": "Required field is missing"
        },
        {
          "field": "max_tokens",
          "reason": "Must be between 1 and 4000",
          "value": 5000
        }
      ]
    }
  }
}
```

### Client-Side Error Handling

**Handle Different Error Types**

```typescript
try {
  const response = await client.generate(request);
} catch (error) {
  if (error instanceof AuthenticationError) {
    // Handle authentication errors
    console.log('Please check your API key');
  } else if (error instanceof RateLimitError) {
    // Handle rate limiting
    console.log('Rate limit exceeded, retrying...');
    await new Promise((resolve) => setTimeout(resolve, error.retryAfter));
  } else if (error instanceof ValidationError) {
    // Handle validation errors
    console.log('Validation errors:', error.details);
  } else {
    // Handle other errors
    console.log('Unexpected error:', error.message);
  }
}
```

**Implement Retry Logic**

```typescript
const client = new WhizuraiClient({
  apiKey: 'your-api-key',
  retries: 3,
  retryDelay: 1000,
  retryCondition: (error) => {
    return error.statusCode >= 500 || error.code === 'NETWORK_ERROR';
  },
});
```

## Authentication & Security

### API Key Security

**Use Environment Variables**

```bash
# .env
CHEDDARWHIZZY_API_KEY=sk_test_your_api_key_here
CHEDDARWHIZZY_BASE_URL=https://api.whizurai.com
```

**Never Hardcode Keys**

```typescript
// Bad
const client = new WhizuraiClient({
  apiKey: 'sk_test_1234567890abcdef', // Never do this!
});

// Good
const client = new WhizuraiClient({
  apiKey: process.env.CHEDDARWHIZZY_API_KEY!,
});
```

**Rotate Keys Regularly**

```typescript
// Implement key rotation
const client = new WhizuraiClient({
  apiKey: process.env.CHEDDARWHIZZY_API_KEY!,
  onTokenExpired: async () => {
    // Refresh API key
    const newKey = await refreshApiKey();
    return newKey;
  },
});
```

### Request Security

**Use HTTPS Always**

```typescript
const client = new WhizuraiClient({
  apiKey: 'your-api-key',
  baseUrl: 'https://api.whizurai.com', // Always use HTTPS
});
```

**Validate Input Data**

```typescript
// Validate user input
const prompt = sanitizeInput(userInput);
const request = {
  prompt: prompt,
  maxTokens: Math.min(maxTokens, 4000), // Enforce limits
};
```

**Sanitize Sensitive Data**

```typescript
// Remove sensitive data from logs
const sanitizedRequest = {
  ...request,
  apiKey: '***masked***',
};
console.log('Request:', sanitizedRequest);
```

## Performance Optimization

### Request Optimization

**Use Appropriate Parameters**

```typescript
// Optimize for your use case
const request = {
  prompt: 'Write a short story',
  maxTokens: 500, // Limit tokens for faster response
  temperature: 0.7, // Use appropriate temperature
  stream: false, // Use streaming for long content
};
```

**Batch Requests When Possible**

```typescript
// Batch multiple requests
const requests = [
  { prompt: 'Story 1', maxTokens: 100 },
  { prompt: 'Story 2', maxTokens: 100 },
  { prompt: 'Story 3', maxTokens: 100 },
];

const responses = await Promise.all(requests.map((request) => client.generate(request)));
```

**Use Caching**

```typescript
const client = new WhizuraiClient({
  apiKey: 'your-api-key',
  cache: {
    enabled: true,
    ttl: 300000, // 5 minutes
    keyGenerator: (request) => {
      return `generate:${hash(request)}`;
    },
  },
});
```

### Response Optimization

**Use Streaming for Long Content**

```typescript
const stream = await client.generateStream({
  prompt: 'Write a long story',
  maxTokens: 2000,
  stream: true,
});

for await (const chunk of stream) {
  if (chunk.type === 'content') {
    process.stdout.write(chunk.content);
  }
}
```

**Implement Pagination**

```typescript
// Use pagination for large datasets
const response = await client.search({
  query: 'machine learning',
  limit: 10,
  offset: 0,
});

// Load more data as needed
if (response.pagination.hasMore) {
  const nextPage = await client.search({
    query: 'machine learning',
    limit: 10,
    offset: 10,
  });
}
```

## Rate Limiting

### Understanding Rate Limits

**Check Rate Limit Headers**

```typescript
const response = await client.generate(request);
console.log('Rate limit:', {
  limit: response.headers['x-ratelimit-limit'],
  remaining: response.headers['x-ratelimit-remaining'],
  reset: response.headers['x-ratelimit-reset'],
});
```

**Implement Exponential Backoff**

```typescript
const client = new WhizuraiClient({
  apiKey: 'your-api-key',
  retries: 5,
  retryDelay: 1000,
  maxRetryDelay: 10000,
  retryMultiplier: 2,
});
```

**Handle Rate Limit Errors**

```typescript
try {
  const response = await client.generate(request);
} catch (error) {
  if (error instanceof RateLimitError) {
    const retryAfter = error.retryAfter * 1000; // Convert to milliseconds
    await new Promise((resolve) => setTimeout(resolve, retryAfter));
    // Retry the request
  }
}
```

### Rate Limit Optimization

**Distribute Requests**

```typescript
// Spread requests over time
const delay = (ms) => new Promise((resolve) => setTimeout(resolve, ms));

for (let i = 0; i < 100; i++) {
  await client.generate({ prompt: `Request ${i}` });
  await delay(100); // 100ms delay between requests
}
```

**Use Request Queuing**

```typescript
class RequestQueue {
  private queue: Array<() => Promise<any>> = [];
  private processing = false;
  private maxConcurrent = 5;

  async add<T>(request: () => Promise<T>): Promise<T> {
    return new Promise((resolve, reject) => {
      this.queue.push(async () => {
        try {
          const result = await request();
          resolve(result);
        } catch (error) {
          reject(error);
        }
      });
      this.process();
    });
  }

  private async process() {
    if (this.processing) return;
    this.processing = true;

    while (this.queue.length > 0) {
      const batch = this.queue.splice(0, this.maxConcurrent);
      await Promise.all(batch.map((request) => request()));
      await new Promise((resolve) => setTimeout(resolve, 100));
    }

    this.processing = false;
  }
}
```

## Caching Strategies

### Client-Side Caching

**Implement Response Caching**

```typescript
class CacheManager {
  private cache = new Map<string, { data: any; expires: number }>();

  set(key: string, data: any, ttl: number = 300000) {
    this.cache.set(key, {
      data,
      expires: Date.now() + ttl,
    });
  }

  get(key: string): any | null {
    const item = this.cache.get(key);
    if (!item) return null;

    if (Date.now() > item.expires) {
      this.cache.delete(key);
      return null;
    }

    return item.data;
  }
}
```

**Cache by Request Hash**

```typescript
import crypto from 'crypto';

const cache = new CacheManager();

async function generateWithCache(request: GenerateRequest) {
  const key = crypto.createHash('md5').update(JSON.stringify(request)).digest('hex');

  const cached = cache.get(key);
  if (cached) {
    return cached;
  }

  const response = await client.generate(request);
  cache.set(key, response, 300000); // 5 minutes
  return response;
}
```

### Server-Side Caching

**Use Appropriate Cache Headers**

```http
HTTP/1.1 200 OK
Content-Type: application/json
Cache-Control: public, max-age=300
ETag: "abc123"
Last-Modified: Wed, 24 Oct 2024 12:00:00 GMT
```

**Implement Cache Invalidation**

```typescript
// Invalidate cache when data changes
const invalidateCache = (pattern: string) => {
  for (const key of cache.keys()) {
    if (key.includes(pattern)) {
      cache.delete(key);
    }
  }
};
```

## Versioning

### API Versioning

**Use URL Versioning**

```http
GET /v1/models
GET /v2/models
```

**Include Version in Headers**

```http
GET /v1/models
API-Version: 1.0
Accept: application/vnd.whizurai.v1+json
```

**Maintain Backward Compatibility**

```typescript
// v1 API
interface GenerateRequestV1 {
  prompt: string;
  max_tokens: number;
}

// v2 API (backward compatible)
interface GenerateRequestV2 extends GenerateRequestV1 {
  temperature?: number;
  model?: string;
}
```

### SDK Versioning

**Use Semantic Versioning**

```json
{
  "name": "@whizurai/sdk",
  "version": "1.2.3",
  "dependencies": {
    "@whizurai/api": "^1.0.0"
  }
}
```

**Handle Version Mismatches**

```typescript
const client = new WhizuraiClient({
  apiKey: 'your-api-key',
  apiVersion: '1.0',
  onVersionMismatch: (expected, actual) => {
    console.warn(`API version mismatch: expected ${expected}, got ${actual}`);
  },
});
```

## Documentation

### API Documentation

**Use OpenAPI Specification**

```yaml
openapi: 3.0.3
info:
  title: Whizurai API
  version: 1.0.0
paths:
  /v1/generate:
    post:
      summary: Generate content
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/GenerateRequest'
```

**Include Examples**

```yaml
examples:
  basic:
    summary: Basic generation
    value:
      prompt: 'Write a haiku about AI'
      max_tokens: 50
  advanced:
    summary: Advanced generation
    value:
      prompt: 'Write a story about a robot'
      max_tokens: 1000
      temperature: 0.8
      model: 'gpt-4'
```

### Code Documentation

**Document Public APIs**

````typescript
/**
 * Generates content using AI models
 * @param request - The generation request
 * @returns Promise that resolves to the generated content
 * @throws {ValidationError} When request parameters are invalid
 * @throws {RateLimitError} When rate limit is exceeded
 * @throws {APIError} When API returns an error
 * @example
 * ```typescript
 * const response = await client.generate({
 *   prompt: 'Write a haiku about AI',
 *   maxTokens: 50
 * });
 * console.log(response.content);
 * ```
 */
async generate(request: GenerateRequest): Promise<GenerateResponse> {
  // Implementation
}
````

## Testing

### Unit Testing

**Test API Calls**

```typescript
import { WhizuraiClient } from '@whizurai/sdk';

describe('WhizuraiClient', () => {
  let client: WhizuraiClient;

  beforeEach(() => {
    client = new WhizuraiClient({
      apiKey: 'test-key',
      baseUrl: 'https://api.test.com',
    });
  });

  it('should generate content', async () => {
    const request = {
      prompt: 'Test prompt',
      maxTokens: 100,
    };

    const response = await client.generate(request);

    expect(response.content).toBeDefined();
    expect(response.model).toBeDefined();
  });
});
```

**Mock External Dependencies**

```typescript
jest.mock('@whizurai/sdk', () => ({
  WhizuraiClient: jest.fn().mockImplementation(() => ({
    generate: jest.fn().mockResolvedValue({
      content: 'Mocked content',
      model: 'gpt-3.5-turbo',
    }),
  })),
}));
```

### Integration Testing

**Test End-to-End Flows**

```typescript
describe('Content Generation Flow', () => {
  it('should generate and enrich content', async () => {
    // Generate content
    const generated = await client.generate({
      prompt: 'Write a product description',
      maxTokens: 200,
    });

    // Enrich content
    const enriched = await client.enrich({
      content: generated.content,
      type: 'text',
    });

    expect(enriched.tags).toBeDefined();
    expect(enriched.sentiment).toBeDefined();
  });
});
```

## Monitoring

### Request Monitoring

**Track Request Metrics**

```typescript
const client = new WhizuraiClient({
  apiKey: 'your-api-key',
  onRequest: (request) => {
    console.log('Request started:', {
      method: request.method,
      url: request.url,
      timestamp: new Date().toISOString(),
    });
  },
  onResponse: (response) => {
    console.log('Request completed:', {
      status: response.status,
      duration: response.duration,
      timestamp: new Date().toISOString(),
    });
  },
});
```

**Implement Health Checks**

```typescript
const healthCheck = async () => {
  try {
    const health = await client.healthCheck();
    console.log('API Health:', health.status);
    return health.status === 'healthy';
  } catch (error) {
    console.error('Health check failed:', error);
    return false;
  }
};
```

### Error Monitoring

**Track Error Rates**

```typescript
const errorTracker = {
  errors: new Map<string, number>(),

  track(error: Error) {
    const key = error.constructor.name;
    this.errors.set(key, (this.errors.get(key) || 0) + 1);
  },

  getStats() {
    return Object.fromEntries(this.errors);
  },
};
```

**Implement Alerting**

```typescript
const alertOnError = (error: Error) => {
  if (error instanceof RateLimitError) {
    // Alert on rate limiting
    console.warn('Rate limit exceeded');
  } else if (error instanceof APIError && error.statusCode >= 500) {
    // Alert on server errors
    console.error('Server error:', error.message);
  }
};
```

## Conclusion

Following these best practices will help you:

- **Build Reliable APIs**: Consistent, predictable interfaces
- **Improve Performance**: Optimized requests and responses
- **Enhance Security**: Proper authentication and data handling
- **Scale Effectively**: Rate limiting and caching strategies
- **Maintain Quality**: Comprehensive testing and monitoring

Remember to:

- Always validate input data
- Use appropriate HTTP status codes
- Implement proper error handling
- Monitor API performance
- Keep documentation up to date
- Test thoroughly before deployment

For more information, see:

- [API Reference](../api/README.md)
- [SDK Documentation](../sdk/)
- [Troubleshooting Guide](../deployment/troubleshooting.md)
