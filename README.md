<p align="center"><img src="docs/portfolio-banner.svg" alt="RAG PDF Chatbot & LLMOps — system overview" width="100%"></p>
<p align="center">
  <img alt="LangChain" src="https://img.shields.io/badge/LangChain-0f3452?style=for-the-badge">
  <img alt="ChromaDB" src="https://img.shields.io/badge/ChromaDB-0f3452?style=for-the-badge">
  <img alt="Groq" src="https://img.shields.io/badge/Groq-0f3452?style=for-the-badge">
  <img alt="LangSmith" src="https://img.shields.io/badge/LangSmith-0f3452?style=for-the-badge">
  <img alt="Gradio" src="https://img.shields.io/badge/Gradio-0f3452?style=for-the-badge">
</p>
<p align="center"><a href="#system-at-a-glance"><img alt="Explore" src="https://img.shields.io/badge/EXPLORE-SYSTEM-0f766e?style=for-the-badge"></a> <a href="#project-navigation"><img alt="Source" src="https://img.shields.io/badge/BROWSE-SOURCE-2563eb?style=for-the-badge"></a> <a href="https://github.com/VamshiKrishnaMacha/rag-llmops-pdf-chatbot/issues"><img alt="Issues" src="https://img.shields.io/badge/OPEN-ISSUES-334155?style=for-the-badge"></a></p>

## From problem to solution

<p align="center"><img src="assets/cinematic-storyboard.svg" width="100%" alt="Ask the document, not the internet. — visual explanation of the problem, mechanism and output"></p>

### The problem

When the answer is contained in a long document, an ordinary language model may lack the relevant text or answer without reliable context. Searching pages manually also takes effort.

### The solution

The notebook indexes PDF chunks using all-MiniLM-L6-v2 embeddings and Chroma, retrieves three relevant chunks, and passes them with the question to a Groq Llama 3.3 model. LangSmith tracing makes the execution path inspectable.

### Understand the mechanism

| Stage | Implementation and interpretation |
|---|---|
| **Ingestion** | PyPDFLoader; CharacterTextSplitter with chunk size 1,000 and overlap 200. |
| **Retrieval** | Persistent Chroma vector store, dense similarity retrieval and k=3. |
| **Generation** | RetrievalQA stuff chain, temperature zero, returned source documents and Gradio interface. |
| **Validation** | Recommended: evaluate retrieval recall, faithfulness, answer relevance and trace latency; no measured benchmark is asserted. |

<p align="center"><a href="RAG_integration_with_llmops.ipynb"><img alt="Notebook" src="https://img.shields.io/badge/Notebook-0f766e?style=for-the-badge"></a> <a href="screenshots/RAG_PDF_ChatBot.png"><img alt="Real interface screenshot" src="https://img.shields.io/badge/Real%20interface%20screenshot-315ca8?style=for-the-badge"></a> <a href="screenshots/Tracing.png"><img alt="Real trace screenshot" src="https://img.shields.io/badge/Real%20trace%20screenshot-334155?style=for-the-badge"></a></p>

*The storyboard is conceptual. The two linked screenshots are existing project artifacts; no claim that all answers are correct is made.*

---

## Engineering case study

<p align="center"><img src="docs/engineering-blueprint.svg" width="100%" alt="Retrieval-Augmented Generation: implementation blueprint and configuration"></p>

A notebook-based retrieval-augmented generation system integrating document ingestion, semantic vector retrieval, context-conditioned generation and LLM observability. The inspected implementation uses all-MiniLM-L6-v2 (not BGE), Chroma, Groq and LangSmith.

<p align="center"><a href="#implementation-evidence"><img src="https://img.shields.io/badge/IMPLEMENTATION-EVIDENCE-0F766E?style=for-the-badge" alt="Implementation evidence"></a> <a href="#validation-and-engineering-roadmap"><img src="https://img.shields.io/badge/VALIDATION-ROADMAP-2563EB?style=for-the-badge" alt="Validation roadmap"></a> <a href="https://github.com/VamshiKrishnaMacha/rag-llmops-pdf-chatbot"><img src="https://img.shields.io/badge/EXPLORE-SOURCE-334155?style=for-the-badge&logo=github" alt="Source repository"></a></p>

### Implementation evidence

| Engineering component | Evidence in repository |
|---|---|
| **Document ETL** | PyPDFLoader → CharacterTextSplitter; 1000-character chunks, 200 overlap |
| **Dense retrieval** | Sentence Transformers all-MiniLM-L6-v2 → persistent Chroma store → top-3 retrieval |
| **Inference orchestration** | RetrievalQA stuff chain with Groq Llama 3.3 70B, temperature 0, returned source documents |
| **Observability** | LangSmith tracing configuration; Gradio interface |

### Validation and engineering roadmap

No benchmarked retrieval recall, faithfulness, latency or production SLA is established. Recommended evaluation: Recall@k, MRR, nDCG, groundedness, answer relevance, latency percentiles, token cost, prompt-injection testing. Rotate any credentials previously embedded in notebooks and use environment variables.

