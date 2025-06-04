**Variable Management (VM)**

- **Purpose**: Manages two types of variables: **common** (public) and **secured** (encrypted).
- **Functionality**:
    - Variables defined in VM are globally accessible across all chains, simplifying configuration reuse.
    - Secured variables are stored in **Kubernetes (K8s) secrets** to ensure sensitive data (e.g., API keys) remains protected.
