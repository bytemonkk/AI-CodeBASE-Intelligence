# **Convert a GitHub repository into knowledge that an LLM can reason over.**


# **Architecture**
START

↓
Repository Index Request

↓
Crawler

↓
Language Detection

↓
AST Parsing

↓
AST Chunking

↓
Metadata Extraction

↓
Embeddings

↓
Store in Qdrant

↓

Store Relationships in Neo4j

↓

Store Repo Information in PostgreSQL

↓

Cache in Redis

====================

User asks Question

↓

LangGraph

↓

Intent Classification

↓

Hybrid Retrieval

↓

Reranker

↓

Graph Augmentation

↓


**what makes my project different from a normal RAG chatbot.**


Git Repository
      │
      ▼
Repository Crawler 
      │
      ▼
Language Detector
      │
      ▼
Tree-sitter AST Parser
      │
      ▼
AST Chunker
      │
      ▼
Embeddings
      │
      ▼
Retriever
      │
      ▼
LLM

LLM

↓

Final Answer


**The AST Parser is where your system starts understanding code structure instead of treating code as plain text.**

**✅ Crawler (Done)
✅ Language Detector (Done)
✅ AST Parser (Current version is good enough)
➡️ AST Chunker (next)
Embeddings
Qdrant
Retrieval
Neo4j integration
Agent orchestration**


**left with proper chunking and Then I'm done**


**preprocessing of the data is the crucial thing of the project dobby..!**
**will update soon dobby..!**

****will update soon dobby..!***
