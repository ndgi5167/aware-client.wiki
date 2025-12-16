The goal of this documentation is to clearly explain what data exists in the system, where it originates, how it flows through the application, and how it is protected. Because the application operates in the background and interacts with network-level information, we've made careful design decisions to balance usefulness, privacy, and performance. This information is useful to know when testing, modifying, and executing the app.

---

## Overview of Collected Data

The application focuses on collecting network performance metrics, not personal content. The types of data collected are limited to what is necessary to evaluate Wi-Fi and cellular behavior.

Examples of collected data include:

* Network type (Wi-Fi or cellular)
* Signal strength indicators
* Latency and connectivity statistics
* Timestamped performance measurements
* Application state metadata (e.g., monitoring active or inactive)

*Disclaimer:* No user-generated content (such as messages, media, or browsing history) is collected by the application.

---

## Data Collection Triggers

Data collection is event-driven and configurable rather than continuous. Collection may occur:

* At scheduled intervals while monitoring is enabled
* When network state changes (Wi-Fi to cellular)
* When the user explicitly enables or disables monitoring

This approach reduces unnecessary resource usage and minimizes battery impact while still capturing meaningful performance data.

---

## Local Data Buffering

Because mobile devices may experience intermittent connectivity, collected data is first stored locally on the device. The local storage layer is responsible for:

* Temporarily buffering collected metrics
* Persisting data across app restarts
* Preventing data loss during offline periods

Buffered data allows the app to operate independently of backend availability and ensures that short-term network outages do not result in lost measurements.

---

## Backend Data Transmission

When network connectivity is available and the user is authenticated, buffered data is transmitted securely to the backend server. Key design considerations include:

* Batched uploads to reduce network overhead
* Secure transmission using encrypted channels
* Authentication tokens attached to upload requests

Uploads are retried automatically if they fail due to connectivity issues, with retry logic designed to avoid excessive battery drain.

---

## Backend Storage Model

On the backend, collected data is stored in a structured format suitable for analysis and visualization.

Backend storage responsibilities include:

* Organizing data by time and device identifier
* Separating raw and processed datasets
* Supporting efficient querying and aggregation

Access to backend-stored data is restricted based on user roles, as defined in the authentication and authorization system.

---

## Privacy and Data Protection

Protecting user privacy is a core requirement of the system. Several measures are applied throughout the data lifecycle:

* Data minimization: only necessary metrics are collected
* Noise injection or aggregation applied before analysis
* Limited retention of raw data when possible
* Role-based access control for sensitive datasets

These protections ensure that even technical performance data cannot easily be linked back to individual users.

---

## Data Retention and Cleanup

Data stored locally on the device is treated as temporary. Once data has been successfully transmitted and confirmed by the backend, local copies may be deleted to free storage space. On the backend:

* Retention policies determine how long raw data is kept
* Older data may be aggregated or anonymized
* Logs and metrics are periodically reviewed and cleaned

Retention policies may be adjusted based on research needs or sponsor requirements.

---

## Failure Handling and Recovery

The system is designed to handle failures gracefully at each stage of data handling:

* Local buffering prevents data loss during offline periods
* Upload retries handle transient network failures
* Validation checks ensure corrupted or incomplete data is rejected

Errors related to data collection or transmission are logged for debugging and monitoring purposes.

---

## Interaction with Other System Components

The data collection and storage pipeline interacts with multiple parts of the system:

* The **mobile app** defines where collection and buffering occur
* The **authentication system** controls when data may be uploaded
* The **backend services** manage storage, processing, and access

Despite these interactions, data handling logic remains isolated from UI components to maintain clean separation of concerns.
