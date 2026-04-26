# README.md 

# Security Case Studies — Supply Chain, CI/CD & Insider Threats

## Overview

This repository contains a structured set of anonymised cybersecurity case studies focusing on modern software security risks, including:

- Software supply chain compromises (npm / Python ecosystems)
- CI/CD pipeline attacks and dependency injection risks
- AI/LLM ecosystem dependency compromise scenarios
- Insider threat models and endpoint-based credential exposure

The case studies are written in a **whitepaper-style format**, designed for academic, research, and professional security analysis purposes.

They are intended to demonstrate how modern software ecosystems fail under real-world adversarial pressure, especially in environments with heavy reliance on third-party dependencies, automation pipelines, and developer tooling.

---

## Structure

The repository is organised into four primary case studies:

### Case Study 1 — Developer Build Tool Supply Chain Compromise
Focuses on malicious compromise of widely used build tools distributed through public package ecosystems (npm).  
Covers:
- Dependency lifecycle attacks
- Developer endpoint exploitation
- Credential harvesting via post-install scripts
- Detection gaps in endpoint security tooling

---

### Case Study 2 — CI/CD Supply Chain Dependency Injection Attack
Focuses on compromise of CI/CD pipelines via malicious dependencies in build and deployment workflows.  
Covers:
- Non-deterministic dependency resolution
- Shared credential risk in CI environments
- Artifact repository compromise
- CI runtime behaviour exploitation

---

### Case Study 3 — AI / LLM Dependency Supply Chain Compromise
Focuses on emerging risks in AI/ML dependency ecosystems (Python-based LLM tooling).  
Covers:
- AI library execution risks
- Prompt/data exfiltration concerns
- Trust boundaries in AI-assisted systems
- Behavioural ambiguity in AI network activity

---

### Case Study 4 — Insider Threat, Endpoint Compromise & Code Exfiltration
Focuses on endpoint compromise, credential leakage, and AI-assisted code exfiltration risks.  
Covers:
- Credential sprawl across developer environments
- Endpoint malware and identity compromise
- SaaS token exposure and blast radius analysis
- AI-assisted repository exfiltration scenarios

---

## Methodology

Each case study follows a consistent analytical structure:

- Introduction  
- Attack surface and preconditions  
- Exploitation mechanism  
- Detection and response timeline  
- Impact assessment  
- Root cause analysis  
- Observations and threat insights  
- Remediation and technical fixes  
- Strategic security evolution  
- Lessons learned  
- References (external sources only)

This structure is designed to mirror real-world security incident postmortems used in enterprise and consultancy environments.

---

## Data Integrity & Scope

- All case studies are **anonymised**
- No proprietary, internal, or sensitive organisational data is included
- External references are used wherever possible for factual grounding
- Internal references (if any existed) are replaced with publicly verifiable sources
- No assumptions are made beyond documented or publicly supported information

---

## References

Each case study includes a dedicated reference section with publicly available sources such as:

- Security vendor postmortems
- Academic research papers
- Open-source vulnerability disclosures
- Threat intelligence reports
- Community incident analyses

A consolidated reference list is also provided where applicable.

CROSS-CASE STRONG “CORE REFERENCES” (USE IN ALL 4 CHAPTERS)

These are your best anchor citations (high credibility, widely accepted in security writing):

https://arxiv.org/abs/2005.09535
https://arxiv.org/abs/2406.10109
https://arxiv.org/abs/1902.09217
https://nx.dev/blog/s1ngularity-postmortem
https://www.exiger.com/perspectives/nx-software-supply-chain-compromise/
https://www.kaspersky.co.uk/blog/nx-build-s1ngularity-supply-chain-attack/29435/

---

## Intended Use

This repository is intended for:

- Cybersecurity research and study
- Threat modelling exercises
- Academic coursework and dissertation support
- Security engineering awareness training
- Supply chain risk analysis reference

---

## Disclaimer

These documents are intended for educational and research purposes only.

They are not affiliated with any organisation and do not represent real internal incident data. All scenarios have been generalised and structured to reflect real-world attack patterns without exposing sensitive or proprietary information.

---

## License

To be defined by repository owner (recommended: MIT or Creative Commons Attribution for research use).

