# API Documentation

## Overview

The Avro platform provides REST APIs for managing MCP (Model Context Protocol) servers and orchestrating AI agents. All APIs follow RESTful conventions with JSON payloads and standard HTTP status codes.

## Base URL
```
https://api.avro.com/v1
```

## Authentication

All API endpoints require authentication using JWT tokens:

```
Authorization: Bearer <jwt-token>
```

### Obtaining Tokens
```http
POST /auth/login
Content-Type: application/json

{
  "username": "developer@avro.com",
  "password": "secure-password"
}
```

## Common Response Formats

### Success Response
```json
{
  "data": { /* response data */ },
  "meta": {
    "timestamp": "2024-01-15T10:30:00Z",
    "requestId": "req-12345"
  }
}
```

### Error Response
```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid request parameters",
    "details": {
      "field": "name",
      "reason": "Required field is missing"
    }
  },
  "meta": {
    "timestamp": "2024-01-15T10:30:00Z",
    "requestId": "req-12345"
  }
}
```

### Pagination Response
```json
{
  "data": [ /* array of items */ ],
  "pagination": {
    "page": 1,
    "pageSize": 20,
    "totalItems": 150,
    "totalPages": 8,
    "hasNext": true,
    "hasPrevious": false
  },
  "meta": {
    "timestamp": "2024-01-15T10:30:00Z",
    "requestId": "req-12345"
  }
}
```

## MCP Server Management

### List MCP Servers
Get a paginated list of registered MCP servers.

```http
GET /mcp/servers?page=1&pageSize=20&status=active
```

**Query Parameters:**
- `page` (integer, optional): Page number (default: 1)
- `pageSize` (integer, optional): Items per page (default: 20, max: 100)
- `status` (string, optional): Filter by status (`active`, `inactive`, `error`)
- `name` (string, optional): Filter by server name (partial match)

**Response:**
```json
{
  "data": [
    {
      "id": "server-123",
      "name": "CodeAnalysis-Server",
      "description": "Provides code analysis capabilities",
      "status": "active",
      "version": "1.2.3",
      "endpoint": "https://mcp.avro.com/code-analysis",
      "capabilities": ["code-review", "static-analysis"],
      "lastHeartbeat": "2024-01-15T10:25:00Z",
      "createdAt": "2024-01-10T08:00:00Z",
      "updatedAt": "2024-01-15T09:00:00Z"
    }
  ],
  "pagination": {
    "page": 1,
    "pageSize": 20,
    "totalItems": 5,
    "totalPages": 1,
    "hasNext": false,
    "hasPrevious": false
  }
}
```

### Get MCP Server Details
Retrieve detailed information about a specific MCP server.

```http
GET /mcp/servers/{serverId}
```

**Path Parameters:**
- `serverId` (string, required): Unique server identifier

**Response:**
```json
{
  "data": {
    "id": "server-123",
    "name": "CodeAnalysis-Server",
    "description": "Provides code analysis capabilities",
    "status": "active",
    "version": "1.2.3",
    "endpoint": "https://mcp.avro.com/code-analysis",
    "capabilities": [
      "code-review",
      "static-analysis",
      "security-scan"
    ],
    "configuration": {
      "timeout": "00:05:00",
      "maxRetries": 3,
      "supportedLanguages": ["csharp", "typescript", "python"]
    },
    "metrics": {
      "totalRequests": 1250,
      "successRate": 0.98,
      "averageResponseTime": "2.3s"
    },
    "lastHeartbeat": "2024-01-15T10:25:00Z",
    "createdAt": "2024-01-10T08:00:00Z",
    "updatedAt": "2024-01-15T09:00:00Z"
  }
}
```

### Register MCP Server
Register a new MCP server with the orchestrator.

```http
POST /mcp/servers
Content-Type: application/json
```

**Request Body:**
```json
{
  "name": "MyCustomServer",
  "description": "Custom MCP server for specialized tasks",
  "endpoint": "https://my-server.com/mcp",
  "capabilities": ["custom-analysis", "data-processing"],
  "configuration": {
    "timeout": "00:10:00",
    "maxRetries": 5
  }
}
```

