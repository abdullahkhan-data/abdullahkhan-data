### Abdullah Khan — AI Engineer

**LLM platforms · Arabic RAG & agents · on-prem GPU inference · production MLOps**

I take LLM and ML systems from prototype to production for government, sovereign-investment, financial-services and enterprise clients, usually on-site with the client team. Based in Riyadh, working US hours, available immediately.

[Portfolio & case studies](https://abdullahkhan-data.github.io) · [LinkedIn](https://www.linkedin.com/in/ak901d) · [Email](mailto:abdullahkhancsc@gmail.com) · [Capability statement (PDF)](https://abdullahkhan-data.github.io/Abdullah_Khan_Capability_Statement.pdf)

---

#### Open-source products

Built to production standard: typed, tested (≥90% coverage gates), CI on every push, documented with architecture decision records, and deployable on-prem.

| Project | What it is | |
|---|---|---|
| [**LLM Capacity Planner**](https://github.com/abdullahkhan-data/LLM-Capacity-Planner) | Plans GPU memory, latency and cost for self-hosted LLMs from first principles (GQA, MLA, MoE, sliding-window, quantization, vLLM memory accounting), calibrates against guidellm/aiperf measurements, and generates vLLM commands and Kubernetes/OpenShift manifests. | [Calculator](https://abdullahkhan-data.github.io/LLM-Capacity-Planner/) |
| [**Uplift Decision Lab**](https://github.com/abdullahkhan-data/Uplift-Decision-Lab) | Decides who to target, with which offer, and what it is worth: five uplift learners, Qini evaluation with confidence intervals, a budget-constrained targeting optimizer, and an executive memo whose every number is checked against the run. | [Live demo](https://abdullahkhan-data.github.io/Uplift-Decision-Lab/) |
| [**Sanad**](https://github.com/abdullahkhan-data/Sanad) | Arabic RAG trust benchmark and reference pipeline: retrieval, dialect and Arabizi robustness, faithfulness judging and prompt-injection testing. A measured improvement ladder takes ARCD nDCG@10 from 0.733 to 0.850, and v0.2 lifts Arabizi queries from 0.49 to 0.83 (clean Arabic: 0.85); ships with an on-prem API, guardrails and OpenShift-ready manifests. | [Live demo](https://abdullahkhan-data.github.io/Sanad/) |

#### Production work

Client systems are confidential, so this code is private. Each case study on the portfolio covers the problem, constraints, architecture, measured impact and my role.

| Case study | Outcome |
|---|---|
| [Sovereign LLM platform](https://abdullahkhan-data.github.io/work/platform/): self-hosted GPT-OSS-120B, Qwen, DeepSeek and Llama on OpenShift with H100/L40S GPUs | Time to first token **7 s → 0.9 s** |
| [Arabic RAG with guarded agents](https://abdullahkhan-data.github.io/work/rag/): LangGraph agents over Arabic regulatory documents with injection guardrails and human approval | **40% fewer** hallucinations |
| [Arabic slide-to-video presenter](https://abdullahkhan-data.github.io/work/video/): Qwen2.5-VL OCR → Saudi-dialect XTTS voice → LatentSync lip-sync on Triton | **6× faster** per slide |
| [Large Action Model agents](https://abdullahkhan-data.github.io/work/lam/): agents that operate enterprise software via MCP, trained with RLHF, DPO and GRPO | Led a team of **23** |
| [Document intelligence on Palantir Foundry](https://abdullahkhan-data.github.io/work/foundry/): AIP pipelines over capital-project documents with a self-hosted agent | Time to first token **3 s → 0.5 s** |
| [Customer value analytics](https://abdullahkhan-data.github.io/work/cvm/): segmentation, churn, lifetime value and next-best-action for a commercial transformation | Full customer base |

#### Experience

- **Now:** Data Scientist on a McKinsey & Company engagement in financial services, leading a team of five.
- **Forward Deployed Engineer** for a global management consulting firm at a sovereign wealth fund (Palantir Foundry/AIP).
- **AI Engineering Lead**, Infosys Consulting at the Saudi Ministry of Commerce: a national AI program with 400+ users, reporting to the Deputy Minister.
- **Junior AI Engineer → Team Lead** at Agile Loop, an AI startup building Large Action Model agents.

#### Other public code

- [policy-navigator-agent](https://github.com/abdullahkhan-data/policy-navigator-agent): multi-agent RAG over U.S. policy and case law, with tests and CI.
- [Financial-Assistant](https://github.com/abdullahkhan-data/Financial-Assistant): FastAPI service with pluggable vLLM / OpenAI-compatible backends, Dockerized, with tests and CI.
- [LangChain](https://github.com/abdullahkhan-data/LangChain): LangChain/LangGraph notebooks: agents, RAG, SQL and Neo4j question answering.

#### Foundations

BS in Artificial Intelligence, GIKI (a Huawei-partnered program). The coursework is still public:

- **Deep learning:** [StarGAN re-implementation](https://github.com/abdullahkhan-data/Star-GAN) · [Denoising GAN](https://github.com/abdullahkhan-data/Denoising-GAN) · [DCGAN](https://github.com/abdullahkhan-data/GAN-DCGAN) · [CNNs on CIFAR-10](https://github.com/abdullahkhan-data/Convolutional-Neural-Network-on-CIFAR10) · [Denoising autoencoders](https://github.com/abdullahkhan-data/Applications-of-Denoising-Auto-Encoders)
- **Computer vision:** [Canny edge detection from scratch](https://github.com/abdullahkhan-data/Canny-Edge-Detection) · [Streamlit edge detector](https://github.com/abdullahkhan-data/Canny-Edge-Detector)
- **NLP & ML:** [N-grams](https://github.com/abdullahkhan-data/Ngrams-in-NLP) · [MLE language model](https://github.com/abdullahkhan-data/Maximum-Likelihood-Estimation-From-Scratch) · [Sentiment classification](https://github.com/abdullahkhan-data/Classifiying-Movie-Reviews-NLP-) · [Spam detection](https://github.com/abdullahkhan-data/Multinominal-Naive-Bayes)
- **Computer science:** [Data structures](https://github.com/abdullahkhan-data/Data-Structure-Course) · [Parallel processing (OpenMP/MPI)](https://github.com/abdullahkhan-data/Parallel-Processing) · [SICP](https://github.com/abdullahkhan-data/Structure-and-Interpretation-of-Computer-Program) · [Bioinformatics](https://github.com/abdullahkhan-data/Bioinformatics)

#### Toolbox

**LLMs & agents:** LangGraph, LangChain, LlamaIndex, MCP, RAG, guardrails, LLM-as-judge evaluation, Azure OpenAI, Vertex AI<br>
**Models & training:** PyTorch, TensorFlow, Hugging Face, SFT, LoRA/QLoRA, DPO, RLHF, GRPO, scikit-learn, XGBoost<br>
**Inference & MLOps:** vLLM, NVIDIA Triton, NIM, LiteLLM, Kubernetes, OpenShift, Docker, MLflow, GitOps CI/CD<br>
**Data & software:** Python, FastAPI, Django, React, TypeScript, PostgreSQL, Palantir Foundry, Power BI

**Research:** *Harnessing Deep Learning for Precision Tree Extraction in ArcGIS Pro* · *SSVSM: An SEO-SEM Model to Improve E-commerce Product Visibility*<br>
**Languages:** English (IELTS 8.0) · Urdu · Hindi · Arabic (working)
