# Walmart AHL AI Platform

A post-call quality auditor and real-time agent copilot for an enterprise Associate Help Line, integrated with NICE CXone and the MAX Agent desktop.

> **Case study only.** This repository describes the architecture and my contribution. It contains no employer source code, data, call recordings or screenshots.

**Portfolio write-up:** [saravanashrutheesh.me/project/walmart-ahl-ai-platform](https://saravanashrutheesh.me/project/walmart-ahl-ai-platform/) · **Built by** [Saravana Shrutheesh M](https://saravanashrutheesh.me/)

## What it does

- **Post-call quality auditor:** scores finished calls against the quality policy and explains each finding.
- **Real-time agent copilot:** surfaces suggested answers and knowledge cards to the agent during the call.
- **Contact-centre integration:** works with NICE CXone and the MAX Agent desktop.

## Architecture (high level)

```mermaid
graph LR
    A[NICE CXone call events] --> B[Redis Streams]
    B --> C[FastAPI services]
    C --> D[Tier 1 LLM: intent classification]
    D --> E[Tier 2 LLM: card generation]
    C --> F[FAISS knowledge retrieval]
    F --> E
    E --> G[MAX Agent desktop cards]
    C --> H[Post-call auditor]
```

- **Two-tier LLM pipeline:** a fast model classifies intent, and a stronger model generates the card shown to the agent.
- **Local retrieval:** knowledge-base articles are embedded with sentence-transformers and searched with FAISS, so answers stay grounded in approved content.
- **Streaming backbone:** Redis Streams carry call events between services.

## Stack

GPT-4o-mini, Claude Sonnet, FastAPI, Redis Streams, FAISS, sentence-transformers, NICE CXone.
