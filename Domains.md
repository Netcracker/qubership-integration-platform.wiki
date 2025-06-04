**Domain-Based Isolation**

- **Definition**: A **domain** is a Kubernetes deployment that groups resources and defines isolation levels (e.g., development, production).
- **Use Case**:
    - The same chain can run on multiple domains simultaneously, enabling environment-specific configurations without duplication.
    - Example: Test a chain in a development domain while running a stable version in production.
