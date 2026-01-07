# Python SDK

The official Python SDK for the Whizurai AI Platform provides a simple, type-safe interface for developers to interact with all platform services using Python.

## Features

- 🚀 **Type-Safe**: Full type hints with comprehensive type definitions
- 🔄 **Async Support**: Native async/await support for high-performance applications
- ✅ **Validation**: Built-in request validation with Pydantic models
- 🛡️ **Error Handling**: Custom exception types with detailed error information
- 🔧 **Configurable**: Flexible configuration options for different environments
- 📦 **Easy Installation**: Simple pip installation with minimal dependencies

## Installation

```bash
# Install via pip
pip install whizurai-sdk

# Install with development dependencies
pip install whizurai-sdk[dev]

# Install from source
git clone https://github.com/whizurai/ai-labs.git
cd ai-labs/sdk/python
pip install -e .
```

## Quick Start

```python
import asyncio
from whizurai import WhizuraiClient, GenerateRequest

async def main():
    # Create a client instance
    client = WhizuraiClient(
        api_key="sk_test_your_api_key_here",
        base_url="https://api.whizurai.com",
    )

    # Generate content
    request = GenerateRequest(
        prompt="Write a haiku about AI",
        max_tokens=50
    )
    
    response = await client.generate(request)
    print(response.content)

# Run the async function
asyncio.run(main())
```

## Configuration

### Basic Configuration

```python
from whizurai import WhizuraiClient, ClientConfig

config = ClientConfig(
    api_key="sk_test_your_api_key_here",  # Required
    base_url="https://api.whizurai.com",  # Optional, defaults to localhost
    timeout=30.0,  # Optional, 30 seconds
    retries=3,  # Optional, 3 retries
    retry_delay=1.0,  # Optional, 1 second initial delay
)

client = WhizuraiClient(config)
```

### Advanced Configuration

```python
from whizurai import WhizuraiClient, ClientConfig
import logging

config = ClientConfig(
    api_key=os.getenv("CHEDDARWHIZZY_API_KEY"),
    base_url=os.getenv("CHEDDARWHIZZY_BASE_URL", "https://api.whizurai.com"),
    timeout=60.0,  # 60 seconds
    retries=5,  # 5 retries
    retry_delay=2.0,  # 2 second initial delay
    max_retry_delay=10.0,  # 10 second max delay
    retry_multiplier=2.0,  # Exponential backoff multiplier
    retry_condition=lambda error: error.status_code >= 500 or error.code == "NETWORK_ERROR",
    headers={
        # Custom headers
        "User-Agent": "MyApp/1.0.0",
        "X-Custom-Header": "value",
    },
    logger=logging.getLogger("whizurai"),
)

client = WhizuraiClient(config)
```

### Environment Variables

```bash
# .env
CHEDDARWHIZZY_API_KEY=sk_test_your_api_key_here
CHEDDARWHIZZY_BASE_URL=https://api.whizurai.com
CHEDDARWHIZZY_TIMEOUT=30.0
CHEDDARWHIZZY_RETRIES=3
```

```python
import os
from dotenv import load_dotenv
from whizurai import WhizuraiClient

load_dotenv()

client = WhizuraiClient(
    api_key=os.getenv("CHEDDARWHIZZY_API_KEY"),
    base_url=os.getenv("CHEDDARWHIZZY_BASE_URL"),
    timeout=float(os.getenv("CHEDDARWHIZZY_TIMEOUT", "30.0")),
    retries=int(os.getenv("CHEDDARWHIZZY_RETRIES", "3")),
)
```

## API Reference

### AI Generation

#### Generate Content

```python
from whizurai import WhizuraiClient, GenerateRequest, GenerateResponse

async def generate_content():
    client = WhizuraiClient(api_key="your-api-key")
    
    request = GenerateRequest(
        prompt="Write a story about a robot",
        model="gpt-3.5-turbo",  # Optional
        max_tokens=1000,  # Optional, 1-4000
        temperature=0.7,  # Optional, 0-2
        top_p=0.9,  # Optional, nucleus sampling
        frequency_penalty=0.1,  # Optional, frequency penalty
        presence_penalty=0.1,  # Optional, presence penalty
        stop=["END"],  # Optional, stop sequences
        stream=False,  # Optional, streaming response
    )
    
    response: GenerateResponse = await client.generate(request)
    
    print(response.content)  # Generated content
    print(response.model)  # Model used
    print(response.usage)  # Token usage
    print(response.finish_reason)  # Finish reason

asyncio.run(generate_content())
```

