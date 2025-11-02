# VeriBIM-KG Wiki

Welcome to the official wiki for the VeriBIM-KG project. This project aims to build an integrated Knowledge Graph system that connects BIM data and technical documentation, providing a **Knowledge Layer for a Compliance Dimension in BIM**.

## Overview

*   [Home](https://github.com/vasilnedev/VeriBIM-KG/wiki)

---

## Home

**VeriBIM-KG** is an integrated knowledge graph system designed to connect Building Information Modelling (BIM) data and technical project documentation with intelligent querying, verification, and contextual reasoning powered by Large Language Models (LLMs).

**Core Objective:** To provide a **Knowledge Layer for a Compliance Dimension in BIM**, enabling automated checks and intelligent insights against project requirements.

The development is planned in four distinct phases to ensure a structured and modular approach.

---

## Project Vision & Goals

The primary goal of VeriBIM-KG is to bridge the gap between unstructured project documentation (like PDF specs) and structured BIM data (IFC models). By creating a unified knowledge graph, the system will:

*   **Automate Compliance Checking:** Automatically verify that a BIM model adheres to the technical requirements outlined in project documentation.
*   **Enable Intelligent Querying:** Allow users to ask complex, natural language questions about the project (e.g., "Are all the doors on the second floor fire-rated as required?").
*   **Provide Contextual Reasoning:** Use LLMs to reason over the connected data, providing explanations, identifying conflicts, and suggesting resolutions.
*   **Create a Single Source of Truth:** Unify BIM data and project requirements into an interconnected knowledge graph, breaking down data silos.

For a deeper dive into the motivation and technical foundation behind this project, please see the blog post: **[VeriBIM: Towards a Verified BIM Knowledge Graph](https://nedev.digital/blog/posts/veribim-dev)** on [nedev.digital/blog](https://nedev.digital/blog).

---

## Development Phases

The project development is organized into four main phases.

### Phase 1: Core Infrastructure
*Focus: Establishing the foundational, containerized platform.*
- **Define system architecture.**
- **Deploy base data layer (Neo4j, MinIO).**
    - Set up Neo4j container as the central graph database.
    - Deploy MinIO container for secure file storage of PDFs and IFCs.
- **Implement Apache Tika microservice.**
    - Containerize Apache Tika for PDF text and metadata extraction.
- **Develop and deploy the Base App API Gateway.**
    - Build the reverse proxy/API gateway to manage routing and access for all future services.

*(Link to detailed Phase 1 tasks and milestones)*

### Phase 2: Pipeline Implementation
*Focus: Building the core data ingestion engines.*
- **Implement core PDF-to-KG pipeline.**
    - Develop backend service to ingest PDFs from MinIO, use Tika for parsing, and apply logic to extract semantic triples for storage in Neo4j.
- **Implement core IFC-to-KG pipeline.**
    - Develop backend service to parse IFC files, extract entities and relationships, and map them into the Neo4j graph structure.

*(Link to detailed Phase 2 tasks and milestones)*

### Phase 3: Intelligence & Interface
*Focus: Adding the "intelligent" layer and user-facing components.*
- **Integrate GraphRAG chat interface with external LLMs.**
    - Develop the backend for the chat application, integrating with LLM APIs (e.g., OpenAI, Anthropic) for RAG-based querying.
    - Implement graph traversal and context retrieval logic.
- **Develop front-end applications for pipelines.**
    - Build user interfaces for uploading documents, monitoring pipeline status, and interacting with the GraphRAG chat.

*(Link to detailed Phase 3 tasks and milestones)*

### Phase 4: Production Readiness
*Focus: Polishing the system for real-world use.*
- **Implement comprehensive documentation.**
    - Finalize user guides, API documentation, and operational runbooks.
- **Set up CI/CD workflows.**
    - Automate testing, building, and deployment processes.
- **Performance tuning and security hardening.**
    - Optimize database queries and API response times.
    - Conduct security reviews and implement best practices.

*(Link to detailed Phase 4 tasks and milestones)*

## System Architecture

*(This page would contain the detailed architecture diagram and explanation from the original README, showing the Base App, Frontend/Backend containers, and connections to Neo4j, MinIO, and Tika.)*

VeriBIM-KG is built on a **modular, containerised architecture** using Docker. All components are isolated and communicate through well-defined APIs, routed through a central API Gateway (the Base App).

**Key Components:**
*   **Base App (API Gateway):** The single entry point for all traffic.
*   **Backend Containers:** Host the business logic for each pipeline (PDF, IFC, Chat).
*   **Frontend Containers:** Provide the user interface.
*   **Neo4j:** The central graph database.
*   **MinIO:** Object storage for files.
*   **Apache Tika:** Microservice for PDF parsing.

## Data Pipelines

*(This page would provide a deep dive into the three main pipelines)*

1.  **PDF-to-KG Pipeline:** Transforms unstructured text from technical specifications into a structured knowledge graph of requirements.
2.  **IFC-to-KG Pipeline:** Extracts entities, properties, and spatial relationships from BIM models and maps them into the graph.
3.  **GraphRAG Chat Pipeline:** Provides a natural language interface for querying the unified knowledge graph, using LLMs to generate contextual answers.

## API Gateway (Base App)

*(This page would detail the role, configuration, and endpoints of the Base App)*

The **Base App** is a critical infrastructure component that acts as a reverse proxy and API Gateway. It provides:
*   A unified access point for all services.
*   Request routing (e.g., `/chat/*` -> chat backend).
*   Centralized management of authentication, CORS, and load balancing.

## Deployment Guide

*(This page would provide instructions for developers to get the system running)*

The system is designed for containerized deployment using **Docker Compose**.

**Quick Start:**
1.  Clone the repository.
2.  Ensure Docker and Docker Compose are installed.
3.  Run `docker-compose up -d` to start the core infrastructure (Phase 1 services).
4.  Access the services via the Base App port.

For detailed deployment instructions for each phase, please see the specific phase documentation.

---

## References & Links

*   **Project Blog Post:** [VeriBIM: Towards a Verified BIM Knowledge Graph](https://nedev.digital/blog/posts/veribim-dev)
*   **Technologies:** Docker, Neo4j, MinIO, Apache Tika, IFC, GraphRAG, LLM APIs

## License

This project is licensed under the MIT License.
