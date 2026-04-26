# Case Study 2 — CI/CD Supply Chain Compromise via Dependency Injection

---

## 1. Introduction

This case study examines a supply chain compromise affecting CI/CD pipelines and developer environments through malicious modifications in widely used HTTP client dependencies and their transitive packages. Unlike isolated endpoint compromises, this incident demonstrates systemic exposure arising from shared build infrastructure, non-deterministic dependency resolution, and insufficient isolation within continuous integration environments.

The primary risk in this case was not limited to individual machines. It extended to pipeline-wide execution contexts with elevated privileges, access to internal systems, and exposure to sensitive credentials used during automated deployment workflows.

---

## 2. Attack Surface and Preconditions

The attack was enabled by a combination of architectural and operational weaknesses within the software delivery lifecycle.

Key preconditions included:

- CI/CD pipelines with unrestricted package installation capabilities
- Non-deterministic dependency resolution across environments
- Shared authentication credentials across multiple repositories and workflows
- Lack of strict artifact integrity enforcement during dependency resolution
- Absence of network egress restrictions in CI execution environments

These conditions allowed a single compromised dependency to propagate across multiple execution environments without consistent version control enforcement or runtime verification.

---

## 3. CI/CD Threat Model

CI/CD systems operate as high-trust execution environments with the following threat surfaces:

- Build agents executing untrusted dependencies
- Artifact registries acting as trust propagation systems
- CI secrets exposed during build-time execution
- Cross-repository credential reuse

This made the CI environment a high-value target because compromise at build time could expose credentials, enable lateral movement, and affect multiple repositories simultaneously.

---

## 4. Exploitation Mechanism

The attacker introduced malicious logic into a widely used HTTP library and one of its transitive dependencies. The malicious code was designed to execute during both installation and runtime phases, depending on the environment in which it was resolved.

In CI/CD systems, the malicious dependency executed within ephemeral build containers. Once active, it initiated outbound network connections to external command-and-control infrastructure. These connections were consistent with structured data exfiltration or remote command signaling patterns.

A key factor in the success of the attack was inconsistent dependency resolution across environments. Different systems resolved different versions of the same dependency tree, meaning the malicious code did not execute uniformly across all systems, complicating detection and response efforts.

---

## 5. Detection and Response Timeline

Detection was achieved through correlation of multiple independent telemetry sources rather than through a single alerting mechanism.

Primary detection inputs included:

- Artifact repository download logs identifying anomalous package retrieval patterns
- Endpoint telemetry indicating unusual outbound network traffic
- Cloud provider alerts flagging suspicious activity within CI infrastructure
- External threat intelligence reports identifying known malicious artifacts

A critical investigative step involved aligning CI pipeline execution timestamps with artifact download events, which enabled identification of specific workflows that executed the compromised dependency.

---

## 6. Impact Assessment

The confirmed impact of this incident included both developer and CI/CD environments:

- Multiple developer machines executed compromised dependencies during local builds
- Several CI/CD pipelines processed malicious packages during automated builds
- Authentication tokens were assumed to be exposed and were rotated as a precautionary measure
- No confirmed compromise of production systems was identified

Despite the absence of confirmed production impact, the potential blast radius was significant due to privileged access within CI/CD environments.

---

## 7. Root Cause Analysis

The root cause was a combination of systemic design weaknesses rather than a single vulnerability.

Key contributing factors included:

- Lack of deterministic dependency locking in CI pipelines
- Shared static credentials across multiple repositories and workflows
- Absence of outbound network restrictions within CI execution environments
- Insufficient validation of artifact integrity prior to execution

These factors collectively enabled the propagation of malicious dependencies across multiple environments without consistent detection or containment.

---

## 8. Attack Classification

This case aligns with known software supply chain attack patterns, including:

- Dependency confusion or dependency injection
- Malicious package update propagation
- CI pipeline credential harvesting through build-time execution

The incident demonstrates how dependency-level compromise can be used to target higher-trust automation systems rather than end-user endpoints alone.

---

## 9. Pipeline Trust Failure Analysis

The trust failure within the pipeline occurred due to several control gaps:

- Absence of artifact provenance verification
- Lack of deterministic dependency resolution enforcement
- Over-permissioned CI tokens
- Missing network segmentation in build runners