#### Stream Generation

```python
async def stream_generation():
    client = WhizuraiClient(api_key="your-api-key")
    
    request = GenerateRequest(
        prompt="Write a long story about space exploration",
        max_tokens=2000,
        stream=True,
    )
    
    async for chunk in client.generate_stream(request):
        if chunk.type == "content":
            print(chunk.content, end="", flush=True)
        elif chunk.type == "done":
            print("\n\nGeneration complete!")
            print("Usage:", chunk.usage)

asyncio.run(stream_generation())
```

### Content Enrichment

#### Enrich Text

```python
from whizurai import WhizuraiClient, EnrichRequest, EnrichResponse

async def enrich_text():
    client = WhizuraiClient(api_key="your-api-key")
    
    request = EnrichRequest(
        content="This is a great product!",
        type="text",
        options={
            "include_summary": True,
            "include_tags": True,
            "include_sentiment": True,
            "include_entities": False,
        },
    )
    
    response: EnrichResponse = await client.enrich(request)
    
    print(response.summary)  # 'Positive product review'
    print(response.tags)  # ['product', 'positive', 'review']
    print(response.sentiment)  # {'label': 'positive', 'score': 0.95}
    print(response.confidence)  # 0.92

asyncio.run(enrich_text())
```

#### Enrich Image

```python
async def enrich_image():
    client = WhizuraiClient(api_key="your-api-key")
    
    request = EnrichRequest(
        content="https://example.com/image.jpg",
        type="image",
        options={
            "include_caption": True,
            "include_tags": True,
            "include_objects": True,
        },
    )
    
    response: EnrichResponse = await client.enrich(request)
    
    print(response.caption)  # 'A beautiful sunset over mountains'
    print(response.tags)  # ['nature', 'sunset', 'mountains']
    print(response.objects)  # ['sky', 'mountain', 'sun']

asyncio.run(enrich_image())
```

### Semantic Search

#### Search Content

```python
from whizurai import WhizuraiClient, SearchRequest, SearchResponse

async def search_content():
    client = WhizuraiClient(api_key="your-api-key")
    
    request = SearchRequest(
        query="machine learning algorithms",
        limit=10,  # Optional, 1-100
        offset=0,  # Optional, pagination
        filters={
            # Optional, search filters
            "type": "article",
            "category": "technology",
        },
        min_score=0.8,  # Optional, minimum similarity score
        include_metadata=True,  # Optional, include metadata
    )
    
    response: SearchResponse = await client.search(request)
    
    print(f"Total: {response.total}")  # Total number of results
    for result in response.results:
        print(f"- {result.content} (score: {result.score})")
        print(f"  Metadata: {result.metadata}")

asyncio.run(search_content())
```

#### Advanced Search

```python
async def advanced_search():
    client = WhizuraiClient(api_key="your-api-key")
    
    request = SearchRequest(
        query="artificial intelligence",
        limit=20,
        filters={
            "date_range": {
                "from": "2024-01-01",
                "to": "2024-12-31",
            },
            "language": "en",
            "category": ["technology", "science"],
        },
        sort_by="relevance",  # 'relevance', 'date', 'score'
        sort_order="desc",  # 'asc', 'desc'
    )
    
    response: SearchResponse = await client.search(request)
    
    for result in response.results:
        print(f"{result.content} (score: {result.score})")

asyncio.run(advanced_search())
```

### Recommendations

#### Get Recommendations

```python
from whizurai import WhizuraiClient, RecommendRequest, RecommendResponse

async def get_recommendations():
    client = WhizuraiClient(api_key="your-api-key")
    
    request = RecommendRequest(
        user_id="user123",
        item_id="item456",  # Optional, reference item
        limit=10,  # Optional, 1-50
        include_reasons=True,  # Optional, include recommendation reasons
        filters={
            # Optional, recommendation filters
            "category": "books",
            "price_range": {"min": 10, "max": 50},
        },
        algorithm="collaborative",  # Optional, 'collaborative', 'content-based', 'hybrid'
    )
    
    response: RecommendResponse = await client.recommend(request)
    
    print(f"User: {response.user_id}")
    for rec in response.recommendations:
        print(f"- {rec.id} (score: {rec.score})")
        print(f"  Reason: {rec.reason}")

asyncio.run(get_recommendations())
```

#### Batch Recommendations

