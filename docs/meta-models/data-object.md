# Data Objects

Data objects are the fundamental building blocks used to organize and represent business information within a system. They act like templates that define the structure and organization of specific data entities relevant to the application's functionality.

## Structure and Properties of Application Portfolio Data Objects

In Application Portfolio Management (APM), managing Data Objects requires capturing three distinct metadata dimensions: Schema, Classification, and Interfaces. Together, these attributes define how business data is structured, secured, and exchanged across the enterprise landscape.

### 1. Schema (Structure & Blueprint)

A Schema defines the formal logical and physical structure of a data object specifying its attributes (fields), data types, formatting rules, and relationships to other entities.

- **What It Captures:** Field names (e.g., `Customer_ID`, `Full_Name`, `Email_Address`), data formats (string, integer, ISO date), primary/foreign keys, and validation constraints.
- **Role in APM:**
  - **Master Data Alignment:** Helps enterprise architects compare how two different systems (e.g., CRM vs. ERP) structure the same business object to identify schema mismatches or master data conflicts.
  - **Migration & Modernization Readiness:** When retiring a legacy application or migrating to the cloud, documenting the data object's schema clarifies data mapping, transformation rules, and database dependencies.

### 2. Classification

Data Classification categorizes a data object according to its confidentiality, regulatory sensitivity, and business impact if exposed or altered.

Data objects are classified across privacy and security tiers:

- **Public:** Non-sensitive information approved for unrestricted external distribution (e.g., product catalogs, published pricing, store locations).
- **Internal:** Operational business information intended strictly for internal employees and authorized staff, which would not cause severe harm if disclosed externally but is not meant for public release (e.g., internal directories, standard SOPs).
- **Confidential:** Sensitive proprietary or business-critical data whose unauthorized disclosure could harm competitive advantage, financial standing, or operations (e.g., financial forecasts, unreleased product specs, vendor contracts).
- **Restricted:** Highly sensitive enterprise data subject to strict access controls and legal/regulatory protections (e.g., trade secrets, executive M&A records, cryptographic keys).
- **PII – Insensitive (Non-Sensitive Personally Identifiable Information):** Basic personal data that can identify an individual on its own or in context, but carries lower regulatory risk if exposed (e.g., business email address, work phone number, job title).
- **PII – Sensitive (Sensitive Personal Information / SPII):** High-risk personal data protected by strict privacy laws (such as GDPR, HIPAA, or DPDP) whose exposure can cause direct harm, identity theft, or discrimination (e.g., government IDs/SSN, financial account numbers, biometric or health records).
- **Customer:** Domain-specific commercial or account data tied directly to external clients and consumers (e.g., customer order history, loyalty profiles, subscription preferences), often governed by contractual privacy terms.

**Role in APM:** Directly dictates security controls (encryption at rest/in transit, masking, RBAC), compliance audit scope, and whether an application is approved for public cloud hosting.

### 3. Interfaces

Interfaces define the technical contracts and integration mechanisms through which a data object is created, read, updated, or transmitted between applications.

- **What It Captures:** Protocol (SMTP, SFTP, HTTP, HTTPS), endpoint, direction of flow (inbound/outbound), and producer/consumer applications.
- **Role in APM:**
  - **System of Record vs. Downstream Consumers:** Identifies which application owns and authors the master data object (the System of Record) and which applications consume copies via interfaces.
  - **Impact Analysis:** Before decommissioning or modifying an application, architects trace all interfaces linked to its data objects to ensure downstream systems do not lose critical data feeds.

## How They Work Together in APM

| Dimension | Core Question Answered | Primary Governance Focus |
| :--- | :--- | :--- |
| **Schema** | "What fields and formats make up this data?" | Data quality, master data management (MDM), and migration mapping |
| **Classification** | "How sensitive is this data and who is allowed to see it?" | Cybersecurity controls, privacy compliance (GDPR/HIPAA), and risk management |
| **Interfaces** | "How does this data move between applications?" | Integration architecture, dependency tracking, and API lifecycle governance |
