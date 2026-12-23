# Agentic Azure Resource Management

Version 0.1 — Initial exploration baseline, 2026-12-23

## Objective and business case
Build an enterprise-grade application that understands natural-language Azure VM requirements, recommends validated and cost-estimated configurations, provisions approved resources, configures software, and subsequently manages and monitors them. Learn Python and agentic AI through hands-on development; explore .NET later.

Example: "Deploy a Windows VM with at least 8 GB RAM, Docker, RabbitMQ and InfluxDB, keeping costs low." Clarify missing requirements, discover feasible regions, sizes and images, validate Windows/Linux container compatibility, compare costs, and obtain approval before execution. Never silently change the requested OS.

## Functional requirements
| ID | Requirement |
|---|---|
| FR01 | Extract structured requirements and clarify missing or conflicting information. |
| FR02 | Discover subscriptions, regions, VM sizes, OS images, SKU restrictions and quotas. |
| FR03 | Estimate compute, disk, network and other applicable costs using current pricing; distinguish estimates from actual billing. |
| FR04 | Recommend and compare feasible configurations with trade-offs. |
| FR05 | Generate a versioned deployment plan with dependencies, risks and cost; obtain explicit approval. |
| FR06 | Provision VM and required network/storage resources using controlled Azure tools. |
| FR07 | Configure approved software using OS-specific automation, initially Docker, RabbitMQ and InfluxDB, including persistent volumes and restricted network access. |
| FR08 | Verify VM and application health, report progress and handle partial failures. |
| FR09 | Persist resource inventory and operation history; reconcile with Azure. |
| FR10 | Later: start, stop, deallocate, restart, resize and delete VMs. |
| FR11 | Later: inspect metrics, logs, container health and certificate expiry; diagnose and recommend remediation. |
| FR12 | Later: execute approved remediation and verify results. |
| FR13 | Provide enterprise UI, authentication, authorization and audit history. |

## Architecture
Proposed modular monolith with durable background workers when required:
- React/TypeScript presentation: chat, dashboard, approval and operation tracking.
- FastAPI: authenticated REST endpoints and progress streaming.
- Agent layer: requirement extraction, recommendation, planning and diagnostics using LangChain and LangGraph.
- Policy layer: deterministic authorization, validation, budget, approvals and tool permissions.
- Application/domain: use cases, typed models, service contracts and operation state.
- Infrastructure adapters: Azure SDK, pricing API, LLM, database and approved software configuration.
- PostgreSQL: business records and durable checkpoints with distinct logical responsibilities.
- Cross-cutting: logging, security, telemetry, error handling and testing.

The agent decides what needs doing; deterministic application services control how it is done. Tools must be reusable without an LLM, through console, API or UI. Begin with a single agent and evaluate multi-agent designs later.

## Proposed technology stack
| Area | Candidate |
|---|---|
| Language | Python, later .NET |
| LLM | OpenAI or Azure OpenAI |
| Agent orchestration | LangChain, LangGraph |
| Validation | Pydantic |
| API and HTTP | FastAPI, HTTPX |
| Azure SDK | azure-identity, azure-mgmt-compute, azure-mgmt-network, azure-mgmt-resource, azure-mgmt-resourcegraph, azure-monitor-query |
| Pricing | Azure Retail Prices API |
| Database | PostgreSQL, SQLAlchemy, Alembic |
| Worker | Celery or alternative durable worker |
| UI | React, TypeScript, Material UI |
| Identity/secrets | Microsoft Entra ID, Azure Key Vault |
| Observability | OpenTelemetry, optionally LangSmith |
| Testing | Pytest |
| Provisioning | Azure SDK initially; evaluate Bicep/ARM |
| Configuration | Approved scripts, Docker Compose |

Candidates are not finalized dependencies; introduce each when needed.

## Tool catalog
Read-only: list_subscriptions, list_regions, list_vm_sizes, list_os_images, check_vm_availability, estimate_vm_cost, get_vm_details, get_vm_status, get_vm_metrics.

Controlled mutation: create_vm, configure_vm, start_vm, stop_vm, deallocate_vm, restart_vm, resize_vm, delete_vm.

Use typed contracts, validation, authorization, structured errors, correlation IDs and audit. Mutations require idempotency where feasible. Distinguish stop from deallocation and require explicit deletion scope.