```python
async def batch_recommendations():
    client = WhizuraiClient(api_key="your-api-key")
    
    user_ids = ["user1", "user2", "user3"]
    requests = [
        RecommendRequest(user_id=user_id, limit=5)
        for user_id in user_ids
    ]
    
    responses = await asyncio.gather(
        *[client.recommend(request) for request in requests]
    )
    
    for response, user_id in zip(responses, user_ids):
        print(f"Recommendations for {user_id}: {response.recommendations}")

asyncio.run(batch_recommendations())
```

### Content Moderation

#### Moderate Content

```python
from whizurai import WhizuraiClient, ModerateRequest, ModerateResponse

async def moderate_content():
    client = WhizuraiClient(api_key="your-api-key")
    
    request = ModerateRequest(
        content="User-generated content to check",
        type="text",
        strict_mode=False,  # Optional, use strict moderation
        include_explanation=True,  # Optional, include explanation
        include_categories=True,  # Optional, include category breakdown
    )
    
    response: ModerateResponse = await client.moderate(request)
    
    print(f"Safe: {response.safe}")  # True/False
    print(f"Confidence: {response.confidence}")  # 0.95
    print(f"Categories: {response.categories}")  # ['safe', 'appropriate']
    print(f"Explanation: {response.explanation}")

asyncio.run(moderate_content())
```

#### Batch Moderation

```python
async def batch_moderation():
    client = WhizuraiClient(api_key="your-api-key")
    
    contents = [
        "This is a great product!",
        "I hate this so much",
        "Please help me with this issue",
    ]
    
    requests = [
        ModerateRequest(content=content, type="text")
        for content in contents
    ]
    
    responses = await asyncio.gather(
        *[client.moderate(request) for request in requests]
    )
    
    for response, content in zip(responses, contents):
        print(f"Content: {content}")
        print(f"Safe: {response.safe}, Confidence: {response.confidence}")

asyncio.run(batch_moderation())
```

### File Management

#### Upload File

```python
from whizurai import WhizuraiClient, UploadRequest, FileResponse
from pathlib import Path

async def upload_file():
    client = WhizuraiClient(api_key="your-api-key")
    
    # Upload from file path
    file_path = Path("document.pdf")
    with open(file_path, "rb") as f:
        file_data = f.read()
    
    request = UploadRequest(
        file=file_data,
        filename=file_path.name,
        content_type="application/pdf",
        category="documents",  # Optional
        metadata={
            # Optional
            "name": file_path.name,
            "description": "Important document",
        },
        generate_variants=True,  # Optional, generate image variants
        compress=True,  # Optional, compress file
    )
    
    response: FileResponse = await client.upload_file(request)
    
    print(f"File ID: {response.id}")
    print(f"URL: {response.url}")
    print(f"Size: {response.size}")
    print(f"Type: {response.type}")

asyncio.run(upload_file())
```

#### Get File Information

```python
async def get_file_info():
    client = WhizuraiClient(api_key="your-api-key")
    
    file_id = "file_1234567890"
    file_info = await client.get_file(file_id)
    
    print(f"ID: {file_info.id}")
    print(f"URL: {file_info.url}")
    print(f"Size: {file_info.size}")
    print(f"Type: {file_info.type}")
    print(f"Created: {file_info.created_at}")
    print(f"Metadata: {file_info.metadata}")

asyncio.run(get_file_info())
```

#### Process File

```python
async def process_file():
    client = WhizuraiClient(api_key="your-api-key")
    
    file_id = "file_1234567890"
    result = await client.process_file(
        file_id,
        action="generate_thumbnails",
        options={
            "sizes": ["small", "medium", "large"],
            "quality": 80,
        }
    )
    
    print(f"Status: {result.status}")  # 'processing', 'completed', 'failed'
    print(f"Result: {result.result}")

asyncio.run(process_file())
```

### Job Management

#### Check Job Status

```python
async def check_job_status():
    client = WhizuraiClient(api_key="your-api-key")
    
    job_id = "job_1234567890"
    job = await client.get_job(job_id)
    
    print(f"Status: {job.status}")  # 'pending', 'processing', 'completed', 'failed'
    print(f"Progress: {job.progress}")  # 0-100
    
    if job.status == "completed":
        print(f"Result: {job.result}")
    elif job.status == "failed":
        print(f"Error: {job.error}")

asyncio.run(check_job_status())
```

#### Wait for Job Completion

```python
async def wait_for_job():
    client = WhizuraiClient(api_key="your-api-key")
    
    job_id = "job_1234567890"
    job = await client.wait_for_job(
        job_id,
        timeout=300.0,  # 5 minutes
        poll_interval=1.0,  # 1 second
    )
    
    print(f"Job completed: {job.result}")

asyncio.run(wait_for_job())
```

