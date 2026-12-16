# 🏗️ KnowledgeHub AI – System Architecture

## 1. Overview

KnowledgeHub AI follows a layered application architecture that integrates a React frontend, Spring Boot backend, and a separate Python-based AI service.

The platform is designed as an internal knowledge management system for a single organization. It combines secure document management, Retrieval-Augmented Generation (RAG), intelligent AI model routing, and centralized AI governance.

The architecture separates application responsibilities from AI processing while integrating shared infrastructure for persistence, caching, vector search, and asynchronous event processing.

## 2. High-Level Architecture

![KnowledgeHub AI System Architecture](architecture/KnowledgeHub_AI_Architecture.png)

### Core Components

| Component               | Technology                   | Responsibility                                             |
|-------------------------|------------------------------|------------------------------------------------------------|
| Frontend                | React                        | User interface and role-specific dashboards                |
| Backend                 | Java, Spring Boot            | Business logic, APIs, security, and governance             |
| Security                | Spring Security, JWT         | Authentication and authorization                           |
| Primary Database        | PostgreSQL                   | Users, roles, departments, documents, and application data |
| AI Service              | Python, FastAPI              | AI orchestration and RAG processing                        |
| AI Framework            | LangChain                    | Retrieval and LLM integration                              |
| Vector Database         | ChromaDB                     | Document embeddings and semantic retrieval                 |
| Cache & Rate Limiting   | Redis                        | Semantic caching and request control                       |
| Event Streaming         | Apache Kafka                 | Asynchronous announcement processing                       |
| LLM Infrastructure      | Groq and configurable models | AI response generation                                     |

## 3. Application Layers

### 3.1 Frontend Layer – React

The frontend provides the interface for different user roles.

Responsibilities:
- Role-specific dashboards.
- Document management interface.
- AI-powered question-answering interface.
- Token usage and quota dashboards.
- Model configuration and analytics.
- Announcement management.
- User and permission management.

The frontend communicates with the Spring Boot backend through REST APIs.

### 3.2 Backend Layer – Spring Boot

The Spring Boot backend acts as the central application layer.

Responsibilities:
- Authentication and JWT validation.
- Role-based and document-level authorization.
- Employee invitation and onboarding workflows.
- User, department, and document management.
- Document versioning and publishing workflows.
- AI request validation and orchestration.
- Token allocation and quota enforcement.
- AI budget and usage governance.
- Administrative analytics.
- Announcement event publishing.

The backend also coordinates communication with the AI service and supporting infrastructure.

### 3.3 AI Processing Layer – FastAPI

The Python FastAPI service handles AI-related processing separately from the main application backend.

Responsibilities:
- Document ingestion and processing.
- Text chunking and embedding generation.
- Semantic retrieval.
- Context preparation.
- LLM orchestration.
- Intelligent model routing.
- Response generation.
- Retrieval-related metadata and source references.

The Spring Boot backend communicates with the AI service through HTTP APIs.

### 3.4 Data & Infrastructure Layer

**PostgreSQL**
- Stores application and user information.
- Maintains role and permission data.
- Stores document metadata and version information.
- Tracks token allocations and usage records.
- Maintains governance and analytics-related data.

**ChromaDB**
- Stores document embeddings.
- Supports semantic similarity search.
- Retrieves relevant document chunks for RAG.

**Redis**
- Supports semantic response caching.
- Helps reduce repeated AI processing.
- Provides rate-limiting functionality.

**Apache Kafka**
- Supports asynchronous announcement event processing.
- Decouples announcement publishing from downstream processing.

## 4. RAG Pipeline Architecture

![RAG Pipeline](architecture/rag-pipeline.jpg)

The RAG pipeline enables employees to retrieve information from authorized organizational documents.

### Document Ingestion Flow

1. An authorized Knowledge Editor uploads a document.
2. The backend validates the request and document permissions.
3. The AI service processes the document.
4. Text is extracted and divided into smaller chunks.
5. Embeddings are generated using the configured embedding model.
6. Document embeddings and associated metadata are indexed in ChromaDB.
7. The document proceeds through the configured testing and publishing workflow.

### Question Answering Flow

1. An employee submits a question through the React interface.
2. The Spring Boot backend validates the JWT and user permissions.
3. The backend applies AI governance checks, including applicable token quotas.
4. The AI service processes the question.
5. Relevant authorized document chunks are retrieved through semantic search.
6. Retrieved context is passed to the selected LLM.
7. The LLM generates a context-aware response.
8. The response and available source references are returned through the backend to the frontend.

