# Development Stack

In Application Portfolio Management (APM), a Development Stack (also referred to as a Technology Stack or Tech Stack) represents the complete, layered collection of programming languages, frameworks, runtime environments, databases, and infrastructure tools used to build, deploy, and operate an application.

## Core Attributes of Application Portfolio Development Stack

### 1. Provider

The Provider identifies the organization, commercial vendor, or open-source foundation that owns, develops, licenses, and supports the underlying technology component.

- **Example:** Microsoft (.NET, SQL Server), Oracle (Java, Oracle DB).
- **APM Value:** Enables vendor consolidation and contract governance. By aggregating all technologies linked to a single Provider, IT leaders can negotiate enterprise-wide volume discounts, track master service agreements (MSAs), and manage third-party vendor lock-in.

### 2. Application

The Application field links the technology stack component directly to every business application in the portfolio that runs on or depends upon it.

- **Example:** A specific version of PostgreSQL 14 linked to the CRM, Billing Portal, and Inventory Service.
- **APM Value:** Establishes critical technology-to-application traceability. When a runtime requires patching, a license audit occurs, or a database is upgraded, architects can immediately identify the exact business applications impacted without manual discovery.

### 3. Category

Category classifies each technology component according to its functional layer within the enterprise architecture taxonomy.

- **Common Categories:** Programming Language, Web/Backend Framework, Frontend Library, Relational/NoSQL Database, Operating System, Middleware/API Gateway, Containerization/Orchestration, or CI/CD Tooling.
- **APM Value:** Prevents "technology sprawl" by grouping competing tools serving the same purpose. For instance, filtering the portfolio by the Database category may reveal five different database engines in use, highlighting an opportunity to standardize onto one or two approved platforms.

### 4. Risks

Risks capture the technical, operational, security, and financial vulnerabilities associated with continuing to run a specific technology version or component.

- **Key Risk Types:**
  - **End-of-Life (EOL) / Obsolescence:** Components no longer receiving security patches or vendor support.
  - **Security Vulnerabilities:** Known CVEs or unpatched zero-day flaws embedded in frameworks or runtimes.
  - **Licensing & Compliance Risk:** Restrictive open-source licenses (e.g., copyleft conflicts) or under-licensed commercial software exposing the organization to audit penalties.
  - **Talent & Maintainability Risk:** Niche or legacy technologies for which skilled engineering talent is scarce or expensive.
- **APM Value:** Drives proactive remediation and modernization roadmaps. High-risk components automatically flag linked applications for refactoring, upgrading, or decommissioning before an outage or breach occurs.

## Summary Governance View

| Attribute | Core Question Answered | Primary APM Governance Focus |
| :--- | :--- | :--- |
| **Provider** | "Who builds, licenses, and supports this technology?" | Vendor management, enterprise licensing, and lock-in mitigation |
| **Application** | "Which business applications depend on this stack?" | Blast-radius analysis, upgrade planning, and patch scoping |
| **Category** | "What architectural layer does this technology fulfill?" | Tech standardization, sprawl reduction, and platform consolidation |
| **Risks** | "What security, EOL, or licensing exposure does it carry?" | Technical debt reduction, compliance audits, and modernization priority |