### Commerce

#### Create Checkout Session

```python
from whizurai import WhizuraiClient, CheckoutRequest, CheckoutResponse

async def create_checkout():
    client = WhizuraiClient(api_key="your-api-key")
    
    request = CheckoutRequest(
        items=[
            {
                "id": "item1",
                "quantity": 1,
                "price": 2999,  # Price in cents
            },
            {
                "id": "item2",
                "quantity": 2,
                "price": 1500,
            },
        ],
        currency="usd",  # Optional, defaults to 'usd'
        customer_id="customer123",  # Optional
        success_url="https://example.com/success",  # Optional
        cancel_url="https://example.com/cancel",  # Optional
        metadata={
            # Optional
            "order_id": "order_12345",
        },
    )
    
    response: CheckoutResponse = await client.create_checkout(request)
    
    print(f"Order ID: {response.order_id}")
    print(f"Status: {response.status}")
    print(f"Total: {response.total}")
    print(f"Payment URL: {response.payment_url}")

asyncio.run(create_checkout())
```

#### Get Usage Statistics

```python
async def get_usage():
    client = WhizuraiClient(api_key="your-api-key")
    
    usage = await client.get_usage("month")  # 'day', 'week', 'month', 'year'
    
    print(f"Period: {usage.period}")
    print(f"Total Requests: {usage.total_requests}")
    print(f"Total Tokens: {usage.total_tokens}")
    print(f"Total Cost: {usage.total_cost}")
    print(f"Breakdown: {usage.breakdown}")

asyncio.run(get_usage())
```

### Model Management

#### Get Available Models

```python
async def get_models():
    client = WhizuraiClient(api_key="your-api-key")
    
    models = await client.get_models()
    
    for model in models:
        print(f"ID: {model.id}")
        print(f"Name: {model.name}")
        print(f"Provider: {model.provider}")
        print(f"Type: {model.type}")
        print(f"Capabilities: {model.capabilities}")
        print(f"Cost per Token: {model.cost_per_token}")
        print(f"Available: {model.available}")
        print()

asyncio.run(get_models())
```

#### Get Model Recommendation

```python
from whizurai import WhizuraiClient, RouteRequest, RouteResponse

async def get_model_recommendation():
    client = WhizuraiClient(api_key="your-api-key")
    
    request = RouteRequest(
        prompt="Generate creative content",
        type="generation",
        preferences={
            # Optional
            "provider": "openai",
        },
        cost_limit=0.01,  # Optional, cost limit
        quality_requirement="high",  # Optional, 'low', 'medium', 'high'
    )
    
    response: RouteResponse = await client.route_model(request)
    
    print(f"Model: {response.model}")
    print(f"Provider: {response.provider}")
    print(f"Reason: {response.reason}")
    print(f"Estimated Cost: {response.estimated_cost}")

asyncio.run(get_model_recommendation())
```

### Health and Status

#### Health Check

```python
async def health_check():
    client = WhizuraiClient(api_key="your-api-key")
    
    health = await client.health_check()
    
    print(f"Status: {health.status}")  # 'healthy' | 'unhealthy'
    print(f"Uptime: {health.uptime}")  # Uptime in seconds
    print(f"Version: {health.version}")  # API version
    print(f"Services: {health.services}")  # Service health status

asyncio.run(health_check())
```

#### API Status

```python
async def api_status():
    client = WhizuraiClient(api_key="your-api-key")
    
    status = await client.get_status()
    
    print(f"Status: {status.status}")  # 'operational' | 'degraded' | 'maintenance'
    print(f"Features: {status.features}")  # Available features
    print(f"Limits: {status.limits}")  # Rate limits

asyncio.run(api_status())
```

#### Ping

```python
async def ping():
    client = WhizuraiClient(api_key="your-api-key")
    
    is_online = await client.ping()
    print(f"Platform is online: {is_online}")

asyncio.run(ping())
```

## Error Handling

### Error Types

