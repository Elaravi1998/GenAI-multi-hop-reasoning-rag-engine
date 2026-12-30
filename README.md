# Multi-Hop Reasoning RAG Engine

A Python OOP project that answers complex questions through multiple reasoning and retrieval steps. It decomposes questions into sub-questions, retrieves relevant evidence, uses previous-hop context to guide subsequent retrieval, and generates evidence-backed answers.

## Features

- Multi-hop question decomposition
- Sequential document retrieval
- Context-aware query construction
- Evidence collection from multiple documents
- Multi-step reasoning trace
- Evidence-based answer composition
- Source document identification
- Retrieval evaluation
- JSON result export
- CSV evaluation report

## Project Structure

```text
multi-hop-reasoning-rag-engine/
├── multi_hop_reasoning_rag_engine.ipynb
├── README.md
└── requirements.txt
```

## Installation

```bash
python -m venv .venv
pip install -r requirements.txt
```

## Run the Notebook

```bash
jupyter notebook multi_hop_reasoning_rag_engine.ipynb
```

## Architecture

1. Question Decomposer – Breaks complex questions into smaller sub-questions.
2. Retriever – Retrieves relevant documents for each reasoning hop.
3. Query Builder – Uses previous-hop evidence to improve subsequent queries.
4. Multi-Hop RAG Engine – Orchestrates sequential retrieval.
5. Answer Composer – Produces answers supported by retrieved evidence.
6. Evaluation Engine – Measures basic retrieval performance.

## Evaluation

- Retrieval hit rate
- Expected document matching
- Evidence coverage
- Multi-hop retrieval trace

## Generated Outputs

- multi_hop_rag_result.json
- multi_hop_retrieval_evaluation.csv

## Technology Stack

- Python
- Python OOP
- Jupyter Notebook
- Pandas
- JSON
- Dataclasses
- Regular Expressions

## Future Enhancements

- LangChain integration
- LangGraph multi-hop reasoning workflow
- Hugging Face embeddings
- OpenAI-compatible LLM integration
- FAISS or ChromaDB vector database
- Hybrid search and reranking
- Query rewriting
- Source-level citations
- Hallucination detection
- Retrieval evaluation using Recall@K and MRR

## Limitations

This initial implementation uses rule-based question decomposition, lexical retrieval, and template-based answer composition. It does not connect to an external LLM or vector database. Its synthetic benchmark and illustrative confidence score are not production performance measurements.
