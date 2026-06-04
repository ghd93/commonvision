# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Purpose

CommonVisionAgent is an LLM-guided vision interview and clustering tool for intentional community co-members. It conducts structured interviews about members' visions and values, then surfaces clusters of alignment across participants.

## Commands

```bash
# Build
.\mvnw.cmd clean package

# Run
.\mvnw.cmd spring-boot:run

# Run tests
.\mvnw.cmd test

# Run a single test class
.\mvnw.cmd test -Dtest=SomeTestClass

# Run a single test method
.\mvnw.cmd test "-Dtest=SomeTestClass#someMethod"
```

## Architecture

**Stack:** Java 21, Spring Boot 4.0.6, Spring AI 2.0.0-M8, PostgreSQL + PGvector, Thymeleaf, Spring Security (OAuth2).

**Key layers:**
- `com.ithaka.commonvisionagent` — root package; `CommonVisionAgentApplication` is the entry point
- REST controllers served via Spring WebMVC; API docs at `/swagger-ui.html` (SpringDoc OpenAPI 3.0.2)
- Persistence via Spring Data JPA + PostgreSQL; vector embeddings stored in PGvector (`spring-ai-starter-vector-store-pgvector`)
- Spring AI handles LLM calls and embedding generation; configure the AI provider in `application.properties` or a profile-specific override
- Thymeleaf templates go in `src/main/resources/templates/`; static assets in `src/main/resources/static/`
- OAuth2 / Spring Security 6 for authentication
- ELKI  - for hierarchical clustering

**Before running:** you need a running PostgreSQL instance with the `pgvector` extension enabled, plus AI provider credentials and OAuth2 provider settings configured in `application.properties` (or `application-local.properties`).
Use docker compose 

** 
## Spring AI Notes

Spring AI 2.0.0-M8 is a milestone release — APIs may differ from GA docs. The `VectorStore` bean is backed by PGvector; inject it directly for similarity search. LLM clients are configured via `spring.ai.*` properties.