**Important:** Document-level authorization must be respected during retrieval so users cannot obtain information from documents they are not permitted to access.

## 5. Authentication & Authorization Architecture

![Authentication Flow](architecture/authentication-flow.jpg)

The platform uses Spring Security and JWT-based authentication.

### Authentication Flow

1. User submits login credentials.
2. Backend validates the credentials.
3. Spring Security authenticates the user.
4. A JWT is generated after successful authentication.
5. The frontend uses the token for subsequent API requests.
6. Backend validates the token and identifies the user's role.
7. Role-based and resource-level permissions determine access to requested operations.

### Supported Roles

| Role               | Primary Responsibility                                |
|--------------------|-------------------------------------------------------|
| Super Admin        | Platform-wide administration and AI governance        |
| Department Manager | Department management and employee invitations        |
| Knowledge Editor   | Document management and knowledge publishing          |
| Employee           | Internal document discovery and AI question answering |
| Guest              | Restricted access to explicitly shared resources      |

### Document-Level Permissions

Access decisions can be controlled separately for:
- Viewing documents.
- Downloading documents.
- Asking AI questions using document knowledge.

Temporary document-sharing links can also be configured with expiration controls.

## 6. Intelligent AI Model Routing

![AI Model Routing](architecture/ai-model-routing.jpg)

KnowledgeHub AI includes a configurable model-routing mechanism to balance response quality, processing time, and AI cost.

### Routing Workflow

1. User submits an AI question.
2. The system checks applicable cache and governance conditions.
3. Query complexity is evaluated.
4. The routing mechanism selects a suitable model.
5. Fast models handle queries that do not require advanced reasoning.
6. Advanced models handle more complex queries.
7. Escalation can occur when a query requires deeper reasoning.
8. The generated response is returned and usage is tracked.

### Optimization Considerations

- Configurable LLMs.
- Configurable model response-token limits.
- Model-wise usage and cost tracking.
- Semantic caching.
- Advanced-model usage limits.
- AI budget controls.

## 7. AI Governance Architecture

AI governance is handled through the Spring Boot application layer and its supporting data services.

Key mechanisms include:

- Individual and bulk employee token allocation.
- Monthly employee token quotas.
- Token consumption tracking.
- Quota enforcement.
- Emergency token requests with administrative approval.
- Per-request AI cost limits.
- Advanced-model daily usage restrictions.
- Department-wise and model-wise usage analytics.

These controls help administrators manage AI consumption and maintain visibility into operational costs.

## 8. Event-Driven Processing

Apache Kafka is used for asynchronous announcement processing.

### Announcement Workflow

1. An authorized Admin or Manager creates an announcement.
2. The backend validates the request.
3. An announcement event is published to Kafka.
4. The configured event-processing component handles the event.
5. Announcement information becomes available to the intended employees.

This approach separates announcement publishing from asynchronous event processing.

## 9. Important Engineering Decisions

| Design Decision             | Reason                                          |
|-----------------------------|-------------------------------------------------|
| Separate FastAPI AI service | Isolates AI processing from core business logic |
| Spring Security and JWT     | Centralized authentication and authorization    |
| PostgreSQL                  | Structured persistence for application data     |
| ChromaDB                    | Semantic vector-based document retrieval        | 
| Redis                       | Caching and rate limiting                       |
| Apache Kafka                | Asynchronous announcement processing            |
| Model routing               | Balances AI response quality and cost           |
| Token governance            | Controls and monitors AI consumption            |
| Document versioning         | Maintains document history and active versions  |
| Permission-aware retrieval  | Protects restricted organizational knowledge    |

## 10. Security Considerations

The architecture incorporates security controls at different application layers:

- JWT-based authentication.
- Role-based authorization.
- Document-level permission checks.
- Permission-aware AI retrieval.
- Controlled document sharing with expiration.
- Token and API usage restrictions.
- Audit tracking of important activities.

Security decisions are enforced by the backend rather than relying solely on frontend visibility or controls.

## 11. Project Scope

KnowledgeHub AI is designed for a single company as an internal knowledge management platform.

It is not a multi-tenant SaaS platform. Its architecture focuses on managing internal organizational knowledge, user permissions, document access, and AI governance within one company.

---

**Documentation Note:** This document describes the intended high-level architecture and major component responsibilities. Individual implementation details and deployment configurations may evolve as the project develops.