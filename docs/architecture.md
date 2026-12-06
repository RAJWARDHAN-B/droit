# Architecture

## System overview

```mermaid
flowchart LR
    User[User] --> Web[Next.js web app]
    Web --> Client[Typed API client]
    Client --> API[FastAPI REST API /api/v1]

    subgraph Backend[FastAPI application]
        API --> Routes[Versioned API routes]
        Routes --> Auth[Authentication and role checks]
        Routes --> Services[Workflow services]
        Services --> Ingest[Document ingestion]
        Services --> Query[Query and conversation]
        Services --> Draft[Drafting and summaries]
        Services --> Settings[Settings and audit]

        Ingest --> Extract[Extract text and metadata]
        Extract --> PII[Anonymize PII and encrypt mappings]
        PII --> Chunk[Chunk and assess risk]
        Chunk --> Embed[Embed and index]

        Query --> Retrieve[Organization-scoped hybrid retrieval]
        Retrieve --> Fuse[Cosine + BM25, reciprocal-rank fusion]
        Fuse --> Rerank[Cross-encoder reranking]
        Rerank --> Generate[Generate grounded answer and citations]
        Draft --> GenerateDraft[Generate draft clauses]
    end

    subgraph Data[Persistence]
        DB[(PostgreSQL<br/>organizations, users, documents,<br/>chunks, jobs, mappings, drafts,<br/>settings, conversations, audit)]
        Files[(Local document storage<br/>original, extracted, anonymized)]
        Vectors[(Qdrant<br/>organization-scoped vectors)]
    end

    Ingest --> Files
    PII --> Files
    PII --> DB
    Chunk --> DB
    Embed --> Vectors
    Services <--> DB
    Retrieve --> DB
    Retrieve --> Vectors

    Generate --> LLM[Configured LLM provider<br/>Groq / OpenAI / Anthropic / Ollama]
    GenerateDraft --> LLM
    Generate --> Query
    GenerateDraft --> Draft
    Query -->|aliases by default;<br/>explicit authorized reveal is audited| API
    Draft --> API

    classDef store fill:#f4f4f5,stroke:#52525b,color:#18181b
    class DB,Files,Vectors store
```

## Data flows and boundaries

- **Document ingestion:** supported files are extracted, PII is replaced with aliases, and encrypted mappings are retained. The anonymized text is risk-scored, chunked, stored in PostgreSQL, and indexed in Qdrant; source and derived files are stored locally.
- **Question answering:** retrieval loads only the current organization's chunks, combines lexical BM25 and Qdrant vector rankings, fuses the rankings, and reranks candidates before sending context to the configured model provider. Answers include citations.
- **Drafting and summaries:** workflow services use the configured model provider to generate content; drafts, versions, and related metadata are persisted in PostgreSQL.
- **Privacy and authorization:** responses use aliases by default. Restoring original values requires an explicit request by an analyst or admin, and the reveal is audited. API and data access remain organization-scoped.

PostgreSQL stores organizations, users, documents, chunks, encrypted PII mappings, processing jobs, LLM settings, conversations, drafts, and audit logs. Qdrant stores vectors. Local disk stores source and derived document files.

Redis, worker queues, streaming, agents, and MCP are deferred infrastructure rather than required request-path dependencies.
