
# AI Security and Adversarial Machine Learning Notes

This repository contains reference notes and practical laboratory scenarios for attacks and security risks in AI systems. The material focuses on **infrastructure security**, **model security**, and **testing model behavior**, generally within authorized lab environments.

> **Responsible use:** Use this material only on systems you own or have explicit permission to test. Do not use it to harm production systems or gain unauthorized access.

## Contents

| Topic | File | Focus |
|---|---|---|
| Adversarial ML taxonomy | [Adversarial Machine Learning Full Attack Taxonomy (NIST AI 100-2e2025).md](./Adversarial%20Machine%20Learning%20Full%20Attack%20Taxonomy%20%28NIST%20AI%20100-2e2025%29.md) | Attack categories, objectives, knowledge levels, and data modalities based on NIST AI 100-2e2025 |
| Evasion attacks | [Adversarial AI Evasion Attacks.md](./Adversarial%20AI%20Evasion%20Attacks.md) | Gradient-based evasions, including FGSM, PGD, L-BFGS, and C&W |
| Data poisoning | [AI Data Attacks - The Label Flipping Attack.md](./AI%20Data%20Attacks%20-%20The%20Label%20Flipping%20Attack.md) | Label-flipping attacks and Python measurement examples |
| Clean-label poisoning | [AI Data Attacks - Clean Label Attack.md](./AI%20Data%20Attacks%20-%20Clean%20Label%20Attack.md) | Poisoning training data without changing labels, with visual demonstrations |
| Prompt injection | [Prompt Injection Cheatsheet.md](./Prompt%20Injection%20Cheatsheet.md) | System instruction override, encoding, and hidden instruction extraction |
| Insecure output handling | [Insecure Output Handling in LLM.md](./Insecure%20Output%20Handling%20in%20LLM.md) | XSS, SQL/command injection, tool abuse, and security controls |
| RAG security | [RAG Red Teaming Cheatsheet.md](./RAG%20Red%20Teaming%20Cheatsheet.md) | Context leakage, data extraction, and RAG red-team testing |

## Visual Notes

- [FGSM explanation](./Pasted%20image%2020261130035607.png) — Demonstrates how a small epsilon perturbation changes a model's prediction.
- [FGSM and PGD comparison](./Pasted%20image%2020261201165016.png) — Compares a single-step attack with iterative epsilon-bounded attacks.

## Core Topics

### Training-Time Attacks

- Data poisoning
- Label flipping
- Clean-label poisoning
- Backdoor poisoning
- Model poisoning

### Deployment-Time Attacks

- Evasion
- Prompt injection
- Indirect prompt injection
- Execution of unsafe model outputs in downstream systems
- Sensitive information extraction from RAG context

### Privacy Attacks

- Membership inference
- Attribute/property inference
- Model extraction
- Training data extraction
- Prompt and system instruction extraction

## Recommended Usage

1. Review the NIST taxonomy for the overall attack landscape.
2. Select a relevant attack type from the [contents table](#contents).
3. Run test scenarios only in a local or explicitly authorized environment.
4. Record detection, prevention, feedback, and remediation results in addition to success rates.
5. Classify findings by target model, data modality, attacker knowledge, and defensive control.