```python
from whizurai import (
    WhizuraiError,
    AuthenticationError,
    RateLimitError,
    ValidationError,
    APIError,
    NetworkError,
    TimeoutError,
)

async def handle_errors():
    client = WhizuraiClient(api_key="your-api-key")
    
    try:
        response = await client.generate(GenerateRequest(prompt="test"))
    except AuthenticationError as e:
        print(f"Authentication failed: {e.message}")
    except RateLimitError as e:
        print(f"Rate limit exceeded: {e.message}")
        print(f"Retry after: {e.retry_after}")
    except ValidationError as e:
        print(f"Validation error: {e.message}")
        print(f"Details: {e.details}")
    except APIError as e:
        print(f"API error: {e.status_code} {e.message}")
        print(f"Response: {e.response}")
    except NetworkError as e:
        print(f"Network error: {e.message}")
    except TimeoutError as e:
        print(f"Request timeout: {e.message}")
    except WhizuraiError as e:
        print(f"SDK error: {e.message}")

asyncio.run(handle_errors())
```

### Retry Logic

The SDK automatically retries failed requests with exponential backoff:

```python
client = WhizuraiClient(
    api_key="your-api-key",
    retries=3,  # Number of retries
    retry_delay=1.0,  # Initial delay in seconds
    max_retry_delay=10.0,  # Maximum delay in seconds
    retry_multiplier=2.0,  # Exponential backoff multiplier
    retry_condition=lambda error: error.status_code >= 500 or error.code == "NETWORK_ERROR",
)
```

### Custom Error Handling

```python
async def custom_error_handling():
    client = WhizuraiClient(
        api_key="your-api-key",
        on_error=lambda error, request, attempt: print(f"Attempt {attempt} failed: {error.message}")
    )
    
    try:
        response = await client.generate(GenerateRequest(prompt="test"))
    except RateLimitError as e:
        print("Rate limited, backing off...")
        await asyncio.sleep(e.retry_after)

asyncio.run(custom_error_handling())
```

## Synchronous Usage

For applications that don't need async/await, you can use the synchronous client:

```python
from whizurai import WhizuraiClientSync, GenerateRequest

# Synchronous client
client = WhizuraiClientSync(api_key="your-api-key")

# Synchronous API calls
request = GenerateRequest(prompt="Write a haiku about AI", max_tokens=50)
response = client.generate(request)

print(response.content)
```

## Type Hints

### Type Definitions

The SDK provides comprehensive type definitions:

```python
from whizurai import (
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
)
```

### Generic Types

```python
from typing import TypeVar, Generic

T = TypeVar('T')

class CustomResponse(Generic[T]):
    def __init__(self, data: T, custom_field: str):
        self.data = data
        self.custom_field = custom_field

# Type-safe API calls
async def custom_generate():
    client = WhizuraiClient(api_key="your-api-key")
    
    request = GenerateRequest(prompt="test")
    response = await client.generate(request)
    
    # response is properly typed as GenerateResponse
    return response.content
```

## Examples

### Complete Example

```python
import asyncio
from whizurai import WhizuraiClient, GenerateRequest, EnrichRequest, SearchRequest

async def main():
    client = WhizuraiClient(
        api_key="sk_test_your_api_key_here",
        base_url="https://api.whizurai.com",
    )

    try:
        # 1. Generate content
        generated = await client.generate(GenerateRequest(
            prompt="Write a product description for wireless headphones",
            max_tokens=150,
            temperature=0.8,
        ))

        print("Generated:", generated.content)

        # 2. Enrich the generated content
        enriched = await client.enrich(EnrichRequest(
            content=generated.content,
            type="text",
            options={
                "include_summary": True,
                "include_tags": True,
                "include_sentiment": True,
            },
        ))

        print("Summary:", enriched.summary)
        print("Tags:", enriched.tags)
        print("Sentiment:", enriched.sentiment)

        # 3. Search for similar content
        search_results = await client.search(SearchRequest(
            query="wireless headphone features",
            limit=5,
        ))

        print(f"Found {search_results.total} results")
        for result in search_results.results:
            print(f"- {result.content} (score: {result.score})")

    except Exception as error:
        print(f"Error: {error}")

if __name__ == "__main__":
    asyncio.run(main())
```

### Error Handling Example

```python
import asyncio
from whizurai import WhizuraiClient, GenerateRequest, WhizuraiError

async def robust_example():
    client = WhizuraiClient(
        api_key="sk_test_your_api_key_here",
        retries=3,
        retry_delay=1.0,
    )

    try:
        response = await client.generate(GenerateRequest(
            prompt="Write a story about AI",
            max_tokens=500,
        ))

        print("Success:", response.content)
    except WhizuraiError as e:
        print("SDK Error:", {
            "message": e.message,
            "code": e.code,
            "status_code": e.status_code,
            "response": e.response,
        })
    except Exception as e:
        print("Unexpected error:", e)

if __name__ == "__main__":
    asyncio.run(robust_example())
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