Together, these failures allowed malicious package execution to inherit the trust of the CI environment without sufficient validation or containment.

---

## 10. Detection Gaps

Observed detection limitations included:

- Lack of build-time behavioral telemetry
- Insufficient egress monitoring in CI environments
- No dependency integrity anomaly detection

These gaps reduced visibility into malicious dependency execution and delayed containment activities.

---

## 11. Remediation and Technical Fixes

Immediate remediation actions focused on containment and credential protection. Compromised dependencies were removed, and authentication credentials were rotated across affected systems.

Technical remediation included:

- Enforcing deterministic dependency resolution through strict lockfile validation
- Replacing shared credentials with repository-scoped or workflow-scoped identity mechanisms
- Introducing network-level restrictions to limit outbound connectivity from CI environments

These measures reduced the ability of compromised dependencies to execute, spread, or communicate externally.

---

## 12. Strategic Security Evolution

The longer-term response treated CI/CD infrastructure as a hardened execution environment rather than a trusted automation layer.

Key strategic initiatives included:

- Implementation of artifact allowlisting mechanisms
- Segmentation of CI network environments from unrestricted internet access
- Introduction of runtime anomaly detection for dependency behavior
- Migration toward identity-bound authentication per repository or workflow

These measures were designed to reduce systemic blast radius in future supply chain incidents.

---

## 13. Observations and Threat Insights

This incident highlights the evolving role of CI/CD infrastructure as a primary target for supply chain attacks.

Key observations include:

- CI/CD environments function as high-privilege execution systems comparable to production infrastructure
- Shared authentication mechanisms significantly increase incident complexity and forensic effort
- Attackers leverage timing correlation between build execution and dependency retrieval to maximize stealth

The incident reinforces that CI/CD systems are not merely automation tools but critical security boundaries.

---

## 14. Lessons Learned

This incident demonstrates that CI/CD systems represent one of the most critical and vulnerable components in modern software delivery pipelines.

Key lessons learned include:

- Dependency determinism is a security control, not just a build reliability feature
- Shared credentials significantly increase both detection complexity and blast radius
- CI/CD pipelines must be treated as production-grade attack surfaces
- Artifact integrity validation must be enforced at every stage of dependency resolution

---

## 15. References

1. **Reddit / r/SecOpsDaily** — [Axios supply chain attack incident](https://www.reddit.com/r/SecOpsDaily/comments/1sd7crw/axios_supply_chain_attack_incident/)
2. **Reddit / r/SecOpsDaily** — [Axios npm supply chain attack cross-platform RAT](https://www.reddit.com/r/SecOpsDaily/comments/1s8i60h/axios_npm_supply_chain_attack_crossplatform_rat/)
3. **Reddit / r/SecOpsDaily** — [UNC6426 exploits Nx npm supply-chain attack](https://www.reddit.com/r/SecOpsDaily/comments/1rqsiq2/unc6426_exploits_nx_npm_supplychain_attack_to/)
4. **SLSA** — [SLSA v1.0 Requirements](https://slsa.dev/spec/v1.0/requirements)
5. **arXiv** — [Paper 2406.10109](https://arxiv.org/abs/2406.10109)
6. **GitHub Docs** — [Security hardening for GitHub Actions](https://docs.github.com/en/actions/security-guides/security-hardening-for-github-actions)
7. **arXiv** — [Paper 2005.09535](https://arxiv.org/abs/2005.09535)
8. **Nx Blog** — [S1ngularity postmortem](https://nx.dev/blog/s1ngularity-postmortem)
9. **GitHub** — [nrwl/nx security advisories](https://github.com/nrwl/nx/security/advisories)
10. **TechRadar Pro** — [Self-replicating Shai-Hulud infects 147 npm packages with over 2 million downloads per week](https://www.techradar.com/pro/security/self-replicating-shai-hulud-infects-147-npm-packages-with-over-2-million-downloads-per-week)
11. **Reddit / r/sysadmin** — [tinycolor npm package compromised in major supply chain incident](https://www.reddit.com/r/sysadmin/comments/1nij8ie/tinycolor_npm_package_compromised_in_major_supply/)
12. **CISA** — [Software Supply Chain Security Guidance](https://www.cisa.gov/resources-tools/resources/software-supply-chain-security-guidance)