**Response:**
```json
{
  "data": {
    "id": "server-456",
    "name": "MyCustomServer",
    "status": "registering",
    "createdAt": "2024-01-15T10:30:00Z"
  }
}
```

### Update MCP Server
Update configuration or metadata for an existing MCP server.

```http
PUT /mcp/servers/{serverId}
Content-Type: application/json
```

**Path Parameters:**
- `serverId` (string, required): Unique server identifier

**Request Body:**
```json
{
  "description": "Updated description with new features",
  "capabilities": ["code-review", "static-analysis", "security-scan", "performance-analysis"],
  "configuration": {
    "timeout": "00:07:00",
    "maxRetries": 3
  }
}
```

### Unregister MCP Server
Remove a MCP server from the orchestrator.

```http
DELETE /mcp/servers/{serverId}
```

**Path Parameters:**
- `serverId` (string, required): Unique server identifier

**Response:** 204 No Content

## Agent Orchestration

### Create Orchestration Task
Start a new AI agent orchestration task.

```http
POST /orchestration/tasks
Content-Type: application/json
```

**Request Body:**
```json
{
  "title": "Implement user authentication system",
  "description": "Create a complete authentication system with JWT tokens, password hashing, and role-based authorization",
  "type": "feature",
  "priority": "high",
  "requirements": [
    "JWT token-based authentication",
    "Password hashing with bcrypt",
    "Role-based access control",
    "User registration and login",
    "Password reset functionality"
  ],
  "technologies": ["csharp", "aspnetcore", "efcore"],
  "estimatedHours": 16
}
```

**Response:**
```json
{
  "data": {
    "id": "task-789",
    "title": "Implement user authentication system",
    "status": "queued",
    "createdAt": "2024-01-15T10:30:00Z",
    "estimatedCompletion": "2024-01-16T02:30:00Z"
  }
}
```

### Get Orchestration Task Status
Check the status and progress of an orchestration task.

```http
GET /orchestration/tasks/{taskId}
```

**Path Parameters:**
- `taskId` (string, required): Unique task identifier

**Response:**
```json
{
  "data": {
    "id": "task-789",
    "title": "Implement user authentication system",
    "status": "in-progress",
    "progress": {
      "percentage": 65,
      "currentPhase": "implementation",
      "phaseDescription": "Generating authentication service code",
      "completedAgents": ["architect", "testing"],
      "activeAgents": ["implementation"],
      "pendingAgents": ["devops", "review"]
    },
    "agents": [
      {
        "type": "architect",
        "status": "completed",
        "output": {
          "architecture": "Clean Architecture with CQRS",
          "components": ["AuthService", "UserRepository", "JwtService"]
        }
      },
      {
        "type": "implementation",
        "status": "in-progress",
        "progress": 80
      }
    ],
    "createdAt": "2024-01-15T10:30:00Z",
    "updatedAt": "2024-01-15T12:45:00Z",
    "estimatedCompletion": "2024-01-16T02:30:00Z"
  }
}
```

### List Orchestration Tasks
Get a list of orchestration tasks with filtering options.

```http
GET /orchestration/tasks?page=1&pageSize=10&status=in-progress&type=feature
```

**Query Parameters:**
- `page` (integer, optional): Page number (default: 1)
- `pageSize` (integer, optional): Items per page (default: 20, max: 100)
- `status` (string, optional): Filter by status (`queued`, `in-progress`, `completed`, `failed`)
- `type` (string, optional): Filter by type (`feature`, `bugfix`, `refactor`)
- `priority` (string, optional): Filter by priority (`low`, `medium`, `high`, `critical`)

### Cancel Orchestration Task
Cancel a running or queued orchestration task.

```http
POST /orchestration/tasks/{taskId}/cancel
```

**Path Parameters:**
- `taskId` (string, required): Unique task identifier

**Response:** 202 Accepted

## System Health

### Health Check
Check the overall system health and component status.

```http
GET /health
```

**Response:**
```json
{
  "status": "healthy",
  "timestamp": "2024-01-15T10:30:00Z",
  "version": "1.0.0",
  "services": {
    "database": {
      "status": "healthy",
      "responseTime": "45ms"
    },
    "mcp-registry": {
      "status": "healthy",
      "activeServers": 8,
      "totalServers": 10
    },
    "agent-orchestrator": {
      "status": "healthy",
      "activeTasks": 3,
      "queuedTasks": 2
    }
  }
}
```

