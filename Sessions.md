
Sessions in QIP are critical for tracking and analyzing the execution of integration workflows. They provide granular visibility into chain operations, enabling troubleshooting, auditing, and optimization. Below is a high-level overview of session functionality and configuration options:

**Key Features:**

Sessions in QIP provide comprehensive tools for monitoring, analyzing, and managing integration workflows. Below are the core functionalities:

1. **Flexible Logging Configuration**
    Sessions allow detailed logging settings, including verbosity levels (_Error_, _Warn_, _Info_).
2. **Session Lifecycle Tracking**
    Each session displays real-time status updates (e.g., _In Progress_, _Completed with Errors_) and metadata such as _Start/Finish Time_, _Duration_, and _Snapshot Version_.
3. **Data Security with Masked Fields**
    Users can define **masked fields** to hide sensitive information in logs.
4. **Detailed Element-Level Diagnostics**  
    Sessions enable deep inspection of individual workflow elements, including _Status_, _Duration_, and _Type_. The **View Diff** feature highlights pre- and post-execution changes for each element, simplifying troubleshooting for large datasets.
5. **Session Actions**  
    Users can perform critical operations:
    - **Retry Failed Sessions** : Re-execute workflows to resolve transient errors.
    - **Export Logs** : Save session data for external analysis or compliance reporting.
    - **Delete Records** : Remove outdated or unnecessary session entries.
6. **Integration with Monitoring Systems**  
    Sessions support **DPT Events** for streaming data to external monitoring tools.

---

### **User Interface Overview**

To make the system start writing sessions for a specific chain, users must configure logging parameters in the **Logging Settings** tab, accessible via the top navigation menu after the _Sessions_ section. This tab is divided into two panels:

- **Left Panel**: **Logging Properties** — defines log behavior and visibility.
- **Right Panel**: **Masked Fields** — manages sensitive data protection.

---

### **Configuring Logging Properties**

To set up logging:

1. Enable **Override default properties** to set system-wide settings.
2. Adjust the following parameters:
    - **Session Level**:
        - _Off_: No logging.
        - _Error_: Logs only critical failures.
        - _Info_: Standard operational details.
        - _Debug_: Detailed diagnostics for troubleshooting.
    - **Log Level**:
        - _Error_, _Warn_, _Info_ — controls verbosity of logged messages.
    - **Log Payload**:
        - _Body_: Full message body content.
        - _Header_: Message header (e.g., HTTP headers).
        - _Properties_: Contextual data (e.g., session IDs).
    - **Produce DPT Events**: Enables event generation for external monitoring.
    - **Enable Logging Masking**: Activates field-level data protection.

---

### **Managing Masked Fields**

To secure sensitive data:

1. Use the **action menu** (right panel below) to:
    - **Add New Masked Field**: Enter a name. The field will be masked at every level of JSON, XML, etc., during chain execution. Masked fields affect logs and sessions by hiding the original data.
    - **Delete Selected Fields**: Remove outdated or unnecessary masks.
2. Each masked field displays:
    - **Created By/At** : Creator and timestamp.
    - **Modified By/At** : Last edit details.

---

### **Session Management**

Sessions are accessible via the **top navigation menu** after _Deployments_. The session list includes:

- **ID**: Unique identifier for tracking.
- **Status**:
    - _In Progress_
    - _Completed Normally_
    - _Completed with Errors/Warnings_
    - _Cancelled or Unknown_
- **Start/Finish Time**: Execution timeline.
- **Session Level**: Logged severity (e.g., _Debug_).
- **Duration**: Total runtime.
- **Snapshot**: Version used for the session.
- **Engine**: Target deployment domain.

**Available Actions**:

- **Delete Selected Sessions**: Removes session records.
- **Export Selected Sessions**: Saves logs for external analysis.
- **Retry Selected Sessions**: Repeats failed workflows.

---

### **Session Details and Element Inspection**

Clicking on a session reveals granular insights:

- **Element-Level Data**:
    - _Element Name_, _Status_, _Duration_, _Start/Finish Time_, _Type_ (e.g., HTTP trigger, Kafka sender).
- **Content Viewing** - to see the difference (Before and After):
    - Use tabs at the top to select:
        - _Body_: Message payload.
        - _Header_: Metadata.
        - _Exchange Properties_: Contextual variables.
        - _Technical Content_: Internal diagnostics.
- **View Diff** : For large datasets, click **View Diff** (right side) to compare pre- and post-execution states.