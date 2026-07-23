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

LLM

↓

Final Answer
