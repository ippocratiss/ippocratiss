## Ippocratis Saltas, PhD

PhD in physics, machine learning, and data science. Modelling, ML building, and high-performance computing for simulations, analysis and propabilistic parameter inference.

---

### Example projects

- **GraviBERT_Flow — Foundational model capabilities for gravitational-wave science**

  
  A self-supervised pretrained transformer backbone for gravitational-wave strain — one encoder, many downstream heads. Supports Bayesian parameter inference via normalising flows, detection and glitch classification from frozen linear probes, waveform denoising, and cross-detector/cross-waveform transfer without re-pretraining. Full pretraining, fine-tuning, evaluation, and real-event inference pipeline included.
  
- **GraviBERT — Pre-trained transformer model for gravitational-wave time series**

  The first pre-trained transformer (BERT-style) that learns universal waveform patterns and adapts to new detectors and modelling assumptions through zero-shot or fine-tuning. Up to 15× faster training and 40% accuracy improvement over previous pipelines.

  https://github.com/GraviBERT/GraviBERT
  
  Paper: https://arxiv.org/abs/2512.21390
 
- **EMRI_MC — GPU-accelerated Bayesian inference for the LISA satellite**

  CUDA-accelerated open-source pipeline for simulation and Bayesian parameter estimation of gravitational-wave signals detectable by ESA's LISA mission. 70% runtime reduction on large-scale datasets.

  [EMRI_MC](https://github.com/ippocratiss/EMRI_MC)

  Zenodo link: https://zenodo.org/records/14039556

  Paper: https://arxiv.org/abs/2311.17174

- **Conditional diffusion-based denoiser for gravitational-wave signals**

  Conditional diffusion model for time-series denoising, applied to gravitational-wave signals. Measurement-seeded DDIM inference with per-sample uncertainty, robust to non-Gaussian artefacts, and transferable across noise distributions without retraining. Pretrained checkpoint and end-to-end notebook included.

  https://github.com/ippocratiss/Deep-diffusion-time-series-reconstruction

  Zenodo link: https://zenodo.org/records/24898624

- **Deep learning classifier for chaotic anomaly detection**

  Anomaly detection model for non-linear chaotic orbits chaotic in 2D phase spaces using deep convolutional networks. 95% precision.

  https://github.com/ippocratiss/Deep-classifier-for-chaos-and-order

  Paper: https://arxiv.org/abs/2402.12359

- **Probabilistic deep learning for neutron star inverse modelling**

  Probabilistic deep learning pipeline for inferring the equation of state of dense matter in neutron stars, with uncertainty quantification. End-to-end: data generation, training, and evaluation.

  https://github.com/ippocratiss/Deep-learning-inference-of-the-neutron-star-equation-of-state
  
  Zenodo link: https://zenodo.org/records/11216586

  Paper: https://arxiv.org/abs/2405.17908

- **Weather forecasting with GNNs and RNNs**

  1) Graph Neural Network using UK weather stations as nodes. >95% accuracy on temperature forecasting.
     https://github.com/ippocratiss/Weather_GNN

  2) Minimal RNN variant for weather prediction.
     https://github.com/ippocratiss/minRNNs-for-weather-prediction

- **GAN for complex dynamical systems**

  Generative model that learns and reconstructs the phase space of chaotic dynamical systems using Generative Adversarial Networks (GANs).

  https://github.com/ippocratiss/Generative-adversarial-network-for-complex-systems

- **RAG/LLM knowledge assistant**

  Agentic retrieval-augmented assistant that searches, retrieves and summarises technical documents using LLMs, vector search and tool-use. 

  https://github.com/ippocratiss/A-simple-chatbot-based-on-LLM-and-RAG-architecture-
---

### Tools

Python, PyTorch, TensorFlow · CUDA, HPC, Fortran · Bayesian and probabilistic inference · Inverse modelling · Deep learning for time series and images: transformers, RNNs, GNNs, GANs, Diffusion models 
