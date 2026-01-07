# Installation Guide

This guide covers detailed installation instructions for the Whizurai AI Platform, including local development setup, production deployment, and all dependencies.

## Table of Contents

- [Prerequisites](#prerequisites)
- [Local Development Setup](#local-development-setup)
- [Production Installation](#production-installation)
- [Docker Installation](#docker-installation)
- [Kubernetes Installation](#kubernetes-installation)
- [SDK Installation](#sdk-installation)
- [Verification](#verification)
- [Troubleshooting](#troubleshooting)

## Prerequisites

### System Requirements

**Minimum Requirements:**

- **CPU**: 2 cores
- **RAM**: 4GB
- **Storage**: 20GB free space
- **OS**: Linux, macOS, or Windows

**Recommended Requirements:**

- **CPU**: 4+ cores
- **RAM**: 8GB+
- **Storage**: 50GB+ free space
- **OS**: Ubuntu 20.04+, macOS 12+, or Windows 10+

### Required Software

1. **Node.js** (18.0.0+)

   ```bash
   # Check version
   node --version

   # Install via Node Version Manager (recommended)
   curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.0/install.sh | bash
   nvm install 18
   nvm use 18
   ```

2. **pnpm** (8.0.0+)

   ```bash
   # Install pnpm
   npm install -g pnpm

   # Verify installation
   pnpm --version
   ```

3. **Docker** (20.10+)

   ```bash
   # Install Docker Desktop
   # Visit: https://www.docker.com/products/docker-desktop

   # Or install via package manager (Ubuntu)
   curl -fsSL https://get.docker.com -o get-docker.sh
   sudo sh get-docker.sh

   # Verify installation
   docker --version
   docker-compose --version
   ```

4. **Git** (2.30+)

   ```bash
   # Install Git
   # Visit: https://git-scm.com/downloads

   # Verify installation
   git --version
   ```

### Optional Software

- **Python** (3.8+) - For Python SDK development
- **Go** (1.19+) - For Go services
- **Rust** (1.70+) - For performance-critical components
- **kubectl** (1.25+) - For Kubernetes deployment
- **Helm** (3.10+) - For Kubernetes package management

## Local Development Setup

### 1. Clone the Repository

```bash
# Clone the repository
git clone https://github.com/whizurai/ai-labs.git
cd ai-labs

# Checkout the latest stable version
git checkout v0.2.0
```

### 2. Install Dependencies

```bash
# Install all dependencies
pnpm install

# Verify installation
pnpm list
```

### 3. Environment Configuration

```bash
# Copy environment template
cp .env.example .env

# Edit environment variables
nano .env
```

**Required Environment Variables:**

```bash
# Database
DATABASE_URL=postgresql://postgres:postgres@localhost:5432/whizurai_dev

# Redis
REDIS_URL=redis://localhost:6379

# Qdrant
QDRANT_URL=http://localhost:6333

# API Configuration
API_PORT=3000
NODE_ENV=development

# JWT Secret (generate a secure secret!)
JWT_SECRET=your-super-secret-jwt-key-change-this-in-production

# API Keys (get from dashboard)
OPENAI_API_KEY=sk-your-openai-key
ANTHROPIC_API_KEY=sk-your-anthropic-key
```

### 4. Start Local Services

```bash
# Start all services with Docker Compose
docker-compose up -d

# Check service status
docker-compose ps

# View logs
docker-compose logs -f
```

**Services Started:**

- **PostgreSQL** (port 5432) - Main database
- **Redis** (port 6379) - Caching and job queues
- **Qdrant** (port 6333) - Vector search

### 5. Run Database Migrations

```bash
# Run migrations
pnpm run migrate

# Verify database setup
pnpm run db:status
```

### 6. Start Development Servers

```bash
# Start all services in development mode
pnpm dev

# Or start individual services
pnpm --filter api-gateway dev
pnpm --filter model-router dev
pnpm --filter vector-search dev
```

### 7. Verify Installation

```bash
# Run health checks
curl http://api.whizurai.com/health

# Run tests
pnpm test

# Run linting
pnpm lint

# Run type checking
pnpm typecheck
```

## Production Installation

### 1. Server Preparation

```bash
# Update system packages
sudo apt update && sudo apt upgrade -y

# Install required packages
sudo apt install -y curl wget git build-essential

# Install Node.js
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt-get install -y nodejs

# Install pnpm
npm install -g pnpm

# Install Docker
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh
sudo usermod -aG docker $USER
```

### 2. Application Setup

```bash
# Clone repository
git clone https://github.com/whizurai/ai-labs.git
cd ai-labs

# Install dependencies
pnpm install --frozen-lockfile

# Build application
pnpm build
```

### 3. Environment Configuration

```bash
# Create production environment file
cp .env.example .env.production

# Edit production configuration
nano .env.production
```

**Production Environment Variables:**

```bash
# Database
DATABASE_URL=postgresql://username:password@db-host:5432/whizurai_prod

# Redis
REDIS_URL=redis://redis-host:6379

# Qdrant
QDRANT_URL=http://qdrant-host:6333

# API Configuration
API_PORT=3000
NODE_ENV=production

# Security
JWT_SECRET=your-super-secure-jwt-secret-key
API_KEY_SECRET=your-api-key-secret

# External Services
OPENAI_API_KEY=sk-your-openai-key
ANTHROPIC_API_KEY=sk-your-anthropic-key
STRIPE_SECRET_KEY=sk_live_your-stripe-key

# Monitoring
SENTRY_DSN=https://your-sentry-dsn
```

### 4. Database Setup

```bash
# Install PostgreSQL
sudo apt install -y postgresql postgresql-contrib

# Create database and user
sudo -u postgres psql
CREATE DATABASE whizurai_prod;
CREATE USER whizurai WITH PASSWORD 'secure_password';
GRANT ALL PRIVILEGES ON DATABASE whizurai_prod TO whizurai;
\q

# Run migrations
NODE_ENV=production pnpm run migrate
```

### 5. Start Services

```bash
# Start with PM2 (process manager)
npm install -g pm2

# Start application
pm2 start ecosystem.config.js

# Save PM2 configuration
pm2 save
pm2 startup
```

## Docker Installation

### 1. Build Images

```bash
# Build all images
docker-compose build

# Or build specific service
docker-compose build api-gateway
```

### 2. Run with Docker Compose

```bash
# Start all services
docker-compose up -d

# Check status
docker-compose ps

# View logs
docker-compose logs -f
```

### 3. Production Docker Setup

```bash
# Use production compose file
docker-compose -f docker-compose.prod.yml up -d

# Scale services
docker-compose up -d --scale api-gateway=3
```

## Kubernetes Installation

### 1. Prerequisites

```bash
# Install kubectl
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl

# Install Helm
curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash
```

### 2. Deploy with Helm

```bash
# Add Helm repository
helm repo add whizurai https://charts.whizurai.com
helm repo update

# Install platform
helm install whizurai whizurai/whizurai \
  --namespace whizurai \
  --create-namespace \
  --set global.domain=api.yourdomain.com \
  --set global.tls.enabled=true
```

### 3. Verify Deployment

```bash
# Check pods
kubectl get pods -n whizurai

# Check services
kubectl get services -n whizurai

# Check ingress
kubectl get ingress -n whizurai
```

## SDK Installation

### TypeScript/JavaScript SDK

```bash
# Install via npm
npm install @whizurai/sdk

# Install via yarn
yarn add @whizurai/sdk

# Install via pnpm
pnpm add @whizurai/sdk
```

### Python SDK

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

### CLI Tool

```bash
# Install globally
npm install -g @whizurai/cli

# Or use with npx
npx @whizurai/cli --help
```

## Verification

### 1. Health Checks

```bash
# API Gateway health
curl http://api.whizurai.com/health

# Expected response
{
  "success": true,
  "data": {
    "status": "healthy",
    "uptime": 3600,
    "version": "0.2.0"
  }
}
```

### 2. API Test

```bash
# Test API endpoint
curl -X POST http://api.whizurai.com/v1/generate \
  -H "X-API-Key: sk_test_your_api_key" \
  -H "Content-Type: application/json" \
  -d '{"prompt": "Hello, world!", "max_tokens": 10}'
```

### 3. Service Verification

```bash
# Check all services
pnpm run health-check

# Run integration tests
pnpm run test:integration

# Check service dependencies
pnpm run check-dependencies
```

## Troubleshooting

### Common Issues

**Port Already in Use**

```bash
# Find process using port
lsof -i :3000

# Kill process
kill -9 <PID>

# Or use different port
API_PORT=3001 pnpm dev
```

**Database Connection Failed**

```bash
# Check PostgreSQL status
sudo systemctl status postgresql

# Check connection
psql -h localhost -U postgres -d whizurai_dev

# Reset database
pnpm run db:reset
```

**Redis Connection Failed**

```bash
# Check Redis status
redis-cli ping

# Check Redis logs
docker-compose logs redis

# Restart Redis
docker-compose restart redis
```

**Docker Issues**

```bash
# Clean up Docker
docker system prune -a

# Rebuild images
docker-compose build --no-cache

# Check Docker logs
docker-compose logs
```

### Performance Issues

**Slow API Responses**

- Check database query performance
- Verify Redis connection
- Monitor memory usage
- Check network latency

**High Memory Usage**

- Increase Node.js heap size: `NODE_OPTIONS="--max-old-space-size=4096"`
- Check for memory leaks
- Optimize database queries
- Use connection pooling

### Getting Help

- 📧 **Email**: [support@whizurai.com](mailto:support@whizurai.com)
- 💬 **Discord**: [Join our community](https://discord.gg/whizurai)
- 🐛 **Issues**: [GitHub Issues](https://github.com/whizurai/ai-labs/issues)
- 📚 **Documentation**: [Full Documentation](../README.md)

## Next Steps

After successful installation:

1. [Quick Start Guide](quick-start.md) - Make your first API call
2. [Configuration Guide](configuration.md) - Configure your environment
3. [API Reference](../api/README.md) - Explore the API
4. [SDK Documentation](../sdk/) - Use our SDKs
5. [Deployment Guide](../deployment/) - Deploy to production

Welcome to the Whizurai AI Platform! 🚀
