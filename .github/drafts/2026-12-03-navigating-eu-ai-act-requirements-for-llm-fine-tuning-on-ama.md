# UNVERIFIED AI DRAFT — NOT APPROVED

Primary publisher: AWS Machine Learning

Source: https://aws.amazon.com/blogs/machine-learning/navigating-eu-ai-act-requirements-for-llm-fine-tuning-on-amazon-sagemaker-ai/

Source publication date: 2026-11-30

Human editor: read the original full article, verify each claim, check sources, and approve a separate public HTML page before publishing.

---

VERDICT: READY_FOR_HUMAN_REVIEW

SEO_TITLE: EU AI Act Compliance for LLM Fine-Tuning

META_DESCRIPTION: Learn how Amazon SageMaker AI and the open-source Fine-Tuning FLOPs Meter help track training compute to navigate EU AI Act requirements.

PRIMARY_KEYWORD: EU AI Act LLM fine-tuning Amazon SageMaker AI

READER_QUESTION: How can organizations track training compute and navigate EU AI Act requirements when fine-tuning LLMs on Amazon SageMaker AI?

SOURCE_URL: https://aws.amazon.com/blogs/machine-learning/navigating-eu-ai-act-requirements-for-llm-fine-tuning-on-amazon-sagemaker-ai/

EVIDENCE_GAPS: Specific details on the complete walkthrough steps, the exact mathematical formulas omitted from graphical placeholders in the source text, and additional code snippets mentioned at the very end of the text are cut off or incomplete.

ARTICLE_DRAFT:

## Understanding EU AI Act Obligations for LLM Fine-Tuning

According to the AWS Machine Learning blog, organizations that fine-tune large language models (LLMs) can sometimes become providers of the modified model under the EU AI Act, carrying their own regulatory obligations. The European Commission’s guidelines use training compute, measured in floating-point operations (FLOPs), as an indicative criterion for when a downstream user changes roles to a general-purpose artificial intelligence (GPAI) model provider. 

The European Commission enforces GPAI model obligations, which apply to models placed on the market or modified, though the text notes that specific enforcement dates and transition periods are established under the Act (such as enforcement beginning August 2, 2026, for certain GPAI obligations). 

## How the Fine-Tuning FLOPs Meter Works on Amazon SageMaker AI

To help address the complexity of manual FLOPs tracking, Amazon SageMaker AI supports the open-source Fine-Tuning FLOPs Meter toolkit, available in the Amazon SageMaker Generative AI recipes repository. This toolkit integrates into Hugging Face training workflows on Amazon SageMaker AI to track computational resources across the fine-tuning lifecycle.

The publisher states that the toolkit covers three main stages:
1. **Pre-training estimation utility:** An optional tool to compare expected FLOPs across training methods (such as LoRA, Spectrum, or Full) prior to launching a job.
2. **Runtime tracking:** The primary feature uses a Hugging Face `TrainerCallback` to calculate FLOPs in real time using both architecture-based analytics and hardware-based GPU monitoring through the NVIDIA Management Library (NVML).
3. **Post-training audit trail:** Automatically stores complete compliance metrics in JSON format, which can be persisted to Amazon Simple Storage Service (Amazon S3) or Amazon DynamoDB.

Users can opt in by adding a single configuration line (`compute_flops: true`) to their recipe YAML.

## Determining Thresholds and Compliance

The European Commission’s guidelines utilize a one-third rule—modifications using more than one-third of the compute used to train the original model—as an indicative compute criterion. Because model providers rarely publish exact training FLOPs, the Fine-Tuning FLOPs Meter helps evaluate thresholds based on whether the `PRETRAIN_FLOPS` environment variable is provided:

- **Default Threshold:** If pretraining FLOPs are unknown, a default threshold of $3.3 \times 10^{22}$ FLOPs applies.
- **Systemic Risk Threshold:** If pretraining compute is $\ge 10^{25}$ FLOPs, a threshold of $3.3 \times 10^{24}$ FLOPs is used.
- **Relative Threshold:** If pretraining compute is $\ge 10^{23}$ FLOPs, a relative threshold of 30% of actual pretraining compute is used. Otherwise, it proceeds to the default threshold.

The toolkit performs automated threshold comparisons to flag whether a fine-tuning job exceeds the applicable limit.

## What remains uncertain

The source article notes that the European Commission's guidelines are not legally binding, though the Commission states it will base enforcement on them. Additionally, exact details regarding the complete end-to-end walkthrough code snippets and full mathematical representations cut off in the source text remain incomplete in the provided documentation.

***

*This is an UNVERIFIED DRAFT requiring human review. No publication approval.*