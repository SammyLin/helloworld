# CLAUDE.md - AI Assistant Guide for Helloworld Repository

> **Last Updated**: 2026-01-07
> **Purpose**: Comprehensive guide for AI assistants working with this codebase

---

## Table of Contents
1. [Project Overview](#project-overview)
2. [Repository Structure](#repository-structure)
3. [Technology Stack](#technology-stack)
4. [Application Architecture](#application-architecture)
5. [Development Workflows](#development-workflows)
6. [Deployment Process](#deployment-process)
7. [Code Conventions](#code-conventions)
8. [Key Files Reference](#key-files-reference)
9. [Common Tasks](#common-tasks)
10. [Important Notes for AI Assistants](#important-notes-for-ai-assistants)

---

## Project Overview

**Project Name**: Helloworld
**Type**: HTTP Web Server
**Language**: Go
**License**: Apache 2.0
**Purpose**: Simple HTTP server demonstrating containerized deployment to Google Kubernetes Engine (GKE)

This is a minimal Go application that serves as a demonstration project for:
- Containerized Go applications
- Multi-stage Docker builds
- GitOps deployment workflows
- Google Cloud Platform integration (Cloud Build, GKE, KMS)

---

## Repository Structure

```
/home/user/helloworld/
├── main.go                    # Main application entry point
├── Dockerfile                 # Multi-stage Docker build configuration
├── LICENSE                    # Apache 2.0 license
├── README.md                  # Basic project description
├── qa/
│   └── cloudbuild.yaml       # QA environment deployment pipeline
└── staging/
    └── cloudbuild.yaml       # Staging environment deployment pipeline
```

### File Descriptions

- **main.go** (48 lines): HTTP server with three endpoints
- **Dockerfile** (9 lines): Multi-stage build using golang:1.9.2 and scratch images
- **qa/cloudbuild.yaml** (116 lines): Google Cloud Build config for QA deployments
- **staging/cloudbuild.yaml** (115 lines): Google Cloud Build config for Staging deployments

---

## Technology Stack

### Core Technologies
- **Language**: Go (Golang)
- **Go Version**: 1.9.2 (specified in Dockerfile)
- **Standard Library**: net/http, context, os, os/signal, syscall

### Infrastructure & Deployment
- **Container Runtime**: Docker
- **Base Image**: golang:1.9.2 (build stage), scratch (runtime stage)
- **Orchestration**: Google Kubernetes Engine (GKE)
- **CI/CD**: Google Cloud Build
- **Secret Management**: Google Cloud KMS
- **GitOps Tool**: GitHub Hub CLI
- **Cloud Provider**: Google Cloud Platform (GCP)

### No External Dependencies
This application uses only Go standard library packages - no third-party dependencies.

---

## Application Architecture

### HTTP Server Details

**Port**: 80
**Version**: v1.0.0 (defined in main.go:17)

### Endpoints

1. **Root Endpoint** (`/`)
   - Method: GET
   - Response: `"Hello universe!\n"`
   - Location: main.go:23-25

2. **Health Check** (`/health`)
   - Method: GET
   - Response: HTTP 200 status
   - Location: main.go:27-29
   - Purpose: Container health/liveness probes

3. **Version Endpoint** (`/version`)
   - Method: GET
   - Response: `"v1.0.0"`
   - Location: main.go:31-33

### Graceful Shutdown

The application implements graceful shutdown handling:
- Listens for SIGINT and SIGTERM signals
- Cleanly shuts down HTTP server on signal receipt
- Implementation: main.go:40-46

### Server Lifecycle

```go
1. Starts HTTP server on port 80 in goroutine (main.go:36-38)
2. Blocks waiting for OS signals (main.go:40-42)
3. On signal receipt, initiates graceful shutdown (main.go:46)
4. Exits cleanly
```

---

## Development Workflows

### Git Workflow

#### Branch Naming Convention
- **Feature branches**: Must start with `claude/` prefix
- **Current branch**: `claude/add-claude-documentation-lHmeg`
- **Session ID suffix**: Required for push operations (e.g., `-lHmeg`)

#### Commit Messages
Recent commits follow the pattern: "changing stuff"
- Keep messages descriptive and focused
- Follow conventional commit style when possible

#### Pushing Changes
```bash
# Always use -u flag with full branch name
git push -u origin claude/add-claude-documentation-lHmeg

# Branch MUST start with 'claude/' and include session ID
# Otherwise push will fail with 403 error
```

#### Retry Policy for Network Operations
- **Retry count**: Up to 4 times
- **Backoff strategy**: Exponential (2s, 4s, 8s, 16s)
- **Applies to**: git push, git fetch, git pull

### Build Process

#### Docker Build
```bash
# Multi-stage build process
docker build -t gcr.io/PROJECT_ID/helloworld:TAG .
```

**Build Stages**:
1. **Stage 0** (golang:1.9.2): Compile Go binary
   - Workdir: `/go/src/github.com/kelseyhightower/app/`
   - Build: `CGO_ENABLED=0 GOOS=linux go build .`
   - Output: Static binary named `app`

2. **Stage 1** (scratch): Minimal runtime image
   - Copy binary from stage 0
   - Entrypoint: `/app`
   - No shell, no OS utilities (scratch base)

#### Local Development
```bash
# Run locally
go run main.go

# Build binary
CGO_ENABLED=0 GOOS=linux go build -o helloworld main.go

# Run binary
./helloworld

# The server will listen on port 80 (requires sudo/elevated privileges)
```

---

## Deployment Process

### GitOps Deployment Model

This repository follows a GitOps pattern with **separate infrastructure repositories**:
- **QA Environment**: `helloworld-infrastructure-qa` repository
- **Staging Environment**: `helloworld-infrastructure-staging` repository

### Cloud Build Pipelines

Both QA and Staging use similar deployment workflows with different triggers:

#### QA Deployment (`qa/cloudbuild.yaml`)
- **Trigger**: Git tags (uses `${TAG_NAME}`)
- **Image Tag**: `gcr.io/${PROJECT_ID}/helloworld:${TAG_NAME}`
- **Target Repo**: `helloworld-infrastructure-qa`

#### Staging Deployment (`staging/cloudbuild.yaml`)
- **Trigger**: Commits (uses `${COMMIT_SHA}`)
- **Image Tag**: `gcr.io/${PROJECT_ID}/helloworld:${COMMIT_SHA}`
- **Target Repo**: `helloworld-infrastructure-staging`

### Deployment Steps (Both Environments)

1. **Build Container Image**
   - Uses `gcr.io/cloud-builders/docker`
   - Builds and tags image for GCR (Google Container Registry)

2. **Retrieve GitHub Credentials**
   - Fetches encrypted hub config from GCS bucket
   - Decrypts using Google Cloud KMS
   - Stores in shared volume for later steps

3. **Generate Kubeconfig**
   - Authenticates to target GKE cluster
   - Creates kubeconfig for kubectl operations
   - Stores in shared volume

4. **Update Infrastructure Repository**
   - Clones infrastructure repo using hub CLI
   - Generates Kubernetes patch with new image tag
   - Patches deployment manifest
   - Commits and pushes changes
   - Commit message includes build ID for traceability

5. **Push Image to Registry**
   - Pushes built image to Google Container Registry

### Required Substitution Variables

Both pipelines require these Cloud Build substitutions:
- `_CLOUDSDK_COMPUTE_ZONE`: GKE cluster zone
- `_CLOUDSDK_CONTAINER_CLUSTER`: GKE cluster name
- `_GITHUB_USERNAME`: GitHub username for infrastructure repos
- `_KMS_KEY`: KMS key name for decryption
- `_KMS_KEYRING`: KMS keyring name

### Expected GCS Bucket Structure
```
gs://${PROJECT_ID}-helloworld-configs/
└── hub.enc  # Encrypted GitHub hub configuration
```

---

## Code Conventions

### Go Code Style

#### File Headers
All Go files include Apache 2.0 license header:
```go
// Copyright 2017 Google Inc. All Rights Reserved.
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

#### Package Structure
- Single package: `main`
- Single file: `main.go`
- No sub-packages or modules

#### Constants
- Defined at package level
- Use `const` blocks for related constants
- Example: `version = "v1.0.0"`

#### Error Handling
- Fatal errors use `log.Fatal()`
- Currently minimal error handling (simple application)

#### Logging
- Uses standard library `log` package
- Logs startup and shutdown events
- Format: `log.Println("message")`

### Docker Conventions

#### Multi-Stage Builds
- Always use multi-stage builds for Go applications
- Build stage: Use official golang image
- Runtime stage: Use scratch for minimal attack surface

#### CGO and Static Linking
- Disable CGO: `CGO_ENABLED=0`
- Target Linux: `GOOS=linux`
- Ensures static binary compatible with scratch image

---

## Key Files Reference

### main.go:17-18
```go
const (
    version = "v1.0.0"
)
```
**Application version constant** - Update this when releasing new versions.

### main.go:23-25
```go
http.HandleFunc("/", func(w http.ResponseWriter, r *http.Request) {
    fmt.Fprintf(w, "Hello universe!\n")
})
```
**Root endpoint handler** - Main application response.

### main.go:35-38
```go
s := http.Server{Addr: ":80"}
go func() {
    log.Fatal(s.ListenAndServe())
}()
```
**HTTP server initialization** - Listens on port 80.

### Dockerfile:4
```dockerfile
RUN CGO_ENABLED=0 GOOS=linux go build .
```
**Build command** - Creates static binary for scratch image.

### Dockerfile:6-8
```dockerfile
FROM scratch
COPY --from=0 /go/src/github.com/kelseyhightower/app/app .
ENTRYPOINT ["/app"]
```
**Runtime image** - Minimal container with only the binary.

---

## Common Tasks

### Updating Application Version

1. Edit `main.go:17` to change version constant
2. Test locally: `go run main.go`
3. Commit changes with descriptive message
4. Push to feature branch

### Changing Response Message

**Root endpoint**: Edit `main.go:24`
```go
fmt.Fprintf(w, "Hello universe!\n")  // Change this text
```

### Adding New Endpoints

Add new handler in `main.go` before server starts (before line 35):
```go
http.HandleFunc("/new-endpoint", func(w http.ResponseWriter, r *http.Request) {
    fmt.Fprintf(w, "Response text\n")
})
```

### Updating Go Version

1. Edit `Dockerfile:1` to change base image version
2. Test build: `docker build -t test .`
3. Verify compatibility with current code

### Modifying Deployment Configuration

**QA**: Edit `qa/cloudbuild.yaml`
**Staging**: Edit `staging/cloudbuild.yaml`

Common changes:
- Update substitution variables
- Modify build steps
- Change image registry paths

---

## Important Notes for AI Assistants

### Code Modification Guidelines

1. **Preserve License Headers**
   - Never remove Apache 2.0 headers from files
   - Maintain copyright notices

2. **Maintain Simplicity**
   - This is a demonstration project
   - Avoid over-engineering solutions
   - Keep dependencies minimal (currently zero)

3. **Backward Compatibility**
   - The application uses Go 1.9.2 (older version)
   - Be cautious with modern Go features not available in 1.9.2
   - Consider compatibility when suggesting changes

4. **Container Security**
   - Scratch base image means no shell access
   - No debugging tools in runtime container
   - Keep binary statically linked

5. **Port 80 Considerations**
   - Requires elevated privileges to bind to port 80
   - Consider security implications in production
   - Alternative: Use port >1024 or container port mapping

### Testing Considerations

**No Test Files Present**
- Currently no automated tests
- When adding tests, create `main_test.go`
- Use standard `testing` package
- Run with: `go test -v`

**Testing Endpoints**
```bash
# After starting server
curl http://localhost:80/           # Should return "Hello universe!"
curl http://localhost:80/health     # Should return 200 OK
curl http://localhost:80/version    # Should return "v1.0.0"
```

### Deployment Workflow Understanding

1. **Two-Repository Pattern**
   - This repo: Application code
   - Infrastructure repos: Kubernetes manifests
   - Changes here trigger updates to infrastructure repos

2. **Image Tagging Strategy**
   - QA: Uses git tags for version control
   - Staging: Uses commit SHA for traceability

3. **GitOps Automation**
   - Cloud Build automatically updates infrastructure repos
   - No manual kubectl commands needed
   - Changes are version controlled in git

### Security Considerations

1. **Secrets Management**
   - GitHub credentials encrypted with KMS
   - Never commit credentials to repository
   - Use GCP Secret Manager or KMS for sensitive data

2. **Docker Security**
   - Scratch base = minimal attack surface
   - No package manager or shell
   - Static binary = no shared library vulnerabilities

3. **Network Security**
   - Application listens on all interfaces (0.0.0.0:80)
   - No TLS/HTTPS termination in application
   - Expect TLS to be handled by load balancer/ingress

### Common Pitfalls

1. **CGO Must Be Disabled**
   - CGO_ENABLED=0 is required for scratch image
   - Dynamic linking will fail with scratch base

2. **Binary Name Mismatch**
   - Dockerfile expects binary named `app`
   - Go build creates binary with directory name
   - Mismatch will cause container to fail

3. **Port Binding Issues**
   - Port 80 requires root/elevated privileges
   - May fail in restricted environments
   - Consider using higher port number

4. **Signal Handling**
   - Application expects SIGTERM for graceful shutdown
   - Force kill (SIGKILL) bypasses graceful shutdown
   - Allow time for shutdown in orchestration

### Recommended Improvements

When asked to enhance this application, consider:

1. **Configuration Management**
   - Add environment variable support for port
   - Make version configurable
   - Support for configuration files

2. **Observability**
   - Add structured logging (JSON format)
   - Implement metrics endpoint (Prometheus format)
   - Add request logging middleware

3. **Testing**
   - Unit tests for handlers
   - Integration tests for server lifecycle
   - Health check validation tests

4. **Modern Go Practices**
   - Update to recent Go version
   - Use Go modules (go.mod)
   - Implement context timeouts

5. **Security Hardening**
   - Add request timeouts
   - Implement rate limiting
   - Add security headers

---

## Quick Reference

### File Locations
- Application code: `/home/user/helloworld/main.go`
- Docker config: `/home/user/helloworld/Dockerfile`
- QA pipeline: `/home/user/helloworld/qa/cloudbuild.yaml`
- Staging pipeline: `/home/user/helloworld/staging/cloudbuild.yaml`

### Important Constants
- Application version: `v1.0.0` (main.go:17)
- Listen port: `80` (main.go:35)
- Go version: `1.9.2` (Dockerfile:1)

### Current Git State
- Branch: `claude/add-claude-documentation-lHmeg`
- Status: Clean working tree
- Recent commits: "changing stuff" pattern

### External Dependencies
- None (uses only Go standard library)

### Required Tools
- Go 1.9.2+
- Docker
- kubectl (for local K8s testing)
- gcloud CLI (for GCP deployments)

---

**End of CLAUDE.md**

This document should be updated whenever significant changes are made to the repository structure, deployment process, or development workflows.
