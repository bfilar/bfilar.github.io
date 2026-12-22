---
name: "Bobby Filar"
title: "Head of AI, Sublime Security"
location: "Minneapolis, MN, USA"
experience:
  - role: "Head of AI"
    institution: "Sublime Security"
    period: "2022 — present"
    description:
      - "Stood up Sublime Labs, Sublime's applied AI research lab pairing AI researchers with detection experts; launched BITE Hard, a benchmark of 424 hard-to-call emails on which 11 frontier models were tested, and published follow-ups measuring harness and fine-tuning uplift."
      - "Designed and co-developed ADÉ (Autonomous Detection Engineer), a specialized coding agent that writes detections through a knowledge base, tool use, and specialized sub-agents."
      - "Co-authored an agent evaluation framework for LLM-generated security rules with hold-out human baselines; introduced metrics for detection accuracy (unique-TP precision), brittleness → robustness, and cost-to-pass syntactic validation."
      - "Built MQLBench, a 30k-example natural-language-to-security-DSL benchmark with a four-metric evaluation framework (validity, field-overlap, LLM-judge, execution-grounded behavioral scoring) and a public six-model leaderboard."
      - "Architected ASA (Autonomous Security Analyst), a deep-reasoning agent for triaging phishing emails."
      - "Designed and shipped a multi-stage prompt-injection detection system (ModernBERT classifier + conformal calibration + LLM-judge cascade)."
      - "Designed a safety-gated LLM-judge rubric for AI-generated phishing simulations, validated via adversarial-degradation and cross-model agreement testing before production use."
      - "Optimized models for resource efficiency, enabling daily operation across millions of emails at a fraction of the prior compute cost."
  - role: "Senior Manager, Security Machine Learning"
    institution: "Elastic"
    period: "2019 — 2022"
    description:
      - "Led Security ML as a function at Elastic — owned the research agenda, scaled the team 3× in 18 months, and shipped ML-backed initiatives like automated alert triage end-to-end from data to production."
      - "Co-authored a passive-aggressive learning method to patch deployed malware-detection models to individual customer environments post-deployment, cutting false positives 23× without retraining or sharing sensitive data."
      - "Credited as a MITRE ATT&CK contributor for sub-technique T1547.009 (Shortcut Modification), a persistence technique covering adversary abuse of startup-folder shortcuts."
      - "Designed ProblemChild, a graph-based framework surfacing anomalous parent-child process relationships from endpoint telemetry to catch living-off-the-land and post-exploit behavior that single-process rules miss."
      - "Built an ML service on top of alert feedback that reduced global false positives by ~40% within 48 hours of model releases."
  - role: "Director of Data Science"
    institution: "Endgame (acquired by Elastic)"
    period: "2015 — 2019"
    description:
      - "Led a distributed team of data scientists and engineers at Endgame, shipping ML features and data-pipeline enablers while serving as independent monitor across ML projects — tracking progress and reporting to key stakeholders."
      - "Designed and developed Artemis, one of the earliest natural-language agents for security analysts — a conversational interface to EDR event data that drove triage and hunt workflows in place of a structured query language."
      - "Red-teamed production ML/security models (PE-malware classifiers, tree-based detectors) via adversarial example generation and reinforcement-learning-based evasion techniques to surface blind spots ahead of deployment."
      - "Built and open-sourced malware_rl, an RL framework for adversarially evading ML malware classifiers (Ember, MalConv); adopted as reference tooling in subsequent academic research (cited in ICML 2024)."
  - role: "Senior Data Scientist"
    institution: "Battelle Memorial Institute"
    period: "2011 — 2015"
    description:
      - "Designed and implemented a social-media collection, analysis, and visualization platform."
      - "Developed an authorship-attribution model for source-code attribution."
      - "Built a model demonstrating information diffusion within small online communities and predicting future propagation."
patents:
  - title: "Voice and textual interface for closed-domain environment"
    number: "US20190088254A1"
    year: "2019"
  - title: "Chatbot interface for network security software application"
    number: "US20210176282A1"
    year: "2021"
  - title: "Systems and methods of anomalous pattern discovery and mitigation"
    number: "US20220100857A1"
    year: "2022"
  - title: "Systems and methods for autonomous generation, assessment, and deployment of threat detection instructions in a threat detection and response service"
    number: "US20260303660A1"
    year: "2026"
education:
  - degree: "Graduate Studies"
    institution: "University of Pittsburgh"
    period: ""
  - degree: "Bachelor of Science"
    institution: "Ohio University"
    period: ""
---

## Selected publications

- **Bertiger, Bell, Filar — Threshold-able Hybrid Search on Metadata and Text with Applications to Agentic Memory Stores in Security.** *arXiv preprint, 2026.* [arXiv:2612.08363](https://arxiv.org/abs/2612.08363)
- **Luthra, Jain, Arya, Filar, Bertiger — Evaluating Agentic Learning Harness Capabilities Without Labels via the Scaling Hypothesis.** *CAMLIS 2025.* [arXiv:2608.13608](https://arxiv.org/abs/2608.13608)
- **Bertiger, Filar, et al. — Evaluating LLM-Generated Detection Rules in Cybersecurity.** *CAMLIS 2025.* [arXiv:2509.16749](https://arxiv.org/abs/2509.16749)
- **Brundage, et al. — The Malicious Use of Artificial Intelligence: Forecasting, Prevention, and Mitigation.** *arXiv preprint, 2018* (co-authored with FHI, OpenAI, CSER, EFF, CNAS). [arXiv:1802.07228](https://arxiv.org/abs/1802.07228)
- **Anderson, Kharkar, Filar, et al. — Learning to Evade Static PE Machine Learning Malware Models via Reinforcement Learning.** *arXiv preprint, 2018.* [arXiv:1801.08917](https://arxiv.org/abs/1801.08917)
- **Filar, et al. — Ask Me Anything: A Conversational Interface to Augment Information Security Workers.** *USENIX SOUPS WSIW 2017.* [Workshop paper](https://www.usenix.org/conference/soups2017/workshop-program/wsiw2017/filar)
- **Raff, Fleshman, Zak, Anderson, Filar, McLean — Classifying Sequences of Extreme Length with Constant Memory Applied to Malware Detection.** *AAAI 2021.* [OJS link](https://ojs.aaai.org/index.php/AAAI/article/view/17131)

For the full list, see [Publications](/publications).

## Professional Service

**Program Committees**

- [CAMLIS](https://www.camlis.org/) — Conference on Applied Machine Learning in Information Security
- [WoRMA 2026](https://worma.gitlab.io/2026/) — 5th Workshop on Rethinking Malware Analysis (co-located with IEEE EuroS&P 2026, Lisbon)
- [ACM AISec](https://aisec.cc/) — ACM Workshop on Artificial Intelligence and Security
