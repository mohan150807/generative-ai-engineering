# Generative AI Engineering

A practical, project-driven learning journey from foundational machine learning to production-ready generative AI systems. This repository is a public learning portfolio: it will collect study notes, exercises, reproducible projects, and demonstrations as they are completed.

## Learning objectives

- Build a solid foundation in Python, machine learning, deep learning, NLP, and transformer architectures.
- Design and evaluate LLM applications, including retrieval-augmented generation (RAG), fine-tuning, and tool-using agents.
- Explore multimodal models and apply responsible AI, security, and evaluation practices.
- Deploy, monitor, and iterate on AI systems using modern LLMOps and cloud services.
- Communicate technical decisions through clear documentation, experiments, and project demonstrations.

## Roadmap

The roadmap moves from fundamentals to advanced systems. The 12-week schedule below is a suggested pace, not a prerequisite order for every topic.

| Stage | Topics | Learning outcome |
| --- | --- | --- |
| 1. Foundations | Python, Git, data handling, linear algebra, probability, machine learning | Prepare data, build baselines, and explain core ML concepts |
| 2. Deep learning and NLP | Neural networks, training, tokenization, embeddings, language modeling | Understand how text representations and neural models work |
| 3. Transformers and LLMs | Attention, transformer architectures, prompting, inference, evaluation | Select and assess models for a task |
| 4. LLM applications | Structured output, APIs, RAG, search, data quality, safety | Build grounded applications and measure their quality |
| 5. Adaptation and agents | Fine-tuning, LoRA/PEFT, tool calling, agent patterns | Adapt models and build bounded, testable workflows |
| 6. Advanced systems | Multimodal AI, LLMOps, observability, deployment, cloud | Deliver and maintain reliable AI services |

## 12-week learning schedule

Plan for around 8–10 hours each week. Each week, study the core concepts, implement a small exercise, review what worked, and write a short learning note.

| Week | Focus | Practical outcome |
| --- | --- | --- |
| 1 | Python, Git, virtual environments, data formats | Set up a reproducible workspace and write a small data-processing script |
| 2 | ML workflow, data splits, metrics, classical baselines | Train and evaluate a simple text-classification baseline |
| 3 | Neural networks, optimization, overfitting, PyTorch basics | Train a small neural model and inspect its errors |
| 4 | NLP, tokenization, embeddings, semantic similarity | Compare lexical and embedding-based text search |
| 5 | Attention, transformers, encoder/decoder models | Explain the transformer pipeline and run a pretrained model |
| 6 | LLM prompting, structured outputs, inference, evaluation | Build a prompt experiment with a small, documented test set |
| 7 | RAG foundations: chunking, retrieval, context, citations | Build a question-answering prototype over a small document collection |
| 8 | RAG evaluation, reranking, failure analysis, safety | Measure retrieval and answer quality and document limitations |
| 9 | Fine-tuning, instruction data, LoRA/PEFT | Run a small adaptation experiment when suitable hardware is available |
| 10 | Tool calling, agent patterns, guardrails | Build a constrained tool-using workflow with explicit checks |
| 11 | Multimodal models: image, audio, and vision-language tasks | Prototype one multimodal task and evaluate representative examples |
| 12 | LLMOps, deployment, monitoring, cloud, capstone review | Package a project, document deployment, and present its evaluation |

## Weekly routine

Use this repeatable cadence alongside the roadmap:

1. **Learn:** Read or watch the week’s core material and record key concepts.
2. **Build:** Complete at least one small exercise before starting a larger project.
3. **Evaluate:** Keep a small test set, record metrics, inspect failures, and note limitations.
4. **Reflect:** Write a learning note and identify the next question to investigate.
5. **Share:** Update the project README with setup steps, results, and a demo when available.

### Daily learning note

Use this template for each study session. Save notes in a dated file such as `notes/YYYY-MM-DD-topic.md` as the notes directory is populated.

```markdown
# YYYY-MM-DD — Topic

## Learning goals
- [ ]

## Key ideas
- [ ]

## Exercise or experiment
- **Question:**
- **Approach:**
- **Result:**

## What I learned / open questions
- [ ]

## Next session
- [ ]
```

### Practical exercise ideas

- Compare token counts and truncation behavior for several text inputs.
- Measure a simple classifier with precision, recall, and F1; inspect its false positives and negatives.
- Compare keyword search with semantic retrieval on a small, hand-written set of questions.
- Change one RAG setting at a time (chunk size, overlap, or number of retrieved passages) and record the impact.
- Create a fixed prompt-evaluation set and compare outputs for clarity, correctness, and format compliance.
- Test an agent workflow with missing, malformed, and out-of-scope inputs; document safe failure behavior.

