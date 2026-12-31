# UNVERIFIED AI DRAFT — NOT APPROVED

Primary publisher: AWS Machine Learning

Source: https://aws.amazon.com/blogs/machine-learning/samsung-account-aiops-multiagent-operations-automation-journey-with-amazon-bedrock-agentcore/

Source publication date: 2026-12-31

Human editor: read the original full article, verify each claim, check sources, and approve a separate public HTML page before publishing.

---

VERDICT: READY_FOR_HUMAN_REVIEW

SEO_TITLE: Samsung Account AIOps with Amazon Bedrock AgentCore

META_DESCRIPTION: Learn how Samsung Account SRE built a hierarchical multiagent AIOps system using Amazon Bedrock AgentCore to automate operations safely.

PRIMARY_KEYWORD: Samsung Account AIOps

READER_QUESTION: How does the Samsung Account SRE team use Amazon Bedrock AgentCore for multiagent operations automation?

SOURCE_URL: https://aws.amazon.com/blogs/machine-learning/samsung-account-aiops-multiagent-operations-automation-journey-with-amazon-bedrock-agentcore/

EVIDENCE_GAPS: The source text cuts off mid-sentence at the end, leaving details about tracing incomplete. It is also Part 1 of a two-part series, meaning practical daily use cases and future autonomy steps are reserved for Part 2.

ARTICLE_DRAFT:

## Introduction to Samsung Account AIOps

