# System Architecture V1: MarketTwin

## 1. Executive Summary
MarketTwin is a lightweight, agentic AI digital twin designed for marketing and media professionals in 2026. It acts as a personalized strategist, syncing real-time data from APIs (Google Analytics, Meta Ads) to a proprietary knowledge base. It leverages a sophisticated tech stack involving fine-tuned LLMs, RAG, and multi-agent workflows to provide proactive insights and actions.

## 2. Architectural Overview
The system follows a modern, event-driven, microservices-oriented architecture (orchestrated via Kubernetes) to ensure scalability, real-time processing (<100ms latency), and modularity.

### High-Level Diagram Description
1.  **Data Ingestion Layer**: Connects to external APIs (Social Platforms, CRM) and streams data via Redis Streams.
2.  **Processing Layer (The "Brain")**: Django-based backend managing requests, orchestrating ZenML workflows, and interfacing with AI services.
3.  **AI/ML Core**: specialized models hosted on SageMaker/Inference Endpoints, managed by ZenML and tracked by MLflow.
4.  **Storage Layer**: Hybrid approach using SQL (structured), NoSQL (logs/unstructured), Qdrant (vectors), and Feast (features).
5.  **Presentation Layer**: Web Dashboard, Mobile App, and Embedded Widgets interacting via REST/GraphQL APIs.

---

## 3. Technology Stack

| Category | Technology | Usage in MarketTwin |
| :--- | :--- | :--- |
| **Language & Framework** | **Python (Django)** | Main backend API, business logic, orchestration. |
| **AI/ML Pipelining** | **ZenML** | Managing ML workflows (Segmenter-Analyzer-Optimizer loops). |
| **Experiment Tracking** | **MLflow** | Tracking model experiments and registry for "Authenticity Guard". |
| **Inference/Training** | **SageMaker** | Hosting fine-tuned Llama/DeepSeek models; flexible inference scaling. |
| **Vector Database** | **Qdrant** | Storing embeddings for RAG (Live Interaction Injection). |
| **Feature Store** | **Feast** | Serving consistent features for training and serving (e.g., User Engagement History). |
| **Observability (LLM)** | **Langfuse** | Tracing and monitoring LLM calls for cost and latency. |
| **Databases** | **SQL (PostgreSQL)**<br>**NoSQL (MongoDB/Dynamo)** | SQL for User/Tenant management, billing.<br>NoSQL for raw stream logs, interaction history. |
| **Event Streaming** | **Redis Streams** | Real-time data buffering between ingestion and processing (Transformer Streams). |
| **Task Queue** | **Celery** | Asynchronous background tasks (Batch Optimization, Daily Reports). |
| **Infrastructure** | **Docker & Kubernetes** | Containerization and orchestration of microservices. |
| **IaC & Security** | **Terraform, Vault** | Infrastructure provisioning and secret management (API Keys). |
| **Monitoring** | **Grafana** | System health dashboards, latency tracking (<100ms goals). |
| **CI/CD & Testing** | **GitHub, Actions, Playwright** | Source control, automated pipelines, and E2E UI testing. |

---

## 4. Core System Modules

### 4.1. Live Interaction Injection (RAG Pipeline)
**Goal**: Instantly inject context into live social/ad streams.
*   **Workflow**:
    1.  **Ingest**: Webhooks/Polling from Meta/Google Ads → Redis Streams.
    2.  **Process**: Celery worker picks up event → Embeds text via Transformer.
    3.  **Retrieve**: Qdrant queries for similar past success cases/CRM notes.
    4.  **Generate**: LLM (via Langfuse wrapper) constructs context-aware response.
    5.  **Deliver**: Pushed via WebSocket to User Dashboard or injected into external CRM via API.

### 4.2. Transformer-Based Engagement Streams (Multimodal)
**Goal**: Unified analysis of text and visuals.
*   **Architecture**:
    *   **Dual-Stream Encoders**: Parallel processing of image (Vision Transformer) and text (BERT-like/Llama) inputs.
    *   **Cross-Attention Layer**: Fuses modalities to find correlations (e.g., "Red thumbanil" + "Urgent text" = High Click-Through Rate).
    *   **Visualization**: Data fed to Grafana/Custom Dashboard for "Stream Graph".

### 4.3. Agentic Optimization (The "Optimizer" Loop)
**Goal**: Autonomous decision making.
*   **Components**:
    *   **Segmenter Agent**: Feast fetches user segments.
    *   **Analyzer Agent**: MLflow models predict performance of current settings.
    *   **Optimizer Agent**: ZenML step proposes actions (Bid Change, Variant Swap).
    *   **Execution**: Django triggers external API (e.g., Meta Marketing API) after user approval (or auto-approve).

### 4.4. Semantic Mapping (Knowledge Graph)
**Goal**: Holistic campaign view.
*   **Implementation**:
    *   **Graph Construction**: Parsed interactions stored in Graph Database (or modeled in SQL/NoSQL) linking Users ↔ Campaigns ↔ Outcomes.
    *   **Access**: API endpoint `/api/v1/graph/query` serves node data to the interactive canvas using D3.js or Cytoscape (frontend).

---

## 5. Real-World Feature Modules

### 5.1. Budget Sentinel
*   **Tech**: Redis Streams monitors spend rates; Time-series forecasting model (SageMaker) predicts end-of-month spend.
*   **Action**: Integration with Finance APIs; alerts sent via Django Channels (WebSockets).

### 5.2. Authenticity Guard
*   **Tech**: "Human-Likeness" Scoring Model hosted on SageMaker.
*   **Flow**: Content Draft → Guard Service → Score & Suggestions → Returned to Editor.
*   **Registry**: Model versions tracked in MLflow/WandB.

### 5.3. ROI Forecaster
*   **Tech**: Bayesian Structural Time Series models for channel attribution.
*   **Privacy**: Differential Privacy techniques applied before processing sensitive user data.

### 5.4. Trend Radar
*   **Tech**: Scrapers/API consumers (Playwright/Requests) gather external trend data → Unsupervised clustering (K-Means on embeddings) → Trend Identification.

---

## 6. Infrastructure & Deployment (DevOps)

### 6.1. CI/CD Pipeline (GitHub Actions)
1.  **Commit**: Code pushed to GitHub.
2.  **Lint/Test**: Python linters, Unit tests (PyTest).
3.  **Build**: Docker images built and pushed to registry.
4.  **E2E Test**: Playwright runs against staging environment.
5.  **Deploy**: Terraform applies changes to Kubernetes cluster.

### 6.2. Security & Compliance
*   **Vault**: Stores API keys (OpenAI, Meta, Google) and DB credentials. injected into Pods at runtime.
*   **SFT & Privacy**: Fine-tuning data pipelines are isolated. PII redaction happens at the Ingestion Layer.

### 6.3. Scalability
*   **Kubernetes (K8s) HPA**: Horizontal Pod Autoscalers trigger on CPU/Memory or Custom Metrics (Queue Length from Redis) to scale Worker Nodes.
*   **Inference**: Batching requests or using optimized runtimes (vLLM/TensorRT) to meet <100ms latency targets.
