<h1 align="center">Hi, I'm Yifan 👋</h1>
<p align="center"><i>(Nafiy is just Yifan spelled backwards)</i></p>

<p align="center">
  <img src="https://img.shields.io/badge/MVA-ENS_Paris--Saclay-1F2A44?style=flat-square" alt="MVA ENS Paris-Saclay"/>
  <img src="https://img.shields.io/badge/Télécom_Paris-2024--2027-1F2A44?style=flat-square" alt="Télécom Paris"/>
  <img src="https://img.shields.io/badge/Open_to-2027_internship-2E7D32?style=flat-square" alt="Open to a 2027 internship"/>
</p>

<p align="center">
  Engineering student at Télécom Paris, doing the MVA master's at ENS Paris-Saclay.<br/>
  I work on machine learning research: interpretability, RL for LLMs, time series and stochastic modeling.<br/>
  Looking for a research internship starting <b>April 2027</b>.
</p>

---

### Featured projects

| Project | What it is | Key result |
|---|---|---|
| **[SignalGym](https://github.com/NafiyTP/SignalGym)** | RL environment with code-verified signal-processing tasks (6 families, 5 levels), and a GRPO + LoRA study on Qwen3-1.7B run on a Slurm cluster | Pass@1 on unseen problems **0.35 → 0.84**. Solves an unseen composition of skills (**0.04 → 0.84**) |
| **[RootCause-SLM](https://github.com/NafiyTP/RootCause-SLM)** · [demo](https://nafiytp.github.io/RootCause-SLM/) | Anomaly detection on 11M lines of HDFS logs, plus a 1.5B model (Qwen2.5, LoRA) fine-tuned to explain each anomaly, running locally | F1 **0.973** on a chronological split. The 1.5B model finds the right cause for **63%** of anomalies vs **67%** for its 120B teacher |
| **[transformer-vs-mamba-induction](https://github.com/NafiyTP/transformer-vs-mamba-induction)** | Mechanistic interpretability: how a Transformer and a from-scratch Mamba implement induction, with activation patching and a pole analysis of the SSM | Same accuracy (**0.854** vs **0.869**), very different circuits: 2 heads in the Transformer, a whole diffuse layer in Mamba |
| **[Cpp-MonteCarlo-Pricer](https://github.com/NafiyTP/Cpp-MonteCarlo-Pricer)** | Multithreaded Monte Carlo pricing engine in C++20 under Black-Scholes: variance reduction, discretisation error, Monte Carlo Greeks, all checked against closed forms | Variance cut **×28.7** on a European call (antithetic + control variate), **×1300** on an arithmetic Asian |
| **[Secretary-AI](https://github.com/NafiyTP/Secretary-AI)** | Team project: multi-agent system for a medical office (voice scheduling, email triage, prescriptions), with a switch between OpenAI and local Hugging Face models | Voice-to-PDF prescription flow with an oral confirmation loop |
| **[Carbon-Project](https://github.com/NafiyTP/Carbon-Project)** | Team numerical analysis project: 8-reservoir model of the global carbon cycle, 1850 to 2600 | Stability and convergence study of Euler vs RK4 vs Adams-Moulton |

### Tech I use

<p align="left">
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white"/>
  <img src="https://img.shields.io/badge/Hugging_Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black"/>
  <img src="https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white"/>
  <img src="https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white"/>
  <img src="https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white"/>
  <img src="https://img.shields.io/badge/TRL_·_vLLM-FF6F00?style=flat-square"/>
  <img src="https://img.shields.io/badge/Slurm-0B5394?style=flat-square"/>
  <img src="https://img.shields.io/badge/LaTeX-008080?style=flat-square&logo=latex&logoColor=white"/>
</p>

### Get in touch

<p align="left">
  <a href="https://www.linkedin.com/in/yifan-wang-99796031b"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white"/></a>
  <a href="mailto:yifan.wgpro@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=flat-square&logo=gmail&logoColor=white"/></a>
  <a href="https://huggingface.co/yifanbg"><img src="https://img.shields.io/badge/Hugging_Face-yifanbg-FFD21E?style=flat-square&logo=huggingface&logoColor=black"/></a>
</p>