## Database and persistence
- DeploymentRequest: user, original prompt, extracted requirements.
- DeploymentPlan: version, configuration, cost, risks and approval.
- VmDeployment: resource ID, subscription, resource group, region, OS, size, IP addresses, FQDN, status.
- InstalledSoftware: application, version, containers and configuration references.
- DeploymentOperation: steps, timestamps, status, errors and correlation ID.
- HealthCheckHistory: metrics, findings and status.
- AuditHistory: actor, action, target, approval and outcome.
- Additional entities: conversations, preferences, approvals, checkpoints and remediation plans.

Separate business records, agent checkpoints, conversational memory and knowledge retrieval. Azure is authoritative for live resource state. Reconcile inventory and never persist plaintext credentials.

## UI
Chat assistant for requests and clarification; deployment review with configurations, costs and approvals; resource dashboard for inventory and lifecycle actions; operation tracking with progress and errors; health dashboard for metrics and remediation; administration for subscriptions, permissions, budgets and policies.

## Security and non-functional requirements
Enforce least privilege, RBAC, scoped identities, deterministic budget and compatibility checks, explicit approval tied to a specific plan version, and audit of mutations. No arbitrary LLM-generated shell execution; use approved scripts and typed tools. No unrestricted public ports or secrets in prompts, logs or source control. Treat logs and tool outputs as untrusted data. Protect against prompt injection. Support durable operations, retries/backoff, idempotency, recovery and compensation. Include tracing, token/cost telemetry, unit/integration/policy tests and agent evaluations. Use a dedicated sandbox and controlled budget.

## Enterprise design principles
Explore Clean Architecture, SOLID, dependency injection, repositories where useful, adapters, OS-specific strategies, command pattern, CQRS where justified, state machines, saga/compensation, idempotency, retries and transactional outbox if messaging is introduced. Avoid premature complexity.

## Agentic concepts
Prompt engineering, structured outputs, tool calling, planning, graph state, nodes and conditional routing, short-term and long-term memory, checkpointing, human-in-the-loop, guardrails, RAG for infrastructure standards, multi-agent comparison, MCP, agent evaluation, observability, context engineering and prompt injection protection.

Use AI for understanding, recommendation and diagnosis. Use deterministic services for pricing calculations, policy enforcement, resource execution and verification.

## Development roadmap
| Phase | Scope |
|---|---|
| 0 | Python foundation: project structure, environments, dependencies, configuration, logging, testing and Azure sandbox. |
| 1 | Read-only Azure discovery: authentication, subscriptions, regions, sizes, images, restrictions, quotas and pricing. |
| 2 | First agent: LLM integration, prompts, structured output, tool calling and requirement extraction. |
| 3 | VM recommendation: comparisons, pricing, compatibility and clarification. |
| 4 | LangGraph: state, nodes, edges, routing, checkpointing, memory and human approval. |
| 5 | Database and deployment planning: SQLAlchemy, migrations, repositories, operation tracking and audit. |
| 6 | Provisioning: SDK/IaC, long-running operations, idempotency, retries and recovery. |
| 7 | Software configuration: Azure VM Run Command, approved scripts, Docker Compose and verification. |
| 8 | Enterprise API/UI: FastAPI, React, authentication, approvals and progress streaming. |
| 9 | Lifecycle: start, stop, deallocate, restart, resize and delete. |
| 10 | Health monitoring: Azure Monitor, diagnostics, containers, certificates and logs. |
| 11 | Remediation: diagnosis, risk assessment, approval, execution and verification. |
| 12 | Production hardening: security, evaluation, observability, concurrency, performance and CI/CD. |

## First milestone acceptance criteria
A Python console application retrieves accessible subscriptions, supported regions, VM sizes with CPU/RAM, OS images, restrictions and quotas, and estimated retail prices; filters candidates by minimum RAM. No LLM, database or UI is needed initially. Verify actual availability, prices and compatibility during implementation.

## Open decisions
Finalize worker framework, database/checkpoint implementation, LLM provider/model, provisioning approach, allowed regions and budgets, software versions, authentication and deployment topology during relevant phases. Architecture is proposed, not a verified production implementation.

## Tutor-led learning agreement
The learner writes implementation code. The tutor introduces concepts, libraries, documentation, architecture, class responsibilities, exercises, pseudocode, debugging guidance and code review. Supply implementation code only when explicitly requested for this project. Each phase follows understand, learn, explore, design, implement, review, test and reflect.
