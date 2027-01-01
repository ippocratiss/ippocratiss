## Ippocratis Saltas, PhD

Physics PhD, modelling, machine learning, data science, AI for science, and high-performance computing.

---

### Example projects

### Machine learning: foundation models, time series, uncertainty
 
- **GraviBERT_Flow — Foundation-model capabilitites for noisy time series**
 
  Self-supervised pre-trained transformer backbone for noisy gravitational-wave time series. One encoder, many downstream heads: Bayesian parameter inference via normalising flows, anomaly detection, signal denoising, and cross-domain transfer without retraining.
 
  [Code](https://github.com/GraviBERT/GraviBERT_Flow) · [Hugging Face](https://huggingface.co/GraviBERTFlow/GraviBERTFlow)
 
- **GraviBERT — Pre-trained transformer for noisy time series**
 
  First BERT-style pre-trained model for noisy gravitational-wave time series. 15× faster convergence, 40% lower error. Zero-shot and fine-tuning transfer across domains and data configurations.
 
  [Code](https://github.com/GraviBERT/GraviBERT) · [Paper](https://arxiv.org/abs/2512.21390)
 
- **Conditional diffusion-based time-series denoiser**
 
  Conditional diffusion model (UNet + DDIM scheduler) for denoising noisy time series with per-sample uncertainty. Robust to non-Gaussian artefacts, transferable across noise distributions without retraining. Pretrained checkpoint included.
 
  [Code](https://github.com/ippocratiss/Deep-diffusion-time-series-reconstruction) · [Zenodo](https://zenodo.org/records/24898624)
 
- **GPU-accelerated Bayesian inference pipeline**
 
  CUDA-accelerated open-source pipeline for large-scale Bayesian parameter estimation and forecasting. 70% runtime reduction. 2,500+ downloads.
 
  [Code](https://github.com/ippocratiss/EMRI_MC) · [Paper](https://arxiv.org/abs/2311.17174) · [Zenodo](https://zenodo.org/records/14039556)
 
- **Anomaly detection in complex dynamical systems**
 
  Deep CNN classifier for detecting anomaly patterns in 2D data. 95% precision.
 
  [Code](https://github.com/ippocratiss/Deep-classifier-for-chaos-and-order) · [Paper](https://arxiv.org/abs/2402.12359)
 
- **Probabilistic deep learning for inverse problems**
 
  Inferring hidden parameters from observational data with calibrated Bayesian uncertainty quantification. End-to-end pipeline: data generation, training, evaluation.
 
  [Code](https://github.com/ippocratiss/Deep-learning-inference-of-the-neutron-star-equation-of-state) · [Paper](https://arxiv.org/abs/2405.17908) · [Zenodo](https://zenodo.org/records/11216586)
 
- **Weather forecasting with GNNs and RNNs**
 
  1. Graph Neural Network on weather station networks. >95% accuracy on temperature forecasting. [Code](https://github.com/ippocratiss/Weather_GNN)
  2. Minimal RNN variant for weather prediction. [Code](https://github.com/ippocratiss/minRNNs-for-weather-prediction)
 
- **GAN for complex dynamical systems**
 
  Generative model that learns and reconstructs phase spaces of complex dynamical systems.
 
  [Code](https://github.com/ippocratiss/Generative-adversarial-network-for-complex-systems)
 
---
 
### LLM / RAG agents
 
- **RAG/LLM knowledge assistant**
 
  Retrieval-augmented assistant for automated document search and summarisation using LLMs, vector search, and tool-use. Deployed internally to 20+ users.
 
  [Code](https://github.com/ippocratiss/A-simple-chatbot-based-on-LLM-and-RAG-architecture-)
 
- **arXiv research agent**
 
  Tool-calling agent that searches and summarises arXiv papers on demand (Llama 3.3 70B).
 
  [Code](https://github.com/ippocratiss/arxiv_agent)
 
---

 
### AI governance & system auditing
 
- **AI Act Model Evaluation** — Reusable validation frameworks for auditing AI systems for compliance, fairness, and reliability. Includes:
  - LLM CV-screener audit: matched-twin fairness testing across gender, age, and nationality. Found a 4.9σ age bias that standard metrics missed.
  - LLM agent validation for financial-crime alert triage: accuracy, forbidden actions, stability, and prompt injection testing.
  - RAG system validation: prompt injection attacks succeeded in 31% of runs.
  - Risk register and human-oversight checklist generator.
 
  [Code & Reports](https://github.com/ippocratiss/AI-Act-Model-Evaluation)
 
---
### Tools
 
Python, PyTorch, TensorFlow · CUDA, HPC · Hugging Face, LangChain · Bayesian & probabilistic inference · Deep learning for time series and images: transformers, RNNs, GNNs, GANs, diffusion models · Git, CI/CD, reproducible pipelines
 