### Technical competencies and search keywords

Retrieval-Augmented Generation (RAG), LLMOps, dense semantic retrieval, document ingestion, embedding models, vector search, vector databases, LangChain, ChromaDB, Sentence Transformers, MiniLM, Groq, Llama 3.3, LangSmith, inference orchestration, context window, provenance, Gradio.

---

## System at a glance

| Plane | Components |
|---|---|
| Ingestion | PDF loading, chunking, MiniLM embeddings |
| Retrieval | Chroma vector store and similarity search |
| Generation | Groq Llama 3.3 via LangChain |
| Observability | LangSmith traces |
| Interface | Gradio |

[Open the notebook](RAG_integration_with_llmops.ipynb) · [View screenshots](screenshots/)

The original screenshots, architecture diagram and detailed workflow are retained below. Keep API keys outside committed notebooks and verify model availability before running.

## Project navigation

```mermaid
flowchart LR
 A["PDF chunks"] --> B["Vector retrieval"] --> C["Grounded response"]
```

[RAG_integration_with_llmops.ipynb](RAG_integration_with_llmops.ipynb) · [screenshots/](screenshots/) · [requirements.txt](requirements.txt) · [LICENSE](LICENSE)

<details open><summary><b>Repository map — selected files</b></summary>

```text
├── RAG_integration_with_llmops.ipynb
├── screenshots/
├── requirements.txt
└── LICENSE
```
</details>

**Keywords:** LangChain · ChromaDB · Groq · LangSmith · Gradio · PDF chunks · Vector retrieval · Grounded response

## Project documentation

# rag-llmops-pdf-chatbot
RAG-based PDF Chatbot built using LangChain, ChromaDB, Hugging Face Embeddings, Groq Llama 3.3, LangSmith Tracing, and Gradio. The system performs document ingestion, chunking, vector embedding generation, similarity search, and contextual question answering over PDF documents while providing observability through LangSmith.


# RAG PDF Chatbot with LLMOps
## Gradio Chatbot Interface

![Gradio Chatbot](screenshots/RAG_PDF_ChatBot.png)

## LangSmith Tracing

![LangSmith Tracing](screenshots/Tracing.png)


## Project Overview

This project implements a Retrieval-Augmented Generation (RAG) chatbot that answers questions from PDF documents using LangChain, ChromaDB, Hugging Face Embeddings, Groq Llama 3.3, LangSmith, and Gradio.

## Features

* PDF Document Loading
* Text Chunking
* Vector Embeddings
* ChromaDB Vector Database
* Similarity Search
* RetrievalQA
* Groq LLM Integration
* LangSmith Tracing
* Gradio Chatbot Interface

## Architecture

<p align="center">
  <img src="screenshots/architecture.png" alt="RAG Chatbot Architecture" width="1000"/>
</p>

### Project Workflow

1. Load PDF using PyPDFLoader
2. Split document into chunks using CharacterTextSplitter
3. Generate embeddings using HuggingFace MiniLM
4. Store embeddings in Chroma Vector Database
5. User asks a question through Gradio/Streamlit
6. Question is converted into embeddings
7. Similarity search is performed in ChromaDB
8. Relevant chunks are retrieved
9. Context and question are sent to Groq Llama 3.3
10. LLM generates a contextual response
11. LangSmith tracks retrieval, prompts, LLM calls, latency, and responses

```mermaid
flowchart TD

    A[PDF Document<br>Python Built-In Functions.pdf]
    B[PyPDFLoader]
    C[LangChain Documents]
    D[CharacterTextSplitter]
    E[Text Chunks]
    F[HuggingFace MiniLM Embeddings]
    G[Vector Embeddings]
    H[Chroma Vector Database]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
    G --> H

    I[User]
    J[Gradio / Streamlit Frontend]
    K[User Question]
    L[Question Embedding]
    M[Similarity Search]
    N[Retrieve Relevant Chunks]
    O[Prompt Construction]
    P[Groq Llama 3.3 LLM]
    Q[Generated Response]

    I --> J
    J --> K
    K --> L
    L --> M
    H --> M
    M --> N
    N --> O
    O --> P
    P --> Q
    Q --> J
    J --> I

    R[LangSmith Tracking]
    S[Monitor Retrieval]
    T[Monitor Prompts]
    U[Monitor LLM Calls]
    V[Monitor Response Time]

    N --> R
    O --> R
    P --> R

    R --> S
    R --> T
    R --> U
    R --> V
```



## Tech Stack

- LangChain
- ChromaDB
- HuggingFace MiniLM Embeddings
- Groq (Llama 3.3 70B)
- LangSmith
- PyPDFLoader
- CharacterTextSplitter
- Gradio / Streamlit
- Python

## Project Type

Retrieval-Augmented Generation (RAG) Chatbot with LLMOps Monitoring

## Author

Vamshi Krishna Macha


