# UNVERIFIED AI DRAFT — NOT APPROVED

Primary publisher: AWS Machine Learning

Source: https://aws.amazon.com/blogs/machine-learning/build-agentic-customer-research-workflows-with-aws-quick-and-listen-labs/

Source publication date: 2026-12-16

Human editor: read the original full article, verify each claim, check sources, and approve a separate public HTML page before publishing.

---

VERDICT: READY_FOR_HUMAN_REVIEW

SEO_TITLE: Build Agentic Customer Research on AWS
META_DESCRIPTION: Learn how to build agentic customer research workflows using AWS Quick, Listen Labs, and the Model Context Protocol (MCP).
PRIMARY_KEYWORD: agentic customer research workflows
READER_QUESTION: How can you build agentic customer research workflows using AWS Quick and Listen Labs?
SOURCE_URL: https://aws.amazon.com/blogs/machine-learning/build-agentic-customer-research-workflows-with-aws-quick-and-listen-labs/
EVIDENCE_GAPS: The source text cuts off mid-sentence at the very end ("Keep a review step before launch – When you launch a study, Lis"), leaving the final recommendation incomplete.
ARTICLE_DRAFT:

You can build an agentic customer research workflow by combining AWS Quick as an agent workspace with Listen Labs as an AI-powered research service, connected via the Model Context Protocol (MCP). According to the source text, this setup allows product and research teams to manage a study from goal setting to findings within a single conversational workspace.

## How the Architecture Works

The research workflow relies on four main layers:
- **AWS Quick:** An agentic AI workspace that reads research requests, plans steps, calls Listen Labs tools, and coordinates the workflow. It also connects to company apps and displays built-in dashboards.
- **AWS Quick Skills:** Saved workflow instructions that capture repeatable processes, such as enforcing approval steps or requiring quoted citations.
- **Listen Labs:** An AI-powered research service that screens and recruits respondents, runs AI-moderated interviews (by voice, video, or text in over 120 languages), and generates analysis reports.
- **Model Context Protocol (MCP):** An open standard providing a shared tool interface that securely connects AWS Quick to external tools and data, following the user's live workspace permissions.

## Designing and Launching a Concept Test

The first workflow demonstrated in the source text involves concept testing. Instead of writing separate briefs, screeners, and study guides manually, a user can provide a plain-language prompt in AWS Quick. 

For example, a user can request a concept test for three mobile banking onboarding messages targeting a specific audience. AWS Quick then executes the following steps:
1. **Confirm the goal:** Restates the research goal, target audience, and decisions the results will support, while searching past Listen Labs studies for related themes.
2. **Draft the study:** Creates a draft in Listen Labs containing screener questions, open questions, and a concept-test block for the messages. Users can request changes—such as adding follow-up questions or language versions—in plain language.
3. **Wait for approval:** Pauses until the user approves the design, after which Quick publishes the study and starts recruitment.

## Turning Interviews into a Findings Brief

Once interviews are complete, AWS Quick can interact with the Listen Labs MCP server to pull analysis reports and transcripts. 

Teams can prompt Quick to summarize main themes, pull verbatim quotes linked back to full interviews, and compare different messages based on respondent understanding, trust, and desired changes. Furthermore, Quick can combine these interview findings with connected business data, such as a previous quarter's onboarding funnel dashboard, to generate a one-end brief with recommendations.

## Saving Processes as Reusable Skills

After running a successful workflow, users can ask AWS Quick to save the process as a reusable Skill. The Skill captures confirmation steps, drafting logic, and reporting formats so that teammates can run the same standardized process in future conversations.

## What remains uncertain

The source text cuts off mid-sentence at the very conclusion of the post (noting "Keep a review step before launch – When you launch a study, Lis"), which leaves the final guidance on production deployment and pre-launch review incomplete.