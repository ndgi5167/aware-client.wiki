The goal of this documentation is to help people understand how the mobile codebase is organized and where specific functionality should be implemented or extended in the future. The mobile app is designed with maintainability and long‑running background operation in mind, since it is expected to collect data over extended periods with minimal user interaction.

---

## High‑Level Architecture

At a high level, the mobile application follows a layered architecture that separates user interface logic, background services, and data handling. This separation helps reduce coupling between components and makes the system easier to test and modify. The main layers of the app include:

* **User Interface (UI) Layer** – screens and user interactions
* **Service Layer** – background monitoring and system services
* **Networking Layer** – communication with backend APIs
* **Data Layer** – local storage and data buffering

Each layer has a clearly defined responsibility and interacts with other layers through well‑defined interfaces.

---

## User Interface Layer

The UI layer is responsible for all user‑facing components of the app. This includes activities, fragments, and UI controllers that allow users to interact with the system. The responsibilities of the UI layer include:

* User login and logout flows
* Enabling or disabling data collection
* Displaying basic status information (e.g., monitoring active or inactive)
* Presenting user settings and preferences

The UI layer does not directly perform network monitoring or data collection. Instead, it communicates with background services to request actions or retrieve summarized state information. This design ensures that UI components remain lightweight and responsive.

---

## Background Services and Monitoring

Because the application must continue collecting data even when not actively in use, background services play a critical role. Key responsibilities of the service layer include:

* Monitoring Wi‑Fi and cellular network performance
* Collecting metrics at scheduled intervals
* Managing long‑running background tasks
* Respecting system power and battery constraints

These services are designed to be event‑driven and resource‑aware, activating only when necessary to avoid unnecessary battery drain. The UI layer communicates with these services through well‑defined interfaces rather than direct method calls.

---

## Networking Layer

The networking layer handles all communication between the mobile app and the backend system. This includes:

* Sending collected performance data to the server
* Receiving configuration updates or control messages
* Handling authentication tokens for API requests

To improve reliability, network requests are designed to be resilient to temporary connectivity loss. If the device is offline, data can be queued locally and transmitted once a stable connection becomes available. This layer does not handle authentication logic directly, but it relies on securely stored access tokens obtained during the authentication process.

---

## Data Layer and Local Storage

The data layer is responsible for temporarily storing collected metrics and application state on the device. Responsibilities include:

* Buffering collected data before upload
* Storing user preferences and app configuration
* Managing cached state information

Local storage allows the app to continue functioning even when backend connectivity is unavailable. Data stored locally is treated as temporary and is synchronized with the backend when possible, in accordance with privacy and retention policies.

---

## Interaction with Authentication

From a structural perspective:

* The UI layer initiates login and logout requests
* Authentication tokens are stored securely and accessed by the networking layer
* Background services rely on valid authentication state before uploading data

---

## Error Handling and Resilience

The mobile app is designed to handle failures gracefully, especially given the challenges of mobile environments. These are some examples:

* Network failures during data upload
* App restarts due to system resource constraints
* Temporary loss of permissions or connectivity

Each layer includes basic error handling to ensure that failures do not crash the app or corrupt data. Errors are logged locally and, when appropriate, reported to the backend for debugging purposes.

---

## Maintainability and Extensibility

The modular structure of the mobile application makes it easier to extend over time. New monitoring features, UI screens, or backend integrations can be added by extending the appropriate layer without rewriting existing components. By keeping responsibilities clearly separated, the app remains readable, testable, and adaptable to future project requirements or research goals.

---
## Sources

Google. “Guide to App Architecture  :   App Architecture  :   Android Developers.” Android Developers, developer.android.com/topic/architecture. Accessed 14 Dec. 2025.

Google. “Background Tasks Overview  :   Background Work  :   Android Developers.” Android Developers, developer.android.com/develop/background-work/background-tasks. Accessed 14 Dec. 2025. 

Google. “Ui Layer  :   App Architecture  :   Android Developers.” Android Developers, developer.android.com/topic/architecture/ui-layer. Accessed 14 Dec. 2025. 