# Master Actionable Plan: Frontier AI Fitness Intelligence Platform [Platform Name TBD]

## Executive Architectural Summary & Decisions
This master plan breaks down the target platform—tentatively designated **[Platform Name TBD]**—into an actionable hierarchy of **Epics**, **User Stories**, and **Engineering Tasks** designed for phased, autonomous execution, testing, and validation by AI agent swarms.

### Key Architectural Decisions (Incorporating User Feedback)
1. **Platform Naming**: All references to `FitnessOS` have been deprecated in favor of `[Platform Name TBD]` pending final brand definition.
2. **Cloud-Agnostic Event Bus Protocol**: While Apache Kafka / Redpanda serves as the open-source reference implementation, the messaging subsystem is abstracted via an `EventBroker` interface to seamlessly support cloud-native messaging engines (AWS Kinesis/EventBridge, GCP Pub/Sub, Azure Event Hubs).
3. **Daily Batch Evaluation Model**: High-frequency real-time wearable streaming (e.g., continuous PPG WebSockets) is superseded by a **Daily Batch Processing Paradigm**. Biometric data is ingested asynchronously, and plan updates, readiness evaluations, and recommendations are computed in batch runs (e.g., daily morning readiness runs or pre-workout syncs), optimizing client battery and cloud operational cost.
4. **Pluggable Edge/Local AI Inference**: The real-time coaching interface uses a pluggable execution strategy. Real-time gym assistance defaults to local/on-device quantized models (e.g., ONNX, CoreML, ExecuTorch, or local LAN-accessible endpoints via Ollama/vLLM) for zero-latency offline operation, reserving cloud LLM orchestration for macrocycle periodization and deep scientific RAG queries.

---

## Master Architecture Diagram (Updated)

```mermaid
graph TD
    subgraph Data Ingestion & Integration Layer
        A1[Wearables & Health Connectors] --> DailyBatch[Daily Batch Ingestion Pipeline]
        A2[Nutrition & Recipe APIs] --> DailyBatch
        A3[Public/User Workouts] --> DailyBatch
        A4[Peer-Reviewed Research] --> DailyBatch
    end

    subgraph Core Canonical Platform
        DailyBatch --> Norm[Canonical Normalizer & Provenance Ledger]
        Norm --> EventBroker[EventBus Interface: Kafka / AWS Kinesis / GCP PubSub]
        EventBroker --> TSDB[(Time-Series DB - Biometrics)]
        EventBroker --> RDB[(Relational DB - User & Plans)]
        EventBroker --> VDB[(Vector DB - Research Embeddings)]
        EventBroker --> KG[(Graph DB - Exercise & Science KG)]
    end

    subgraph Intelligence & Evaluation Layer
        TSDB & RDB & VDB & KG --> RecoveryEng[Daily Recovery & Fatigue Engine]
        TSDB & RDB & VDB & KG --> WorkoutEng[Workout Generation Engine]
        TSDB & RDB & VDB & KG --> NutriEng[Nutrition Engine]
        
        RecoveryEng & WorkoutEng & NutriEng --> SymEngine[Deterministic Symbolic Rules Engine]
        SymEngine --> SafeGuard[Safety Guardrails & Constraint Validation]
    end

    subgraph Cognitive & AI Layer
        SafeGuard --> CloudAgent[Cloud LLM Multi-Agent Orchestrator - Heavy Periodization]
        SafeGuard --> EdgeAgent[Pluggable Edge/Local AI Coach - Realtime On-Device]
        CloudAgent & EdgeAgent --> RecEngine[Explainable Recommendation Engine]
    end

    subgraph Client Experience Layer
        RecEngine --> App[Mobile App / Local Client / Web Dashboard]
    end
```

---

## Epic Hierarchy & Agent Work Breakdown

