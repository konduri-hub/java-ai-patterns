# java-ai-patterns

Curated, standalone Spring AI + LangChain4j patterns for Java developers.

Each pattern lives in its own package with a runnable `main` method and a README explaining
**why** the pattern matters — not just what it does.

---

## Patterns

| Package | Pattern | Framework | Why it matters |
|---------|---------|-----------|---------------|
| `basicchat` | Simple ChatClient / ChatLanguageModel | Spring AI + LangChain4j | Foundation of all LLM interactions |
| `structuredoutput` | BeanOutputConverter / typed Java records | Spring AI | Eliminates free-text parsing; interview gold |
| `embeddings` | EmbeddingClient + cosine similarity | Spring AI | Foundation of RAG and semantic search |
| `rag` | Retrieval-Augmented Generation end-to-end | Spring AI + LangChain4j | #1 enterprise AI pattern in 2026 |
| `tooluse` | FunctionCallback / @Tool annotation | Spring AI + LangChain4j | Enables agents to call real code |
| `streaming` | Streaming ChatClient responses | Spring AI | Required for real-time UX |

---

## Prerequisites

- Java 21 (Temurin)
- `OPENAI_API_KEY` environment variable set

## Running a Pattern

Each package contains a `main` method — run directly from your IDE or:

```bash
export OPENAI_API_KEY=sk-...
mvn spring-boot:run -Dstart-class=com.javaaipatterns.basicchat.BasicChatExample
```

---

> Built as a companion to [ClinicalAssist](https://github.com/YOUR_USERNAME/clinicalassist) —
> a production-grade healthcare AI system using these exact patterns.
