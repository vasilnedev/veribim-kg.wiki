# VeriBIM-KG Wiki

Welcome to the official wiki for the VeriBIM-KG project. This project aims to build an integrated Knowledge Graph system that connects BIM data and technical documentation, providing a **Knowledge Layer for a Compliance Dimension in BIM**.

## Overview

*   [Home](https://github.com/vasilnedev/VeriBIM-KG/wiki)
*   [Phase 1 Completion](https://github.com/vasilnedev/veribim-kg/releases/tag/Phase-1)
*   [Phase 2 - Doc2KG Backend](https://github.com/vasilnedev/veribim-kg/wiki/Phase-2-%E2%80%90-Doc2KG-Backend)
*   [Phase 2 - Doc2KG User's Guide](https://github.com/vasilnedev/veribim-kg/wiki/Phase-2-%E2%80%90Doc2KG-User's-Guide)

---

## Home

**VeriBIM-KG** is an integrated Knowledge Graph system designed to connect Building Information Modelling (BIM) data and technical project documentation with intelligent querying, verification, and contextual reasoning powered by Large Language Models (LLMs).

**Core Objective:** To provide a **Knowledge Layer for a Compliance Dimension in BIM**, enabling automated checks and intelligent insights against project requirements. The project vision is articulated in Vasil Nedev's blog article [Envisioning veribim-kg: The Knowledge Layer for Construction Compliance](https://nedev.digital/blog/posts/veribim-kg).

The development is planned in distinct phases to ensure a structured and modular approach.

---

## Development Phases

### Phase 1: Scaffolding Repositories and Containers
*Focus: Establishing the foundational, containerised platform.*
- **Define system architecture** – Set up a Git repository and main folder structure
- **Create Docker Compose YAML** to deploy the following containers:
- **Base data layer (Neo4j, MinIO)**
    - Set up Neo4j container as the central graph database
    - Deploy MinIO container for secure file storage of PDFs and IFC files
- **Apache Tika microservice**
    - Containerise Apache Tika for PDF text and metadata extraction
- **Develop and deploy the Base App API Gateway**
    - Build the reverse proxy/API gateway to manage routing and access for all future services

### Phase 2: PDF-to-KG Pipeline Implementation
*Focus: Building the components to store and transform technical documentation into Knowledge Graph*
- **Technical documentation file repository**
    - Develop front-end and back-end containers to manage PDF CRUD operations in MinIO
    - Use Tika for parsing plain text
- **Knowledge ingestion**
    - Provide UI for cleansing plain text input and marking nodes and relationships
    - Generate text embedding ingestion into Neo4j
    - Create/update vector and full-text indexes

### Phase 3: IFC-to-KG Pipeline Implementation
*Focus: Building the components to store and transform BIM models into Knowledge Graph*
- *To be defined...*

### Phase 4: GraphRAG Chat Application
*Focus: Building the components to transform user queries into Cypher and retrieve context from the Knowledge Graph*
- *To be defined...*

### Phase 5: Production Readiness
*Focus: Polishing the system for real-world use*
- *To be defined...*

## System Architecture

VeriBIM-KG is built on a **modular, containerised architecture** using Docker. All components are isolated and communicate through REST APIs, routed through a central API Gateway (the Base App).

**Key Components:**
*   **Base App (API Gateway):** The single entry point for all traffic
*   **Backend Containers:** Host the business logic for each pipeline (PDF, IFC, Chat)
*   **Frontend Containers:** Provide the user interface
*   **Neo4j:** The central graph database
*   **MinIO:** Object storage for files
*   **Apache Tika:** Microservice for PDF parsing

## Deployment Guide

The system is designed for containerised deployment using **Docker Compose**.

**Quick Start:**
1.  Clone the repository
2.  Ensure Docker and Docker Compose are installed
3.  Run `docker-compose up -d` to start the core infrastructure (Phase 1 implementation)
4.  Access the services via the Base App port

For detailed deployment instructions for each phase, please see the specific phase documentation.

---

## References & Links

*   **Project Blog Post:** [VeriBIM: Towards a Verified BIM Knowledge Graph](https://nedev.digital/blog/posts/veribim-dev)
*   **Technologies:** Docker, Neo4j, MinIO, Apache Tika, IFC, GraphRAG, LLM APIs

## License

This project is licensed under the MIT License.

---

© 2025 VeriBIM Project – Developed by [Vasil Nedev](https://nedev.digital)