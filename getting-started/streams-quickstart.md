# Whizurai Streams - Quickstart Guide

Get started with Whizurai Streams in 5 minutes.

---

## Overview

Whizurai Streams is an AI-native video platform that provides:
- ✅ Upload → Transcode → AI Analysis → CDN Delivery
- ✅ TikTok/Instagram-style aesthetic scoring
- ✅ Scene detection and smart highlights
- ✅ Virality prediction markers
- ✅ Multi-resolution HLS streaming

---

## Prerequisites

- Whizurai account (signup at https://whizur.qa.whizurai.com)
- API key (get from Dashboard → Settings → API Keys)
- Video file (MP4, MOV, AVI, or WebM, max 5GB)

---

## Step 1: Install SDK

### JavaScript/TypeScript

```bash
npm install @whizurai/sdk
```

### Python

```bash
pip install whizurai
```

---

## Step 2: Upload Your First Video

### JavaScript

```javascript
import { WhizuraiClient } from '@whizurai/sdk';

const client = new WhizuraiClient({
  apiKey: 'whizur_sk_your-api-key',
  tenantId: 'your-tenant-id',
  projectId: 'your-project-id',
});

// Upload video
const videoId = await client.streams.uploadFile('./my-video.mp4', {
  title: 'My First Video',
  tags: ['demo'],
  onProgress: (progress) => console.log(`${progress}%`),
});

console.log('✅ Uploaded:', videoId);
```

### Python

```python
from whizurai import WhizuraiClient

client = WhizuraiClient(
    api_key="whizur_sk_your-api-key",
    tenant_id="your-tenant-id",
    project_id="your-project-id",
)

# Upload video
video_id = client.streams.upload_file(
    "my-video.mp4",
    title="My First Video",
    tags=["demo"],
    on_progress=lambda p: print(f"{p}%"),
)

print(f"✅ Uploaded: {video_id}")
```

### cURL

```bash
# 1. Get presigned upload URL
curl -X POST https://api.whizurai.com/v1/streams/upload-url \
  -H "Authorization: Bearer whizur_sk_your-api-key" \
  -H "X-Tenant-ID: your-tenant-id" \
  -H "X-Project-ID: your-project-id" \
  -H "Content-Type: application/json" \
  -d '{
    "filename": "my-video.mp4",
    "fileSize": 104857600,
    "contentType": "video/mp4",
    "metadata": {
      "title": "My First Video"
    }
  }'

# Response:
# {
#   "videoId": "vid_abc123xyz",
#   "uploadUrl": "https://s3.amazonaws.com/...",
#   "expiresAt": "2025-12-04T19:00:00Z"
# }

# 2. Upload video to presigned URL
curl -X PUT "{uploadUrl}" \
  -H "Content-Type: video/mp4" \
  --data-binary "@my-video.mp4"
```

---

## Step 3: Wait for Processing

Videos are processed in ~5 minutes (for 10-minute video).

### JavaScript

```javascript
// Wait for video to be ready
const video = await client.streams.waitForReady(videoId, {
  timeout: 300000, // 5 minutes
  onStatusChange: (status) => console.log('Status:', status),
});

console.log('✅ Video ready!');
```

### Python

```python
# Wait for video to be ready
video = client.streams.wait_for_ready(
    video_id,
    timeout=300,
    on_status_change=lambda s: print(f"Status: {s}"),
)

print("✅ Video ready!")
```

### Check Status (API)

```bash
curl https://api.whizurai.com/v1/streams/{videoId} \
  -H "Authorization: Bearer whizur_sk_your-api-key" \
  -H "X-Tenant-ID: your-tenant-id"

# Response:
# {
#   "id": "vid_abc123xyz",
#   "status": "READY",  # UPLOADING → TRANSCODING → ENRICHING → ANALYZING → READY
#   "duration": 600.5,
#   "variants": [...]
# }
```

---

## Step 4: Get AI Insights

### JavaScript

```javascript
const insights = await client.streams.getInsights(videoId);

console.log('Aesthetic Score:', insights.aestheticScore); // 0.87
console.log('Scenes:', insights.scenes.length); // 12
console.log('Highlights:', insights.highlights); // Top 5 moments
console.log('Predicted Engagement:', insights.viralityMarkers.predictedEngagement); // 0.78
```

### Python

```python
insights = client.streams.get_insights(video_id)

print(f"Aesthetic Score: {insights.aesthetic_score}")  # 0.87
print(f"Scenes: {len(insights.scenes)}")  # 12
print(f"Highlights: {len(insights.highlights)}")  # 5
print(f"Engagement: {insights.virality_markers['predicted_engagement']}")  # 0.78
```

### API

```bash
curl https://api.whizurai.com/v1/streams/{videoId}/insights \
  -H "Authorization: Bearer whizur_sk_your-api-key" \
  -H "X-Tenant-ID: your-tenant-id"
```

---

## Step 5: Publish to CDN

### JavaScript

```javascript
const result = await client.streams.publish(videoId);
console.log('CDN URL:', result.cdnUrl);
// https://streams.whizurai.com/tenant-123/vid_abc/master.m3u8
```

### Python

```python
result = client.streams.publish(video_id)
print(f"CDN URL: {result['cdnUrl']}")
```

### API

```bash
curl -X POST https://api.whizurai.com/v1/streams/{videoId}/publish \
  -H "Authorization: Bearer whizur_sk_your-api-key" \
  -H "X-Tenant-ID: your-tenant-id"
```

---

## Step 6: Embed in Your App

### HTML (iframe)

```html
<iframe
  src="https://streams.whizurai.com/embed/vid_abc123xyz"
  width="640"
  height="360"
  frameborder="0"
  allow="autoplay; fullscreen"
  allowfullscreen>
</iframe>
```

### React

```tsx
import { VideoPlayer } from '@whizurai/sdk/react';

function MyComponent() {
  return (
    <VideoPlayer
      videoId="vid_abc123xyz"
      width="100%"
      height="auto"
      controls={true}
    />
  );
}
```

### HLS.js (Custom Player)

```javascript
import Hls from 'hls.js';

const video = document.getElementById('video');
const hls = new Hls();
hls.loadSource('https://streams.whizurai.com/tenant-123/vid_abc/master.m3u8');
hls.attachMedia(video);
```

---

## Common Use Cases

### Batch Upload

```python
import glob

for video_path in glob.glob("videos/*.mp4"):
    video_id = client.streams.upload_file(video_path, title=video_path)
    print(f"Uploaded: {video_id}")
```

### Auto-Publish After Upload

```javascript
const videoId = await client.streams.uploadFile(file);
const video = await client.streams.waitForReady(videoId);
await client.streams.publish(videoId);
console.log('Published:', video.cdnUrl);
```

### Get All Highlights

```javascript
const insights = await client.streams.getInsights(videoId);

for (const highlight of insights.highlights) {
  console.log(`Highlight at ${highlight.startTime}s - Score: ${highlight.score}`);
  // Generate clip from highlight (future feature)
}
```

---

## Next Steps

- [API Reference](../api/streams-api.md)
- [SDK Documentation](../sdk/streams-examples.md)
- [Dashboard UI Guide](../dashboard/streams-ui-guide.md)
- [Architecture Overview](../prd/streams/01-system-architecture.md)

---

## Support

- **Documentation**: https://docs.whizurai.com/streams
- **API Reference**: https://api.whizurai.com/docs
- **Discord**: https://discord.gg/whizurai
- **Email**: support@whizurai.com

---

**You're all set!** 🎉 Start uploading videos and get AI-powered insights in minutes.

