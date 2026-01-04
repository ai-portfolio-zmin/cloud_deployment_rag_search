### Cloud-Deployed Retrieval & RAG Services

A deployment of a Vector Search API and an End-to-End RAG API on AWS, demonstrating persistent retrieval, grounded generation, CI/CD and observability.

#### Architecture Overview
```
Client
  ├─ POST /search ───────────────▶ Vector Search API (App Runner)
  │                                  ├─ FAISS + BM25 hybrid retrieval
  │                                  ├─ Persistent indexes loaded from S3
  │                                  └─ Logs → CloudWatch
  │
  └─ POST /ask ──────────────────▶ RAG API (App Runner)
                                     ├─ Calls Vector Search API
                                     ├─ Builds grounded prompt from retrieved chunks
                                     ├─ Calls Gemini Flash
                                     ├─ Returns answer + citations + trace
                                     └─ Logs → CloudWatch
```

#### CI/CD:
GitHub Actions → Docker build → ECR → App Runner (auto-redeploy)

#### Persistence:
S3 → retrieval artifacts (FAISS index, BM25 index, chunk store)

#### Deployed Services
Vector Search API

- Purpose: Hybrid retrieval (dense + BM25) with persistent indexes

- Runtime: AWS App Runner

- Storage: Amazon S3 (indexes + metadata)

- Endpoints:
```
GET /health

POST /retrieve

Example

curl -X POST https://9xb5r3mcu8.eu-west-2.awsapprunner.com/retrieve \
  -H "Content-Type: application/json" \
  -d '{"corpus": "amzn","query": "How does FastAPI validate request bodies?"}'
![curl example](pics/mixed_search_curl.png)
```

RAG API

- Purpose: Grounded question answering over retrieved context

- Runtime: AWS App Runner

- LLM: Gemini Flash

- Endpoints:
```
GET /health

POST /answer

Example

curl -X POST https://83h2x72nvg.eu-west-2.awsapprunner.com/answer \
  -H "Content-Type: application/json" \
  -d '{"corpus":"fastapi","query": "How do I define a request body with Pydantic models?"}'
![curl example](pics/rag_curl.png)
```

#### Persistence & Correctness

- Retrieval artifacts (FAISS index, BM25 index, chunk store) are stored in Amazon S3

- Services are stateless

- Artifacts are downloaded to the container filesystem

#### This design guarantees:

- restart safety

- reproducibility

- minimal container images

#### CI/CD

Both services use the same CI/CD pattern:

- Trigger: push to main

- Build: GitHub Actions builds Docker images

- Auth: GitHub OIDC → AWS (no long-lived credentials)

- Registry: Amazon ECR

- Deploy: App Runner auto-redeploys on image update

This provides a push-to-deploy workflow with minimal infrastructure.

#### Observability

Structured logs emitted by both services

Logs visible
![rag log example](pics/rag_log.png)
![search log example](pics/search_log.png)


#### Source Repositories

Vector Search API:
https://github.com/ai-portfolio-zmin/mixed_search

RAG API:
https://github.com/ai-portfolio-zmin/rag

Each repository contains:

- service-specific README

- local run instructions

- container configuration

