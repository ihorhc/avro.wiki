# Development Setup

## Prerequisites

Before setting up the Avro development environment, ensure you have the following installed:

### Required Software
- **.NET 10 SDK** - Download from [Microsoft](https://dotnet.microsoft.com/download)
- **Git** - Version control system
- **Docker Desktop** - For containerized development
- **Visual Studio Code** or **Visual Studio 2022**
- **GitHub CLI** (optional) - For enhanced GitHub integration

### System Requirements
- **OS**: Windows 10/11, macOS 12+, or Linux (Ubuntu 20.04+)
- **RAM**: 8GB minimum, 16GB recommended
- **Disk Space**: 10GB free space
- **Network**: Stable internet connection for package downloads

## Quick Start

### 1. Clone the Repository
```bash
git clone https://github.com/ihorhc/avro.git
cd avro
```

### 2. Initialize Submodules
```bash
# Initialize and update all submodules (including wiki)
git submodule update --init --recursive
```

### 3. Install Dependencies
```bash
# Restore NuGet packages
dotnet restore

# Build the solution
dotnet build
```

### 4. Run Tests
```bash
# Run unit tests
dotnet test --filter "Category=Unit"

# Run integration tests (requires Docker)
dotnet test --filter "Category=Integration"
```

### 5. Start Development Environment
```bash
# Run the orchestrator
cd src/Avro.Mcp.Orchestrator
dotnet run

# Or run from solution root
dotnet run --project src/Avro.Mcp.Orchestrator
```

## Detailed Setup

### Environment Configuration

Create environment-specific configuration files:

#### Development (`appsettings.Development.json`)
```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Debug",
      "Microsoft": "Warning",
      "Microsoft.Hosting.Lifetime": "Information"
    }
  },
  "ConnectionStrings": {
    "DefaultConnection": "Host=localhost;Database=avro_dev;Username=postgres;Password=password"
  },
  "Mcp": {
    "ConfigPath": "~/.avro/mcp-config.json",
    "AgentTimeout": "00:05:00"
  }
}
```

#### Database Setup
```bash
# Start PostgreSQL with Docker
docker run --name avro-postgres -e POSTGRES_PASSWORD=password -e POSTGRES_DB=avro_dev -p 5432:5432 -d postgres:15

# Run migrations
dotnet ef database update --project src/Avro.Mcp.Infrastructure
```

### IDE Configuration

#### Visual Studio Code
Install recommended extensions:
- C# Dev Kit
- .NET Core Test Explorer
- GitLens
- Docker
- GitHub Pull Requests

#### Visual Studio 2022
Ensure you have:
- .NET desktop development workload
- ASP.NET and web development workload
- Azure development workload

## Project Structure

```
avro/
├── src/                    # Source code
│   ├── Avro.Mcp.Abstractions/    # Interfaces & contracts
│   ├── Avro.Mcp.Domain/          # Business logic & aggregates
│   ├── Avro.Mcp.Application/     # Commands & queries (CQRS)
│   ├── Avro.Mcp.Infrastructure/  # Data access & external services
│   ├── Avro.Mcp.Orchestrator/    # Main application entry point
│   └── Avro.Mcp.WebApi/          # REST API (future)
├── tests/                  # Test projects
│   ├── Avro.Mcp.UnitTests/       # Unit tests
│   └── Avro.Mcp.IntegrationTests/ # Integration tests
├── infra/                  # Infrastructure as Code
├── docs/                   # Documentation
├── .github/               # GitHub Actions & templates
└── wiki/                  # GitHub Wiki (submodule)
```

## Development Workflow

### 1. Create Feature Branch
```bash
# Create and switch to feature branch
git checkout -b feature/your-feature-name

# Or use the AI workflow for ai-ready issues
# Label issue with 'ai-ready' and let the pipeline create the branch
```

### 2. Implement Changes
Follow the established patterns:
- **SOLID Principles**: Single responsibility, dependency injection
- **CQRS Pattern**: Separate commands from queries
- **Event-Driven**: Use domain events for decoupling
- **Async/Await**: All I/O operations must be asynchronous

### 3. Run Quality Checks
```bash
# Format code
dotnet format

# Run tests with coverage
dotnet test --collect:"XPlat Code Coverage"

# Check for security vulnerabilities
dotnet list package --vulnerable

# Build and verify
dotnet build --configuration Release
```

### 4. Commit Changes
```bash
# Stage changes
git add .

# Commit with conventional format
git commit -m "feat: add agent orchestration capability

- Implement agent registration system
- Add task delegation logic
- Update domain events for coordination

Closes #65"
```

### 5. Create Pull Request
```bash
# Push branch
git push origin feature/your-feature-name

# Create PR via GitHub UI or CLI
gh pr create --title "Add agent orchestration" --body "Implementation of agent coordination system"
```

## Testing Strategy

### Unit Tests
- Test business logic in isolation
- Mock external dependencies
- Use xUnit, Moq, and FluentAssertions
- Target: 80%+ code coverage

### Integration Tests
- Test component interactions
- Use TestContainers for databases
- Verify end-to-end workflows
- Run in CI/CD pipeline

### AI Agent Testing
- Test agent registration and discovery
- Validate task routing logic
- Mock agent responses for reliability
- Test error handling and recovery

## Debugging

### Common Issues

#### Build Failures
```bash
# Clean and rebuild
dotnet clean
dotnet restore
dotnet build

# Check for missing packages
dotnet list package --outdated
```

#### Test Failures
```bash
# Run specific test
dotnet test --filter "TestName"

# Debug test
dotnet test --logger "console;verbosity=detailed"
```

#### Database Issues
```bash
# Reset database
dotnet ef database drop --force
dotnet ef database update

# Check connection
dotnet run --project src/Avro.Mcp.Orchestrator -- --check-db
```

### Logging
Enable debug logging in `appsettings.Development.json`:
```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Debug",
      "Avro": "Trace"
    }
  }
}
```

## Contributing Guidelines

### Code Style
- Follow C# coding conventions
- Use file-scoped namespaces
- Prefer `var` when type is obvious
- Use meaningful variable names
- Add XML documentation for public APIs

### Commit Messages
Use conventional commits:
```
feat: add new feature
fix: bug fix
docs: documentation changes
refactor: code refactoring
test: add tests
chore: maintenance tasks
```

### Pull Request Process
1. Ensure CI passes
2. Add tests for new features
3. Update documentation
4. Get code review approval
5. Squash merge to main

## Troubleshooting

### Common Development Issues

**Issue**: "Unable to resolve service for type"
- **Solution**: Check DI registration in `Program.cs` or `ServiceCollectionExtensions.cs`

**Issue**: "No migrations found"
- **Solution**: Run `dotnet ef migrations add InitialCreate` in Infrastructure project

**Issue**: "Agent not responding"
- **Solution**: Check agent registration and network connectivity

**Issue**: "Test timeout"
- **Solution**: Increase timeout or check for async deadlocks

### Getting Help

- **Documentation**: Check this wiki and `/docs` folder
- **Issues**: Search existing GitHub issues
- **Discussions**: Post questions in GitHub Discussions
- **Code Review**: Request help in pull request comments

## Next Steps

Once your environment is set up:

1. [Explore the Architecture](Architecture)
2. [Learn about AI Agents](AI-Agents)
3. [Check out Workflows](Workflows)
4. [Review API Documentation](API-Documentation)

Happy coding! 🚀