### Detailed Health Check
Get detailed health information including metrics.

```http
GET /health/detailed
```

**Response:**
```json
{
  "status": "healthy",
  "timestamp": "2024-01-15T10:30:00Z",
  "uptime": "7d 4h 23m",
  "memory": {
    "used": "1.2GB",
    "available": "6.8GB",
    "percentage": 15
  },
  "cpu": {
    "usage": 23.5,
    "cores": 4
  },
  "database": {
    "connections": {
      "active": 5,
      "idle": 10,
      "total": 15
    },
    "responseTime": "45ms"
  },
  "mcp": {
    "totalServers": 10,
    "activeServers": 8,
    "inactiveServers": 1,
    "errorServers": 1
  },
  "orchestration": {
    "activeTasks": 3,
    "queuedTasks": 2,
    "completedTasks": 156,
    "failedTasks": 2
  }
}
```

## Rate Limiting

All API endpoints are subject to rate limiting:

- **Authenticated Requests**: 1000 requests per hour per user
- **Anonymous Requests**: 100 requests per hour per IP
- **Burst Limit**: 50 requests per minute

Rate limit headers are included in responses:
```
X-RateLimit-Limit: 1000
X-RateLimit-Remaining: 999
X-RateLimit-Reset: 1642249200
```

## Error Codes

| Code | HTTP Status | Description |
|------|-------------|-------------|
| `VALIDATION_ERROR` | 400 | Request validation failed |
| `UNAUTHORIZED` | 401 | Authentication required |
| `FORBIDDEN` | 403 | Insufficient permissions |
| `NOT_FOUND` | 404 | Resource not found |
| `CONFLICT` | 409 | Resource conflict |
| `RATE_LIMITED` | 429 | Too many requests |
| `INTERNAL_ERROR` | 500 | Internal server error |
| `SERVICE_UNAVAILABLE` | 503 | Service temporarily unavailable |

## SDKs and Libraries

### C# SDK
```csharp
using Avro.Api.Client;

// Initialize client
var client = new AvroClient("https://api.avro.com", apiKey);

// List MCP servers
var servers = await client.McpServers.ListAsync();

// Create orchestration task
var task = await client.Orchestration.CreateTaskAsync(new CreateTaskRequest
{
    Title = "Implement feature",
    Description = "Detailed requirements...",
    Type = TaskType.Feature
});
```

### JavaScript/TypeScript SDK
```javascript
import { AvroClient } from '@avro/api-client';

// Initialize client
const client = new AvroClient({
  baseUrl: 'https://api.avro.com',
  apiKey: 'your-api-key'
});

// List MCP servers
const servers = await client.mcpServers.list();

// Create orchestration task
const task = await client.orchestration.createTask({
  title: 'Implement feature',
  description: 'Detailed requirements...',
  type: 'feature'
});
```

## Webhooks

Subscribe to events for real-time notifications:

### Supported Events
- `task.created` - New orchestration task created
- `task.status_changed` - Task status updated
- `task.completed` - Task successfully completed
- `task.failed` - Task failed
- `server.registered` - New MCP server registered
- `server.status_changed` - MCP server status changed

### Webhook Payload
```json
{
  "event": "task.completed",
  "timestamp": "2024-01-15T10:30:00Z",
  "data": {
    "taskId": "task-789",
    "title": "Implement user authentication system",
    "status": "completed",
    "result": {
      "pullRequestUrl": "https://github.com/ihorhc/avro/pull/123",
      "filesChanged": 15,
      "testsAdded": 8
    }
  }
}
```

## Versioning

API versioning follows semantic versioning:
- **v1**: Current stable version
- **Breaking Changes**: New major version
- **Additions**: Minor version bump
- **Bug Fixes**: Patch version bump

## Support

For API support:
- **Documentation**: This wiki page
- **Issues**: GitHub Issues with `api` label
- **Discussions**: GitHub Discussions for questions
- **Status Page**: https://status.avro.com for service status

## Changelog

### v1.0.0 (Current)
- Initial API release
- MCP server management endpoints
- Agent orchestration endpoints
- Health check endpoints
- Rate limiting and authentication