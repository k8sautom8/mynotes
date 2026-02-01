# Notes (myStory) - Deployment Guide

Self-hosted knowledge management platform with comprehensive health tracking and AI-powered insights.

## About Notes (myStory)

Notes (myStory) is a privacy-first, self-hosted knowledge management platform designed for tracking health patterns, managing notes, and gaining AI-powered insights into your data. Built with security and privacy as foundational principles, your data never leaves your infrastructure.

### Key Features

**📝 Note Management**
- Markdown-based note-taking with syntax highlighting
- Rich text editing with inline formatting toolbar
- Tags and hierarchical organization
- Full-text search across all notes
- Customizable templates
- Visibility control (public, protected, private)

**🏥 Comprehensive Health Tracking**
- **Symptoms**: Track symptoms with severity levels, mood, and body map visualization
- **Food**: Log meals with nutrition data, meal types, and photos
- **Hydration**: Track water and beverage intake
- **Exercise**: Record workouts with duration, intensity, calories, and metrics
- **Sleep**: Monitor sleep duration, quality, and patterns
- **Medications**: Track medications with scheduling, dosages, and meal-relative timing
- **Weather**: Log weather conditions and environmental factors
- **Screen Time**: Monitor device usage across different devices
- **Alcohol**: Track alcohol consumption

**🤖 AI-Powered Insights**
- **MCP Chat Interface**: Natural language queries to analyze your health data
  - "Show me all days when I had dizziness after eating dairy"
  - "What's my average sleep duration this month?"
  - "Which medications did I take when symptoms were most severe?"
- **AI Summary**: Automated analysis of health patterns and trends
- **LLM Integration**: Supports Ollama (self-hosted), OpenAI, Google Gemini, and DeepSeek
- **Priority-based Fallback**: Automatically switches between LLM providers for reliability

**🔒 Security & Privacy**
- Full database encryption at rest (SQLCipher)
- Field-level encryption for sensitive credentials (AES-256-GCM)
- Token security (MCP tokens stored only in memory)
- bcrypt password hashing
- JWT and Personal Access Token (PAT) authentication
- User-scoped data isolation

**🔌 Integrations**
- **Garmin Connect**: Sync exercise and sleep data
- **Google Fit**: Sync health metrics
- **MCP (Model Context Protocol)**: 65+ tools for querying and managing data
- **REST API + Connect RPC**: Dual protocol architecture for flexibility

**💾 Data Management**
- Multi-database support (SQLite, MySQL, PostgreSQL)
- Self-hosted architecture
- Complete data ownership
- Export capabilities

## Quick Start

- **Demo**: https://mystory.ajlab.uk
- **Docker Hub**: https://hub.docker.com/repository/docker/sybadm/notes.v3.0

## Docker Deployment

### Basic Docker Run

```bash
docker run -d \
  --name notes \
  -p 5230:5230 \
  -p 8082:8082 \
  -v notes-data:/var/opt/memos \
  -e MEMOS_MODE=prod \
  -e MEMOS_PORT=5230 \
  -e MEMOS_ADDR=0.0.0.0 \
  -e MCP_SERVER_PORT=8082 \
  sybadm/notes.v3.0:latest \
  --port 5230
```

### Docker Compose

Create a `docker-compose.yml` file:

```yaml
version: '3.8'

services:
  notes:
    image: sybadm/notes.v3.0:latest
    container_name: notes
    restart: unless-stopped
    ports:
      - "5230:5230"
      - "8082:8082"
    volumes:
      - notes-data:/var/opt/memos
    environment:
      - MEMOS_MODE=prod
      - MEMOS_PORT=5230
      - MEMOS_ADDR=0.0.0.0
      - MCP_SERVER_PORT=8082
      # Optional: Ollama configuration for AI features
      - OLLAMA_BASE_URL=http://ollama:11434
      - OLLAMA_MODEL=gpt-oss:120b
      # Optional: Encryption keys (recommended for production)
      - MEMOS_ENCRYPTION_KEY=${MEMOS_ENCRYPTION_KEY}
      - MEMOS_SQLITE_ENCRYPTION_KEY=${MEMOS_SQLITE_ENCRYPTION_KEY}
    command: ["--port", "5230"]

volumes:
  notes-data:
```

