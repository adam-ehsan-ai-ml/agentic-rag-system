# Agentic RAG System

I built this system to answer questions over large, messy document collections where a single retrieval pass kept missing the context that actually mattered. Instead of treating retrieval as one step, I broke it into a small team of agents that plan, search, check their own work, and only then write an answer.

This repo is a clean write-up of the design I used in production work. I have left out client code and data, but the architecture, trade-offs, and lessons are the real ones.

## What I built

- A LangGraph workflow with separate nodes for query planning, retrieval, grading, rewriting, and answer generation, so I could debug and improve each step on its own.
- Hybrid retrieval that combines dense vector search with keyword search, because product names, codes, and exact phrases still matter in enterprise documents.
- Semantic chunking that splits documents on meaning and structure rather than a fixed character count, which kept tables and related paragraphs together.
- Query rewriting when the first search came back weak. The system reformulates the question, searches again, and compares what it found instead of giving up or guessing.
- Reranking of the candidate passages before generation, so the model sees the most relevant evidence first and the prompt stays focused.
- Grounding checks that tie the final answer back to retrieved passages and make it easier to spot unsupported claims.

## Architecture

```text
User question
     |
     v
Query planner  ->  decides what to search for and how to split the question
     |
     v
Hybrid retrieval  ->  vector search (Pinecone / pgvector) + keyword search
     |
     v
Reranker  ->  reorders passages by relevance to the actual question
     |
     v
Grader  ->  is the evidence good enough?
     |            |
     | yes        | no
     v            v
Answer with    Query rewriting -> search again
citations
```

## Stack

- **Orchestration:** LangGraph, Python
- **Vector stores:** Pinecone and pgvector, depending on where the data already lived
- **Retrieval:** dense embeddings, keyword/BM25-style search, hybrid fusion, cross-encoder reranking
- **Ingestion:** document parsing, semantic chunking, metadata extraction, embedding pipelines
- **Serving:** FastAPI-style service layer with logging and tracing around each agent step

## Design choices I would defend

**Why agents instead of one chain?** A single chain is easier to demo and harder to fix. When an answer was wrong, I needed to know whether planning, retrieval, or generation failed. Separate nodes gave me that visibility.

**Why hybrid retrieval?** Pure vector search was good at meaning and bad at exact terms. Adding keyword search fixed a whole class of embarrassing misses.

**Why rerank?** Retrieval optimizes for recall; the answer needs precision. Reranking a larger candidate set was one of the cheapest quality wins I found.

## What I learned

- Most RAG problems are data and chunking problems wearing a model costume. I spent more time on ingestion quality than on prompts.
- Evaluation has to be built early. I kept a set of real questions with expected sources so changes to chunking or reranking could be measured, not argued about.
- Latency is a budget. Every extra agent step has to earn its place, which is why the grader only triggers a rewrite when the evidence is genuinely weak.
- Users trust answers they can check. Citations and visible sources did more for adoption than any model upgrade.

## Background

I have led delivery of 8-12 enterprise AI/ML solutions used by 1,500+ users, working with teams of 6-8 engineers. This design comes from that work, cleaned up so I can share it openly.

## Contact

Adam Ehsan - Sacramento, CA (remote, US)
LinkedIn: https://www.linkedin.com/in/adam-ehsan-840914451
Email: adamehsan62@gmail.com
