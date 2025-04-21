# Welcome to the qubership-integration-platform wiki!

# Qubership Integration Platform
Qubership Integration Platform (QIP) is an open-source solution built on Apache Camel (for more details see [Apache Camel](https://camel.apache.org/)).
It enables integration between diverse systems while handling critical tasks such as data transformation (incoming/outgoing), process orchestration and mapping between different system formats.

The key concept of QIP is its use of chains, which define the workflow for processing requests — from receiving a request to generating a response. These chains are designed in the front-end interface and deployed in the back-end via the Apache Camel framework. This framework manages the execution of chains using Apache Camel Context, which configures how they interact with systems [Apache Camel Context](https://camel.apache.org/manual/camelcontext.html).

QIP simplifies complex operations by separating design (front-end) and execution (back-end). For example, users can create chains to automate workflows, map data formats between systems, or orchestrate processes without deep technical expertise. The platform’s modular architecture ensures scalability, adapting to evolving integration needs.

# QIP Architecture
The QIP architecture is built on a microservices model, where each component operates independently but collaborates via APIs to ensure seamless integration. Below is a detailed breakdown of its key elements:
![Architecture](https://github.com/user-attachments/assets/7b97825a-4b52-4707-a498-0b6139a40946)

## **Core Microservices**:

1. **Engine**
    - **Role**: Executes predefined workflows ("chains") and manages their lifecycle.
    - **Dependencies**:
        - Uses **Postgres** for scheduling tasks and storing checkpoints (state-saving markers);
        - Communicates with the **Run-Time Catalog** to retrieve chain configurations.
    - **Integration**: Sends logs and metrics to **Elastic** for monitoring and analytics.
2. **Variables Management**
    - **Role**: Manages dynamic variables across workflows.
    - **Storage**: Relies on **Consul** to store global variables and configuration data.
3. **Sessions Management**
    - **Role**: Handles session creation, tracking, and termination.
    - **Integration**: Uses **Elastic** to log session activities and troubleshoot issues.
4. **Design-Time Catalog**
    - **Role**: Enables users to create, configure, and deploy chains and services.
    - **Features**:
        - Provides a UI for visual design of workflows;
        - Stores metadata in **Postgres** (chain definitions, snapshots, service integrations).
5. **Run-Time Catalog**
    - **Role**: Prepares chains for execution by compiling dependencies and validating configurations.
    - **Process**: Translates high-level designs from the Design-Time Catalog into executable formats for the Engine.
---

### **Supporting Services:**

- **Consul**
    - **Data Storage**: Maintains session details, logging levels, and shared variables critical for system operations.
- **Postgres**
    - **Use Cases**:
        - Stores chain configurations, runtime states, and historical snapshots in the Catalogs;
        - Manages scheduling logic and checkpoints for the Engine.
- **Elastic**
    - **Purpose**: Centralized logging and monitoring tool for real-time insights into workflow performance and errors.
---

### **Scalability & Flexibility:**

QIP’s modular design allows independent scaling of microservices based on demand (e.g., increasing Engine instances during peak loads). New functionalities, such as integrating monitoring systems, can be added without disrupting existing workflows.

---

### **Key Benefits:**

- **Decentralized Governance**: Each microservice acts autonomously, aligning technical architecture with organizational needs.
- **Fault Isolation**: Issues in one service (e.g., Variables Management) do not affect others, ensuring system stability.

This architecture balances technical complexity with operational efficiency, making QIP adaptable for enterprise-scale integration tasks.

