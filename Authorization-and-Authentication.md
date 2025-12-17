This is an explanation of the authentication and authorization system we plan to use for our mobile Wi‑Fi and cellular performance monitoring application. It is intended for developers and project sponsors who need to understand how access control is designed, why certain security decisions were made, and how these mechanisms fit into the overall system architecture.

---

## Overview

Because our application collects network performance data that may still be sensitive even after privacy protections (such as noise injection), controlling who can access the system and what they are allowed to do is a core design requirement. To address this, our system separates access control into two related but distinct processes:

* **Authentication**: verifying a user’s identity (who the user is)
* **Authorization**: determining what actions that authenticated user is permitted to perform

Authentication must always occur before authorization. This separation allows us to design a flexible and secure access model that supports multiple user roles while minimizing unnecessary access to sensitive data.

---

## User Roles and Access Model

Our application will use Role-Based Access Control (RBAC) to manage authorization. Instead of granting permissions directly to individual users, permissions are grouped by role. Each user is assigned one role, which determines what they can do within the app and backend systems.

### Defined Roles

The following roles are planned for the system:

* **Administrator**

  * Full system access
  * Manage users and roles
  * Modify server configurations
  * View processed data
  * Delete logs and audit records (when necessary)

* **Developer**

  * Access backend metrics and logs
  * Debug performance issues
  * View processed (privacy-protected) data
  * No permission to modify access policies

* **Tester / Regular User**

  * Start and stop data collection on their own device
  * View their own collected data
  * Enable or disable logging at any time
  * No access to other users’ data or backend systems

This role separation enforces the principle of least privilege, ensuring that users only have access to the minimum resources necessary to perform their tasks.

---

## User Data Ownership and Consent

In addition to administrator-controlled authorization, end users still retain control over data collection on their own devices. Test users can:

* Enable or disable data logging
* Stop data collection at any time
* Control when background monitoring is active

This design choice supports transparency and user autonomy, which are needed for building trust in a monitoring application that runs in the background for extended periods.

---

## Authentication Strategy

### Single-Factor vs Multi-Factor Authentication

Basic single-factor authentication (username and password) is easy to implement but not very secure for users with higher privilege. To reduce the risk of credential theft and account compromise, our system differentiates authentication strength by role:

* **Regular users**: single-factor authentication is acceptable
* **Administrators and developers**: multi-factor authentication (MFA) is required

### Supported MFA Methods

The primary MFA approach for privileged users is two-factor authentication (2FA) using software-based tokens:

* Time-based one-time passwords (TOTP)
* Authenticator applications instead of SMS-based codes

This approach provides strong security while remaining practical for a small development team and a mobile-first environment. On supported Android devices, biometric authentication (such as fingerprint unlock) may be used as a convenience layer, but it does not replace the underlying authentication factors.

---

## Identity Provider Integration

To avoid storing passwords directly in the application, the system will integrate with a secure identity provider using OAuth 2.0 and/or OpenID Connect. Key benefits of this approach include:

* Reduced exposure of user credentials
* Token-based authentication instead of password reuse
* Clear separation between authentication and application logic

Access tokens will be short-lived to limit the impact of token compromise, while refresh tokens will be securely stored and rotated when necessary.

---

## Session and Token Management

To further protect authenticated sessions, the system takes several precautionary measures:

* Session timeouts to prevent unauthorized access if a device is lost or left unattended
* Short-lived access tokens to reduce the attack window
* Secure token storage on the mobile device

These measures balance security with performance, ensuring that authentication checks do not significantly impact battery life or background execution.

---

## Audit Logging and Monitoring

The backend system maintains audit logs for security-critical events, including:

* Authentication attempts (successful and failed)
* Role changes
* Privilege escalation events

Audit logs provide traceability and make it possible to investigate suspicious behavior or misconfigurations. Access to these logs is restricted to administrators.

---

## Performance and Usability Considerations

Because the application is designed to run for long periods in the background, authentication mechanisms must be efficient:

* Cryptographic operations are minimized during normal operation
* Authentication checks are event-driven rather than continuous
* MFA is only required during login or privilege-sensitive actions

Usability is also a concern. While stronger authentication improves security, frequent prompts can frustrate users. Our design aims to strike a balance between security and ease of access, especially for testers with limited technical background.

---

## Code Review

All authentication and authorization logic is subject to peer review through GitHub to reduce the risk of introducing vulnerabilities. Faculty advisors are consulted to validate security decisions and ensure privacy requirements are met.

---

## Sources

*CISA. “Multi-Factor Authentication.” Cybersecurity & Infrastructure Security Agency, [www.cisa.gov/mfa](http://www.cisa.gov/mfa). Accessed 14 Dec. 2025.
*Fortinet. “Authentication vs Authorization.” Fortinet CyberGlossary, [www.fortinet.com/resources/cyberglossary/authentication-vs-authorization](http://www.fortinet.com/resources/cyberglossary/authentication-vs-authorization). Accessed 14 Dec. 2025.
*IBM. “Authentication vs. Authorization.” IBM Documentation, [www.ibm.com/topics/authentication-authorization](http://www.ibm.com/topics/authentication-authorization). Accessed 14 Dec. 2025.
*ManageEngine. “Authentication vs Authorization: What’s the Difference?” ManageEngine, [www.manageengine.com/identity-access-management/authentication-vs-authorization.html](http://www.manageengine.com/identity-access-management/authentication-vs-authorization.html). Accessed 14 Dec. 2025.
*Microsoft Learn. “Authentication vs. Authorization.” Microsoft Learn Identity Platform Documentation, [learn.microsoft.com/en-us/entra/identity/authentication-vs-authorization](http://learn.microsoft.com/en-us/entra/identity/authentication-vs-authorization). Accessed 14 Dec. 2025.
*Weir, C. S., et al. “Usability and Security of Two-Factor Authentication.” arXiv, 2013, [arxiv.org/abs/1309.5344](http://arxiv.org/abs/1309.5344).