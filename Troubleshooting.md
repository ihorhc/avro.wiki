# Troubleshooting

## Development Environment Issues

### Build Failures

#### "The type or namespace name 'MediatR' could not be found"
**Symptoms**: Compilation errors referencing missing NuGet packages.

**Solutions**:
```bash
# Restore packages
dotnet restore

# Clear NuGet cache
dotnet nuget locals all --clear

# Rebuild solution
dotnet build --no-restore
```

#### "Could not load file or assembly 'System.Runtime'"
**Symptoms**: Runtime errors about missing assemblies.

**Solutions**:
```bash
# Check .NET version
dotnet --version

# Update global.json if needed
cat global.json

# Reinstall .NET SDK
# Download from: https://dotnet.microsoft.com/download
```

### Database Issues

#### "A network-related or instance-specific error occurred"
**Symptoms**: Cannot connect to database during development.

**Solutions**:
```bash
# Start PostgreSQL container
docker run --name avro-postgres \
  -e POSTGRES_PASSWORD=password \
  -e POSTGRES_DB=avro_dev \
  -p 5432:5432 \
  -d postgres:15

# Check connection string in appsettings.Development.json
{
  "ConnectionStrings": {
    "DefaultConnection": "Host=localhost;Database=avro_dev;Username=postgres;Password=password"
  }
}

# Test connection
psql -h localhost -U postgres -d avro_dev
```

#### "The entity type requires a primary key to be defined"
**Symptoms**: EF Core migration errors.

**Solutions**:
```bash
# Check entity configuration
# Ensure entities have [Key] attribute or fluent configuration

# Regenerate migrations
dotnet ef migrations remove
dotnet ef migrations add InitialCreate
dotnet ef database update
```

### Test Failures

#### "The following constructor parameters did not have matching fixture data"
**Symptoms**: xUnit test failures with fixture issues.

**Solutions**:
```csharp
// Use IClassFixture for shared setup
public class MyTests : IClassFixture<TestFixture>
{
    private readonly TestFixture _fixture;

    public MyTests(TestFixture fixture)
    {
        _fixture = fixture;
    }
}

// Or use constructor injection
public class MyTests
{
    private readonly IService _service;

    public MyTests()
    {
        var services = new ServiceCollection();
        // Configure services
        var provider = services.BuildServiceProvider();
        _service = provider.GetRequiredService<IService>();
    }
}
```

#### "No test matches the given testcase filter"
**Symptoms**: Tests not discovered by test runner.

**Solutions**:
```bash
# Run all tests
dotnet test

# Run specific test
dotnet test --filter "TestName"

# Check test project structure
# Ensure test methods are public, parameterless, and decorated with [Fact] or [Theory]
```

## Agent Orchestration Issues

### Agent Registration Problems

#### "Agent failed to register with orchestrator"
**Symptoms**: Agents not appearing in the registry.

**Solutions**:
```bash
# Check agent configuration
cat ~/.avro/mcp-config.json

# Verify network connectivity
curl -f https://api.avro.com/health

# Check agent logs
tail -f /var/log/avro/agent.log

# Restart agent service
systemctl restart avro-agent
```

#### "Agent timeout during task execution"
**Symptoms**: Tasks fail with timeout errors.

**Solutions**:
```json
// Increase timeout in configuration
{
  "agents": {
    "architect": {
      "timeout": "00:15:00",  // Increase from default 00:10:00
      "maxRetries": 3
    }
  }
}
```

### Task Execution Failures

#### "Task stuck in 'queued' status"
**Symptoms**: Tasks not progressing beyond queued state.

**Solutions**:
```bash
# Check orchestrator service status
systemctl status avro-orchestrator

# Verify agent availability
curl https://api.avro.com/mcp/servers

# Check queue depth
curl https://api.avro.com/orchestration/queue

# Restart orchestrator if needed
systemctl restart avro-orchestrator
```

#### "Quality gate failures"
**Symptoms**: Tasks fail during review phase.

