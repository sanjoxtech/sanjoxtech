# Sanjay Kumar

**Engineering leader building production AI systems: agents, LLM inference and evaluation.**

Former Head of Engineering at Drive lah (Singapore and Australia). I have 10+ years in software
engineering, and I led 12–15 engineers, owning hiring, performance, the product roadmap and the
infrastructure budget.

[Portfolio](https://sanjox.tech) · [LinkedIn](https://www.linkedin.com/in/sanjoxtech/) · [Email](mailto:sanjox.tech@gmail.com)

## What I am building

Three connected systems: one adapts models, one serves them efficiently, and one runs agents on real
tasks. Measured failures from those runs guide the next improvement.

![Connected model, inference and agent systems](assets/model-systems.svg)

| Project | What it is | Measured result |
| --- | --- | --- |
| **[InferStack](https://github.com/sanjoxtech/inferstack)** (open source) | LLM inference engine in PyTorch and Triton: CUDA-graph decode, continuous batching, prefix caching and speculative decoding. A fair benchmark harness runs it against vLLM and SGLang. | Ahead of both in 12 of 16 benchmark cells (1.13–1.55×) on one NVIDIA L4 with Qwen3.5-2B. It still trails on prefill-heavy load, and the README says so. |
| **FactoryOS** (private) | Agent control plane and evaluation lab: durable work graph, Docker and Kubernetes sandboxes, approvals, MCP and A2A, and sealed held-out evals | 99.8% success vs 52–66% for three open-source agent harnesses on the same model, tasks and checker. One harness change added 28 points on 270 unseen coding tasks. |
| **Model Foundry** (private) | Model registry, lineage and post-training (SFT, GRPO, LoRA) | A 2B coding agent went from 13/60 to 41/60 on unseen tasks with GRPO, and scored 180/180 on held-out internal tasks after SFT |

Every result comes from the repo's own dated reports, with the setup stated. FactoryOS and Model Foundry
results are on internal task suites, not public benchmarks.

## Engineering leadership

At Drive lah and Drive mate, I:

- put 8 AI agents into production: support agents handle 60% of support volume, collections reached an
  89% collection rate, and the sales agent converts 23% of leads vs 11% for the human team;
- built an identity-verification pipeline with LLM and vision checks, where edge cases go to human
  reviewers;
- replaced QuickBooks with an in-house AI finance ledger;
- directed the rebuild of the marketplace core into about 19 domain services, using gRPC, Kafka and the
  transactional outbox pattern, with Terraform on AWS;
- set up engineering automation in which Jira tickets become reviewable pull requests through coding
  agents, and engineers always merge.

Company source code and confidential operational details remain private.

## Public work

- **[InferStack](https://github.com/sanjoxtech/inferstack)**: open-source LLM inference engine and benchmark harness.
- **[penprint](https://github.com/sanjoxtech/penprint)**: deterministic text-style checks for writing workflows.
- **[pipper](https://github.com/sanjoxtech/pipper)**: runs the Claude CLI headlessly from scripts and jobs.

## Work with me

I'm based in Delhi, India, and open to Head or Director of Engineering, Staff AI or Platform, and Forward
Deployed AI roles.

**Python · TypeScript · PyTorch · Triton · vLLM · SGLang · AWS · Terraform · Kubernetes · Kafka · PostgreSQL**