Samsung Account serves as the unified authentication system connecting approximately 2.1 billion users worldwide to Samsung devices and services like Samsung Wallet, Bixby, SmartThings, and Samsung Health. Managing global traffic around the clock requires extensive infrastructure. To address growing operational complexity across microservices, AWS Regions, and accounts, the Samsung Account site reliability engineering (SRE) team built an agentic AIOps system on **Amazon Bedrock AgentCore** [https://aws.amazon.com/blogs/machine-learning/samsung-account-aiops-multiagent-operations-automation-journey-with-amazon-bedrock-agentcore/].

According to the publisher, the system coordinates specialized agents in a hierarchy to support incident analysis, change tracking, security reviews, cost optimization, and routine operational tasks [https://aws.amazon.com/blogs/machine-learning/samsung-account-aiops-multiagent-operations-automation-journey-with-amazon-bedrock-agentcore/].

## Challenges in Large-Scale Operations

The SRE team faced three recurring challenges while operating the multi-Region active-active architecture [https://aws.amazon.com/blogs/machine-learning/samsung-account-aiops-multiagent-operations-automation-journey-with-amazon-bedrock-agentcore/]:
* **Complex dependencies:** Incidents often cross multiple components, regions, accounts, and microservices, making cause identification difficult [https://aws.amazon.com/blogs/machine-learning/samsung-account-aiops-multiagent-operations-automation-journey-with-amazon-bedrock-agentcore/].
* **Expanding maintenance workload:** Each new technology adds a stack to operate, increasing security checks, monitoring metrics tuning, and resource optimization [https://aws.amazon.com/blogs/machine-learning/samsung-account-aiops-multiagent-operations-automation-journey-with-amazon-bedrock-agentcore/].
* **Pressure to respond immediately:** Customer-facing services demand rapid movement from investigation to action, which manual workflows struggled to match [https://aws.amazon.com/blogs/machine-learning/samsung-account-aiops-multiagent-operations-automation-journey-with-amazon-bedrock-agentcore/].

## Hierarchical Multiagent Architecture

To tackle these challenges, the team chose a three-level hierarchy: the Orchestrator, domain Supervisors, and sub-agents [https://aws.amazon.com/blogs/machine-learning/samsung-account-aiops-multiagent-operations-automation-journey-with-amazon-bedrock-agentcore/]. 

Requests arrive through Slack or a web console and converge on a single processing path managed by the Orchestrator [https://aws.amazon.com/blogs/machine-learning/samsung-account-aiops-multiagent-operations-automation-journey-with-amazon-bedrock-agentcore/]. The system organizes operational responsibilities into six domain Supervisors [https://aws.amazon.com/blogs/machine-learning/samsung-account-aiops-multiagent-operations-automation-journey-with-amazon-bedrock-agentcore/]:
* **Incident Supervisor** (Incident Analyzer, Dependency Mapper, DR Status Checker, DR Failover Executor) [https://aws.amazon.com/blogs/machine-learning/samsung-account-aiops-multiagent-operations-automation-journey-with-amazon-bedrock-agentcore/]
* **DB Supervisor** (Aurora Monitor, DynamoDB Monitor, Valkey Monitor) [https://aws.amazon.com/blogs/machine-learning/samsung-account-aiops-multiagent-operations-automation-journey-with-amazon-bedrock-agentcore/]
* **SecOps Supervisor** (Security Inspector) [https://aws.amazon.com/blogs/machine-learning/samsung-account-aiops-multiagent-operations-automation-journey-with-amazon-bedrock-agentcore/]
* **Infra Supervisor** (EKS Operator, CloudTrail Analyzer, Infra Log Analyzer, Code Reviewer) [https://aws.amazon.com/blogs/machine-learning/samsung-account-aiops-multiagent-operations-automation-journey-with-amazon-bedrock-agentcore/]
* **FinOps Supervisor** (Anomaly Analyzer, Unitcost Manager, RI/SP Manager) [https://aws.amazon.com/blogs/machine-learning/samsung-account-aiops-multiagent-operations-automation-journey-with-amazon-bedrock-agentcore/]
* **Task Supervisor** (Task Planner, Task Reviewer, Task Executor, Skills Calibrator) [https://aws.amazon.com/blogs/machine-learning/samsung-account-aiops-multiagent-operations-automation-journey-with-amazon-bedrock-agentcore/]

Additionally, General Assistant (SA-Kiro) and System agents connect directly to the Orchestrator to support and manage the AIOps system [https://aws.amazon.com/blogs/machine-learning/samsung-account-aiops-multiagent-operations-automation-journey-with-amazon-bedrock-agentcore/].

## Foundations for Dependable Operations

Because large language models are nondeterministic and can occasionally make incorrect judgments, the team established clear boundaries between autonomy and human control, requiring operator approval for higher-risk actions like production changes [https://aws.amazon.com/blogs/machine-learning/samsung-account-aiops-multiagent-operations-automation-journey-with-amazon-bedrock-agentcore/]. 

The system relies on several core Amazon Bedrock AgentCore capabilities [https://aws.amazon.com/blogs/machine-learning/samsung-account-aiops-multiagent-operations-automation-journey-with-amazon-bedrock-agentcore/]:
* **AgentCore Runtime:** Provides managed hosting, session isolation via individual microVM environments, and support for long-running investigations [https://aws.amazon.com/blogs/machine-learning/samsung-account-aiops-multiagent-operations-automation-journey-with-amazon-bedrock-agentcore/].
* **AgentCore Observability:** Offers call tracing linked by trace IDs to track latency and token usage across tools, models, and agents [https://aws.amazon.com/blogs/machine-learning/samsung-account-aiops-multiagent-operations-automation-journey-with-amazon-bedrock-agentcore/].
* **AgentCore Evaluations & Guardrails:** Delivers quality scoring after changes, alongside data protection and sensitive data handling [https://aws.amazon.com/blogs/machine-learning/samsung-account-aiops-multiagent-operations-automation-journey-with-amazon-bedrock-agentcore/].

## What remains uncertain

The source article is Part 1 of a two-part series focusing on architecture and operational foundations [https://aws.amazon.com/blogs/machine-learning/samsung-account-aiops-multiagent-operations-automation-journey-with-amazon-bedrock-agentcore/]. Practical details regarding how the system is used in daily practice, how operational work has shifted, and specific next steps toward greater autonomy are reserved for Part 2 [https://aws.amazon.com/blogs/machine-learning/samsung-account-aiops-multiagent-operations-automation-journey-with-amazon-bedrock-agentcore/]. Furthermore, the source text ends mid-sentence during the explanation of tracing features [https://aws.amazon.com/blogs/machine-learning/samsung-account-aiops-multiagent-operations-automation-journey-with-amazon-bedrock-agentcore/].