**Common Issues**:
- **Code Coverage**: Below 80% threshold
- **Security Scan**: Vulnerabilities detected
- **Style Check**: Code formatting issues

**Solutions**:
```bash
# Run quality checks locally
dotnet test --collect:"XPlat Code Coverage"
dotnet format --check
dotnet list package --vulnerable

# Fix issues and retry
# Or adjust quality gates for development
```

## Docker and Container Issues

### Container Startup Failures

#### "Container exits immediately"
**Symptoms**: Docker containers stop right after starting.

**Solutions**:
```bash
# Check container logs
docker logs <container-id>

# Run container interactively
docker run -it --entrypoint /bin/bash avro/orchestrator:latest

# Verify environment variables
docker run --env-file .env avro/orchestrator:latest
```

#### "Port already in use"
**Symptoms**: Container fails to bind to ports.

**Solutions**:
```bash
# Find process using port
lsof -i :5432

# Kill conflicting process
kill -9 <pid>

# Or use different port mapping
docker run -p 5433:5432 postgres:15
```

### Image Build Issues

#### "Build context too large"
**Symptoms**: Docker build fails due to large context.

**Solutions**:
```dockerfile
# Use .dockerignore file
node_modules/
.git/
docs/
*.log

# Or build from specific directory
docker build -f src/Avro.Mcp.Orchestrator/Dockerfile .
```

## Git and Repository Issues

### Submodule Problems

#### "Wiki submodule not initialized"
**Symptoms**: Wiki content not available.

**Solutions**:
```bash
# Initialize submodules
git submodule update --init --recursive

# Update to latest
git submodule update --remote

# Check submodule status
git submodule status
```

#### "Submodule changes not committed"
**Symptoms**: Git status shows uncommitted submodule changes.

**Solutions**:
```bash
# Commit submodule changes
cd wiki/
git add .
git commit -m "Update wiki documentation"
cd ..
git add wiki/
git commit -m "Update wiki submodule"
```

### Merge Conflicts

#### "Merge conflict in package.json"
**Symptoms**: Package version conflicts.

**Solutions**:
```bash
# Check conflicting versions
git diff package.json

# Choose appropriate version
# Edit package.json to resolve conflict
# Then commit
git add package.json
git commit
```

## Performance Issues

### Slow Build Times

#### "dotnet build takes too long"
**Solutions**:
```bash
# Use incremental builds
dotnet build --no-restore

# Enable parallel builds
dotnet build -m:4

# Use binary logs for analysis
dotnet build -bl
```

### Memory Issues

#### "Out of memory during test execution"
**Solutions**:
```bash
# Run tests in parallel with limited workers
dotnet test --maxcpucount 2

# Increase container memory
docker run -m 2g avro/orchestrator:latest

# Check for memory leaks
dotnet-trace collect --process-id <pid>
```

### Database Performance

#### "Slow query performance"
**Solutions**:
```bash
# Check query execution plan
EXPLAIN ANALYZE SELECT * FROM orders WHERE status = 'pending';

# Add missing indexes
CREATE INDEX idx_orders_status ON orders(status);

# Optimize query
SELECT o.id, o.customer_name
FROM orders o
WHERE o.status = 'pending'
ORDER BY o.created_at DESC
LIMIT 20;
```

## Security Issues

### Authentication Problems

#### "JWT token rejected"
**Symptoms**: Authentication failures.

**Solutions**:
```bash
# Check token expiration
# Verify issuer and audience in appsettings.json
{
  "Jwt": {
    "Issuer": "https://api.avro.com",
    "Audience": "avro-api",
    "Key": "your-256-bit-secret"
  }
}

# Regenerate token if expired
curl -X POST https://api.avro.com/auth/refresh \
  -H "Authorization: Bearer <refresh-token>"
```

### Authorization Failures

#### "Access denied to resource"
**Solutions**:
```bash
# Check user roles
curl https://api.avro.com/auth/me \
  -H "Authorization: Bearer <token>"

# Verify policy requirements
[Authorize(Policy = "AdminOnly")]
public class AdminController : ControllerBase

# Update user permissions
```