```
EPIC-1: Core Data Platform & Event Infrastructure
├── Story 1.1: EventBus Provider Abstraction
├── Story 1.2: Canonical Domain Model & Serialization Schema
└── Story 1.3: Daily Batch Ingestion Adapter Framework

EPIC-2: Deterministic Workout Generation Engine
├── Story 2.1: Exercise Knowledge Graph (Neo4j Schema & Seed)
├── Story 2.2: Deterministic Progressive Overload & Deload Math
└── Story 2.3: Equipment & Contraindication Substitution Engine

EPIC-3: Nutrition Intelligence & Metabolic Engine
├── Story 3.1: Adaptive TDEE Exponential Smoothing Calculator
├── Story 3.2: Food Database Normalization Pipeline (USDA / Open Food Facts)
└── Story 3.3: Macronutrient Partitioning & Calorie Cycling Logic

EPIC-4: Daily Recovery & Fatigue Analytics Engine
├── Story 4.1: Daily HRV Z-Score & Baseline Calculator
├── Story 4.2: Local Muscle Group Fatigue Decay Model
└── Story 4.3: Perceived Exertion (RPE/RIR) & e1RM Tracking

EPIC-5: Pluggable AI Coaching & Multi-Agent RAG System
├── Story 5.1: Cloud Multi-Agent Orchestrator (Macrocycle Periodization)
├── Story 5.2: On-Device / Local LAN Edge AI Interface Adapter
└── Story 5.3: PubMed & Sports Science RAG Vector Store (Qdrant)

EPIC-6: Security, Compliance & User Experience
├── Story 6.1: Zero-Trust API Gateway & OAuth2/PKCE Authentication
├── Story 6.2: Client-Side Zero-Knowledge Health Data Encryption
└── Story 6.3: Multi-Platform Client Dashboard & Interactive Workout UI
```

---

## Detailed Epics & Implementation Tasks

### EPIC-1: Core Data Platform & Event Infrastructure

#### Story 1.1: EventBus Provider Abstraction
* **Objective**: Create a pluggable event broker interface decoupling domain services from specific cloud/open-source message buses.
* **Engineering Tasks**:
  * `TASK-1.1.1`: Define `EventBroker` interface in Go/TypeScript supporting `Publish(topic, event)` and `Subscribe(topic, handler)`.
  * `TASK-1.1.2`: Implement Apache Kafka / Redpanda provider driver.
  * `TASK-1.1.3`: Implement AWS EventBridge / Kinesis provider driver.
  * `TASK-1.1.4`: Implement GCP Pub/Sub provider driver.
  * `TASK-1.1.5`: Write integration tests verifying topic publishing and outbox pattern idempotency across drivers.
* **Acceptance Criteria**: Switching environment flags (`EVENT_BUS_PROVIDER=kafka|kinesis|pubsub`) requires zero domain code changes.

#### Story 1.2: Canonical Domain Model Definition
* **Objective**: Establish strict schema contracts for User Profiles, Exercises, Meals, Biometrics, and Recommendations.
* **Engineering Tasks**:
  * `TASK-1.2.1`: Draft Protocol Buffer specifications (`.proto`) for all domain entities.
  * `TASK-1.2.2`: Generate TypeScript and Go data bindings via `protoc`.
  * `TASK-1.2.3`: Build JSON Schema validators for API payload verification.
* **Acceptance Criteria**: 100% schema validation pass rate for cross-language RPCs.

#### Story 1.3: Daily Batch Ingestion Adapter Framework
* **Objective**: Build an asynchronous ingestion service for daily wearable and nutrition batch syncs.
* **Engineering Tasks**:
  * `TASK-1.3.1`: Implement batch ingestion scheduler (cron/temporal) for overnight sync.
  * `TASK-1.3.2`: Build Apple HealthKit and Google Health Connect daily export payload parsers.
  * `TASK-1.3.3`: Build USDA FoodData Central and Open Food Facts daily delta sync adapters.
* **Acceptance Criteria**: Ingests 24 hours of user physiological logs in $<100\text{ms}$ execution time per user.

---

### EPIC-2: Deterministic Workout Generation Engine

