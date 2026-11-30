# 👋 Hi there, I'm Mario D'Aniello

**AI/ML Engineer** | 🎓 MSc Computer Engineering — AI & Machine Learning @ University of Salerno (graduated November 2026)

I build end-to-end LLM and deep learning systems: retrieval-augmented generation, conditional generative models, and the infrastructure to serve them. Python/PyTorch, daily Linux user, comfortable with Docker, Kubernetes and HPC clusters.

---

## 🚀 About Me

On 17 November 2026 I graduated with an MSc in Computer Engineering (AI/ML track) from the University of Salerno. My thesis, *Retrieval-Augmented LLMs for Linear Algebra Education: Agentic Architecture and Symbolic Verification*, built an **agentic RAG system that checks every step of a math solution with SymPy**. I evaluated it on **312 exercises** from a real university course, with **4 LLMs**, on an A100 HPC cluster (details below).

In 2025 I was awarded a competitive 6-month AI research scholarship on **MUMBLE**, a project on multimodal, multitask and unbalanced learning applied to digital medicine. I designed and built the complete front-end of *ExperimentLab*, a platform that lets researchers configure and run multimodal ML experiments without writing code — a 7-page guided workflow (data upload → feature engineering → preprocessing → feature selection → experiment setup → ensembling → results) in Streamlit and Plotly, supporting 4 data modalities (tabular, images, audio, digital handwriting/InkML) with deep feature extractors (ResNet50, EfficientNet, ViT, Wav2Vec2, MFCC). Experiments run in isolated Docker containers via the Docker SDK, with resource limits, timeouts, live progress monitoring and automatic error recovery. *(Research project — code not public.)*

---

## 📌 Highlighted Projects

### 🎓 Master's Thesis: Agentic RAG with Symbolic Verification

