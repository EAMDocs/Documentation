# Interface

In the realm of computers, an application interface, also commonly referred to as an Application Programming Interface (API), acts as an intermediary that facilitates communication between different software programs. It defines a set of rules and protocols that govern how applications exchange data and functionalities.

## Core Interface Components in APM

To govern an interface effectively within APM, five core components are documented:

### 1. Provider

The Provider is the application or service that owns, hosts, and exposes the data or business capability.

- **Role:** Acts as the authoritative System of Record (SoR). It defines the integration contract, enforces authentication and rate limits, and maintains availability and backward compatibility.
- **APM Significance:** Any downtime, upgrade, or decommissioning of a Provider creates downstream risk across every connected system.

### 2. Consumer

The Consumer is the application, portal, or external platform that requests, receives, or subscribes to the capability exposed by the Provider.

- **Role:** Relies on the Provider's interface to execute business workflows without duplicating master data or core logic.
- **APM Significance:** Cataloging all Consumers prevents unexpected outages during modernization. Before retiring a Provider, architects must repoint every linked Consumer to a replacement source.

### 3. API (Application Programming Interface)

The API is the structured set of rules, protocols, and specifications (such as Web API, Database API, Operating System API) that governs how the Consumer and Provider communicate.

- **Role:** Abstracts internal code complexity by defining accepted methods (`GET`, `POST`, `PUT`, `DELETE`), request/response schemas (e.g., JSON/XML), authentication standards (e.g., OAuth 2.0, API keys), and versioning.
- **APM Significance:** Enables API lifecycle governance, version deprecation tracking, and security compliance audits across the integration landscape.

### 4. Endpoint

The Endpoint is the specific network location (URL or URI) where the API listens for incoming requests and returns responses.

- **Role:** Pinpoints the exact resource path being invoked—for example, `https://api.enterprise.com/v2/customers/{id}`—along with its environment (Production, Staging, Dev) and network boundary (internal VPN vs. public internet).
- **APM Significance:** Critical for operational routing, firewall/WAF configuration, SSL/TLS certificate monitoring, and troubleshooting live integration failures.

### 5. Data Objects (The Payload)

The structured business entities defined by a clear schema that travel across the interface.

- **Role:** Tracking Data Objects and their Data Classification directly on the interface lets security and governance teams see exactly where sensitive data moves across network boundaries, enforce encryption, and maintain regulatory compliance.
- **APM Significance:** Drives data privacy governance (GDPR, SOC 2), encryption-in-transit requirements, and master data lineage tracking.

## End-to-End Summary

| Component | Core Question Answered | Primary Governance Focus |
| :--- | :--- | :--- |
| **Provider** | "Which application owns and supplies the data?" | System of Record ownership, SLAs, and uptime |
| **Consumer** | "Which application receives and depends on the data?" | Dependency mapping, blast-radius analysis, and migration |
| **API** | "What protocol and contract govern the exchange?" | Versioning, standardization, and authentication |
| **Endpoint** | "Where exactly is the interface accessed?" | Network routing, security perimeter, and environment tracking |
| **Data Objects** | "What specific business data is being transferred?" | Data lineage, privacy classification, and compliance |