Start with:
```bash
docker-compose up -d
```

## Kubernetes Deployment

### Prerequisites

- Kubernetes cluster
- `kubectl` configured
- Namespace created (if not using default)

### Create Secrets

First, create a secret for encryption keys:

```bash
kubectl create namespace memos

kubectl create secret generic memos-secret \
  --namespace=memos \
  --from-literal=encryption-key='your-aes-256-encryption-key-here-min-32-chars' \
  --from-literal=sqlite-encryption-key='your-sqlite-encryption-key-here'
```

**Important**: 
- `encryption-key`: Minimum 32 characters, used for AES-256-GCM encryption of sensitive credentials
- `sqlite-encryption-key`: Used for SQLCipher database encryption (if building with `-tags sqlcipher`)

### Deployment YAML

Create `deployment.yaml`:

```yaml
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: memos-data
  namespace: memos
spec:
  accessModes: [ReadWriteOnce]
  resources:
    requests:
      storage: 5Gi
  storageClassName: longhorn  # Change to your storage class

---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: memos
  namespace: memos
spec:
  replicas: 1
  selector:
    matchLabels:
      app: memos
  template:
    metadata:
      labels:
        app: memos
    spec:
      containers:
      - name: memos
        image: sybadm/notes.v3.0:latest
        imagePullPolicy: Always
        args: ["--port", "5230"]
        ports:
        - name: http
          containerPort: 5230
          protocol: TCP
        - name: mcp
          containerPort: 8082
          protocol: TCP
        env:
        - name: MEMOS_MODE
          value: "prod"
        - name: MEMOS_PORT
          value: "5230"
        - name: MEMOS_ADDR
          value: "0.0.0.0"
        # MCP Server Configuration
        - name: MCP_SERVER_PORT
          value: "8082"
        # Optional: Ollama Configuration
        - name: OLLAMA_BASE_URL
          value: "http://ollama.local:11434"
        - name: OLLAMA_MODEL
          value: "gpt-oss:120b"
        # Encryption Configuration
        # REQUIRED if using Garmin or Google Fit integrations
        # Encrypts sensitive credentials (Garmin passwords, Google Fit tokens)
        - name: MEMOS_ENCRYPTION_KEY
          valueFrom:
            secretKeyRef:
              name: memos-secret
              key: encryption-key
              optional: true  # Set to false if encryption is required
        # SQLite Database Encryption (optional)
        # Only needed if building with SQLCipher support (-tags sqlcipher)
        # Encrypts the entire SQLite database file at rest
        - name: MEMOS_SQLITE_ENCRYPTION_KEY
          valueFrom:
            secretKeyRef:
              name: memos-secret
              key: sqlite-encryption-key
              optional: true  # Only required if using SQLCipher
        volumeMounts:
        - name: data
          mountPath: /var/opt/memos
      volumes:
      - name: data
        persistentVolumeClaim:
          claimName: memos-data
---
apiVersion: v1
kind: Service
metadata:
  name: memos
  namespace: memos
  labels:
    app: memos
spec:
  type: ClusterIP
  ports:
  - port: 80
    targetPort: http
    protocol: TCP
    name: http
  - port: 8082
    targetPort: mcp
    protocol: TCP
    name: mcp
  selector:
    app: memos
```

### Deploy to Kubernetes

```bash
kubectl apply -f deployment.yaml
```

### Expose via Ingress (Optional)

Example Ingress configuration:

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: memos-ingress
  namespace: memos
spec:
  rules:
  - host: mystory.yourdomain.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: memos
            port:
              number: 80