#### Story 2.1: Exercise Knowledge Graph (Neo4j)
* **Objective**: Model relationships between movement patterns, muscle groups, equipment, and injury contraindications.
* **Engineering Tasks**:
  * `TASK-2.1.1`: Provision Neo4j graph database instance and Cypher schema.
  * `TASK-2.1.2`: Seed database with 500+ standard resistance exercises, primary/secondary muscles, and stabilizers.
  * `TASK-2.1.3`: Create graph queries for exercise substitution based on equipment availability and joint stress constraints.
* **Acceptance Criteria**: Cypher query returns valid exercise substitutions in $<20\text{ms}$.

#### Story 2.2: Deterministic Volume & Progressive Overload Engine
* **Objective**: Calculate workout sets, reps, and weights deterministically without LLM intervention.
* **Engineering Tasks**:
  * `TASK-2.2.1`: Implement Brzycki / Epley e1RM velocity tracking function.
  * `TASK-2.2.2`: Implement linear, wave, and block periodization progressive overload rules.
  * `TASK-2.2.3`: Build automatic deload trigger (evaluates rolling 7-day HRV and e1RM stall duration).
* **Acceptance Criteria**: Deload automatically triggers when performance drops $>5\%$ with HRV Z-Score $< -1.5$ for 3 consecutive days.

---

### EPIC-3: Nutrition Intelligence & Metabolic Engine

#### Story 3.1: Adaptive TDEE Calculator
* **Objective**: Dynamically recalculate TDEE based on body weight changes and caloric logs.
* **Engineering Tasks**:
  * `TASK-3.1.1`: Build exponential smoothing TDEE adjustment algorithm:
    $$\text{TDEE}_{t} = \text{TDEE}_{t-1} + \alpha \left( \text{Intake}_t - \Delta \text{Weight}_t \times 7700 - \text{TDEE}_{t-1} \right)$$
  * `TASK-3.1.2`: Build outlier rejection filter for abnormal weight spikes (e.g. sodium retention, hydration shifts).
* **Acceptance Criteria**: TDEE converges to true metabolic expenditure within 14 days of daily logging.

#### Story 3.2: Macronutrient Partitioning
* **Objective**: Allocate daily carbs, fats, and protein based on workout glycolytic demand.
* **Engineering Tasks**:
  * `TASK-3.2.1`: Build carb-cycling logic matching macro distribution to workout intensity (High/Medium/Low/Rest).
  * `TASK-3.2.2`: Build meal plan candidate generator supporting dietary restrictions (Vegan, Keto, Mediterranean).

---

### EPIC-4: Daily Recovery & Fatigue Analytics Engine

#### Story 4.1: Daily HRV & Baseline Engine
* **Objective**: Compute daily Readiness Scores from wearable batch exports.
* **Engineering Tasks**:
  * `TASK-4.1.1`: Implement rMSSD and SDNN 30-day rolling baseline algorithm.
  * `TASK-4.1.2`: Compute normalized HRV Z-Score:
    $$Z = \frac{\text{HRV}_{\text{today}} - \mu_{30}}{\sigma_{30}}$$
  * `TASK-4.1.3`: Map Z-Score, sleep efficiency, and RHR into a 0-100 Daily Readiness Index.

#### Story 4.2: Local Muscle Group Fatigue Decay Model
* **Objective**: Track per-muscle-group recovery timelines.
* **Engineering Tasks**:
  * `TASK-4.2.1`: Build fatigue accumulator adding strain per concentric set.
  * `TASK-4.2.2`: Implement exponential decay model:
    $$F_{\text{muscle}}(t) = F_0 \cdot e^{-\lambda t}$$

---

### EPIC-5: Pluggable AI Coaching & Multi-Agent RAG System

#### Story 5.1: Cloud Multi-Agent Periodization Orchestrator
* **Objective**: Execute complex multi-week periodization and natural language explanation generation using Cloud LLMs.
* **Engineering Tasks**:
  * `TASK-5.1.1`: Configure LangGraph / Agent framework with Planner, Workout Specialist, and Safety Supervisor agents.
  * `TASK-5.1.2`: Build RAG retriever querying Qdrant sports science vector store.
  * `TASK-5.1.3`: Implement output guardrail parser enforcing deterministic safety rules.

