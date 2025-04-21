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

# QIP Feature Highlights
## Creation Integration
To create an integration in QIP, follow these essential steps:

1. **Create the Chain**: Define the workflow by configuring modules (e.g., Apache Camel or custom components) and setting triggers (HTTP, Kafka, etc.) to initiate processes.
2. **Generate a Snapshot**: Capture the current configuration state as a snapshot. This ensures version consistency and simplifies rollback if errors occur during deployment.
3. **Deploy**: Finalize the configuration, then deploy it to at least one **Engine Domain** to activate the integration. This step aligns with standardized implementation protocols for reliability.

**Enhanced Features for Convenience**:  
Beyond the core steps, QIP offers tools to streamline integration management:

- **Batch Deployment**: Deploy entire folders of chains or individual workflows with a single action, reducing manual effort.
- **Reusable Workflows**: Embed existing chains into others to avoid redundancy, promoting efficiency across projects.
- **Automated Testing**: Validate deployments through predefined test cases before full-scale implementation.

These features simplify integration maintenance while adhering to best practices for quality improvement and process standardization.

### Creation Chain

A **chain** is an integration workflow composed of modules, which can be based on Apache Camel or custom-built components. Every chain must start with a **trigger** (e.g., HTTP request, Kafka message, or scheduled task). After configuring a chain, it must be deployed to at least one **Engine Domain** (see [[Engine Domain documentation]] for details).

**Key Features**:

1. **Integration Flexibility**:  
    Since Apache Camel supports most Enterprise Integration Patterns (EIP), QIP inherits this capability. For example, routing, filtering, or messaging patterns can be implemented using Camel’s extensive component library. For more details on EIPs, visit: [EIP](https://camel.apache.org/components/4.8.x/eips/enterprise-integration-patterns.html).
2. **Organizational Convenience**:  
    Chains can be grouped into **folders** for better organization. Users can deploy either an entire folder or individual chains with a single click. This simplifies management of complex workflows.
3. **Reusable Workflows**:  
    A powerful feature allows one chain to call another. This avoids redundancy when the same logic (e.g., authentication or data validation) is needed across multiple workflows. Simply create a reusable chain and reference it in other configurations.
4. **Lifecycle Management**:  
    Users can perform the following actions on chains:
    - **Export**: Save configurations for backup or sharing.
    - **Import**: Reuse or migrate existing chain setups.
    - **Redeployment**: Update deployed chains without rebuilding from scratch.

### Snapshot
A **snapshot** is a preserved state of a chain at a specific moment in time, capturing its configuration and operational parameters for later reference or restoration. This state is defined using a **Apache Camel Domain-Specific Language (DSL)**.

**Key Features of Snapshots**:

1. **Create**: Users can generate snapshots at critical points during chain development to mark stable configurations.
2. **Delete**: Redundant or outdated snapshots can be removed to maintain an organized version history.
3. **Revert to a Specific Snapshot**: Chains can be rolled back to any saved snapshot, enabling quick recovery from errors or unintended modifications.

### Deployment

Deployment is a critical phase in integration creation, ensuring that configured chains are operationalized in production environments. To use a chain, it must be deployed on an **Engine Domain** using a **snapshot** that captures its current state. The deployment process involves:

**Update and Redeployment**  
When modifying a chain, redeployment is required to apply changes. QIP simplifies this through:

- **Bulk Redeploy**: Deploy multiple chains simultaneously with a single action, streamlining large-scale updates.

---

**Logging Capabilities**
QIP provides robust logging to monitor and secure deployed chains:

- **Runtime Configuration**: Users can adjust logging settings (e.g., verbosity, output paths) dynamically while the chain is running.
- **Data Masking**: Sensitive parameters (e.g., passwords) can be masked in logs to prevent unauthorized access.
- **Granular Control**:
    - Apply logging levels (e.g., DEBUG, ERROR) to individual chains or groups for targeted monitoring.
    - Create **masked fields** in logs to hide private information automatically.

## Working with Services

In the following chapter, we will explore two types of connections between services:

1. **External Service**: This refers to a service that is deployed within an external environment, typically outside the direct control or infrastructure of the primary organization. Interactions with such services often require specific integration strategies to manage external pressures and ensure data quality.
2. **Internal Service**: In contrast, this type of service is deployed within the same environment as the main application, often leveraging technologies like Kubernetes (K8s) for orchestration. These services may take advantage of automatic discovery mechanisms using K8s, streamlining the process of identifying and connecting with other internal services.

Understanding these distinctions is crucial for designing effective integration solutions tailored to both internal and external service requirements.

### Working with External Services

QIP easily integrates with external services by leveraging **specifications** that define data formats, protocols, or business rules. The only required step is to **upload specifications** to QIP using standardized templates. Once uploaded, specifications are stored in the **System Catalog** , a centralized repository for all imported configurations.

**System Catalog Functionality**:

- **Stores Specifications**: The Catalog retains all imported specifications, ensuring consistency and accessibility across workflows.
- **Parameter Customization**: Users can define environment details (e.g., production vs. test), API paths, query parameters, and other metadata directly in **snapshots** linked to the Catalog.
- **Streamlined Chain Configuration**: By referencing the Catalog, developers avoid manual parameter setup. For example, specifying a Medicaid ID or NDC list for claims analysis becomes automated.

This design reduces errors and accelerates deployment, as specifications like value sets or security protocols are pre-configured and reusable.

### Working with Internal Services

**Auto Discovery** is a service that automates the collection and storage of system specifications in a unified repository. This eliminates the need for manual tracking, ensuring all API definitions, configuration parameters, and service details are accessible in one location.

**Key Features**:

- **Real-Time Accessibility**: Users can search for any service specification at any time to validate compatible APIs or dependencies.
- **Automated Updates**: The system continuously scans and updates specifications, reducing errors caused by outdated or incomplete data.
- **Process Optimization**: By centralizing specifications, Auto Discovery simplifies API compatibility checks and accelerates development cycles.

**Benefits**:

- **Cost Efficiency**: Reduces redundancy and rework by ensuring teams use accurate, up-to-date specifications.
- **Risk Mitigation**: Minimizes misconfigurations through automated validation of specifications against defined standards.

## Other Features

QIP offers several advanced features to streamline integration workflows and improve reliability:

---

### **1. Variable Management (VM)**

- **Purpose**: Manages two types of variables: **common** (public) and **secured** (encrypted).
- **Functionality**:
    - Variables defined in VM are globally accessible across all chains, simplifying configuration reuse.
    - Secured variables are stored in **Kubernetes (K8s) secrets** to ensure sensitive data (e.g., API keys) remains protected.

---

### **2. Domain-Based Isolation**

- **Definition**: A **domain** is a Kubernetes deployment that groups resources and defines isolation levels (e.g., development, production).
- **Use Case**:
    - The same chain can run on multiple domains simultaneously, enabling environment-specific configurations without duplication.
    - Example: Test a chain in a development domain while running a stable version in production.

---

### **3. Session Management & Debugging**

- **Session Tracking**: Provides detailed logs for each session, including input/output data and error traces.
- **Debug Mode**:
    - Visualizes state changes (e.g., "before" and "after" execution of a chain element) to identify bottlenecks.
    - Supports real-time monitoring of variable values and workflow progression.