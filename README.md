# Younes Hassani

**Machine learning researcher and engineer — scientific ML, agentic AI, evaluation.** Berlin, Germany.

I work at the point where machine learning research meets systems that have to hold up in production. Currently Senior ML Research Engineer at Sabo Mobile IT and finishing a PhD in Mathematics at Freie Universität Berlin, with research done at the Fritz-Haber-Institut der Max-Planck-Gesellschaft.

## What I work on

- **Scientific ML** — neural network surrogates that replaced kinetic Monte Carlo simulations in device-scale catalysis models, accelerating them 100×, then coupled to finite volume transport models in Julia.
- **Small language models under constraints** — trained SLMs with reinforcement learning and DPO to obey the physical constraints of different industrial machines, raising constraint adherence in multi-step planning from 60% to over 90%.
- **Knowledge systems for agents** — knowledge graphs and semantic layers that give LLM agents a consistent, queryable view of machines, processes and documentation, with schema-validated actions and guardrails.
- **Evaluation** — the part I care most about. Benchmark datasets, LLM-as-judge harnesses, ablation studies, regression pipelines, uncertainty and sensitivity analysis. A model is only as good as the evidence that it can be trusted.

## Selected work

| | |
|---|---|
| **Neural surrogates for multiscale simulation** | Regression networks trained on kMC data to predict reaction rates from electrostatic potential, concentration and temperature (oxygen reduction on Pt(111)); architecture and training-set comparisons tracked in Weights & Biases; uncertainty propagated through to continuum simulations. Presented at ModVal 2023. |
| **SenseDrive** | Industrial knowledge and action platform, led end to end. A/B tested hypotheses that reduced hallucinations by 50% and improved safety by 80%. The knowledge engine was picked up by other teams for their own agents. |
| **EdgeMind** (with Fraunhofer ITWM and RPTU) | Hardware-aware framework that jointly fine-tunes, compresses and partitions domain-expert SLMs. LoRA/PEFT, quantization and pruning for edge devices, with hardware-in-the-loop optimization. |
| **Knowledge management for VW** | RAG and multi-agent retrieval over 2k Jira tickets, 3k Confluence pages and 100 code repositories, combining dense and sparse search with knowledge graphs. |

## Tools

**ML** · PyTorch (incl. DDP) · Hugging Face Transformers · TensorFlow · Keras · scikit-learn
**LLMs and agents** · LangGraph · LangChain · MCP · multi-agent orchestration · RL · DPO · LoRA/PEFT · quantization · pruning
**Retrieval** · knowledge graphs · semantic layers · embeddings · dense and sparse retrieval · RAG
**Evaluation** · dataset design · LLM-as-judge · ablation studies · statistical testing · Weights & Biases · Phoenix · OpenTelemetry
**Scientific computing** · kinetic Monte Carlo · finite volume methods · spiking neural networks · Linux/HPC (MPI) · CUDA
**Engineering** · Python · C++ · Julia · TypeScript · FastAPI · PostgreSQL · vLLM · llama.cpp · Docker · CI/CD · Azure · AWS

## Background

- **PhD in Mathematics**, Freie Universität Berlin — in progress. Supervised by Rupert Klein (FU Berlin), Sebastian Matera (Fritz-Haber-Institut) and Jürgen Fuhrmann (WIAS).
- **MSc in Physics**, neuromorphic computing — Institute for Advanced Studies in Basic Sciences, Zanjan.
- Earlier: a music recommender scaled to over 1M users, and neuromorphic circuit simulators in C++ and Python for HPC clusters.

## Elsewhere

[LinkedIn](https://www.linkedin.com/in/younes-hassani)
