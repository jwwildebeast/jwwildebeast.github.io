---
layout: archive
title: "CV"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

{% include base_path %}

[Download my CV (PDF)]({{ base_path }}/files/John_Williams_CV.pdf)

Education
======
* **Ph.D., Industrial and Systems Engineering**, University of Tennessee, Knoxville, Jun 2024 – expected Dec 2027
  * Ph.D. candidate; comprehensive exams passed
* **M.S., Industrial and Systems Engineering**, University of Tennessee, Knoxville, 2026
  * Earned concurrently with the Ph.D.
* **B.S., Computer Science** (Software Engineering concentration), Colorado Technical University, 2023
  * Summa Cum Laude; GPA 3.98/4.00

Research experience
======
* **Graduate Research Assistant, Applied Systems Laboratory**, University of Tennessee, Knoxville, Jan 2024 – present
  * Led development of an XR digital twin for industrial motor predictive maintenance, now copyrighted by UT and being licensed for commercialization ([project page]({{ base_path }}/portfolio/xr-digital-twin/))
  * Design and evaluate LLM-based agents and multi-agent systems for complex reasoning, planning, and decision-making; built CortexRuntime, an event-sourced multi-agent runtime with market-based task scheduling and policy-gated tool use
  * Built graphmem, a graph-database (FalkorDB/Cypher) plus vector-search agentic memory system for LLM agents combining RAG and GraphRAG, with a swappable multimodal embedding backend (text/image/video); manuscript under review at ICLR
  * Studying repeated cycles of LoRA fine-tuning, weight merging, and quantization across open-weight model families (Qwen, Phi, Gemma, and others) to measure whether fine-tuning recovers capability lost to quantization; abstract submitted to IISE; preprint submitted to arXiv
  * Applied the same fine-tuning pipeline to train an LLM as a cybersecurity analyst on 23 NIST security publications, benchmarked on CyberMetric-10000 and CTIBench (MITRE ATT&CK/CWE/CAPEC)
  * Built CNN classifiers (ResNet18/50, EfficientNet-B0) for mechanical CAD part classification, including a domain-randomized synthetic-rendering pipeline generating ~46,680 training images from CAD/STL meshes, validated against real-world photos of the same parts ([project page]({{ base_path }}/portfolio/cad-vision-model/))
  * Fine-tuned multimodal vision-language models (LLaVA, Qwen-VL) to classify motor fault types from vibration waveform/FFT plots as an exploratory alternative to tabular sensor features
  * Study how AI assistants affect human situational awareness and team performance
  * Apply agent-based simulation and machine learning to model sociotechnical systems
* **Graduate Research Assistant, Ideation Laboratory (iLab)**, University of Tennessee, Knoxville, Aug 2023 – Jan 2024
  * Advisor: Dr. Xueping Li
  * Developed a digital twin framework for predictive maintenance combining machine learning with LLM-generated maintenance work instructions
  * Contributed to rule-based automated cancer staging from scanned pathology reports

Intellectual property and technology transfer
======
* **XR Digital Twin for Industrial Motor Predictive Maintenance**: copyrighted software, University of Tennessee; co-developer. Licensing to industry partners for commercialization in progress.

Independent projects
======
* **Interactive ML Trainer**: Streamlit app that trains a Random Forest and an LSTM live, in-browser, on any uploaded labeled dataset, with automated EDA and side-by-side model comparison ([project page]({{ base_path }}/portfolio/interactive-ml-trainer/))
* **NIST Vulnerability Checker**: command-line toolkit against the NIST NVD API 2.0 that scans software inventories, installers, and ISO images for known CVEs and generates CVSS-scored vulnerability reports ([project page]({{ base_path }}/portfolio/nist-vulnerability-checker/))
* **ImaGen**: self-hosted, fully offline text-to-image generation (Qwen-Image) served through a local Ollama-compatible runtime

Publications
======
  <ul>{% for post in site.publications reversed %}
    {% include archive-single-cv.html %}
  {% endfor %}</ul>

Talks, posters and demonstrations
======
  <ul>{% for post in site.talks reversed %}
    {% include archive-single-talk-cv.html  %}
  {% endfor %}</ul>

Mentoring
======
* Peer mentor, Applied Systems Laboratory, 2024 – present: mentor fellow students on research methods, tooling, and project development, and give pre-submission feedback on lab members' manuscripts

Honors and awards
======
* Summa Cum Laude, B.S. Computer Science, Colorado Technical University, 2023
* Upsilon Pi Epsilon, Computer Science Honor Society
* Purple Beacon Award for quality performance, FedEx Office

Certifications
======
* NIST Cyber Quests, Fall 2026
* Deep Learning with PyTorch: Zero to GANs, Jovian / freeCodeCamp, 2021
* Data Analysis with Python: Zero to Pandas, Jovian / freeCodeCamp, 2020

Skills
======
* **Languages:** Python, R, Java, C++, JavaScript, SQL
* **AI and machine learning:** PyTorch, TensorFlow/Keras, scikit-learn; CNNs (ResNet, EfficientNet, DenseNet), RNNs (LSTM, GRU), transfer learning, large language models, LLM agents and multi-agent systems, fine-tuning (LoRA, model merging, quantization), RAG and GraphRAG, multimodal/vision-language models, data analysis and visualization
* **Computer vision:** image classification, synthetic data generation and domain randomization, medical imaging classification
* **Cybersecurity:** CVE/CVSS vulnerability analysis (NIST NVD API), security-domain LLM benchmarking (CyberMetric, CTIBench)
* **Modeling and methods:** agent-based modeling, simulation, digital twins, optimization, graph theory, parallel computing, human-computer interaction, VPN/secure remote access

Professional memberships
======
* Association for Computing Machinery (ACM)
* Institute for Operations Research and the Management Sciences (INFORMS)
* Institute of Industrial and Systems Engineers (IISE)
* Upsilon Pi Epsilon

Prior professional experience
======
* **Medical Coder / Biller**, Dermatopathology Partners, Sep 2019 – Jun 2023
* **Store Manager**, FedEx Office, Mar 2012 – Sep 2019
