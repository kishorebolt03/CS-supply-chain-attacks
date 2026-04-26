# CASE STUDY 2 — CI/CD SUPPLY CHAIN COMPROMISE VIA DEPENDENCY INJECTION

---

## 1. INTRODUCTION

This case study examines a supply chain compromise affecting CI/CD pipelines and developer environments through malicious modifications in widely used HTTP client dependencies and their transitive packages. Unlike isolated endpoint compromises, this incident demonstrates systemic exposure arising from shared build infrastructure, non-deterministic dependency resolution, and insufficient isolation within continuous integration environments.

The primary risk in this case is not limited to individual machines but extends to pipeline-wide execution contexts that possess elevated privileges, access to internal systems, and exposure to sensitive credentials used during automated deployment workflows.

---

## 2. ATTACK SURFACE AND PRE-CONDITIONS

The attack was enabled by a combination of architectural and operational weaknesses within the software delivery lifecycle.

Key preconditions included:

* CI/CD pipelines with unrestricted package installation capabilities
* Non-deterministic dependency resolution across environments
* Shared authentication credentials across multiple repositories and workflows
* Lack of strict artifact integrity enforcement during dependency resolution
* Absence of network egress restrictions in CI execution environments

These conditions allowed a single compromised dependency to propagate across multiple execution environments without consistent version control enforcement or runtime verification.

---

## 3. EXPLOITATION MECHANISM (DETAILED ATTACK FLOW)

The attacker introduced malicious logic into a widely used HTTP library and one of its transitive dependencies. The malicious code was designed to execute during both installation and runtime phases, depending on the environment in which it was resolved.

In CI/CD systems, the malicious dependency executed within ephemeral build containers. Once active, it initiated outbound network connections to external command-and-control infrastructure. These connections were consistent with structured data exfiltration or remote command signaling patterns.

A key factor in the success of the attack was inconsistent dependency resolution across environments. Different systems resolved different versions of the same dependency tree, meaning the malicious code did not execute uniformly across all systems, complicating detection and response efforts.

---

## 4. DETECTION AND RESPONSE TIMELINE

Detection was achieved through correlation of multiple independent telemetry sources rather than a single alerting mechanism.

The primary detection inputs included:

* Artifact repository download logs identifying anomalous package retrieval patterns
* Endpoint telemetry indicating unusual outbound network traffic
* Cloud provider alerts flagging suspicious activity within CI infrastructure
* External threat intelligence reports identifying known malicious artifacts

A critical investigative step involved aligning CI pipeline execution timestamps with artifact download events, enabling identification of specific workflows that executed the compromised dependency.

---

## 5. IMPACT ASSESSMENT

The confirmed impact of this incident included both developer and CI/CD environments.

* Multiple developer machines executed compromised dependencies during local builds
* Several CI/CD pipelines processed malicious packages during automated builds
* Authentication tokens were assumed to be exposed and were rotated as a precautionary measure
* No confirmed compromise of production systems was identified

Despite the absence of confirmed production impact, the potential blast radius was significant due to privileged access within CI/CD environments.

---

## 6. ROOT CAUSE ANALYSIS

The root cause was a combination of systemic design weaknesses rather than a single vulnerability.

Key contributing factors included:

* Lack of deterministic dependency locking in CI pipelines
* Shared static credentials across multiple repositories and workflows
* Absence of outbound network restrictions within CI execution environments
* Insufficient validation of artifact integrity prior to execution

These factors collectively enabled the propagation of malicious dependencies across multiple environments without consistent detection or containment.

---

## 7. OBSERVATIONS AND THREAT INSIGHTS

This incident highlights the evolving role of CI/CD infrastructure as a primary target for supply chain attacks.

Key observations include:

* CI/CD environments function as high-privilege execution systems comparable to production infrastructure
* Shared authentication mechanisms significantly increase incident complexity and forensic effort
* Attackers leverage timing correlation between build execution and dependency retrieval to maximize stealth

The incident reinforces that CI/CD systems are not merely automation tools but critical security boundaries.

---

## 8. REMEDIATION AND TECHNICAL FIXES

Immediate remediation actions focused on containment and credential protection. Compromised dependencies were removed, and authentication credentials were rotated across affected systems.

From a technical standpoint, deterministic dependency resolution was enforced through strict lockfile validation. Shared credentials were progressively replaced with repository-scoped identity mechanisms to reduce cross-system exposure.

Additionally, network-level restrictions were introduced to limit outbound connectivity from CI environments, reducing the ability of compromised dependencies to communicate externally.

---

## 9. STRATEGIC SECURITY EVOLUTION

The strategic response to this incident involved treating CI/CD infrastructure as a hardened execution environment rather than a trusted automation layer.

Key strategic initiatives included:

* Implementation of artifact allowlisting mechanisms
* Segmentation of CI network environments from external internet access
* Introduction of runtime anomaly detection for dependency behaviour
* Migration toward identity-bound authentication per repository or workflow

These measures were designed to reduce systemic blast radius in future supply chain incidents.

---

## 10. LESSONS LEARNED

This incident demonstrates that CI/CD systems represent one of the most critical and vulnerable components in modern software delivery pipelines.

Key lessons include:

* Dependency determinism is a security control, not just a build reliability feature
* Shared credentials significantly increase both detection complexity and blast radius
* CI/CD pipelines must be treated as production-grade attack surfaces
* Artifact integrity validation must be enforced at every stage of dependency resolution

---

## 11. REFERENCES

Incident coverage (Axios + npm compromise)

https://www.reddit.com/r/SecOpsDaily/comments/1sd7crw/axios_supply_chain_attack_incident/
https://www.reddit.com/r/SecOpsDaily/comments/1s8i60h/axios_npm_supply_chain_attack_crossplatform_rat/
https://www.reddit.com/r/SecOpsDaily/comments/1rqsiq2/unc6426_exploits_nx_npm_supplychain_attack_to/

Related npm ecosystem supply chain attack context

https://www.techradar.com/pro/security/self-replicating-shai-hulud-infects-147-npm-packages-with-over-2-million-downloads-per-week
https://www.reddit.com/r/sysadmin/comments/1nij8ie/tinycolor_npm_package_compromised_in_major_supply/

Supply chain research (CI/CD exploitation framing)

https://arxiv.org/abs/2406.10109
https://arxiv.org/abs/2005.09535