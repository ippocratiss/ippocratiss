## Ippocratis Saltas, PhD

Theoretical physics PhD, modelling, machine learning, AI for science, high-performance computing.

---

### Example projects

| Project | What it does | Links |
|---|---|---|
| **GraviBERT_Flow — Foundation-model capabilities for noisy gravitational-wave time series** | Self-supervised pre-trained transformer backbone for noisy gravitational-wave from binary black holes. One transformer encoder, many downstream heads: Bayesian parameter inference via normalising flows, glitch classification, signal denoising, and cross-domain transfer without retraining (detector and waveforms). | [Code](https://github.com/GraviBERT/GraviBERT_Flow) · [HF](https://huggingface.co/GraviBERTFlow/GraviBERTFlow) |
| **GraviBERT — Pre-trained transformer for noisy gravitational-wave signals** | First BERT-style, masked pre-trained model for  gravitational-wave signals from binary black hole mergers. 15× faster convergence, 40% lower error. Zero-shot and fine-tuning transfer across domains and data configurations.  | [Code](https://github.com/GraviBERT/GraviBERT) · [Paper](https://arxiv.org/abs/2512.21390) · [Zenodo](https://zenodo.org/records/18671949) |
| **Conditional diffusion-based time-series denoiser** | Conditional diffusion model (UNet + DDIM scheduler) for gravitational waves,  with per-sample uncertainty. Robust to non-Gaussian artefacts, transferable across noise distributions (detectors) without retraining, and robust under glitches. Pretrained checkpoint included. | [Code](https://github.com/ippocratiss/Deep-diffusion-time-series-reconstruction) · [Zenodo](https://zenodo.org/records/24898624) |
| **GPU-accelerated Bayesian inference pipeline** | CUDA-accelerated open-source pipeline for large-scale Bayesian parameter estimation and forecasting. 70% runtime reduction. 2,500+ downloads. | [Code](https://github.com/ippocratiss/EMRI_MC) · [Paper](https://arxiv.org/abs/2311.17174) · [Zenodo](https://zenodo.org/records/14039556) |
| **Anomaly detection in complex dynamical systems** | Deep CNN classifier for detecting anomaly patterns in 2D data with promising generalisation capabilities. 95% precision. | [Code](https://github.com/ippocratiss/Deep-classifier-for-chaos-and-order) · [Paper](https://arxiv.org/abs/2402.12359) · [Zenodo](https://zenodo.org/records/10602483) |
| **Probabilistic deep learning for inverse problems** | Inferring hidden parameters from observational data with calibrated Bayesian uncertainty quantification. End-to-end pipeline: data generation, training, evaluation. 4,000+ downloads. | [Code](https://github.com/ippocratiss/Deep-learning-inference-of-the-neutron-star-equation-of-state) · [Paper](https://arxiv.org/abs/2405.17908) · [Zenodo](https://zenodo.org/records/11216586) |
| **Weather forecasting (GNN + RNN)** | Graph Neural Network on weather station networks, >95% accuracy on temperature forecasting. Minimal RNN variant compared on the same task. | [GNN](https://github.com/ippocratiss/Weather_GNN) · [RNN](https://github.com/ippocratiss/minRNNs-for-weather-prediction) |
| **GAN for complex dynamical systems** | Generative model that learns and reconstructs phase spaces of complex dynamical systems. | [Code](https://github.com/ippocratiss/Generative-adversarial-network-for-complex-systems) |

---

### LLM / RAG agents

| Project | What it does | Links |
|---|---|---|
| **RAG/LLM knowledge assistant** | Retrieval-augmented assistant for automated document search and summarisation using LLMs, vector search, and tool-use. Deployed internally to 20+ users. | [Code](https://github.com/ippocratiss/A-simple-chatbot-based-on-LLM-and-RAG-architecture-) |
| **arXiv research agent** | Tool-calling agent that searches and summarises arXiv papers on demand (Llama 3.3 70B). | [Code](https://github.com/ippocratiss/arxiv_agent) |

---

### Tools

Python, PyTorch, TensorFlow · CUDA, HPC · Hugging Face, LangChain · Bayesian & probabilistic inference · Deep learning for time series and images: transformers, RNNs, GNNs, GANs, diffusion models · Git, CI/CD, reproducible pipelines
