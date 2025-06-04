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