## Technologies and tools

The exact stack will be selected per project and recorded with its dependencies and versions.

- **Language and workflow:** Python, Git, virtual environments, Jupyter
- **Data and ML:** NumPy, pandas, scikit-learn, PyTorch
- **LLMs and NLP:** Hugging Face Transformers and Datasets, model APIs, tokenizers
- **RAG and agents:** Embedding models, vector search, retrieval evaluation, tool calling, agent frameworks where appropriate
- **Quality and operations:** pytest, experiment tracking, tracing, evaluation, monitoring, containerization
- **Cloud:** Google Cloud Platform services such as Vertex AI, with deployment choices documented per project

## Hands-on project portfolio

Projects are planned work until their source, instructions, evaluation, and demonstration are checked in. Each project should include a focused README, reproducible setup, sample inputs, evaluation results, known limitations, and a demo (screenshots, notebook, or short recording as appropriate).

| Project | Topics | Status | Planned demonstration |
| --- | --- | --- | --- |
| Prompt and model evaluation lab | Prompting, structured output, evaluation | Upcoming | Reproducible comparison on a small test set |
| Document Q&A with RAG | Ingestion, chunking, retrieval, citations | Upcoming | Ask questions over sample documents and inspect cited passages |
| Domain adaptation experiment | Fine-tuning, LoRA/PEFT, evaluation | Upcoming | Compare a baseline model with an adapted model |
| Tool-using research assistant | Agents, tool calling, guardrails | Upcoming | Demonstrate a bounded workflow and safe failure cases |
| Multimodal explorer | Vision-language or audio models | Upcoming | Run a documented set of multimodal examples |
| Deployed GenAI service | LLMOps, monitoring, cloud deployment | Upcoming | Show deployment architecture and an end-to-end request |

### Progress tracker

- **Completed:** No portfolio projects have been published yet.
- **In progress:** Learning roadmap and repository setup.
- **Upcoming:** Prompt evaluation lab, RAG document Q&A, domain adaptation, tool-using agent, multimodal prototype, and deployed service.

Update this tracker only when project code and its documentation are present in the repository.

## Research papers and useful resources

### Papers

- [Attention Is All You Need](https://arxiv.org/abs/1706.03762) — Transformer architecture
- [BERT: Pre-training of Deep Bidirectional Transformers](https://arxiv.org/abs/1810.04805) — Encoder pretraining
- [Language Models are Few-Shot Learners](https://arxiv.org/abs/2005.14165) — In-context learning
- [Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks](https://arxiv.org/abs/2005.11401) — RAG
- [Training language models to follow instructions with human feedback](https://arxiv.org/abs/2203.02155) — Instruction following and human feedback
- [LoRA: Low-Rank Adaptation of Large Language Models](https://arxiv.org/abs/2106.09685) — Parameter-efficient fine-tuning
- [ReAct: Synergizing Reasoning and Acting in Language Models](https://arxiv.org/abs/2210.03629) — Tool-using model workflows
- [Learning Transferable Visual Models From Natural Language Supervision](https://arxiv.org/abs/2103.00020) — Vision-language learning

### Documentation and learning resources

- [Hugging Face course](https://huggingface.co/learn)
- [PyTorch tutorials](https://pytorch.org/tutorials/)
- [Google Cloud Vertex AI documentation](https://cloud.google.com/vertex-ai/docs)
- [Full Stack Deep Learning](https://fullstackdeeplearning.com/)
- [Papers with Code](https://paperswithcode.com/)

## Installation and execution

This repository currently contains the learning plan; project-specific code and dependencies will be added with each project. To prepare a local Python environment:

```bash
git clone https://github.com/mohan150807/generative-ai-engineering.git
cd generative-ai-engineering
python -m venv .venv
```

Activate the environment:

```bash
# macOS / Linux
source .venv/bin/activate

# Windows PowerShell
.venv\Scripts\Activate.ps1
```

Check that Python is available:

```bash
python --version
```

When a project is added, follow its README for any project-specific installation and execution commands. Keep credentials in environment variables or a local, ignored `.env` file; never commit secrets.

## Future goals and contributions

The goal is to grow this repository into an industry-ready portfolio for internships, Google and other MNC opportunities, and open-source contributions such as Google Summer of Code. Priorities are reproducible experiments, clear technical writing, honest evaluation, and projects that solve well-scoped problems.

Contributions and learning suggestions are welcome. Open an issue to propose a project, resource, or improvement; for code contributions, include setup instructions, tests or evaluation evidence, and a description of known limitations. Please do not include private data, API keys, or other credentials in examples.
