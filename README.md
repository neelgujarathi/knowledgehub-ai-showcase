# KnowledgeHub AI
### Enterprise AI-Powered Knowledge Management & Document Intelligence Platform

KnowledgeHub AI is an enterprise-oriented knowledge management platform designed to help organizations securely manage internal documents, retrieve information using AI, control employee access, and govern organizational AI usage.

It combines Retrieval-Augmented Generation (RAG), document lifecycle management, role-based access control, AI token governance, and intelligent model routing in one centralized platform.

## Problem Statement

Organizations often face challenges with scattered documentation, information accessibility, document version management, access control, and the cost of AI adoption.

KnowledgeHub AI addresses these challenges through secure document management and AI-powered knowledge discovery.

## Key Features

### 1. Enterprise Security & Access Control
- Five roles: Super Admin, Department Manager, Knowledge Editor, Employee, and Guest.
- JWT authentication and Spring Security.
- Granular document and AI permissions.
- Email-based employee onboarding.
- Temporary document-sharing links and audit tracking.

### 2. Document Lifecycle & Version Management
- Document upload, publishing, and expiration.
- Multiple document versions and version comparison.
- Active document version selection.
- AI-assisted document testing before publishing.
- Vector index synchronization.

### 3. RAG-Powered Knowledge Discovery
- Context-aware AI question answering.
- Permission-aware document retrieval.
- Source references and retrieved-chunk analysis.
- Configurable LLM and embedding models.

### 4. AI Governance & Token Management
- Individual and bulk employee token allocation.
- Monthly token quotas and consumption tracking.
- Emergency token requests and administrative approval.
- AI budgets, usage limits, and response-token controls.

### 5. Intelligent Model Routing & Cost Analytics
- Fast and Advanced model routing.
- Automatic escalation based on query complexity.
- Model-wise and department-wise usage analytics.
- Semantic caching and cost monitoring.

### 6. Event-Driven Processing & AI Observability
- Kafka-based asynchronous announcement processing.
- Redis-based caching and API rate limiting.
- AI retrieval and generation performance monitoring.
- Knowledge gap detection and answer-quality analysis.

## Technology Stack

| Layer              |           Technologies             |
|--------------------|------------------------------------|
| Backend            | Java, Spring Boot, Spring Security |
| Frontend           | React                              |
| Database           | PostgreSQL                         |
| AI Service         | Python, FastAPI                    |
| AI Framework       | LangChain, RAG                     |
| LLM Integration    | Groq                               |
| Vector Database    | ChromaDB                           |
| Caching            | Redis                              |
| Event Streaming    | Apache Kafka                       |
| Authentication     | JWT, RBAC                          |

## Architecture

See [ARCHITECTURE.md](ARCHITECTURE.md) for the system architecture and component responsibilities.

## Application Screenshots

See the `screenshots/` directory for application screenshots covering authentication, AI question answering, document management, and administration.

## Project Demonstration

Project Demo Video Link - https://drive.google.com/file/d/1c8NMQ13KS6IQ2DHptoisM9ftz8lutBE3/view?usp=drivesdk

## Engineering Highlights

- Integration of independently running Spring Boot and FastAPI services.
- Permission-aware AI document retrieval.
- Employee-level AI token governance.
- Intelligent model routing and usage controls.
- Document version management and vector index synchronization.
- Event-driven announcement processing using Kafka.

## Project Status

Developed as an individual engineering project.

**Source Code:** Private. This repository is a public project showcase containing documentation, architecture, and selected screenshots.

For technical discussions or project walkthroughs, feel free to connect with me on LinkedIn.
