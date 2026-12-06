# Private AI Operational Knowledge Base — Reference Architecture

Reference architecture for transforming scattered IT documentation (Word, PDFs, SharePoint, Teams, wikis, and runbooks) into a **private, searchable AI Knowledge Base** with exact source citations.

---

### Architecture Overview (100% Data Sovereignty)

```mermaid
flowchart LR
    A["Searchable Docs (.md, .txt, .docx, PDF)"] --> B["Curation & Taxonomy"]
    B --> C["Semantic Indexing (ChromaDB / DuckDB / PostgreSQL)"]
    C --> D["Private LLM Runtime (Docker + Ollama / Azure OpenAI)"]
    D --> E["Operations Assistant (Open WebUI + Source Citations)"]
```
