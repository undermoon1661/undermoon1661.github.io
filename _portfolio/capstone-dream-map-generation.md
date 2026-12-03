---
title: "LLM-based Procedural 2D Adventure Map Generation"
excerpt: "Capstone Design, Soongsil University (Mar. 2025 – Sep. 2025) · Team Lead (6 members)<br/>A game that turns a user's dream journal into a playable 2D top-down adventure map and generates a psychological analysis report from in-game behavior logs."
collection: portfolio
date: 2025-09-01
---

**Capstone Design, Soongsil University** · Mar. 2025 – Sep. 2025 · Team of 6 (Team Lead)

## Overview
A game that generates a playable 2D top-down adventure map from a user's dream journal, then analyzes the player's in-game behavior logs to produce a psychological analysis report.

## My Role
As team lead, I led project planning and scheduling, and was responsible for training and deploying three AI servers. The backend and Unity client were developed by other team members.

- **Map Generation:** Fine-tuned distilgpt2 on a self-built map dataset, with ChromaDB-based RAG to retrieve similar tilemaps
- **Interaction:** Real-time object dialogue generation using gemma-2b-it
- **Psychological Analysis:** 28-class emotion classifier (gemma-2b-it, QLoRA fine-tuned on GoEmotions) and report generation with gemma-2-9b-it
- **Deployment:** Trained on AWS EC2 (g5.2xlarge) and deployed each server as a Docker container integrated with the Spring backend

## Result
- Average largest connected component (LCC) ratio of **61.14%** across 100 generated maps
