<h1 align="center">Hi, I'm Amardeep — aka FireHacker 🔥</h1>

<p align="center">
  <b>Founder of <a href="https://www.bubblspace.com/firehacker">AIEdx</a> · AI researcher · building small language models from scratch, in the open</b><br/>
  Mumbai, India
</p>

<p align="center">
  <a href="https://www.bubblspace.com/"><img src="assets/badges/bubblspace-big.svg" alt="BubblSpace"/></a>
  <a href="https://huggingface.co/TheFireHacker"><img src="assets/badges/hugging-face-big.svg" alt="Hugging Face"/></a>
  <a href="https://x.com/thefirehacker"><img src="assets/badges/x-big.svg" alt="X"/></a>
  <a href="https://www.linkedin.com/in/thefirehacker/"><img src="assets/badges/linkedin-big.svg" alt="LinkedIn"/></a>
  <a href="https://www.youtube.com/@TheFireHacker"><img src="assets/badges/youtube-big.svg" alt="YouTube"/></a>
  <a href="https://www.bubblspace.com/firehacker/blog"><img src="assets/badges/blog-big.svg" alt="Blog"/></a>
</p>

---

## 🫧 BubblSpace — a small language model, built in the open

**[BubblSpace](https://www.bubblspace.com/)** is AIEdx's open research project: pretraining a sparse Mixture-of-Experts language model **from scratch** on a **$1,000 budget** and **a single H100** — and publishing every step, number and mistake along the way.

| | |
|---|---|
| 🧠 **Model** | [`BubblSpace MoE-0.9B-A0.2B`](https://github.com/thefirehacker/bubblspace-MoE-0.9B-A0.2B): ~915M total / ~211M active params |
| 🧩 **Architecture** | 16 layers · GQA (16 / 4 KV heads) · QK-norm · RoPE · 64 experts, top-8 dropless SwiGLU MoE |
| ⚙️ **Training** | Muon + AdamW · bf16 · 1× H100 80GB · ~39B tokens · 16k context |
| 📈 **Progress** | Phase 1 & 2 pretraining ✅ · Phase 2.5 (knowledge, code, 16k context) ✅ · Phase 3 SFT 🔄 · Phase 4 RL ⏭️ |
| 🤗 **Weights & data** | [Model](https://huggingface.co/TheFireHacker/bubblspace-moe0.9b-a0.2b) · [Training states](https://huggingface.co/TheFireHacker/bubblspace-moe0.9b-a0.2b-training-states) · [Relational passages (484k)](https://huggingface.co/datasets/TheFireHacker/bubblspace-relational-passages-Qwen3-30B) · [Contrastive binding (15.8M)](https://huggingface.co/datasets/TheFireHacker/bubblspace-contrastive-binding) · [Collection](https://huggingface.co/collections/TheFireHacker/bubblspace) |
| 📝 **Write-ups** | [Story](https://www.bubblspace.com/story) · [Research notes](https://www.bubblspace.com/research-notes) · [Blog](https://www.bubblspace.com/firehacker/blog) |

> A research base model for learning, not a production model. Benchmarks and raw logs are in the repo and on the model card.

---

## 🚀 Other things I build

| Project | What it is |
|---|---|
| 🎓 **[First Break AI](https://github.com/thefirehacker/firstbreakai)** | A free, open-to-all cohort for self-learners who want their first break in AI: training, inference and building AI products, in public. → [cohort.bubblnet.com](https://cohort.bubblnet.com) |
| 📓 **[FirstBreakAI-Code](https://github.com/thefirehacker/FirstBreakAI-Code)** | Code notebooks for the First Break AI cohort |
| ⚡ **[ddp-training](https://github.com/thefirehacker/ddp-training)** | PyTorch DDP and multi-GPU LLM training, from a minimal example to NanoGPT speedruns, Muon and H100 profiling. → [interactive walkthrough](https://bubblnet.com/lab/speedrun) |
| 💻 **[QWEN3-RunLocally](https://github.com/thefirehacker/QWEN3-RunLocally)** | Run Qwen3 0.6B and Qwen3.5 0.8B locally |
| 🧪 **[FBA Labs](https://bubblnet.com/)** | Hands-on labs for learning how LLMs are trained and served |

---

## 🔬 What I'm working on

- **Pretraining small sparse LMs from scratch:** MoE routing, load balancing, Muon + AdamW
- **Data:** synthetic data and data mixes for knowledge and reasoning in small models
- **Systems:** multi-GPU training, profiling and kernels on a tight compute budget
- **Post-training:** SFT now, RL next, for BubblSpace

## 🧭 Background

- **2025 – now:** first-principles AI research at AIEdx
- **2022 – 2025:** founded AIEdx; built BubblSpace as a platform for AI personas and multi-agent workflows
- **Before 2022:** enterprise IT leadership: BU IT Head / CIO at Godrej Industries (Chemicals), SAP Manager at Kokuyo Camlin, and roles at Capgemini, Ness Technologies and Accenture

More on my [about page](https://www.bubblspace.com/firehacker).

---

## 🛠️ Tools I use

<p>
  <img src="assets/badges/python-flat.svg" alt="Python"/>
  <img src="assets/badges/pytorch-flat.svg" alt="PyTorch"/>
  <img src="assets/badges/cuda-flat.svg" alt="CUDA"/>
  <img src="assets/badges/hugging-face-flat.svg" alt="Hugging Face"/>
  <img src="assets/badges/weights-biases-flat.svg" alt="Weights & Biases"/>
  <img src="assets/badges/typescript-flat.svg" alt="TypeScript"/>
  <img src="assets/badges/jupyter-flat.svg" alt="Jupyter"/>
  <img src="assets/badges/google-colab-flat.svg" alt="Google Colab"/>
</p>

---

## 🤝 Let's connect

I post training logs, research notes and lessons from building BubblSpace on **[X](https://x.com/thefirehacker)** and **[LinkedIn](https://www.linkedin.com/in/thefirehacker/)**, with longer walkthroughs on **[YouTube](https://www.youtube.com/@TheFireHacker)**.

I'm open to collaborating on open-source small models, training efficiency and AI education. Reach me through the [BubblSpace contact page](https://www.bubblspace.com/contact) or at contact@aiedx.com.