#### Story 5.2: Pluggable Edge / On-Device AI Interface Adapter
* **Objective**: Enable zero-latency real-time coaching via local or on-device LLMs.
* **Engineering Tasks**:
  * `TASK-5.2.1`: Define `LLMInferenceProvider` interface in client SDK.
  * `TASK-5.2.2`: Implement ONNX / ExecuTorch / CoreML driver for local mobile execution.
  * `TASK-5.2.3`: Implement local LAN endpoint driver (Ollama / vLLM API).
  * `TASK-5.2.4`: Build offline prompt cache for common gym coaching interactions.
* **Acceptance Criteria**: Local inference latency $<150\text{ms}$ on modern mobile hardware or LAN server; functions completely offline without internet connection.

---

### EPIC-6: Security, Compliance & User Experience

#### Story 6.1: Zero-Trust Security & Encryption
* **Objective**: Secure health data at rest and in transit.
* **Engineering Tasks**:
  * `TASK-6.1.1`: Implement AES-256 envelope encryption for database records using AWS KMS / HashiCorp Vault.
  * `TASK-6.1.2`: Build client-side Zero-Knowledge encryption module for user biometrics.
  * `TASK-6.1.3`: Configure mTLS for internal microservice communications.

#### Story 6.2: User Experience Dashboard & Session UI
* **Objective**: Build cross-platform interface for daily plans and live workout logging.
* **Engineering Tasks**:
  * `TASK-6.2.1`: Build React / React Native daily dashboard showing Readiness, Target Macros, and Daily Workout.
  * `TASK-6.2.2`: Build interactive workout logger with RPE/RIR input, set timer, and exercise substitution modal.

---

## Agent Task Execution Matrix & Roadmap

| Task ID | Component Domain | Target Skill / Stack | Priority | Estimated Complexity | Dependent Tasks |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `TASK-1.1.1` | Event Infrastructure | Go / TypeScript Interface | P0 | Low | None |
| `TASK-1.1.2` | Event Infrastructure | Kafka / Redpanda Driver | P0 | Medium | TASK-1.1.1 |
| `TASK-1.1.3` | Event Infrastructure | AWS Kinesis Driver | P1 | Medium | TASK-1.1.1 |
| `TASK-1.2.1` | Domain Model | Protocol Buffers (`.proto`) | P0 | Medium | None |
| `TASK-1.3.1` | Ingestion Pipeline | Daily Batch Scheduler | P0 | Medium | TASK-1.2.1 |
| `TASK-2.1.1` | Workout Engine | Neo4j Cypher Schema | P0 | High | None |
| `TASK-2.2.1` | Workout Engine | Go Math Library (e1RM) | P0 | Low | None |
| `TASK-3.1.1` | Nutrition Engine | Python / Go TDEE Math | P0 | Medium | None |
| `TASK-4.1.1` | Recovery Engine | Time-Series Analytics | P0 | Medium | TASK-1.3.1 |
| `TASK-5.2.1` | AI Coaching | Pluggable Edge SDK | P1 | High | TASK-1.2.1 |
| `TASK-5.2.2` | AI Coaching | ONNX / ExecuTorch Driver | P1 | Very High | TASK-5.2.1 |
| `TASK-6.1.1` | Security | KMS Envelope Encryption | P0 | High | TASK-1.2.1 |

---

## Evaluation & Automated Validation Framework

To ensure that autonomous coding agents build components adhering strictly to physical safety and architectural rules, every task must pass the following evaluation battery prior to merge:

1. **Deterministic Safety Battery**: 10,000 automated synthetic training runs verifying zero illegal progressive overload jumps (e.g. weight increase $>10\%$ in a single session without deload).
2. **Offline Local AI Benchmark**: Latency evaluation verifying local on-device LLM responses return within $150\text{ms}$ with zero WAN calls.
3. **Daily Batch Performance Test**: Batch ingestion test evaluating 100,000 simulated daily user wearable payloads processed in under 60 seconds total execution time.
4. **Cloud-Agnostic Event Bus Test**: Continuous integration suite running identical domain event pipelines against Kafka, AWS EventBridge, and GCP Pub/Sub mock servers.
