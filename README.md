# 👋 Hi there, I'm Mario D'Aniello

**AI/ML Engineer** | 🎓 MSc Computer Engineering — AI & Machine Learning @ University of Salerno (graduating October 2026)

I build end-to-end LLM and deep learning systems: retrieval-augmented generation, conditional generative models, and the infrastructure to serve them. Python/PyTorch, daily Linux user, comfortable with Docker, Kubernetes and HPC clusters.

📍 Salerno, Italy · Open to relocation · EU citizen · Available from November 2026

---

## 🚀 About Me

I'm completing my MSc in Computer Engineering (AI/ML track) at the University of Salerno. My thesis focuses on **agentic RAG for mathematical content**: an LLM agent that decides when to retrieve, invoke tools or iterate validation, combining LLM-based checks with formal verification of mathematical steps via symbolic computation (SymPy).

In 2025 I was awarded a competitive 6-month AI research scholarship on **MUMBLE**, a project on multimodal, multitask and unbalanced learning applied to digital medicine. I designed and built the complete front-end of *ExperimentLab*, a platform that lets researchers configure and run multimodal ML experiments without writing code — a 7-page guided workflow (data upload → feature engineering → preprocessing → feature selection → experiment setup → ensembling → results) in Streamlit and Plotly, supporting 4 data modalities (tabular, images, audio, digital handwriting/InkML) with deep feature extractors (ResNet50, EfficientNet, ViT, Wav2Vec2, MFCC). Experiments run in isolated Docker containers via the Docker SDK, with resource limits, timeouts, live progress monitoring and automatic error recovery. *(Research project — code not public.)*

---

## 📌 Highlighted Projects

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

**ML / Deep Learning** — PyTorch, Transformers, LLMs, RAG, Diffusion Models, Computer Vision

**AI Tooling** — LangChain, Hugging Face, Qdrant, OpenCV, CARLA (Simulator), FastAPI, Streamlit

**Infrastructure & Security** — Linux, Git, Docker, Kubernetes, NGINX/WAF, SLURM/HPC clusters

---

## 📫 Let's Connect

- 📧 mariodaniello2002@gmail.com
- 💼 [LinkedIn](https://linkedin.com/in/mariodaniello)
- 🌐 [GitHub](https://github.com/mariodan02)

🇮🇹 Italian (native) · 🇬🇧 English (C1)