**[rag-linear-algebra-tutor](https://github.com/mariodan02/rag-linear-algebra-tutor)**: an LLM system that solves the exercises of the first-year linear algebra course at the University of Salerno. It retrieves from the course's 2 textbooks, writes the solution as steps with one formal claim each, and verifies each claim with SymPy. When a step is refuted, the agent rewrites the solution from that point. I designed and built the whole system and its evaluation, and ran all the experiments: **312 course exercises + 2 external benchmarks (U-MATH, UGMathBench), 5 research questions, 4 models** (Nemotron 3 Super 120B, Qwen3-235B, Llama 3.3 70B, GPT-5.2).

<img src="https://raw.githubusercontent.com/mariodan02/rag-linear-algebra-tutor/main/docs/figures/agentic_architecture.png" alt="Classical RAG pipeline compared with the agentic architecture of the thesis" width="720">

- **Step-level verifier:** a formal claim language for linear algebra. SymPy returns *verified / refuted / abstained / error* for each claim, and it abstains instead of guessing. It decided **466 of 1,721 steps**. It also caught **55 solutions** that the LLM judge accepted even though one of their claims had been refuted. An LLM-as-judge alone is not enough.
- **Agentic verify-and-regenerate loop:** after one regeneration, the share of final answers certified by the verifier rose from **0.619 to 0.816**. The LLM judge's acceptance did not move (**0.795 vs 0.796**), and each exercise took **21 s instead of 14 s**. So the loop is worth it only where certified answers are the goal.
- **Retrieval:** letting the LLM reformulate the exercise as a concept query almost doubles unit recall@20 (**0.297 → 0.560**), and at least one relevant passage is found for **80.5%** of exercises. Structure-aware chunking (3 strategies following theorems, definitions and examples) did **not** beat fixed-size chunks (**0.067–0.096 vs 0.104** recall@5). I report this negative result rather than hiding it.
- **RAG vs long context:** retrieval was accepted on **0.789** of solutions, against **0.662** with both textbooks in the context, and its median prompt was **4.8× smaller (42,054 vs 202,563 tokens)**.
- **Open-weight vs commercial:** Qwen3-235B reaches **0.901** acceptance against **0.938** for GPT-5.2 according to the LLM judge, but not according to the symbolic verifier.
- **Reproducibility:** every experiment has a versioned config, and every run saves a manifest with commit, parameters and model. All tables are generated from the runs, a script re-checks the figures quoted in the thesis against them, and the code has **3,505 tests**.
- Also includes a **web app** (FastAPI + React) to solve exercises or check a student's solution step by step.
- `Python` `SymPy` `vLLM` `RAG` `LLM agents` `bge-m3` `FastAPI` `React` `SLURM/HPC (4× A100)`

### 🤖 LLMs & Retrieval-Augmented Generation

**[diem-rag-chatbot](https://github.com/francescopiocirillo/diem-rag-chatbot)** — End-to-end RAG chatbot answering institutional queries over the DIEM department's web content.
- Custom crawlers over 5 university domains + three-level deduplication: **2,488 raw records → 1,609 canonical documents → 17,951 semantically chunked passages** indexed in Qdrant
- Two-stage hybrid retrieval (BM25 + dense embeddings) with Cohere reranking (top-15) and recency bias toward current academic-year regulations
- Query optimization via HyDE, Multi-Query and conversational query rewriting
- Corrective RAG (CRAG) with per-answer confidence scoring; input guardrails block off-domain queries and prompt-injection attempts **before** retrieval — the system abstains instead of hallucinating
- Cross-lingual QA: English questions answered correctly from Italian-only sources via multilingual reranking
- `FastAPI` `Streamlit` `LangChain` `Qdrant` `GPT` `Cohere` `LLaMA 3.1 (NVIDIA NIM)`

### 🎨 Generative AI

**[GenerativeAI](https://github.com/mariodan02/GenerativeAI)** — Three conditional generative models trained on CelebA (attribute-conditioned 64×64 face generation), on a SLURM-managed HPC cluster with NVIDIA A100 GPUs.
- **Diffusion:** improved a conditional U-Net with FiLM-style scale-and-shift conditioning, self-attention at 16×16 and 8×8 resolutions and deeper residual blocks, eliminating the deformed outputs of the initial architecture
- **CVAE:** diagnosed and documented posterior collapse (KL weight ablation); recovered image sharpness through face-region center cropping, matching the gains from architectural changes
- **VQ-VAE + Transformer:** two-stage pipeline with an autoregressive decoder-only Transformer; tuned codebook commitment (β=0.5), sampling temperature and top-k to stabilize facial structure and texture
- `PyTorch` `Diffusion Models` `VAE` `Transformers` `SLURM/HPC`

### 📸 Computer Vision

**[ArtificialVision-on-SoccerNet](https://github.com/mariodan02/ArtificialVision-on-SoccerNet)** — Multi-object tracking and behavior analysis pipeline for football broadcast video (SoccerNet), handling high player density and fast camera movement.
- Fine-tuned YOLO11s and optimized input resolutions: **+28% mAP@0.5 over the zero-shot baseline**, Precision 0.76 / Recall 0.85
- Integrated BoT-SORT with Global Motion Compensation (GMC) for spatial stability
- Analytics module for frame-by-frame player counting within predefined Regions of Interest
- `YOLO11` `BoT-SORT` `OpenCV` `PyTorch` 

### 🔐 MLOps & Security

**[SecureCloudComputing](https://github.com/mariodan02/SecureCloudComputing)** — Cloud-native ML microservice for credit card fraud detection (Random Forest) on a Kubernetes (Kind) cluster, built security-first.
- Network Policies and WAF; NGINX Ingress with ModSecurity (OWASP CRS v4) to mitigate injection attacks; endpoint rate-limiting on the inference API
- Automated secret management (K8s Secrets, TLS everywhere, JWT RS256, Argon2) with **zero plaintext credentials**, validated with Gitleaks, Docker Scout and Nuclei
- Dynamic scaling via Horizontal Pod Autoscaling
- `Kubernetes` `Docker` `FastAPI` `ModSecurity` `DevSecOps`

### 🛡️ Adversarial Machine Learning

**Adversarial Attacks on Face Recognition** — Two-network evaluation setup (InceptionResNetV1, SE-ResNet-50) studying white-box and transfer attacks in PyTorch.
- Implemented FGSM and Carlini–Wagner (C&W) attacks; analyzed attack transferability across architectures
- Evaluated preprocessing defenses (JPEG compression, bit-depth reduction, median blur) and authored the full technical documentation of methodology and results
- `PyTorch` `Adversarial ML` `Computer Vision`

---

## 🛠️ Tech Stack

**Languages** — Python (advanced), C, Java, Swift, SQL, Bash, LaTeX

**ML / Deep Learning** — PyTorch, Transformers, LLMs, RAG, LLM agents, Diffusion Models, Computer Vision

**AI Tooling** — LangChain, Hugging Face, vLLM, SymPy, Qdrant, OpenCV, CARLA (Simulator), FastAPI, Streamlit

**Infrastructure & Security** — Linux, Git, Docker, Kubernetes, NGINX/WAF, SLURM/HPC clusters

---

## 📫 Let's Connect

- 📧 mariodaniello2002@gmail.com
- 💼 [LinkedIn](https://linkedin.com/in/mariodaniello)
- 🌐 [GitHub](https://github.com/mariodan02)

🇮🇹 Italian (native) · 🇬🇧 English (C1)
