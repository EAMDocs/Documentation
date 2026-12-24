# Capabilities

In Enterprise Architecture (EA), Business Capabilities serve as the structural backbone that connects executive strategy to operational reality and IT execution.

When we look at an enterprise operating model, a capability does not sit in a vacuum. It acts as the pivot point linking who owns the revenue (Line of Business), what goes to market (Products & Services), how the work executes (Processes), and what enables it technologically (Applications).

## The Architectural Relationship Chain

In a mature EA repository, these five domains connect in a clear, traceable hierarchy:

### Line of Business (LoB) in Relation to Capabilities

An LoB requires and funds a portfolio of capabilities to operate. Crucially, some capabilities are unique to a single LoB (differentiating), while foundational ones (like Financial Accounting or Talent Acquisition) are shared across multiple LoBs. Mapping this prevents every business unit from building its own siloed version of the same capability.

### Products & Services in Relation to Capabilities

Products and Services are enabled and delivered by Business Capabilities. A single product (like a Mortgage Loan) typically draws upon a cross-section of capabilities (Credit Underwriting, Document Management, Loan Servicing, Regulatory Compliance). Conversely, changing or retiring a capability immediately signals which market offerings are impacted.

### Business Capability — The Stable Core ("What")

Defines what the organization must be able to do to support its LoBs and deliver its Products & Services—completely independent of org charts, geography, or software. Because capabilities are stable over time, they provide the enduring anchor for long-term roadmapping and investment planning.

### Business Process in Relation to Capabilities

Capabilities are operationalized by processes. While a single capability remains stable for decades, the processes executing it may vary by LoB, region, or product line—and are continuously optimized over time for speed, cost, or compliance.

### Applications in Relation to Capabilities

Applications automate and enable processes and, by extension, the parent capability. In EA/APM, mapping applications back through processes to capabilities gives architects clear line-of-sight into technical debt, licensing redundancy, and business criticality.

## Why This Matters in Practice

When an organization links these five layers together in an APM/EA platform, leadership shifts from reactive IT firefighting to strategic portfolio management:

- **Eliminating Siloed Duplication:** If LoB A and LoB B both execute the same capability using different processes and three different applications, EA exposes a concrete consolidation opportunity that reduces run-cost and licensing overhead.
- **True Impact Analysis:** If an executive wants to retire a legacy application, EA traces upward: `Application → Process → Capability → Product/Service → Line of Business`. You immediately see which revenue-generating products and business units will feel the impact.
- **Focused Modernization Investments:** Rather than funding IT upgrades based on whoever shouts loudest, leaders can overlay business criticality (from the LoB and Product layers) against technical health (from the Application layer) to invest modernization dollars where they protect or grow actual revenue.
