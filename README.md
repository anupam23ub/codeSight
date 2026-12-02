<div align="center">

# CodeSight

### Understand any GitHub codebase through conversation.

**An AI-powered codebase assistant that helps developers explore repositories, ask questions about implementation, and trace answers back to source code.**

![Java](https://img.shields.io/badge/Java-Spring_Boot-orange?logo=springboot)
![Next.js](https://img.shields.io/badge/Next.js-16-black?logo=nextdotjs)
![TypeScript](https://img.shields.io/badge/TypeScript-5-blue?logo=typescript)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-pgvector-4169e1?logo=postgresql)
![License](https://img.shields.io/badge/License-To_be_determined-lightgrey)

</div>

---

## What is CodeSight?

CodeSight is a repository-aware AI assistant. Instead of pasting files into a chatbot, connect a GitHub repository, let the application index its source code, and ask questions about how the project works.

The goal is to make unfamiliar codebases easier to navigate: understand where a feature lives, follow relationships between components, and get answers grounded in repository content.

## Core capabilities

- **GitHub connection** — connect a repository through the GitHub OAuth flow.
- **Code indexing** — prepare repository source files for semantic retrieval.
- **Conversational code exploration** — ask natural-language questions about the indexed codebase.
- **Retrieval-augmented generation** — retrieve relevant code context before generating an answer.
- **Vector search** — use PostgreSQL with pgvector for embedding similarity search.
- **Modern web interface** — a Next.js and React client backed by a Spring Boot API.

> Availability of repository visibility, language support, indexing limits, and citation granularity depends on the current implementation. Check the application configuration before using this with sensitive or production repositories.

## Architecture

```mermaid
flowchart LR
    U[Developer] --> W[Next.js Web Client]
    W --> API[Spring Boot API]
    API --> GH[GitHub OAuth / Repository API]
    API --> IDX[Repository Indexing]
    IDX --> EMB[Embedding Model]
    EMB --> DB[(PostgreSQL + pgvector)]
    W -->|Question| API
    API --> RET[Semantic Retrieval]
    DB --> RET
    RET --> LLM[LLM]
    LLM --> API
    API -->|Answer| W
```

## Technology stack

| Layer | Technologies |
|---|---|
| Frontend | Next.js, React, TypeScript |
| Backend | Java, Spring Boot, Spring Security, Spring AI |
| Authentication | GitHub OAuth2 |
| Database | PostgreSQL |
| Vector search | pgvector |
| AI | Embeddings and chat model integration |
| Local infrastructure | Docker Compose, Maven, npm |

## Repository structure

```text
codeSight/
├── backend/             # Spring Boot API and AI/retrieval logic
├── client/              # Next.js frontend
├── docker/              # Database initialization and support files
├── docker-compose.yml   # Local PostgreSQL + pgvector
└── README.md
```

## Getting started

### Prerequisites

- Git
- Java version required by the backend Maven configuration
- Maven (or the included Maven wrapper, if present)
- Node.js and npm
- Docker Desktop / Docker Engine with Compose

### 1. Clone the repository

```bash
git clone https://github.com/anupam23ub/codeSight.git
cd codeSight
```

### 2. Start PostgreSQL

```bash
docker compose up -d postgres
```

The Compose configuration exposes PostgreSQL on host port **5433** and uses the pgvector image. The current local development defaults are defined in `docker-compose.yml`; change them before using a shared or production environment.

### 3. Configure the backend

Open the backend project and inspect its application configuration for the required environment variables (AI provider credentials, GitHub OAuth client credentials, and database connection settings). Supply secrets through your local environment or an untracked local configuration file.

**Never commit API keys, OAuth client secrets, access tokens, or production database credentials.**

Start the Spring Boot application using the Maven wrapper from the backend directory when available:

```bash
./mvnw spring-boot:run
```

If the wrapper is not present, use your installed Maven version:

```bash
mvn spring-boot:run
```

### 4. Start the frontend

```bash
cd client
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

### 5. Build and lint the frontend

From the `client/` directory:

```bash
npm run lint
npm run build
```

Backend test and package commands should be run from the backend project directory:

```bash
./mvnw test
./mvnw clean package
```

## Configuration and security

- Keep local secrets in environment variables or ignored local configuration files.
- Use least-privilege GitHub OAuth permissions.
- Do not connect repositories containing secrets or confidential source code unless you have authorization and understand where code snippets and embeddings are processed.
- Rotate credentials immediately if they are accidentally committed.
- Use non-default database credentials outside local development.
- Review provider retention and privacy policies before sending source code to an external AI service.

## Development

1. Create a focused branch for each change.
2. Keep frontend and backend changes independently testable.
3. Add tests for new API behavior and indexing/retrieval edge cases.
4. Update this README when setup, configuration, or user-facing behavior changes.
5. Open a pull request with a clear description and verification steps.

See [CONTRIBUTING.md](CONTRIBUTING.md) for contribution guidelines and [SECURITY.md](SECURITY.md) for vulnerability reporting.

## Roadmap

- [ ] Add end-to-end setup verification and CI checks
- [ ] Expand automated tests for indexing and retrieval
- [ ] Improve observability for indexing jobs and model calls
- [ ] Add robust retry and recovery for failed indexing tasks
- [ ] Document supported repository sizes, languages, and file exclusions
- [ ] Publish a hosted demo and real product screenshots

## Project status

CodeSight is an active development project. Features, configuration, and setup instructions may evolve. Contributions and constructive feedback are welcome.

---

<div align="center">

**Built to make large codebases easier to understand.**

[GitHub repository](https://github.com/anupam23ub/codeSight)

</div>
