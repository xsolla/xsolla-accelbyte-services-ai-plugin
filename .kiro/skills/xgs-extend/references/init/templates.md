---
last-verified: 2026-04-21
sources:
- https://github.com/Xsolla
- https://github.com/AccelByte/extend-service-extension-go
- https://docs.gamingservices.xsolla.com/gaming-services/services/extend/
see-also:
- '[manifest-schema.md](manifest-schema.md)'
- '[resource-defaults.md](resource-defaults.md)'
---

# GitHub Templates

Official Xsolla open-source template repositories for each Extend pattern and language combination.

## Template URLs

| Type | Language | GitHub Repository |
|---|---|---|
| Override | Go | `Xsolla/extend-override-go` |
| Override | Python | `Xsolla/extend-override-python` |
| Override | Java | `Xsolla/extend-override-java` |
| Override | C# | `Xsolla/extend-override-csharp` |
| Event Handler | Go | `Xsolla/extend-event-handler-go` |
| Event Handler | Python | `Xsolla/extend-event-handler-python` |
| Event Handler | Java | `Xsolla/extend-event-handler-java` |
| Event Handler | C# | `Xsolla/extend-event-handler-csharp` |
| Service Extension | Go | `Xsolla/extend-service-extension-go` |
| Service Extension | Python | `Xsolla/extend-service-extension-python` |
| Service Extension | Java | `Xsolla/extend-service-extension-java` |
| Service Extension | C# | `Xsolla/extend-service-extension-csharp` |

Clone URL format: `https://github.com/{repository}`

## What Each Template Includes

- gRPC proto files (Override, Event Handler) or REST/gRPC Gateway boilerplate (Service Extension)
- `.env.template` with the environment variable keys required by the app
- `Dockerfile` for building the container image
- `Makefile` with build, test, and proto generation targets
- `docker-compose.yaml` for running the app locally with sidecars
- `.devcontainer/` config for VS Code / containerized development
- `.vscode/` settings for local development
- Proto generation script (e.g. `proto.sh` for Go)
- Built-in observability instrumentation (metrics, traces, logs)
- Demo/test files (e.g. Postman collections, Swagger UI)
- Basic README with getting-started, testing, and deployment steps

## Sample Apps Directory

Beyond starter templates, Xsolla maintains a directory of complete Extend sample apps:
https://xsolla.github.io/extend-apps-directory/

Useful for reference implementations before or after scaffolding.
