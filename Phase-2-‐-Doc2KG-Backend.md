# Doc2KG Backend Specification

This document describes the design and implementation of the **Doc2KG Backend**, a Node.js API for converting documents into a structured **Knowledge Graph (KG)** stored in Neo4j.

---

# Overview

The Doc2KG Backend provides a REST API to:

* Upload PDF documents (via file or URL)
* Extract plain text and page images from PDFs
* Store and retrieve document metadata and content
* Define extraction ranges for document processing
* Build and update a knowledge graph based on document structure and content

---

# API Routes

| Method | Endpoint                                  | Description                                                                                                                                                                                                                                       |
| ------ | ----------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `POST` | `/doc2kg-backend/document`                | Create a new document. Accepts two inputs in the request body: `file` (PDF document) and `url`. If no file is attached, the system attempts to download the PDF from the provided URL. The URL is always stored as the document source reference. |
| `GET`  | `/doc2kg-backend/document/:id`            | Returns metadata for a specific document.                                                                                                                                                                                                         |
| `GET`  | `/doc2kg-backend/document/:id/plaintext`  | Returns the document plain text stored in the `.txt` file.                                                                                                                                                                                        |
| `PUT`  | `/doc2kg-backend/document/:id/plaintext`  | Updates the document plain text using the request body.                                                                                                                                                                                           |
| `GET`  | `/doc2kg-backend/document/:id/ranges`     | Returns the stored extraction ranges for the document.                                                                                                                                                                                            |
| `PUT`  | `/doc2kg-backend/document/:id/ranges`     | Updates extraction ranges using the request body.                                                                                                                                                                                                 |
| `GET`  | `/doc2kg-backend/document/:id/pdf`        | Returns the original PDF file as a data stream.                                                                                                                                                                                                   |
| `GET`  | `/doc2kg-backend/document/:id/page/:page` | Returns a PNG image of a specific page.                                                                                                                                                                                                           |
| `PUT`  | `/doc2kg-backend/document/:id/extract`    | Triggers text extraction from the PDF using the ranges stored on the server.                                                                                                                                                                      |
| `GET`  | `/doc2kg-backend/document/:id/graph`      | Returns the document knowledge graph as JSON.                                                                                                                                                                                                     |
| `PUT`  | `/doc2kg-backend/document/:id/graph`      | Generates graph data from the saved plain text. Accepts options in the request body, e.g. `{"importInDB": true, "createEmbeddings": true}`.                                                                                                       |
| `GET`  | `/doc2kg-backend/documents`               | Returns a list of all stored documents.                                                                                                                                                                                                           |

---

# Core Principles

## 1. Unique Document ID

Each document is assigned a unique identifier:

* Generated from the **hash of the PDF file**
* Used as:

  * the **file base name in MinIO**
  * the **`doc-id` property in Neo4j**

---

## 2. Consistent Node Properties in Neo4j

Every node stored in Neo4j includes:

* `doc-id` — identifier linking nodes to the source document
* `text` — the textual content of the node
* `embedding` — vector embedding of the text content

---

## 3. Indexing

Neo4j indexing supports efficient search and semantic queries:

* **Full-text index** on the `text` property
* **Vector index** on the `embedding` property

---

# ⚙️ Workflows

## 1. Document Creation Workflow

Triggered via:

```
POST /doc2kg-backend/document
```

### Step 1 – Store Files in MinIO

Files are stored using the document `<id>` as the base name.

Stored files include:

```
<id>.pdf
<id>.txt
<id>.<page-number>.png
```

Where:

* `<id>.pdf` – original PDF
* `<id>.txt` – extracted plain text
* `<id>.<page-number>.png` – PNG image for each page

---

### Step 2 – Create Root Node in Neo4j

A `:Document` node is created containing:

| Property    | Description                                                    |
| ----------- | -------------------------------------------------------------- |
| `doc-id`    | Hash of the PDF file                                           |
| `text`      | Metadata extracted via LLM (title, author, date, ISBN, etc.)   |
| `embedding` | LLM-generated embedding of `text` using a local Ollama service |
| `url`       | Optional source URL                                            |
| `pages`     | Total number of pages in the document                          |

---

## 2. Text Extraction Workflow

Triggered via:

```
PUT /doc2kg-backend/document/:id/extract
```

The system extracts text from the PDF using **predefined page ranges**.

These ranges allow:

* removal of boilerplate text (headers, footers, etc.)
* correct handling of multi-column layouts
* targeted extraction of relevant content

The extracted text is saved to:

```
<id>.txt
```

---

## 3. Graph Generation Workflow

Triggered via:

```
PUT /doc2kg-backend/document/:id/graph
```

Optional request body parameters:

```json
{
  "importInDB": true,
  "createEmbeddings": true
}
```

### Step 1 – Parse Plain Text into Nodes

The `.txt` file is parsed into graph nodes.

The parsing rules are:

* Text is split into **blocks separated by blank lines**
* Each block represents **one node**
* The first block contains the **document root**
* Each block starts with a **manually defined label**

Example node labels include:

| Label         | Description                                                   |
| ------------- | ------------------------------------------------------------- |
| `Section`     | Organises document hierarchy                                  |
| `Information` | General informational content                                 |
| `Requirement` | Mandatory statements (typically containing "shall" or "must") |
| `Guidance`    | Recommended practices (typically containing "should")         |
| `Definition`  | Definition of a term                                          |
| `Reference`   | Reference to another document or source                       |

---

### Step 2 – Graph Construction

Nodes are linked according to their **hierarchical structure**.

* `:Section` nodes define the structural hierarchy
* Other nodes are attached either to the **root document node** or to a **section node**

If enabled:

* **Embeddings are generated**
* **Nodes are imported into Neo4j**

---

# Technology Stack

| Component               | Technology               |
| ----------------------- | ------------------------ |
| Backend                 | Node.js                  |
| Graph Database          | Neo4j                    |
| File Storage            | MinIO                    |
| Text & Image Extraction | PDF processing libraries |
| LLM Integration         | Local Ollama service     |

---

# LLM and Embeddings

## Embedding Generation

Text embeddings are generated using a **local Ollama service**, which provides:

* semantic vector representations
* support for semantic search in Neo4j
* no external API dependencies

---

## Metadata Extraction

Document metadata such as:

* title
* author
* publication date
* ISBN

is extracted using the same local LLM service.

---

# File Naming Convention

All stored files follow the naming format:

```
<id>.pdf
<id>.txt
<id>.<page-number>.png
```

Where:

```
<id> = hash of the PDF file
```

---

# Notes

* PNG images are generated for every PDF page to support preview functionality.
* Extraction ranges are stored separately and applied during the text extraction workflow.
* Graph generation requires **manual block labelling** in the `.txt` file.
* Embeddings are generated automatically using **local Ollama** when enabled.

