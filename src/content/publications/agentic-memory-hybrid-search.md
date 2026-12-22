---
title: "Threshold-able Hybrid Search on Metadata and Text with Applications to Agentic Memory Stores in Security"
author: "Anna Bertiger, Beth Bell, Bobby Filar"
date: "2026-12-04"
journal: "arXiv preprint"
external_url: "https://arxiv.org/abs/2612.08363"
description: "A hybrid similarity over structured and unstructured data that lets an agentic memory store abstain from retrieval when nothing relevant exists, applied to email security."
tags:
  - "Agentic Systems"
  - "LLMs"
  - "Cybersecurity"
---

Agentic memory is only useful if the agent can tell when it has nothing relevant to recall — especially in security, where passing a weak match to an agent is worse than passing nothing. This paper proposes a similarity that pulls together items sharing rare structured data and items with similar text, then compares it against a chosen threshold to decide whether to retrieve the closest item or abstain.

It is compared against a baseline of concatenated structured and unstructured embeddings, and evaluated on labeled email campaign data and on a live agentic security system that analyzes potentially malicious email.

[arXiv:2612.08363](https://arxiv.org/abs/2612.08363)
