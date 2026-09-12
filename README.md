<div align="center">

# Yash Choudhary

### AI Systems • ML Infrastructure • Backend • Edge & Distributed Systems

I build **AI systems, not just AI models** — with a focus on memory, reasoning, voice, computer vision, distributed runtimes, and reliable software/hardware integration.

[![GitHub](https://img.shields.io/badge/GitHub-Yash--200608-181717?logo=github)](https://github.com/Yash-200608)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Yash%20Choudhary-0A66C2?logo=linkedin)](https://www.linkedin.com/in/yash-choudhary-a0a070381/)

</div>

---

## What I Build

My work sits at the intersection of:

`AI Systems` `ML Engineering` `Backend Infrastructure` `Voice AI` `Computer Vision` `Distributed Systems` `Edge AI` `Embedded Systems`

I am particularly interested in turning individual AI capabilities into **coherent, testable and deployable systems**.

That means working on things such as:

* Persistent memory and cognitive architectures
* Agents, planning and tool execution
* Autodiff, training infrastructure and model internals
* Voice identity, context and real-time generation
* Computer vision and sensor fusion
* APIs, persistence, queues and service boundaries
* MQTT, device capabilities and distributed execution
* Firmware, simulation and cyber-physical systems

My engineering bias is toward **explicit interfaces, measurable behavior, reproducible experiments and systems that can survive beyond a demo**.

> **Models are components. Systems are the product.**

---

# Selected Engineering Work

## 🧠 Brain

### Cognitive Runtime for AI Systems

A distributed cognitive architecture focused on **memory, planning, reasoning, execution and device orchestration**.

The system is moving toward a clear separation between cognition, infrastructure and physical-device execution.

**Core pipeline**

```text
Understand
    ↓
Plan
    ↓
Retrieve
    ↓
Reason
    ↓
Act
    ↓
Learn
```

**Engineering focus**

* Session ownership and per-session actors
* Persistent / episodic / vector memory
* Typed event and service boundaries
* Model-provider abstraction
* Capability registry and deterministic dispatch
* Approval gates and safety policies
* Correlation IDs and observability
* FastAPI services and operator interfaces
* Automated regression testing

[Explore Brain →](https://github.com/Yash-200608/Brain)

---

## 🔬 MiniTorch

### Glass-Box Deep Learning Infrastructure

A deep-learning framework built from first principles to keep the important parts of machine learning **inspectable rather than hidden behind abstractions**.

**Core engineering areas**

* Tensor operations and computation graphs
* Reverse-mode automatic differentiation
* Topological graph traversal
* Optimizers and training loops
* Data loading and checkpointing
* Graph optimization and verification
* Quantization and compression
* Mixed precision
* Profiling and performance experiments
* Deterministic experiment infrastructure
* Diagnostic tooling for gradients, graphs and models

The project increasingly emphasizes **verification, benchmarks, architecture documentation and reproducibility**, not just implementation.

[Explore MiniTorch →](https://github.com/Yash-200608/Minitorch)

---

## 🎙️ Voice-Cloning

### Persistent Voice Identity & Real-Time Voice Runtime

What began as an offline voice-cloning application has evolved into a layered voice system covering **identity, expression, context, memory and runtime behavior**.

```text
Voice Identity
      ↓
Expression
      ↓
Context
      ↓
Memory
      ↓
Real-Time Runtime
      ↓
Renderer
```

**Engineering focus**

* Stable voice identities
* Versioned voice metadata
* Speaker embedding persistence
* Expression and style control
* Context-aware rendering policies
* Identity-scoped pronunciation/style memory
* Interruption and cancellation
* TTFA / TTFP / RTF measurement
* Testable fake model/renderer infrastructure
* Real-time chunked generation

The current real-time mode uses **chunked generation and buffered playback**, rather than claiming native model streaming.

[Explore Voice-Cloning →](https://github.com/Yash-200608/Voice-Cloning)

---

## 🌲 AEIOS

### Distributed Cyber-Physical Environmental Intelligence

A systems project designed around **edge intelligence, unreliable connectivity, power constraints and autonomous operation** in remote environments.

**Engineering focus**

* Hierarchical edge intelligence
* Offline-first operation
* LoRa communications
* Frozen wire protocols
* Firmware / HAL / driver isolation
* Static-allocation-first embedded design
* Requirements traceability
* Verification and validation
* Architecture Decision Records
* Hardware-independent simulation
* Digital-twin style experimentation

This project is particularly important to me because it connects **AI software with real physical constraints**.

[Explore AEIOS →](https://github.com/Yash-200608/AEIOS)

---

## 💳 Subscription & Billing Service

### Modular SaaS Billing Backend

A dedicated billing service designed to separate subscription and payment concerns from the main HRM application.

**Owns**

* Organizations and plans
* Subscription and trial lifecycle
* Usage limits
* Feature gating
* Invoices
* Payments
* Refunds and credits
* Operator authentication
* Background jobs
* Outbox / inbox event flows

**Stack**

`TypeScript` `Node.js` `Express` `MongoDB` `Redis` `BullMQ` `JWT` `Razorpay` `S3` `OpenAPI`

[Explore Subscription Billing →](https://github.com/Yash-200608/-Subscription-Billing-Service)

---

## 🦷 DENTOVISION

### AI-Assisted Dental Radiograph Analysis

A FastAPI-based inference platform for dental radiograph analysis combining computer vision with a service-oriented backend.

**Engineering focus**

* YOLO-based detection
* DICOM handling
* Image preprocessing
* Inference abstraction
* API/service separation
* Structured configuration
* Docker deployment
* Automated API testing
* Logging and operational behavior

[Explore DENTOVISION →](https://github.com/Yash-200608/DENTOVISION)

---

## 🦾 Mobility Assistant

### Gait Analysis • Fall Prevention • Assistive Navigation

An edge-oriented rehabilitation platform combining **vision, IMU telemetry, sensor fusion and voice interaction**.

**Engineering areas**

* Human pose estimation
* YOLO-based obstacle perception
* IMU + vision fusion
* State-based fall detection
* Assistive navigation
* Safety alerts
* Arduino integration
* Local speech recognition
* Software-only fallback paths

[Explore Mobility Assistant →](https://github.com/Yash-200608/mobility-assistant)

---

# How I Engineer

### 01 — Separate policy from mechanism

Domain decisions should not be tightly coupled to transports, vendors, models or hardware.

### 02 — Prefer explicit contracts

Typed models, protocols, adapters, registries and service boundaries make complex systems easier to reason about.

### 03 — Make expensive dependencies replaceable

Heavy models and external services should have simulation, fake or lightweight paths where practical.

### 04 — Measure instead of marketing

Performance claims should come from reproducible measurements with a clearly defined workload.

### 05 — Treat migrations as engineering work

Legacy compatibility layers should have explicit ownership, boundaries and retirement criteria.

### 06 — Build for the system, not the demo

A successful prototype answers **“can it work?”**

A good system answers:

```text
Can it work?
Can it be tested?
Can it be measured?
Can it fail safely?
Can it be deployed?
Can it be maintained?
Can it be replaced?
```

---

# Technical Toolkit

### Languages

`Python` `C` `C++` `TypeScript` `JavaScript`

### AI / ML

`PyTorch` `NumPy` `LLMs` `RAG` `Memory-Augmented AI` `Multi-Agent Systems` `Autodiff` `Quantization` `Computer Vision` `Speech AI`

### AI Infrastructure

`FastAPI` `Node.js` `Express` `Docker` `MQTT` `Ollama` `ChromaDB` `SQLite` `MongoDB` `Redis` `BullMQ`

### Vision / Edge

`OpenCV` `MediaPipe` `YOLOv8` `ESP-IDF` `Arduino` `LoRa` `IMU Sensor Fusion`

### Engineering

`Git` `GitHub Actions` `pytest` `REST APIs` `OpenAPI` `Type Checking` `Observability` `Architecture Decision Records`

---

# Experience & Learning

### Education

**B.Tech — Computer Science & Engineering (AI/ML)**

**100% Merit Scholarship Recipient**

### Certifications & Programs

* Microsoft Azure AI Fundamentals — **AI-900**
* Microsoft Azure Fundamentals — **AZ-900**
* Deloitte Data Analytics Job Simulation
* Investment Banking Job Simulation — Forage

### Engineering Contributions

**Colado**

Contributed across engineering and product workflows involving frontend work, AI interaction, context retention and LLM-oriented improvements.

**SGT Navigator**

Contributed to backend engineering and platform development involving APIs, authentication, database operations and university-focused workflows.

---

# Current Direction

I am increasingly interested in the gap between **“AI capability”** and **“AI system.”**

My current direction looks roughly like this:

```text
Prototype
    ↓
Domain Model
    ↓
Architecture
    ↓
Tests & Simulation
    ↓
Observability
    ↓
Deployment
    ↓
Maintenance
    ↓
Retirement / Replacement
```

The long-term goal is to build systems that can:

```text
Remember
   ↓
Reason
   ↓
Perceive
   ↓
Plan
   ↓
Act
   ↓
Adapt
```

and do so **reliably in the real world**.

---

# What I'm Exploring

`AI Systems Architecture`

`Memory & Cognitive Architectures`

`Agentic Systems`

`ML Infrastructure`

`Voice AI`

`Computer Vision`

`Distributed AI`

`Edge Intelligence`

`Embedded Systems`

`Human-AI Interaction`

`AI + Hardware`

---

# A Few Things I Care About

```text
Correctness > Hype
Architecture > Glue Code
Measurement > Claims
Interfaces > Coupling
Reproducibility > “Works on my machine”
Systems > Isolated Models
```

---

# Connect

📧 **Email:** [yashkadyan2008@gmail.com](mailto:yashkadyan2008@gmail.com)

💼 **LinkedIn:** [Yash Choudhary](https://www.linkedin.com/in/yash-choudhary-a0a070381/)

🐙 **GitHub:** [Yash-200608](https://github.com/Yash-200608)

---

<div align="center">

### Building systems that are inspectable, measurable and useful.

</div>
