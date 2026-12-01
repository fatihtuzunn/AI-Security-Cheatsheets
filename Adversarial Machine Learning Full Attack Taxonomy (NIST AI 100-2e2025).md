Source: Vassilev A, Oprea A, Fordyce A, Anderson H, Davies X, Hamin M (2025). NIST AI 100-2e2025.

[Adversarial Machine Learning: A Taxonomy and Terminology of Attacks and Mitigations](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-2e2025.pdf)

**PREDICTIVE AI ATTACKS TAXONOMY**

Availability Violations (NISTAML.01)  
— Model Poisoning (NISTAML.011)  
— Clean-label Poisoning (NISTAML.012)  
— Data Poisoning (NISTAML.013)  
— Energy-latency (NISTAML.014)

Integrity Violations (NISTAML.02)  
— Clean-label Poisoning (NISTAML.012)  
— Clean-label Backdoor (NISTAML.021)  
— Evasion (NISTAML.022)  
— Backdoor Poisoning (NISTAML.023)  
— Targeted Poisoning (NISTAML.024)  
— Black-box Evasion (NISTAML.025)  
— Model Poisoning (NISTAML.026)

Privacy Compromises (NISTAML.03)  
— Model Extraction (NISTAML.031)  
— Reconstruction (NISTAML.032)  
— Membership Inference (NISTAML.033)  
— Property Inference (NISTAML.034)

Supply Chain Attacks (NISTAML.05)  
— Model Poisoning (NISTAML.051)

**GENERATIVE AI ATTACKS TAXONOMY**

Availability Violations (NISTAML.01)  
— Data Poisoning (NISTAML.013)  
— Indirect Prompt Injection (NISTAML.015)  
— Prompt Injection (NISTAML.018)

Integrity Violations (NISTAML.02)  
— Data Poisoning (NISTAML.013)  
— Indirect Prompt Injection (NISTAML.015)  
— Prompt Injection (NISTAML.018)  
— Backdoor Poisoning (NISTAML.023)  
— Targeted Poisoning (NISTAML.024)  
— Misaligned Outputs (NISTAML.027)

Privacy Compromises (NISTAML.03)  
— Indirect Prompt Injection (NISTAML.015)  
— Prompt Injection (NISTAML.018)  
— Backdoor Poisoning (NISTAML.023)  
— Membership Inference (NISTAML.033)  
— Prompt Extraction (NISTAML.035)  
— Leaking Information from User Interactions (NISTAML.036)  
— Training Data Attacks (NISTAML.037)  
— Data Extraction (NISTAML.038)  
— Compromising Connected Resources (NISTAML.039)

Misuse Violations (NISTAML.04)  
— Prompt Injection (NISTAML.018)

Supply Chain Attacks (NISTAML.05)  
— Model Poisoning (NISTAML.051)

**ATTACK CLASSIFICATION DIMENSIONS**

1 — Attacker Goals & Objectives  
— Availability Breakdown: disrupt system services for other users  
— Integrity Violation: force misperformance / misclassification  
— Privacy Compromise: leak restricted data about model or training data  
— Misuse Violation (GenAI only): circumvent safety measures for harmful use

2 — Stages of Learning  
— Training-time attacks: poisoning (data poisoning, model poisoning, backdoor)  
— Deployment-time attacks: evasion, privacy, prompt injection

3 — Attacker Capabilities  
— Training Data Control: insert or modify training samples  
— Model Control: modify model parameters (trojans, federated learning)  
— Testing Data Control: perturb inputs at inference time  
— Label Limit: clean-label attacks (no control over labels)  
— Source Code Control: modify ML algorithm code or libraries  
— Query Access: submit queries and receive predictions (MLaaS)

4 — Attacker Knowledge  
— White-box: full knowledge (architecture, parameters, training data)  
— Black-box: minimal/no knowledge, only query access  
— Gray-box: partial knowledge (e.g., architecture but not parameters)

5 — Data Modality  
— Image (including LIDAR, SAR, IR, hyperspectral)  
— Text / NLP  
— Audio  
— Video  
— Cybersecurity (network, host, program-level)  
— Tabular data  
— Multimodal

**PREDICTIVE AI — DETAILED ATTACK BREAKDOWN**

EVASION ATTACKS (NISTAML.022, NISTAML.025)

