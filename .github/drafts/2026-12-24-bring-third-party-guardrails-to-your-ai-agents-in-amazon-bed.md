# UNVERIFIED AI DRAFT — NOT APPROVED

Primary publisher: AWS Machine Learning

Source: https://aws.amazon.com/blogs/machine-learning/bring-third-party-guardrails-to-your-ai-agents-in-amazon-bedrock-agentcore/

Source publication date: 2026-12-24

Human editor: read the original full article, verify each claim, check sources, and approve a separate public HTML page before publishing.

---

VERDICT: READY_FOR_HUMAN_REVIEW

SEO_TITLE: Third-Party Guardrails in Amazon Bedrock AgentCore
META_DESCRIPTION: Learn how Amazon Bedrock AgentCore supports third-party guardrail providers for AI agents, including setup, benefits, and launch partners.
PRIMARY_KEYWORD: third-party guardrails Amazon Bedrock AgentCore
READER_QUESTION: How can I use third-party guardrails with AI agents in Amazon Bedrock AgentCore?
SOURCE_URL: https://aws.amazon.com/blogs/machine-learning/bring-third-party-guardrails-to-your-ai-agents-in-amazon-bedrock-agentcore/
EVIDENCE_GAPS: The source text cuts off mid-sentence at the very end ("an empty mismatched_policies list confirms that the policy references tools on the gateway that the engine is associat"), and does not provide exact code snippets or syntax for the forbid policy example.

ARTICLE_DRAFT:
## Introduction to Third-Party Guardrails in Amazon Bedrock AgentCore

According to AWS Machine Learning, Amazon Bedrock AgentCore announced the general availability of third-party guardrails in policy at AWS re:Invent 2026. This capability allows security teams to apply existing provider checks to prompts, model responses, and tool interactions within their AI agents. Rather than integrating individual provider APIs into every agent, AgentCore policy evaluates results and makes consistent allow or deny decisions.

At launch, the supported third-party providers include Check Point AI Guardrails, Netskope AI Guardrails, Rubrik Agent Cloud, SentinelOne Prompt Security, and Zscaler AI Guard, with planned support for CrowdStrike pre-announced.

## How Third-Party Guardrails Work

Requests routed through an AgentCore gateway are evaluated by an associated policy engine. According to the source text, the mechanism operates through several steps:

1. **Registration:** You register a provider using your existing license and configure API credentials through AgentCore Identity. Credentials can also be stored as an AWS Secrets Manager secret tagged `BedrockAgentCoreThirdPartyGuardrailsSecret`.
2. **Policy Evaluation:** When a request matches a policy, AgentCore sends the content to the provider. The provider performs detection, and AgentCore policy evaluates the results against Cedar policies. Enforcement is deterministic, even if detection is probabilistic.
3. **Action:** Based on evaluation, the system allows the request, denies it, or suppresses/redacts output. If a provider times out, rejects credentials, returns an error, or cannot be reached, the request is denied.

## Key Benefits

The publisher highlights three main benefits of using third-party guardrails in AgentCore policy:

* **Use existing operators:** Security teams can continue using the providers, detector categories, and profiles they already operate and tune.
* **Create a single enforcement point:** AgentCore policy evaluates Amazon Bedrock Guardrails, third-party providers, and other policy conditions to establish a consistent decision with centralized visibility.
* **Keep enforcement outside the agent:** Running checks through AgentCore policy removes integration code from individual agents, helping prevent agents from altering policy decisions.

## Implementation and Testing Walkthrough

To implement and test third-party guardrails, the source outlines a multi-step process:

* **Gateway Association:** You associate your gateway with a policy engine and can initially select "Emits logs only" enforcement mode to evaluate requests without blocking them.
* **Provider Configuration:** Select a supported provider, configure the API key, and set the detection endpoint.
* **Policy Creation:** Add a baseline permit policy (using permissive validation mode if necessary) and write a forbid policy using the Code option in the policy editor to apply your provider profile.
* **Testing:** Use Amazon CloudWatch metrics (`AllowDecisions` and `DenyDecisions` with mode set to `LOG_ONLY`) to review edge cases and tune your provider profile before switching the enforcement mode to "Enable enforcement."

When enforcement is active, denied requests receive an HTTP 403 response, and details appear in GenAI Observability traces on CloudWatch.

## What remains uncertain

The provided source text cuts off abruptly mid-sentence regarding the `mismatched_policies` list in gateway traces. Furthermore, while the source lists the launch providers and general configuration requirements, it does not supply the full syntax or line-by-line code for the forbid policy example mentioned in the walkthrough. Readers should consult the official Amazon Bedrock AgentCore Developer Guide and individual provider documentation for complete reference materials.

Source: [Bring third-party guardrails to your AI agents in Amazon Bedrock AgentCore](https://aws.amazon.com/blogs/machine-learning/bring-third-party-guardrails-to-your-ai-agents-in-amazon-bedrock-agentcore/)