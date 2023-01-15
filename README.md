# Franklin: Distributed Compute Framework for Go

Franklin is a distributed computing framework designed specifically for Go applications, enabling the creation of scalable, fault-tolerant, and performant systems by clearly separating stateless, asynchronous, and stateful, persistent compute elements.

## 🚀 Core Concepts of Franklin

Franklin provides three fundamental building blocks to define and manage distributed workloads: **Activity**, **Process**, and **Artifact**.

### 1. Activity (Stateless & Asynchronous Compute)

An `Activity` represents a single, self-contained unit of work.

* **Nature:** Stateless, idempotent, and side-effect free (where possible).

* **Execution:** Asynchronous. Activities can be triggered and run independently without reliance on previous internal state.

* **Use Case:** Ideal for tasks like data transformation, external API calls, fan-out/fan-in parallel processing, or one-off tasks.

### 2. Process (Stateful Compute)

A `Process` represents a long-running computation that requires managing and persisting internal state over time.

* **Nature:** Stateful, durable, and persistent.

* **Execution:** Typically sequential within a single instance, ensuring consistency and correctness across state changes.

* **Use Case:** Perfect for long-running workflows, tracking application status, managing conversational state, or implementing the Saga pattern.

### 3. Artifact (Object Store / Distributed Shared Memory)

An `Artifact` serves as the durable, distributed storage layer that allows `Activities` and `Processes` to interact and persist data.

* **Role:** Acts as both a simple object store for large data payloads and a mechanism for distributed shared memory (DSM) for smaller, high-access data structures.

* **Function:** Provides reliable storage and retrieval of data objects, decoupling the compute layer from the storage layer.

## ⚙️ FranklinKube: Kubernetes Deployment

`FranklinKube` is the dedicated distribution and operational layer for running Franklin applications on Kubernetes, ensuring high availability, scalability, and lifecycle management.

| **Component** | **Role** | **Description** | 
| :--- | :--- | :--- |
| **Operator** | **Lifecycle Management** | Manages the full lifecycle of Franklin applications, including deployment, configuration, and upgrades of Head and Worker Node Pods based on custom resource definitions (CRDs). | 
| **Autoscaler** | **Scalability & Efficiency** | Monitors the workload queue depth and resource utilization across the cluster. Dynamically adjusts the number of Worker Node Pods to match demand. | 
| **Head Node Pod** | **Orchestration & Coordination** | The central command and control plane. It is responsible for task scheduling, queue management, state persistence coordination, and maintaining cluster health. | 
| **Worker Node Pods** | **Compute Execution** | The distributed execution engines. These nodes pull `Activity` and `Process` tasks from the queues managed by the Head Node and perform the actual application logic. | 

## 🛠 Getting Started

### Prerequisites

* Go (1.20+)

* Docker (for containerizing FranklinKube components)

* A running Kubernetes Cluster (1.25+)

* `kubectl` and `helm`

### Installation

1. **Build the Go application:**
