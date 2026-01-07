# WhizAI API Reference

> ⚠️ **For interactive API endpoint documentation, see [API Reference](/api-docs).**  
> This file contains only conceptual API information. All endpoint details are auto-generated and available in the interactive API documentation.

The WhizAI Platform provides a comprehensive REST API for accessing all platform capabilities including AI generation, content enrichment, search, recommendations, and moderation.

## Quick Links

- **[Interactive API Documentation](/api-docs)** - Complete endpoint reference with request testing
- **[Core Concepts](/docs/core-concepts)** - Understand the mental model (Apps, Capabilities, Workflows)
- **[Getting Started](/docs/getting-started)** - Quick start guide

## Base URL

```
https://api.whizur.ai/v1
```

For local development:

```
http://api.whizurai.com/v1
```

## Authentication

All API requests require authentication using either an API key or JWT token.

### API Key Authentication

Include your API key in the request header:

```bash
curl -H "X-API-Key: sk_test_1234567890abcdef" \
     https://api.whizur.ai/v1/status
```

**Conceptual Note:** API keys are scoped to an **App**. When you create an API key, it's associated with a specific App in your Organization. See [Core Concepts](/docs/core-concepts) for more about Apps and the platform hierarchy.

### JWT Authentication

Include your JWT token in the Authorization header:

```bash
curl -H "Authorization: Bearer <jwt-token>" \
     https://api.whizur.ai/v1/status
```

## Rate Limiting

API requests are rate limited per project:

- **Headers**: `X-RateLimit-Limit`, `X-RateLimit-Remaining`, `X-RateLimit-Reset`
- **Algorithm**: Token bucket with Redis backend
- **Limits**: Configurable per project (requests per minute/hour/day)

**Conceptual Note:** Rate limits are applied at the App level. Each App has its own rate limit quota, allowing you to isolate usage between different applications or services.

## Response Format

All API responses follow a consistent format:

### Success Response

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

### Error Response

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
  },
  "meta": {
    "request_id": "req_1234567890",
    "timestamp": "2024-10-24T12:00:00Z",
    "version": "0.2.0"
  }
}
```

## API Endpoints

> **All endpoint documentation has been moved to the [Interactive API Documentation](/api-docs).**  
> The interactive documentation includes:
> - Complete endpoint definitions with request/response schemas
> - Try-it-out functionality to test endpoints
> - Auto-generated from code (always up-to-date)
> - Environment selection (dev, staging, production)
> 
> For endpoint details, request/response schemas, and examples, visit the [Interactive API Documentation](/api-docs).

## Error Codes

> **For complete error code documentation with response schemas, see the [Interactive API Documentation](/api-docs).**

Common error codes returned by the API:

| Code                   | HTTP Status | Description                       |
| ---------------------- | ----------- | --------------------------------- |
| `VALIDATION_ERROR`     | 400         | Invalid request parameters        |
| `AUTHENTICATION_ERROR` | 401         | Invalid or missing authentication |
| `AUTHORIZATION_ERROR`  | 403         | Insufficient permissions          |
| `NOT_FOUND`            | 404         | Resource not found                |
| `RATE_LIMIT_EXCEEDED`  | 429         | Rate limit exceeded               |
| `INTERNAL_ERROR`       | 500         | Internal server error             |
| `SERVICE_UNAVAILABLE`  | 503         | Service temporarily unavailable   |

**Conceptual Note:** Error responses follow the standard response format shown above. All errors include a `request_id` in the `meta` field for tracking and debugging.

## SDKs

We provide official SDKs for easy integration:

- [TypeScript/JavaScript SDK](../sdk/typescript.md)
- [Python SDK](../sdk/python.md)
- [CLI Tool](../sdk/cli.md)

## OpenAPI Specification

The complete API specification is available in OpenAPI 3.0 format:

- [OpenAPI YAML](openapi.yaml) - Machine-readable API specification
- [Interactive API Documentation](/api-docs) - Interactive documentation with request testing

## Examples

> **For complete examples with request/response schemas, see the [Interactive API Documentation](/api-docs).**  
> The interactive documentation includes try-it-out functionality to test endpoints directly.

Basic authentication example:

```bash
# Include API key in header
curl -H "X-API-Key: YOUR_API_KEY" \
     https://api.whizur.ai/v1/health
```

For detailed endpoint examples and request/response schemas, visit the [Interactive API Documentation](/api-docs).

## Support

- 📧 **Email**: [support@whizur.ai](mailto:support@whizur.ai)
- 💬 **Discord**: [Join our community](https://discord.gg/whizur)
- 🐛 **Issues**: [GitHub Issues](https://github.com/whizur/whizur/issues)
- 📚 **Documentation**: [Full Documentation](../README.md)
