# Mark Mitchell

::: {custom-style="ContactRight"}
**Email:** [mark@camelcase.email](mailto:mark@camelcase.email)  
**LinkedIn:** [linkedin.com/in/mark-mitchell-camelcase](https://www.linkedin.com/in/mark-mitchell-camelcase/)  
**Portfolio:** [www.camelcase.club](https://www.camelcase.club/)  
**GitHub:** [github.com/mm-camelcase](https://github.com/mm-camelcase)  
:::

## Summary

Platform & AI Engineer. Wrote production software and infrastructure by hand for 25 years: Java and Spring, then DevOps, SRE and cloud platforms on AWS, Kubernetes and Terraform. Now directs coding agents that write it, and builds the set-up that lets a team do the same safely: isolated runs, spending limits, written rules, review by a second model, human approval and an audit trail. Also builds LLM systems that run in production (RAG, Amazon Bedrock, evals, Langfuse) and makes infrastructure meet ISO 27001 and SOC 2 by building the controls in.

## How I Work: Own Projects

- **agentgate** (Go, MCP, Open Policy Agent, AWS STS). A governance gateway between AI coding agents and AWS. The agent holds no cloud keys, policy decides each call, a person approves changes outside a dev account, and every step goes to a hash-chained audit log. Status: works on one machine, tested against faked AWS. No run against a real AWS account is recorded. [github.com/mm-camelcase/agentgate](https://github.com/mm-camelcase/agentgate)
- **Code factory** (GitHub Actions, Rego, Node.js). A small pipeline that lets a coding agent fix one issue at a time. Written rules, not a model, decide what happens to each change, a second vendor's model reviews it, and the agent cannot write to the repo. Central, and installed per repo. Status: practice mode, with two public runs that anyone can open. [github.com/mm-camelcase/code-factory](https://github.com/mm-camelcase/code-factory) and [camelcase.club/code-factory](https://camelcase.club/code-factory/)
- **Agent standard** (Python). One standard for how coding agents work in my repos, each rule with a public source, and a read-only audit that checks every repo against it. It also sets one shape for every README. Status: the standard, the templates and the audit are built. Shared CI and a scheduled audit are not. [github.com/mm-camelcase/agent-standards](https://github.com/mm-camelcase/agent-standards)
- **The agent on camelcase.club** (Amazon Bedrock, AWS Lambda, Langfuse). Answers questions about this CV from a versioned knowledge base. Tested with a fixed question set, three trials each, marked by a model from another vendor.
- **weather-bridge-mcp** (Java 21, Spring AI). An MCP server that gives agents weather tools. [github.com/mm-camelcase/weather-bridge-mcp](https://github.com/mm-camelcase/weather-bridge-mcp)

I designed, directed, reviewed and shipped these. Coding agents wrote most of the code, to my design and review.

## Technical Expertise

**Agent Engineering**

- Coding agents run as a team (Claude Code, Codex), with isolated runs, spending limits, fixed checks, review by a second vendor's model, policy gates in Rego (Open Policy Agent), human approval and audit logs. Model Context Protocol (MCP) servers and tools. Shared agent rules (AGENTS.md), audited across repos

**LLM Systems**

- RAG pipelines (Azure Document Intelligence, vector search, tool calling), Amazon Bedrock, multi-cloud AI infrastructure (AWS and Azure), evals (fixed test sets, repeated trials, a judge from a second vendor), Langfuse tracing and cost tracking

**Cloud & Platform Architecture**

- AWS (Bedrock, EKS, ECS, Lambda, S3, SQS, CloudWatch, IAM, VPC/Networking), Azure, Kubernetes, ArgoCD, Terraform/Terragrunt, Docker/Helm, CI/CD (GitHub Actions, Jenkins, GitLab CI)

**Security & Compliance**

- ISO 27001, SOC 2, DevSecOps, IAM/SSO design, least-privilege access architecture, OAuth 2.0/JWT, secure-by-default infrastructure patterns

**Core Development**

- Java and Spring (Spring Boot, Spring Security, Spring Cloud, Hibernate): 25 years. TypeScript, Python and Go in current work, where coding agents write most of the code to my design and review. REST and GraphQL APIs, microservices and event-driven systems. Frontend with React, Angular and Vue.js

## Professional Experience

### Platform & AI Engineer — AI agent platform startup  

**Jul 2025 – Present**

Lead platform engineer and developer for an AI agent product. The role is wide: the core agent tooling, the platform, DevOps and SRE, observability, security and compliance, and the set-up that lets coding agents work safely. Joined before there was a platform and built most of its foundation. Coding agents write most of the code, to my design and review.

**Key Achievements:**

- Designed and built the entire multi-cloud infrastructure-as-code foundation from scratch (Terraspace + Terraform modules), establishing the architectural base the platform has scaled on since
- Built the first end-to-end automated release process: SemVer-versioned (major/minor/patch + hotfix), fully automated via GitHub Actions, Kubernetes and ArgoCD
- Set up single sign-on with role-based, least-privilege access across pipelines and infrastructure, including access to Amazon Bedrock
- Built a full observability stack from zero visibility to fully correlated traces, logs and metrics (Grafana), enabling direct trace-to-log-to-metric navigation during incident response; extended this with Langfuse for AI agent observability, correlated back to the same trace data
- Built automated cost and error reporting that feeds weekly management reports
- Delivered a multi-cloud RAG pipeline end-to-end — infrastructure, code and architecture — ingesting and extracting documents via Azure Document Intelligence, indexing to a vector store, and retrieving results into LLM tool calls for downstream Q&A; selected the ingestion engine via a structured, data-driven bake-off, documented and presented as a formal recommendation
- Designed and built the infrastructure for a second product on its own isolated AWS account, including a self-serve developer setup that lets non-technical users configure and manage their own environment by pointing an agent at a page
- Documented every major architectural decision as an ADR with a risk/reward analysis, ensuring decisions were deliberately scoped to the organisation's size and stage rather than over-engineered

### Principal Engineer (Contract) — Financefair  

**Oct 2023 – Nov 2024**

Fintech platform enabling SMEs to access working capital through invoice trading.

Led technical architecture and infrastructure modernisation; built and mentored the engineering team.

- Diagnosed and resolved critical system stability issues via JVM memory optimisation, eliminating production crashes
- Implemented Datadog observability with custom alarms and dashboards, reducing incident response time by 80%
- Rebuilt infrastructure using Terraform, Terragrunt and GitHub Actions, improving deployment consistency
- Migrated services and databases to private subnets with AWS Session Manager, eliminating SSH access vulnerabilities
- Orchestrated EC2/Docker → AWS ECS migration, improving scalability and reducing infrastructure costs by 40%

### Senior Software Developer (Contract) — Workhuman (Integrations Team)  

**Aug 2021 – Apr 2023**

Recognition software enabling employees to recognise and reward each other.

- Led security modernisation for public-facing APIs
- Built a Kubernetes sandbox development environment (Minikube, Helm, Skaffold)
- Delivered technical training across squads (POCs, documentation, presentations) covering AWS ECS deployment, Spring Security/Ping Federate/Cognito, microservice patterns, and feature-flag deployment (AWS AppConfig)

### Senior Software Developer (Contract) — LexisNexis Risk Solutions (Telematics Team)  

**Sept 2020 – Aug 2021**

Analytic solutions for car insurance companies using automaker-supplied event data.

- Architected and deployed Spring Boot microservices enriching Connected Car event data with PII, reading from encrypted S3 and publishing to SQS
- Wrote Terraform infrastructure modules and designed AWS deployment pipelines (Fargate, via GitLab)
- Built unit/integration/BDD test suites using LocalStack; mentored team members

### Head of Technology (Contract) — Invoicefair  

**Sept 2017 – Jan 2020**

Fintech invoice-trading platform (€1.5bn+ traded; Deloitte Most Disruptive Fintech 2019).

- Led migration of a legacy .NET monolith to microservices architecture
- Secured Angular/Spring Boot services using OAuth 2.0 and Zuul; rewrote internal banking API (Spring Boot, SQL Server)
- Integrated external APIs (Experian, MoneyCorp, Slack); configured Terraform/Chef infrastructure and Jenkins-on-Kubernetes CI/CD
- Built a remote developer sandbox on Eclipse Che for fully emulated personal dev environments

### Senior Software Developer (Contract) — The Now Factory (an IBM company)  

**Mar 2013 – June 2017**

Real-time network/business data analytics for communications service providers (acquired by IBM, 2014).

- Built a high-speed data loading CLI distributing 100s of millions of records across ~80 Oracle instances (Java, Spring Batch, SQL Loader)
- Developed a next-gen analytics UI POC (ES6, Node.js, React, Redux)

### Senior Software Developer — Wedo Technologies  

**Jul 2008 – Feb 2013**

Revenue assurance products for communications service providers.

- Built backend for a Java/Spring/REST/JMS data analytics application (Presto, Hive)
- Implemented a formula parser/validation service (Spring, ANTLR) and configurable charting dashboards

### Software Developer — In1Solutions  

**Jan 2001 – Sep 2006**

Hotel booking engine technology provider.

- Developed a booking engine used by hundreds of hoteliers (Flash UI, Java/EJB, Oracle)
- Integrated with hotelier property management systems via SOAP/REST/JAXB/Axis

## Education & Certifications

- Sun Certified Programmer (Java 5.0)
- H. Dip in Computing — Athlone Institute of Technology (1999–2000)
- B. Eng Polymer Engineering (1995–1999)