## Deployment Issues

### AWS ECS Problems

#### "Service fails to start"
**Solutions**:
```bash
# Check ECS service logs
aws logs tail /ecs/avro-orchestrator

# Verify task definition
aws ecs describe-task-definition --task-definition avro-orchestrator

# Check environment variables
aws ecs describe-services --cluster avro-cluster --services avro-orchestrator
```

#### "Database connection fails in production"
**Solutions**:
```bash
# Check RDS security group
aws ec2 describe-security-groups --group-ids <sg-id>

# Verify connection string
# Use RDS endpoint, not localhost
"Host=avro-db.cluster-xyz.us-east-1.rds.amazonaws.com;Database=avro_prod;Username=avro_user;Password=<secret>"
```

### GitHub Actions Failures

#### "CI/CD pipeline fails"
**Solutions**:
```bash
# Check workflow logs in GitHub Actions
# Look for specific error messages

# Run pipeline locally
act -j build

# Check secrets and permissions
# Ensure GITHUB_TOKEN has required permissions
```

## Monitoring and Observability

### Logging Issues

#### "Logs not appearing"
**Solutions**:
```json
// Check logging configuration
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Avro": "Debug"
    }
  }
}

// Verify log sink configuration
{
  "Serilog": {
    "WriteTo": [
      {
        "Name": "Console"
      },
      {
        "Name": "File",
        "Args": {
          "path": "logs/avro-.log",
          "rollingInterval": "Day"
        }
      }
    ]
  }
}
```

### Metrics Problems

#### "Metrics not collected"
**Solutions**:
```csharp
// Check OpenTelemetry configuration
services.AddOpenTelemetry()
    .WithMetrics(builder =>
    {
        builder.AddMeter("Avro.Orchestrator");
        builder.AddPrometheusExporter();
    });

// Verify metrics endpoint
curl http://localhost:9090/metrics
```

## Getting Help

### Debug Information Collection

When reporting issues, include:

```bash
# System information
uname -a
dotnet --version

# Environment details
env | grep -E "(ASPNETCORE|DOTNET|AVRO)"

# Recent logs
tail -n 100 /var/log/avro/*.log

# Configuration (redact secrets)
cat appsettings.json | jq '.ConnectionStrings = "REDACTED"'
```

### Support Channels

1. **GitHub Issues**: For bugs and feature requests
2. **GitHub Discussions**: For questions and help
3. **Documentation**: Check this troubleshooting guide
4. **Logs Analysis**: Include relevant log excerpts
5. **Environment Details**: OS, .NET version, configuration

### Emergency Contacts

- **Security Issues**: security@avro.com
- **Production Outages**: ops@avro.com
- **General Support**: support@avro.com

## Common Error Codes

| Error Code | Description | Solution |
|------------|-------------|----------|
| `AGENT_TIMEOUT` | Agent exceeded execution time | Increase timeout or simplify task |
| `QUALITY_GATE_FAILED` | Code failed quality checks | Fix linting, coverage, or security issues |
| `DB_CONNECTION_FAILED` | Cannot connect to database | Check connection string and network |
| `DOCKER_BUILD_FAILED` | Container build failed | Check Dockerfile and build context |
| `GIT_SUBMODULE_ERROR` | Submodule operation failed | Reinitialize submodules |
| `JWT_EXPIRED` | Authentication token expired | Refresh token or re-authenticate |
| `RATE_LIMIT_EXCEEDED` | Too many API requests | Wait for rate limit reset |
| `SERVICE_UNAVAILABLE` | Service temporarily down | Check service status and retry |

## Prevention Tips

- **Regular Updates**: Keep dependencies updated
- **Code Reviews**: Catch issues before merge
- **Testing**: Run full test suite before deployment
- **Monitoring**: Set up alerts for key metrics
- **Documentation**: Keep runbooks updated
- **Backups**: Regular database and configuration backups