```

## Use Cases

- **Chronic Condition Tracking**: Track symptoms, medications, and triggers to identify patterns
- **Health Pattern Analysis**: Use AI chat to discover correlations between food, sleep, exercise, and symptoms
- **Personal Knowledge Base**: Organize notes, ideas, and documentation
- **Health Data Aggregation**: Centralize health data from multiple sources (Garmin, Google Fit)
- **Privacy-First Health Management**: Keep sensitive health data on your own infrastructure

## Environment Variables

### Required

- `MEMOS_MODE`: Set to `prod` for production
- `MEMOS_PORT`: HTTP server port (default: 5230)
- `MEMOS_ADDR`: Bind address (default: 0.0.0.0)

### Optional - MCP Server

- `MCP_SERVER_PORT`: MCP server port (default: 8082)

### Optional - LLM Providers

Configure one or more LLM providers for AI features:

- `AI_PROVIDER_PRIORITY`: Provider priority order (default: `ollama,openai,gemini,deepseek`)
- `OLLAMA_BASE_URL`: Ollama API base URL (default: `http://localhost:11434`)
- `OLLAMA_MODEL`: Ollama model (default: `gpt-oss:120b`)
- `OPENAI_API_KEY`: OpenAI API key
- `OPENAI_MODEL`: OpenAI model (default: `gpt-4o-mini`)
- `OPENAI_BASE_URL`: OpenAI API base URL (default: `https://api.openai.com/v1`)
- `GEMINI_API_KEY`: Google Gemini API key
- `GEMINI_MODEL`: Gemini model (default: `gemini-pro`)
- `DEEPSEEK_API_KEY`: DeepSeek API key
- `DEEPSEEK_MODEL`: DeepSeek model (default: `deepseek-chat`)
- `DEEPSEEK_BASE_URL`: DeepSeek API base URL (default: `https://api.deepseek.com/v1`)

### Optional - Security

- `MEMOS_ENCRYPTION_KEY`: AES-256-GCM encryption key for sensitive credentials (min 32 chars)
- `MEMOS_SQLITE_ENCRYPTION_KEY`: SQLCipher encryption key for database file encryption

### Optional - Database

- `MEMOS_DATA`: Data directory path (default: /var/opt/memos)
- `MEMOS_DRIVER`: Database driver: `sqlite`, `mysql`, or `postgres` (default: sqlite)
- `MEMOS_DSN`: Database connection string

## Security Features

- **Full database encryption at rest**: SQLCipher encryption for entire SQLite database file (when `MEMOS_SQLITE_ENCRYPTION_KEY` is set)
- **Field-level encryption**: AES-256-GCM encryption for sensitive credentials (API keys, third-party tokens)
- **Token security**: MCP authentication tokens stored only in memory (not persisted), encrypted in transit via HTTPS
- **bcrypt password hashing**: One-way cryptographic hashing
- **JWT and PAT authentication**: With user-scoped data isolation

## Ports

- **5230**: HTTP API and web interface
- **8082**: MCP (Model Context Protocol) server

## Data Persistence

Data is stored in `/var/opt/memos` inside the container. Ensure this volume is properly mounted and backed up.

## MCP Chat Examples

The built-in MCP chat interface allows you to query your health data using natural language:

```
User: Show me all days when I had dizziness after eating dairy
AI: [Queries food logs and symptom logs, finds correlations]

User: What's my average sleep duration this month?
AI: [Calculates average from sleep logs]

User: Which medications did I take when symptoms were most severe?
AI: [Analyzes symptom severity and medication logs]
```

## API Access

Notes provides comprehensive API access:

- **REST API**: Standard HTTP/JSON endpoints at `/api/v1/*`
- **Connect RPC**: Type-safe RPC endpoints at `/memos.api.v1.*`
- **MCP Server**: Model Context Protocol server on port 8082
- **65+ MCP Tools**: Query and manage memos, health logs, and system information

## Tech Stack

- **Backend**: Go 1.25, gRPC + Connect RPC, Protocol Buffers
- **Frontend**: React 18.3, TypeScript, Vite 7
- **Database**: SQLite (default), MySQL, PostgreSQL
- **AI**: Ollama, OpenAI, Google Gemini, DeepSeek

## Support

For issues, questions, or contributions, please visit the project repository or contact the maintainer.

---

**Built with**: Go 1.25, React 18.3, TypeScript, SQLite/MySQL/PostgreSQL