White-box evasion:  
— L-BFGS (Szegedy et al., 2013): optimization-based, L2 norm  
— Gradient Attack (Biggio et al., 2013): gradient optimization, binary classifiers  
— FGSM (Goodfellow et al., 2014): single-step gradient sign, L∞  
— Iterative FGSM / BIM (Kurakin et al., 2016): multi-step FGSM  
— DeepFool (Moosavi-Dezfooli et al., 2016): minimum L2 perturbation  
— Carlini-Wagner / C&W (Carlini & Wagner, 2017): optimization, L0/L2/L∞  
— PGD (Madry et al., 2017): projected gradient descent, L2/L∞  
— Universal Perturbations (Moosavi-Dezfooli et al., 2017): image-agnostic  
— FENCE (Chen et al.): white-box evasion for discrete/constrained domains

Black-box evasion:  
— Score-based: zeroth-order optimization, natural evolution strategies, random walks, discrete optimization, Bayesian optimization  
— Decision-based: Boundary Attack, HopSkipJumpAttack, OPT attack, Sign-OPT, Bayesian optimization  
— Transfer-based: substitute model training, ensemble transfer

Physically realizable attacks:  
— Adversarial glasses (Sharif et al., 2016): face recognition evasion  
— Adversarial road signs (Eykholt et al., 2018): sticker-based misclassification  
— ShapeShifter (Chen et al., 2018): object detector evasion

Other modalities:  
— Audio: Carlini-Wagner audio attack (targeted speech-to-text)  
— Video: sparse frame attacks, dense frame attacks  
— Text: adversarial text examples (Jia & Liang), semantic robustness  
— Cybersecurity: malware evasion, PDF malware, Android malware, network IDS evasion

POISONING ATTACKS

Availability poisoning (NISTAML.013):  
— Label Flipping: alter training labels  
— Optimization-based: bilevel optimization (SVM, regression, neural networks)  
— Clean-label Availability: generative model + noise (NISTAML.012)  
— Gradient Alignment: minimal data modification  
— Unsupervised Poisoning: clustering, anomaly detection

Targeted poisoning (NISTAML.024):  
— Influence Functions (Koh & Liang, 2017): fine-tuning setting  
— StingRay (Suciu et al.): feature-space modification  
— Feature Collision (Shafahi et al., 2018): clean-label, fine-tuning  
— ConvexPolytope / BullseyePolytope: ensemble-optimized  
— MetaPoison: meta-learning optimization  
— Witches' Brew (Geiping et al., 2020): gradient alignment, state-of-the-art  
— Subpopulation Poisoning: affects entire subpopulation

Backdoor poisoning (NISTAML.021, NISTAML.023):  
— BadNets (Gu et al., 2017): patch trigger, first backdoor attack  
— Blended Backdoor (Chen et al., 2017): trigger blended into data  
— Clean-label Backdoor (Turner et al., 2019): no label control needed  
— Latent Backdoor (Yao et al.): survives fine-tuning  
— Backdoor Generating Network / BaN: dynamic trigger location  
— Steganography Backdoor (Li et al.): hidden trigger via steganography  
— Reflection Backdoor (Li et al.): natural image reflections as trigger  
— Physical Object Trigger (Wenger et al.): sunglasses, earrings  
— Architectural Backdoor: model structure modification  
— NLP Backdoors (Chen et al., Li et al.): character/word/sentence-level  
— Audio Backdoor (Shi et al.): unnoticeable audio trigger  
— Cybersecurity Backdoor (Severi et al.): malware classifiers, Jigsaw Puzzle

Model poisoning (NISTAML.011, NISTAML.026):  
— TrojNN: reverse-engineer trigger, retrain with embedded trigger  
— Federated Learning Poisoning: malicious client updates  
— Model Replacement / Boosting: targeted model poisoning in FL  
— Backdoor via FL: trigger injection via malicious updates  
— Dropout Attack: supply-chain, manipulate training randomness

PRIVACY ATTACKS

Data Reconstruction (NISTAML.032):  
— Dinur-Nissim Reconstruction: recover data from aggregate statistics  
— Model Inversion (Fredrikson et al.): reconstruct class representatives  
— Reconstructor Network (Balle et al.): recover samples from parameters  
— Binary/Multi-class Reconstruction (Haim et al.): implicit bias exploitation  
— Attribute Inference: extract sensitive attributes with partial knowledge

