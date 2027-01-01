![Awesome AI Security & Governance Banner](assets/banner.svg)

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# Awesome AI Security & Governance

## 🛡️ Top AI Security, LLM Guardrails & Compliance Ecosystem

**Curated List of Enterprise SaaS Platforms & Open-Source GitHub Projects**  
*Focused on AI Security Posture Management (AI-SPM), MLSecOps, Shadow AI Discovery, EU AI Act / NIST AI RMF / ISO 42001 Compliance, Runtime Guardrails & GenAI DLP*  
**Last updated: January 2027**

This repository tracks the leading **SaaS platforms** and **open-source projects** for **AI Security & Governance**. These solutions unify enterprise AI discovery, shadow AI visibility, model and data lineage, automated regulatory compliance mapping (EU AI Act, NIST AI RMF, ISO/IEC 42001), inline runtime LLM guardrails, and sensitive data loss prevention (DLP) across predictive ML models, generative AI applications, and autonomous agents.



**Examples** include Zscaler Security for AI, Protect AI, Credo AI, Holistic AI, Lakera, HiddenLayer, CalypsoAI, Palo Alto AI Security, Nightfall AI, and Harmonic Security (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, AI governance and compliance registers, programmable policy enforcement, model security scanning, red teaming, and privacy-preserving DLP gateways — ideal for AI governance leads, CISOs, DevSecOps engineers, and compliance architects.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## 📑 Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## 📊 Sector Overview & Market Dynamics

The global AI security and governance market is estimated at **$3.5B–$5.0B+ in 2026–2027**, driven by enterprise GenAI adoption, shadow AI proliferation, and mandatory regulatory enforcement under the EU AI Act, NIST AI RMF, and ISO/IEC 42001. The sector is **moderately fragmented and rapidly consolidating**: major cybersecurity incumbents (Palo Alto Networks, Zscaler, F5, Check Point) are acquiring specialized runtime guardrail and MLSecOps startups, while pure-play governance and DLP vendors compete across specialized compliance and data-protection niches.

## ☁️ SaaS/Hosted Platforms

| Product | Description | Pricing | Free Tier Limit | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[Palo Alto Networks AI Security (Prisma AIRS)](https://paloaltonetworks.com)** | Comprehensive AI security and governance platform delivering inline shadow AI access control, AI Security Posture Management (AI-SPM), automated red teaming, and runtime defense. | Starts ~$1.50/hr (Cloud NGFW) / ~$2,000/mo (Prisma AIRS) | 30-day EVAL / LAB license for enterprise evaluation | ~$8.0B+ annual rev (~$110B+ market cap) |
| **[Zscaler Security for AI](https://zscaler.com)** | Zero-trust AI security and governance suite providing shadow AI discovery, user prompt/response DLP inspection, risk scoring, and granular access policies across public and private GenAI applications. | Starts ~$5/user/mo (Zero Trust Exchange add-on) | 30-day guided Secure AI Starter Pack (detect-and-monitor mode) | ~$2.5B+ ARR (~$30B+ market cap) |
| **[Protect AI](https://protectai.com)** | End-to-end MLSecOps and AI security governance platform offering AI Bill of Materials (AI-BOM), model serialization scanning, posture management, and runtime threat protection (acquired by Palo Alto Networks). | Starts ~$1,500/mo (AWS Marketplace / Prisma AIRS credits) | 14-day scoped enterprise evaluation via cloud marketplace | ~$600M est. acquisition value (2025) |
| **[HiddenLayer](https://hiddenlayer.com)** | Adversarial AI security platform combining supply-chain model scanning, automated penetration testing, and Machine Learning Detection and Response (MLDR) across production environments. | Starts ~$2,000/mo (modular enterprise tier) | 14-day scoped enterprise evaluation & attack simulation | $156M+ raised ($10M+ ARR) |
| **[CalypsoAI](https://calypsoai.com)** | Enterprise AI security and governance platform pairing model-agnostic runtime guardrails and automated adversarial red-teaming with centralized compliance auditing (acquired by F5). | Starts ~$1,500/mo (F5 AI Guardrails enterprise tier) | 14-day scoped enterprise evaluation via F5 sales | ~$180M acquisition value (2025) |
| **[Lakera](https://lakera.ai)** | Real-time AI security firewall and red-teaming platform protecting LLM applications and agents against prompt injections, jailbreaks, and sensitive data exposure (acquired by Check Point). | $0/mo (Community); Paid from ~$500/mo | Up to 10,000 screening requests/mo, 8,000-token max prompt | ~$100M–$250M est. valuation (acquired 2025) |
| **[Nightfall AI](https://nightfall.ai)** | AI-native Data Loss Prevention (DLP) platform using deep-learning classifiers to detect, redact, and govern PII, credentials, and sensitive IP across LLM APIs, browsers, and SaaS tools. | Starts ~$125/user/yr (Foundation) / ~$140/user/yr (Endpoint) | 14-day free trial (full DLP & AI classifier access) | ~$135M–$190M est. valuation (~$25M–$35M ARR) |
| **[Harmonic Security](https://harmonic.security)** | Context-aware AI data protection and governance solution utilizing specialized small language models to prevent corporate IP leaks into GenAI tools while coaching employees on safe usage. | Starts ~$60/user/yr (Explore tier, annual contract) | 14-day guided shadow AI discovery pilot | $76M total funding (~$7M est. rev) |
| **[Credo AI](https://credo.ai)** | Enterprise AI governance, risk, and compliance platform automating AI system registries, Policy Packs, technical risk assessments, and audit-ready evidence for the EU AI Act and NIST AI RMF. | Starts ~$2,500/mo (annual enterprise subscription) | 14-day guided enterprise PoC (up to 5 AI use cases) | $41M+ total funding (~$4M–$8M est. rev) |
| **[Holistic AI](https://holisticai.com)** | AI governance and risk management suite delivering centralized AI inventories, automated fairness, robustness, and privacy audits, and global regulatory compliance tracking. | Starts ~$2,000/mo (annual governance tier) | 14-day scoped enterprise demo & pilot audit | ~$8M–$13M est. rev |



## 🛠️ Open-Source GitHub Projects

- **[LiteLLM Proxy](https://github.com/BerriAI/litellm)** [![GitHub_Stars](https://img.shields.io/github/stars/BerriAI/litellm?style=social&color=white)](https://github.com/BerriAI/litellm/stargazers)  
  Centralized open-source LLM gateway routing, RBAC key governance, spend budgets, and pluggable guardrail hooks across 100+ model providers.

- **[Promptfoo](https://github.com/promptfoo/promptfoo)** [![GitHub_Stars](https://img.shields.io/github/stars/promptfoo/promptfoo?style=social&color=white)](https://github.com/promptfoo/promptfoo/stargazers)  
  Open-source CLI and CI/CD evaluation and red-teaming framework mapping automated adversarial test suites directly to OWASP LLM Top 10, NIST AI RMF, and MITRE ATLAS controls.

- **[OpenMetadata](https://github.com/open-metadata/OpenMetadata)** [![GitHub_Stars](https://img.shields.io/github/stars/open-metadata/OpenMetadata?style=social&color=white)](https://github.com/open-metadata/OpenMetadata/stargazers)  
  Unified open-source metadata, lineage, and governance catalog supporting ML model inventories, automated spaCy PII classification, ownership tracking, and policy enforcement.

- **[NVIDIA garak](https://github.com/NVIDIA/garak)** [![GitHub_Stars](https://img.shields.io/github/stars/NVIDIA/garak?style=social&color=white)](https://github.com/NVIDIA/garak/stargazers)  
  Open-source LLM vulnerability scanner and red-teaming framework providing automated adversarial probing to validate security governance controls prior to deployment.

- **[DataHub](https://github.com/datahub-project/datahub)** [![GitHub_Stars](https://img.shields.io/github/stars/datahub-project/datahub?style=social&color=white)](https://github.com/datahub-project/datahub/stargazers)  
  Enterprise data and AI metadata cataloging platform delivering column-level lineage, ownership governance, and automated compliance tagging.

- **[Microsoft Presidio](https://github.com/microsoft/presidio)** [![GitHub_Stars](https://img.shields.io/github/stars/microsoft/presidio?style=social&color=white)](https://github.com/microsoft/presidio/stargazers)  
  Industry-standard open-source PII and PHI detection and anonymization framework used to enforce data privacy governance across prompts, logs, and RAG ingestion pipelines.

- **[Open Policy Agent (OPA)](https://github.com/open-policy-agent/opa)** [![GitHub_Stars](https://img.shields.io/github/stars/open-policy-agent/opa?style=social&color=white)](https://github.com/open-policy-agent/opa/stargazers)  
  General-purpose open-source policy-as-code engine (Rego) enabling unified, auditable authorization and governance rules across AI gateways, microservices, and agent tool calls.

- **[NVIDIA NeMo Guardrails](https://github.com/NVIDIA/NeMo-Guardrails)** [![GitHub_Stars](https://img.shields.io/github/stars/NVIDIA/NeMo-Guardrails?style=social&color=white)](https://github.com/NVIDIA/NeMo-Guardrails/stargazers)  
  Programmable open-source toolkit for enforcing topical, safety, and compliance policies across conversational and agentic LLM applications via Colang workflows.

- **[Guardrails AI](https://github.com/guardrails-ai/guardrails)** [![GitHub_Stars](https://img.shields.io/github/stars/guardrails-ai/guardrails?style=social&color=white)](https://github.com/guardrails-ai/guardrails/stargazers)  
  Open-source Python framework for adding structural, type, and quality guardrails to LLM outputs using composable validators from the Guardrails Hub.

- **[Giskard](https://github.com/Giskard-AI/giskard)** [![GitHub_Stars](https://img.shields.io/github/stars/Giskard-AI/giskard?style=social&color=white)](https://github.com/Giskard-AI/giskard/stargazers)  
  Open-source AI quality and security testing suite automatically scanning ML and LLM applications for bias, hallucinations, prompt injection, and sensitive data disclosure.

- **[CISO Assistant (Intuitem)](https://github.com/intuitem/ciso-assistant-community)** [![GitHub_Stars](https://img.shields.io/github/stars/intuitem/ciso-assistant-community?style=social&color=white)](https://github.com/intuitem/ciso-assistant-community/stargazers)  
  Self-hosted open-source GRC and AI governance platform featuring built-in compliance mappings for the EU AI Act, NIST AI RMF, and ISO/IEC 42001 alongside centralized risk registers.

- **[LLM Guard (Protect AI)](https://github.com/protectai/llm-guard)** [![GitHub_Stars](https://img.shields.io/github/stars/protectai/llm-guard?style=social&color=white)](https://github.com/protectai/llm-guard/stargazers)  
  Modular open-source security toolkit offering inline pre- and post-inference scanners for prompt injection, PII anonymization, secrets detection, and ban-topics governance.

- **[Microsoft Responsible AI Toolbox](https://github.com/microsoft/responsible-ai-toolbox)** [![GitHub_Stars](https://img.shields.io/github/stars/microsoft/responsible-ai-toolbox?style=social&color=white)](https://github.com/microsoft/responsible-ai-toolbox/stargazers)  
  Integrated open-source suite for fairness auditing, error analysis, interpretability, counterfactuals, and Responsible AI scorecards.

- **[ModelScan (Protect AI)](https://github.com/protectai/modelscan)** [![GitHub_Stars](https://img.shields.io/github/stars/protectai/modelscan?style=social&color=white)](https://github.com/protectai/modelscan/stargazers)  
  Open-source model serialization scanner inspecting PyTorch, TensorFlow, Keras, and Pickle artifacts for arbitrary code execution and supply-chain backdoors before registry promotion.

- **[Credo AI Lens](https://github.com/credo-ai/credoai_lens)** [![GitHub_Stars](https://img.shields.io/github/stars/credo-ai/credoai_lens?style=social&color=white)](https://github.com/credo-ai/credoai_lens/stargazers)  
  Open-source Python AI governance and assessment framework evaluating ML models and datasets for fairness, performance, privacy, and security risks while exporting structured compliance evidence.

**Frameworks for building custom systems**: Combine **CISO Assistant** + **OpenMetadata** (AI inventory, lineage & regulatory GRC) with **Credo AI Lens + Giskard** (fairness, risk & red-team audits), **ModelScan** (artifact supply-chain gating), and **NeMo Guardrails + Microsoft Presidio** (runtime policy & DLP enforcement) for end-to-end open-source AI security and governance.



## 🤝 How to Contribute



1. Fork the repo.

2. Add/edit entries in `README.md` (follow existing format).

3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.

4. Submit PR with a short explanation.



Star the repo if you find it useful!



## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-AI-Security-Governance&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-AI-Security-Governance&type=date&legend=top-left)

## 💖 Support

Thank you for exploring **Awesome AI Security & Governance**! If you find this resource helpful for your AI security, compliance, or engineering work, please **star, fork, and share** the repository to help others discover it.

☕ **[Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)**
