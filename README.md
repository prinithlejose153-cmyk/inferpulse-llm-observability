# InferPulse — LLM Observability & Inference Monitoring

### Capture. Track. Understand. Improve.

**A full-stack platform for logging, monitoring and visualizing Large Language Model inference activity.**

InferPulse demonstrates how LLM-powered applications can capture inference metadata, process and store logs, and turn model activity into useful operational insights.

It combines a React-based chatbot and observability dashboard with a Flask backend, a lightweight inference-logging wrapper, a log-ingestion API and SQLite persistence.

The project focuses on making LLM application behaviour more observable through latency tracking, token usage monitoring, success and error tracking, and PII-aware log processing.

---

## 🚀 What InferPulse Does

LLM applications often make multiple model calls without providing developers with a clear view of what happens behind those calls.

Understanding latency, token consumption, failed requests and inference history becomes increasingly important as AI applications grow.

InferPulse explores a lightweight observability layer that captures inference activity and makes it accessible through a centralized dashboard.

### Core capabilities

- **LLM-powered chatbot:** Interactive chat interface with short conversational context.
- **Inference logging wrapper:** Lightweight SDK-style wrapper around LLM calls.
- **Log ingestion API:** Receives and validates inference metadata.
- **Inference persistence:** Stores chat messages and inference logs using SQLite and Flask-SQLAlchemy.
- **Latency monitoring:** Tracks inference latency.
- **Token usage tracking:** Captures token-related metadata.
- **Success and error monitoring:** Provides visibility into successful and failed requests.
- **PII redaction:** Detects and redacts email- and phone-like information in inference logs.
- **Conversation management:** View, resume, cancel and delete conversations.
- **Provider integration:** Gemini API integration with a mock fallback.
- **Observability dashboard:** Visualizes inference activity and recent logs.

---

## 🏗️ Architecture

InferPulse separates the chatbot experience, LLM interaction, inference logging, ingestion and monitoring layers.

### High-level architecture

```mermaid
flowchart TD
    A["React Frontend"] --> B["Flask Chat API"]
    B --> C["LLM SDK / Wrapper"]
    C --> D["Gemini Provider"]
    D --> C
    C --> E["Inference Metadata"]
    E --> F["Log Ingestion API"]
    F --> G["Payload Validation"]
    G --> H["PII Redaction"]
    H --> I["SQLite Database"]
    I --> J["Dashboard APIs"]
    J --> K["React Observability Dashboard"]
```

### Inference logging lifecycle

```mermaid
sequenceDiagram
    participant UI as React Application
    participant API as Flask Backend
    participant LLM as LLM Provider
    participant SDK as Inference Logger
    participant DB as SQLite
    participant Dash as Dashboard

    UI->>API: Submit chat message
    API->>LLM: Execute model request
    LLM-->>API: Model response
    API->>SDK: Capture inference metadata
    SDK->>API: Send inference log
    API->>API: Validate and redact PII
    API->>DB: Persist processed log
    API-->>UI: Return chat response

    Dash->>API: Request dashboard metrics
    API->>DB: Retrieve inference records
    DB-->>API: Stored metrics and logs
    API-->>Dash: Dashboard data
```

---

## 🧩 Main Components

### 1. Chat Application

The chatbot provides an interactive interface for communicating with the configured LLM provider.

Features include:

- Multi-turn conversations.
- Short conversational context.
- Conversation listing and resumption.
- Conversation cancellation and deletion.
- Gemini integration.
- Mock fallback support.

### 2. Inference Logger

InferPulse includes a lightweight SDK-style wrapper around LLM calls.

Its purpose is to capture inference-related metadata and forward it to the application's ingestion layer.

This creates a separation between model interaction and observability responsibilities.

### 3. Log Ingestion API

The ingestion layer receives inference metadata and processes it before persistence.

Its documented responsibilities include:

- Receiving inference log payloads.
- Validating incoming data.
- Redacting email- and phone-like information.
- Storing processed inference records.

### 4. Observability Dashboard

The dashboard provides a consolidated view of inference activity.

| Metric | Purpose |
|---|---|
| Total requests | Overall inference activity |
| Success rate | Successful request proportion |
| Average latency | Average inference response time |
| Total tokens | Token consumption tracking |
| Errors | Visibility into failed requests |
| Provider information | Provider-level activity |
| Latency chart | Visual latency trends |
| Recent inference logs | Inspect recent logged activity |