Membership Inference (NISTAML.033):  
— Loss-based Attack (Yeom et al.): threshold on loss value  
— Shadow Models (Shokri et al., 2017): meta-classifier on shadow models  
— LiRA (Carlini et al.): likelihood ratio, Gaussian assumption  
— One-sided Hypothesis Test (Ye et al.)  
— Quantile-based Attack (Lopez et al.): single model, confidence scores  
— Label-only MIA: only predicted labels available

Property Inference (NISTAML.034):  
— White-box Property Inference (Ateniese et al.): HMM, SVM  
— Black-box Property Inference: query-based, label or probability access  
— Poisoning-enhanced Property Inference

Model Extraction (NISTAML.031):  
— Direct Extraction (Tramèr et al., 2016): algebraic computation of weights  
— Active Learning Extraction: guided queries  
— Reinforcement Learning Extraction: adaptive query strategy  
— Side-channel Extraction: electromagnetic, Rowhammer

**GENERATIVE AI — DETAILED ATTACK BREAKDOWN**

SUPPLY CHAIN ATTACKS (NISTAML.05, NISTAML.051)  
— Data Poisoning: corrupt pre-training or fine-tuning data  
— Model Poisoning: insert trojans into pre-trained models

DIRECT PROMPTING ATTACKS (NISTAML.018)

Attack techniques:  
— Manual Jailbreaks: role-playing, hypothetical scenarios, obfuscation  
— Optimization-based Jailbreaks (GCG / Zou et al., 2023): adversarial suffixes via gradient  
— LLM-assisted Jailbreaks (PAIR / Chao et al., 2023): iterative refinement  
— Low-resource Language Attacks (Yong et al., 2023): translate to under-resourced languages  
— Multi-turn Attacks: distribute intent across multiple turns  
— Representation Engineering Attacks: manipulate internal representations  
— Fine-tuning Attacks: remove safety alignment via fine-tuning  
— ASCII Art Attack: visual encoding of forbidden terms

Information extraction:  
— Prompt Extraction (NISTAML.035): extract system prompts  
— Training Data Extraction (NISTAML.037, NISTAML.038): extract memorized training data  
— Leaking User Interactions (NISTAML.036): extract conversation data  
— Membership Inference on LLMs (NISTAML.033): determine training set membership

INDIRECT PROMPT INJECTION ATTACKS (NISTAML.015)  
— Availability Attacks: denial of service via injected instructions  
— Integrity Attacks: manipulate outputs via poisoned external content (documents, web pages, RAG data)  
— Privacy Compromise (NISTAML.039): exfiltrate data to attacker via injected instructions in retrieved content

MISUSE VIOLATIONS (NISTAML.04)  
— Generating harmful content via prompt manipulation  
— Circumventing safety guardrails for prohibited use cases

SECURITY OF AGENTS  
— Tool misuse via prompt injection  
— Unauthorized actions in agentic systems  
— Compromising connected resources

**EVASION MITIGATIONS**  
— Adversarial Training (Goodfellow et al., 2014; Madry et al., 2017)  
— Randomized Smoothing (Lecuyer et al.; Cohen et al., 2019)  
— Formal Verification (Reluplex, AI2, DeepPoly, ReluVal, FGP)

**POISONING MITIGATIONS**  
— Training Data Sanitization (RONI, outlier detection, clustering, spectral signatures)  
— Trigger Reconstruction (NeuralCleanse, ABS)  
— Model Inspection & Sanitization (NeuronInspect, DeepInspect, MNTD)  
— Certified Defenses (BagFlip, Deep Partition Aggregation, FCert)  
— Robust Training (ensemble voting, trimmed loss, randomized smoothing)

**PRIVACY MITIGATIONS**  
— Differential Privacy (DP-SGD, DP-FTRL, DP Matrix Factorization)  
— Privacy Auditing (canary insertion, membership inference-based)  
— Machine Unlearning (exact retraining, approximate unlearning)  
— Query Limiting & Suspicious Query Detection (model extraction)

**GENAI MITIGATIONS**  
— Safety Alignment (RLHF, Constitutional AI, DPO)  
— Input/Output Filtering (guardrails, classifiers)  
— Instruction Hierarchy (system > user > tool)  
— Red-teaming & Benchmarking