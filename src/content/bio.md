---
name: "Bobby Filar"
avatar: "prof_pic.png"
shortBio: "Head of AI at Sublime Security. Research on agentic systems, LLM evaluation, adversarial ML, and AI governance."
institution: "Sublime Security"
---

**Head of AI at [Sublime Security](https://sublime.security/). I build and evaluate AI agents that have to work against adversaries.**

I lead the team behind Sublime's detection models and its production agents, ASA and ADÉ, and I stood up [Sublime Labs](https://sublime.security/topic/sublime-labs/), our applied AI research lab. Before Sublime, I led security ML at Elastic and Endgame (acquired by Elastic).

<div class="stat-row">
<div class="stat"><span class="stat-num">71% → 94%</span><span class="stat-label">Same model, inside our harness (<a href="https://sublime.security/blog/measuring-harness-uplift-on-bite-hard/">BITE Hard</a>)</span></div>
<div class="stat"><span class="stat-num">ICML 2024</span><span class="stat-label">Cites my RL tool, <a href="/projects/malware-rl">malware_rl</a></span></div>
<div class="stat"><span class="stat-num">16× faster</span><span class="stat-label">~70% cheaper: our ASA agent in production</span></div>
<div class="stat"><span class="stat-num">3× team</span><span class="stat-label">Elastic security ML, in 18 months</span></div>
</div>

Much of my work addresses three primary challenges that intensify when AI operates in real-world, adversarial environments: comprehensive evaluation, robust architectural security, and evidence-based transition from supervised to autonomous deployment.

Regarding evaluation, I co-authored the [CAMLIS 2025 paper](/projects/camlis-2025), which introduced three methodologies for assessing LLM-generated detection rules. I also lead the [MQL Benchmark](/projects/mql-benchmark), an open-source evaluation suite containing 30,000 examples for testing natural-language-to-DSL generation, accompanied by a public model leaderboard. In terms of security, I designed the [secure-by-design architecture](/projects/secure-by-design-agents) for our two production agents, ASA and ADÉ, emphasizing that the platform, rather than solely the model, should enforce security. For governance, I established and manage Sublime's AI Governance program, which adheres to the [*Trust, Then Autonomy*](/projects/trust-then-autonomy) framework. Under this approach, human oversight is prioritized, and autonomy is incrementally introduced as trust is established through transparency and evidence.

Before joining Sublime, I led security machine learning teams at Elastic and Endgame, where I developed [Artemis](https://www.elastic.co/blog/artemis-intelligent-assistant-cyber-defense), one of the earliest natural language agents designed for security analysts.

My research encompasses adversarial machine learning, malware classification, and human-AI collaboration in security contexts. I have published at AAAI, ACM AISec, and USENIX, and have co-authored significant work on the [malicious use of artificial intelligence](https://arxiv.org/abs/1802.07228).

## Current research interests

- Designing benchmarks and evaluation methodologies for LLM agents deployed in adversarial production environments
- Architecting agent security, including platform-enforced boundaries, prompt injection mitigation, and the implementation of graduated autonomy
- Developing AI governance frameworks that scale proactively with system capabilities rather than reactively adapting to advancements
