# Doc2KG Backend specification

This document outlines the design and implementation of the **Doc2KG Backend**, a Node.js API for converting documents into a structured knowledge graph stored in Neo4j.

---

## Overview

The Doc2KG Backend provides a REST API to:
- Upload PDF documents (via file or URL)
- Extract plain text and page images
- Store and retrieve document metadata and content
- Build and update a knowledge graph based on document structure and content

---

## API Routes

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/documents` | Returns a JSON array of all `:Document` nodes |
| `GET` | `/document/:id` | Returns JSON of a specific `:Document` node |
| `POST` | `/document` | Creates a new `:Document` from a PDF or URL |
| `GET` | `/document/:id/plaintext` | Returns plain text from `.txt` file |
| `UPDATE` | `/document/:id/plaintext` | Updates plain text in `.txt` file |
| `GET` | `/document/:id/pdf` | Returns PDF file as data stream |
| `GET` | `/document/:id/page/:page` | Returns PNG of a specific page |
| `DELETE` | `/document/:id` | Deletes all graph data and files |
| `GET` | `/document/:id/graph` | Returns JSON graph data of the document tree |
| `UPDATE` | `/document/:id/graph` | Triggers Graph Data Workflow for the document |

---

## Core Principles

1. **Unique Document ID**  
   - Generated from PDF file hash sum
   - Used as the filename in MinIO and as `doc-id` in Neo4j

2. **Consistent Node Properties in Neo4j**  
   - Every node has a `doc-id` property
   - Every node has `text` and `embedding` properties

3. **Indexing**  
   - Full-text index on `text` property
   - Vector index on `embedding` property

---

## ⚙️ Workflows

### 1. Create Document Workflow  
Triggered via `POST /document`

**Step 1 – Store files in MinIO**  
Save using the `<id>` as base name:
- `<id>.pdf` – original PDF
- `<id>.txt` – extracted plain text
- `<id>.<page-number>.png` – PNG images per page

**Step 2 – Create root node in Neo4j**  
Create a `:Document` node with:
- `doc-id` – PDF hash sum
- `text` – metadata extracted via LLM (title, author, date, ISBN, etc.)
- `embedding` – **LLM-generated embedding of `text` using a local Ollama service**
- `url` – optional source URL
- `pages` – total page count

---

### 2. Graph Data Workflow  
Triggered via `UPDATE /document/:id/graph`

**Step 1 – Parse plain text into nodes**  
From the `.txt` file, create linked nodes starting from the root `:Document`.  
Node labels include:

| Label | Description |
|-------|-------------|
| `Section` | Breaks text into sections |
| `Information` | General content not fitting other categories |
| `Requirement` | Mandatory instructions (contains "shall" or "must") |
| `Guidance` | Recommended methods (contains "should") |
| `Definition` | Defines a term |
| `Reference` | Reference to another document or URL |

**Step 2 – Manual text formatting**  
- Split text into blocks using blank lines
- Each block = one node
- First block contains root metadata
- Each block starts with a manually added label tag
- `:Section` nodes organize hierarchy; all other nodes link from root or a section

---

## Technology Stack

- **Backend:** Node.js
- **Graph Database:** Neo4j
- **File Storage:** MinIO
- **Text/Image Extraction:** PDF processing libraries
- **Metadata/Embedding Extraction:** LLM integration via **local Ollama service**

---

## LLM & Embeddings

- **Embedding Generation:**  
  Text embeddings are generated using a **local Ollama service**, ensuring privacy and avoiding external API dependencies.

- **Metadata Extraction:**  
  Document metadata (title, author, date, etc.) is also extracted using the same local LLM via Ollama.

---

## File Naming Convention

All stored files follow:
```
<id>.pdf
<id>.txt
<id>.<page-number>.png
```
Where `<id>` = hash of the PDF file.

---

## Notes

- PNG images are generated for each PDF page for preview purposes.
- Graph updates require manual text block labeling in the `.txt` file.
- Embeddings are generated automatically via **local Ollama** for semantic search support.