The dashboard uses React and Recharts to present monitoring information.

---

## 🛠️ Technology Stack

| Layer | Technologies |
|---|---|
| Programming Language | Python, JavaScript |
| Backend Framework | Flask |
| ORM | Flask-SQLAlchemy |
| Database | SQLite |
| Frontend Framework | React |
| Frontend Tooling | Vite |
| HTTP Client | Axios |
| Data Visualization | Recharts |
| LLM Integration | Gemini API |
| API Architecture | REST |
| Containerization | Docker |
| Orchestration | Docker Compose |

---

## 🔌 API Overview

The application exposes backend endpoints used by the chatbot and observability dashboard.

### Chat API

| Endpoint | Purpose |
|---|---|
| `POST /api/chat` | Submit a chat message and receive an LLM response |

### Dashboard APIs

| Endpoint | Purpose |
|---|---|
| `GET /api/dashboard/summary` | Retrieve aggregated dashboard metrics |
| `GET /api/dashboard/recent-logs` | Retrieve recent inference logs |

The application also includes conversation-management functionality.

For the complete request and response contracts, refer to the backend implementation.

---

## 📊 Observability in Practice

InferPulse brings inference metadata together to make LLM application activity easier to inspect.

The dashboard focuses on four important dimensions:

**Performance**
- Average inference latency.
- Latency trends.

**Usage**
- Total requests.
- Token consumption.

**Reliability**
- Successful request rate.
- Error visibility.

**Traceability**
- Recent inference logs.
- Provider-related metadata.

This provides a foundation for understanding how an LLM-powered application behaves beyond the final text generated by a model.

---

## 🔐 Privacy & Data Handling

Inference logs can contain information that should not be exposed unnecessarily.

InferPulse incorporates PII-aware log processing through email- and phone-like data redaction.

The ingestion flow includes payload validation and redaction before processed logs are stored.

For production use, additional controls would be important:

- Authentication and authorization for monitoring endpoints.
- Encryption in transit and at rest.
- Defined log-retention policies.
- Access controls for sensitive inference metadata.
- Audit logging.
- Secure management of provider credentials.

---

## 📂 Repository Structure

```text
inferpulse-llm-observability/
│
├── backend/
│   └── ...
│
├── frontend/
│   └── ...
│
├── docs/
│   └── ...
│
└── README.md
```

The repository is organized into backend, frontend and documentation areas.

Refer to the individual directories for their implementation details.

---

## 🐳 Containerization

Docker and Docker Compose configuration are included in the repository to support a containerized application setup.

The intended architecture separates the frontend and backend application components.

Review the repository's Docker configuration for the available services, ports, environment variables and startup instructions before deployment.

---

## 🧠 Engineering Concepts Demonstrated

InferPulse brings together several practical software engineering concepts:

- REST API development with Flask.
- Full-stack frontend/backend integration.
- LLM provider integration.
- Inference metadata capture.
- SDK-style abstraction around model calls.
- Request validation and data processing.
- Relational persistence using SQLAlchemy.
- PII-aware data handling.
- Dashboard metrics and data visualization.
- Separation of application and observability responsibilities.
- Fallback handling for provider integration.

---

## 🔮 Potential Future Improvements

The following are possible extensions rather than claims about the current implementation.

- [ ] Distributed tracing across model calls.
- [ ] Persistent monitoring storage for larger workloads.
- [ ] Provider-specific latency and cost comparisons.
- [ ] Advanced filtering and search across inference logs.
- [ ] Configurable log-retention policies.
- [ ] Authentication and role-based dashboard access.
- [ ] Alerting for latency spikes and error-rate increases.
- [ ] Expanded automated testing and API contract coverage.
- [ ] Production deployment with centralized monitoring.

---

## 👨‍💻 Author

**Lejose Prinith**

Python Backend Engineer | Applied AI Engineer

Interested in backend engineering, AI infrastructure, LLM applications, API development and reliable software systems.

- **GitHub:** [prinithlejose153-cmyk](https://github.com/prinithlejose153-cmyk)
- **LinkedIn:** [Lejose Prinith](https://linkedin.com/in/lejose-prinith)
- **Email:** [prinithlejose.153@gmail.com](mailto:prinithlejose.153@gmail.com)

---

<p align="center">
  <strong>Make LLM applications observable. Turn inference activity into engineering insights.</strong>
</p>
