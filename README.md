<div align="center">

# 🤖 Daily HuggingFace AI Papers

### 📊 Your Automated AI Research Companion

> **Never miss groundbreaking AI research again!** Get daily updates on the hottest papers from HuggingFace, automatically curated and archived. Perfect for researchers, ML engineers, and AI enthusiasts. 🔥

[![Update Daily](https://img.shields.io/badge/Update-Daily-brightgreen?style=for-the-badge&logo=github-actions)](https://github.com/AtharvaDomale/Daily-HuggingFace-AI-Papers/actions)
[![Papers Today](https://img.shields.io/badge/Papers%20Today-50-blue?style=for-the-badge&logo=arxiv)](data/latest.json)
[![Total Papers](https://img.shields.io/badge/Total%20Papers-10799+-orange?style=for-the-badge&logo=academia)](data/)
[![License](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)](LICENSE)
[![GitHub stars](https://img.shields.io/github/stars/AtharvaDomale/Daily-HuggingFace-AI-Papers?style=social)](https://github.com/AtharvaDomale/Daily-HuggingFace-AI-Papers/stargazers)

**Automatically updated every day at 00:00 UTC** ⏰

[📊 View Data](data/) | [🔍 Latest Papers](data/latest.json) | [📅 Archives](#-historical-archives) | [⭐ Star This Repo](https://github.com/AtharvaDomale/Daily-HuggingFace-AI-Papers)

</div>

---

## 🎯 Why This Repo?

- ✅ **Saves 30+ minutes** of daily paper hunting
- ✅ **Organized archives** - daily, weekly, and monthly snapshots
- ✅ **Direct links** to arXiv, PDFs, and GitHub repositories
- ✅ **Machine-readable JSON** format for easy integration
- ✅ **Zero maintenance** - fully automated via GitHub Actions
- ✅ **Historical data** - track AI research trends over time

---

## 🚀 Who Is This For?

<table>
<tr>
<td align="center">🔬<br/><b>Researchers</b><br/>Stay current with latest developments</td>
<td align="center">💼<br/><b>ML Engineers</b><br/>Discover SOTA techniques</td>
<td align="center">📚<br/><b>Students</b><br/>Learn from cutting-edge research</td>
</tr>
<tr>
<td align="center">🏢<br/><b>Companies</b><br/>Track AI trends & competition</td>
<td align="center">📰<br/><b>Content Creators</b><br/>Find topics for blogs & videos</td>
<td align="center">🤖<br/><b>AI Enthusiasts</b><br/>Explore the latest in AI</td>
</tr>
</table>

---

## ⚡ Quick Start

### 1️⃣ Get Today's Papers (cURL)

```bash
curl https://raw.githubusercontent.com/AtharvaDomale/Daily-HuggingFace-AI-Papers/main/data/latest.json
```

### 2️⃣ Python Integration

```python
import requests
import pandas as pd

# Load latest papers
url = "https://raw.githubusercontent.com/AtharvaDomale/Daily-HuggingFace-AI-Papers/main/data/latest.json"
papers = requests.get(url).json()

# Convert to DataFrame for analysis
df = pd.DataFrame(papers)
print(f"📚 Today's papers: {len(df)}")

# Filter by stars
trending = df[df['stars'].astype(int) > 10]
print(f"🔥 Trending papers: {len(trending)}")
```

### 3️⃣ JavaScript/Node.js

```javascript
const fetch = require('node-fetch');

async function getTodaysPapers() {
  const response = await fetch(
    'https://raw.githubusercontent.com/AtharvaDomale/Daily-HuggingFace-AI-Papers/main/data/latest.json'
  );
  const papers = await response.json();
  
  console.log(`📚 Found ${papers.length} papers today!`);
  papers.forEach(paper => {
    console.log(`\n📄 ${paper.title}`);
    console.log(`⭐ ${paper.stars} stars`);
    console.log(`🔗 ${paper.details.arxiv_page_url}`);
  });
}

getTodaysPapers();
```

---

## 📈 Statistics

<table>
<tr>
<td align="center"><b>📄 Today</b><br/><font size="5">50</font><br/>papers</td>
<td align="center"><b>📅 This Week</b><br/><font size="5">50</font><br/>papers</td>
<td align="center"><b>📆 This Month</b><br/><font size="5">359</font><br/>papers</td>
<td align="center"><b>🗄️ Total Archive</b><br/><font size="5">10799+</font><br/>papers</td>
</tr>
</table>

**Last Updated:** December 07, 2026

---

## 🔥 Today's Trending Papers

> Latest AI research papers from HuggingFace Papers, updated daily

<details>
<summary><b>1. ORGWorld: Benchmarking AI Agents as Collaborative Coworkers in Realistic Company Environments</b> ⭐ 4</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.04464) • [📄 arXiv](https://arxiv.org/abs/2612.04464) • [📥 PDF](https://arxiv.org/pdf/2612.04464)

**💻 Code:** [⭐ Code](https://github.com/SecondAct-AI/ORGWorld) • [⭐ Code](https://github.com/huggingface)

> ORGWorld puts an AI agent to work for a full day inside a realistic company to measure Organizational Intelligence: can it get things done like a coworker?

</details>

<details>
<summary><b>2. MiniMax Sparse Attention 2: Hardware-Efficient Long-Context Modeling at Frontier Scale</b> ⭐ 0</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.07395) • [📄 arXiv](https://arxiv.org/abs/2612.07395) • [📥 PDF](https://arxiv.org/pdf/2612.07395)

**💻 Code:** [⭐ Code](https://github.com/huggingface)

> Sparse attention bounds the number of tokens each query attends to, yet reducing theoretical FLOPs does not automatically translate into end-to-end speedups. On modern GPUs, realized efficiency is governed by matrix-unit arithmetic intensity, spec...

</details>

<details>
<summary><b>3. CodeV: Taming Video Generation via Agentic Coding</b> ⭐ 15</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.07890) • [📄 arXiv](https://arxiv.org/abs/2612.07890) • [📥 PDF](https://arxiv.org/pdf/2612.07890)

**💻 Code:** [⭐ Code](https://github.com/robingg1/CodeV) • [⭐ Code](https://github.com/huggingface)

> CodeV: Taming Video Generation via Agentic Coding

</details>

<details>
<summary><b>4. Toward Social World Models: Emergent Stories and Playable Cinematic Worlds</b> ⭐ 0</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2611.35062) • [📄 arXiv](https://arxiv.org/abs/2611.35062) • [📥 PDF](https://arxiv.org/pdf/2611.35062)

**💻 Code:** [⭐ Code](https://github.com/huggingface)

> Hi everyone! We’re excited to share Zoooo-WM, our exploration of social world models for emergent stories and playable cinematic worlds. We envision social world models that sustain persistent, evolving virtual societies, where autonomous characte...

</details>

<details>
<summary><b>5. PokéWorld: Training Video World Models for an Hours-Long Role-Playing Game</b> ⭐ 6</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.07628) • [📄 arXiv](https://arxiv.org/abs/2612.07628) • [📥 PDF](https://arxiv.org/pdf/2612.07628)

**💻 Code:** [⭐ Code](https://github.com/SNU-VGILab/pokeworld) • [⭐ Code](https://github.com/huggingface)

> PokéWorld is a video world model that lets you play Pokémon Emerald from the start to the first badge, with no game engine or emulator behind it. Our three-stage training recipe keeps its game logic consistent over hours of play: partner recall ri...

</details>

<details>
<summary><b>6. Inverse VFX: Recovering Executable Effect Trees from Text and Video</b> ⭐ 1.65k</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.03822) • [📄 arXiv](https://arxiv.org/abs/2612.03822) • [📥 PDF](https://arxiv.org/pdf/2612.03822)

**💻 Code:** [⭐ Code](https://github.com/OpenDCAI/GameFactory-3A) • [⭐ Code](https://github.com/huggingface)

> This work focuses on real-time visual effects (VFX) generation, offering a systematic overview and a formal definition of the task. We introduce the executable effect tree as a unified representation, casting effect generation as the inverse probl...

</details>

<details>
<summary><b>7. The True Teacher Is Data: Matching Diffusion Rollouts to Data Distributions</b> ⭐ 16</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.05783) • [📄 arXiv](https://arxiv.org/abs/2612.05783) • [📥 PDF](https://arxiv.org/pdf/2612.05783)

**💻 Code:** [⭐ Code](https://github.com/baojudezeze/DaRo) • [⭐ Code](https://github.com/huggingface)

> We’ve released the interactive project page, inference scripts, and our first two 8-step checkpoints for DaRo ( Data-aligned Rollout Distribution Matching ), which post-trains few-step diffusion models directly from unpaired target images without ...

</details>

<details>
<summary><b>8. VideoPkg: Bringing Code-as-Action to Small Video Agents</b> ⭐ 4</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.06392) • [📄 arXiv](https://arxiv.org/abs/2612.06392) • [📥 PDF](https://arxiv.org/pdf/2612.06392)

**💻 Code:** [⭐ Code](https://github.com/HKU-MMLab/VideoPkg) • [⭐ Code](https://github.com/huggingface)

> Abstract Code-as-Action enables video agents to gather evidence and perform computations through executable Python code. Small vision-language models offer faster inference and enable deployment on memory-constrained devices. However, small models...

</details>

<details>
<summary><b>9. EasySwitch: Flexible Reference Switching for Long-Horizon Consistent Streaming Avatars</b> ⭐ 0</summary>

<br/>

**👥 Authors:** Wei Xing, Lei Zhao, Xiaoda Yang, Shuolin Xu, LuckyLiGY

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.05000) • [📄 arXiv](https://arxiv.org/abs/2612.05000) • [📥 PDF](https://arxiv.org/pdf/2612.05000)

**💻 Code:** [⭐ Code](https://github.com/huggingface)

> 🚀 Excited to share EasySwitch: Flexible Reference Switching for Long-Horizon Consistent Streaming Avatars! Can a streaming avatar switch between multiple objects and accurately recall previously presented ones, without changing its identity or bac...

</details>

<details>
<summary><b>10. MobileWorld-Safety: Benchmarking Safe and Compliant Mobile-Use Agents</b> ⭐ 3</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.07271) • [📄 arXiv](https://arxiv.org/abs/2612.07271) • [📥 PDF](https://arxiv.org/pdf/2612.07271)

**💻 Code:** [⭐ Code](https://github.com/Tongyi-MAI/MobileWorld-Safety) • [⭐ Code](https://github.com/huggingface)

> 🚀 Your mobile-use agent can control your phone help you with diffrerent tasks — but completing a task ≠ doing it safely. Meet MobileWorld-Safety (Alibaba MAI-UI Team, Alibaba Group Security & Fudan University): an interactive safety benchmark buil...

</details>

<details>
<summary><b>11. Robots Should Not Start Over</b> ⭐ 6</summary>

<br/>

**👥 Authors:** Ken Li, Yong Wang, Shaohan Yu, Yanhong Zeng, Zeyu Lou

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.05284) • [📄 arXiv](https://arxiv.org/abs/2612.05284) • [📥 PDF](https://arxiv.org/pdf/2612.05284)

**💻 Code:** [⭐ Code](https://github.com/robbyant-research/Agentic-SnowBall) • [⭐ Code](https://github.com/huggingface)

> How can a past attempt guide a robot’s next move? In our demo, the arm holding a block can’t find a feasible path to the stack. SnowBall draws on an earlier handoff. The first arm sets the block down where the other arm can reach it, and the secon...

</details>

<details>
<summary><b>12. GigaWorld-Policy-0.6: Learning Dexterous Manipulation from Human Videos</b> ⭐ 0</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2611.40739) • [📄 arXiv](https://arxiv.org/abs/2611.40739) • [📥 PDF](https://arxiv.org/pdf/2611.40739)

**💻 Code:** [⭐ Code](https://github.com/open-gigaai/giga-world-policy) • [⭐ Code](https://github.com/huggingface)

> Excited to share GigaWorld-Policy-0.6! We connect large-scale egocentric human videos and robot demonstrations through a shared arm–hand action space to learn diverse dexterous skills. Temporal compression enables faster, coordinated execution, wh...

</details>

<details>
<summary><b>13. GC-Motion: Streaming Text-to-Motion with Granularity-Aware Conditioning and Contact-Guided Decoding</b> ⭐ 0</summary>

<br/>

**👥 Authors:** Zhao Wang, Jack Yu, Jamie, Leo Fung

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2611.38624) • [📄 arXiv](https://arxiv.org/abs/2611.38624) • [📥 PDF](https://arxiv.org/pdf/2611.38624)

**💻 Code:** [⭐ Code](https://github.com/huggingface)

> Streaming text-to-motion generates continuous motion from instructions that arrive one at a time, without access to future prompts. Training such a model should assign each piece of text to the motion it describes, yet many motion datasets caption...

</details>

<details>
<summary><b>14. InterMo: Streaming Interactive Co-Speech Motion Generation via Speech-Motion Interleaving</b> ⭐ 0</summary>

<br/>

**👥 Authors:** Zhao Wang, Leo Fung, Jamie, Jiangtao Hu, Jack Yu

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2611.38824) • [📄 arXiv](https://arxiv.org/abs/2611.38824) • [📥 PDF](https://arxiv.org/pdf/2611.38824)

**💻 Code:** [⭐ Code](https://github.com/huggingface)

> Interactive co-speech motion generation requires responding to both participants' speech and the preceding exchange while maintaining coherent motion as speech arrives. However, conditioning on separately encoded speech limits joint speech-motion ...

</details>

<details>
<summary><b>15. Denoising Predictive Coding: End-to-End Generative World Models</b> ⭐ 4</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.07941) • [📄 arXiv](https://arxiv.org/abs/2612.07941) • [📥 PDF](https://arxiv.org/pdf/2612.07941)

**💻 Code:** [⭐ Code](https://github.com/kdwonn/DPC) • [⭐ Code](https://github.com/huggingface)

> Abstract World models predict how an environment evolves from past observations and actions, a basis for policy learning and planning. Real-world observations are partial and bury high-level structure in perceptual detail, calling for a stochastic...

</details>

<details>
<summary><b>16. ExecHMR: Transition-Aware Recovery of Robot-Executable Human Motion with Bidirectional Alignment</b> ⭐ 0</summary>

<br/>

**👥 Authors:** Zhao Wang, Jack Yu, Leo Fung, Jamie

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2611.38651) • [📄 arXiv](https://arxiv.org/abs/2611.38651) • [📥 PDF](https://arxiv.org/pdf/2611.38651)

**💻 Code:** [⭐ Code](https://github.com/huggingface)

> Human motion recovery (HMR) from monocular video enables humanoid robot imitation, yet existing methods prioritize pose accuracy without explicitly modeling the transition dynamics required for reliable robot execution. Recent post-hoc fine-tuning...

</details>

<details>
<summary><b>17. Asynchronous Agentic Poisoning</b> ⭐ 0</summary>

<br/>

**👥 Authors:** Xinchao Wang, Qi Li, Shizun Wang, Guangnian Wan

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.06851) • [📄 arXiv](https://arxiv.org/abs/2612.06851) • [📥 PDF](https://arxiv.org/pdf/2612.06851)

**💻 Code:** [⭐ Code](https://github.com/huggingface)

> This work introduces asynchronous agentic poisoning, a provider-side threat in which a malicious provider releases a model that appears safe under fresh-context evaluation but exhibits unsafe behavior after self-evolving.

</details>

<details>
<summary><b>18. NatureSwarm: Nature-Inspired Coordination for Large-Scale LLM Multi-Agent Systems</b> ⭐ 17</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.06455) • [📄 arXiv](https://arxiv.org/abs/2612.06455) • [📥 PDF](https://arxiv.org/pdf/2612.06455)

**💻 Code:** [⭐ Code](https://github.com/NatureSwarm/NatureSwarm) • [⭐ Code](https://github.com/huggingface)

> NatureSwarm is a nature/bio inspired multiagent orchestration method that help scaling up thousands of LLM agents coordination

</details>

<details>
<summary><b>19. What Transfers to Action: Linking VLM Capabilities to VLA Performance</b> ⭐ 0</summary>

<br/>

**👥 Authors:** Shaojia Xing, Zecong Tang, Kaixuan Wang, Yichen Zhu, kesnick

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.05699) • [📄 arXiv](https://arxiv.org/abs/2612.05699) • [📥 PDF](https://arxiv.org/pdf/2612.05699)

**💻 Code:** [⭐ Code](https://github.com/huggingface)

> Excited to share our recent work! 🤖 What Transfers to Action: Linking VLM Capabilities to VLA Performance Do stronger Vision-Language Models (VLMs) lead to better robotic manipulation performance? And do the capabilities learned during VLM pretrai...

</details>

<details>
<summary><b>20. Projective Steering of In Situ-Identified Attention Heads Improves Directional Relation Prediction in Vision-Language Models</b> ⭐ 0</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2611.38708) • [📄 arXiv](https://arxiv.org/abs/2611.38708) • [📥 PDF](https://arxiv.org/pdf/2611.38708)

**💻 Code:** [⭐ Code](https://github.com/huggingface)

> A paper that leverages mechanistic interpretability tools to find causally important attention heads to steer. The attention heads are steered via projective steering to improve directional relation prediction in vision-language models.

</details>

<details>
<summary><b>21. Suspicion of the user outlasts a refused jailbreak through a neural circuit in language models</b> ⭐ 0</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.07331) • [📄 arXiv](https://arxiv.org/abs/2612.07331) • [📥 PDF](https://arxiv.org/pdf/2612.07331)

**💻 Code:** [⭐ Code](https://github.com/kkt94/suspicion-refusal) • [⭐ Code](https://github.com/huggingface)

> After a jailbreak attempt is refused, does the model keep holding it against the user? We find that it does, and trace where this lives inside the model. Across eight open-weight models (Qwen3-4B/8B/32B, Llama-3.2-3B, Llama-3.1-8B/70B, Mistral-Sma...

</details>

<details>
<summary><b>22. The Balloon Effect: Subliminal Traits Always Slip Through the Channel Left Open</b> ⭐ 2</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2611.02509) • [📄 arXiv](https://arxiv.org/abs/2611.02509) • [📥 PDF](https://arxiv.org/pdf/2611.02509)

**💻 Code:** [⭐ Code](https://github.com/kkt94/balloon-effect) • [⭐ Code](https://github.com/huggingface)

> Subliminal learning lets a teacher pass hidden traits (e.g., a love of snails) to a student through outputs that never mention them, like lists of numbers. The obvious defence is to ban whatever tokens carry the trait. We show this fails: across t...

</details>

<details>
<summary><b>23. Generate, Track, Match (GTM): Zero-Shot 3D Shape Correspondence via Video Generation</b> ⭐ 1</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.05610) • [📄 arXiv](https://arxiv.org/abs/2612.05610) • [📥 PDF](https://arxiv.org/pdf/2612.05610)

**💻 Code:** [⭐ Code](https://github.com/royvelich/gtm) • [⭐ Code](https://github.com/huggingface)

> Code coming soon.

</details>

<details>
<summary><b>24. AutoformBench: A Lean Formalization Benchmark for Advanced Mathematics</b> ⭐ 18</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2611.33165) • [📄 arXiv](https://arxiv.org/abs/2611.33165) • [📥 PDF](https://arxiv.org/pdf/2611.33165)

**💻 Code:** [⭐ Code](https://github.com/facebookresearch/autoformbench) • [⭐ Code](https://github.com/huggingface)

> AI systems are increasingly capable of producing machine-checked Lean proofs of advanced mathematical results. Real mathematical formalization, however, is not isolated theorem proving: it requires building the definitions and intermediate lemmas ...

</details>

<details>
<summary><b>25. CoRe: Jointly Learning Contextual Representations for Understanding and Generation</b> ⭐ 0</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2611.31397) • [📄 arXiv](https://arxiv.org/abs/2611.31397) • [📥 PDF](https://arxiv.org/pdf/2611.31397)

**💻 Code:** [⭐ Code](https://github.com/huggingface)

> Introducing CoRe, our work at Apple exploring what happens when understanding and generation jointly shape ONE contextual representation per modality from scratch (no pretrained LLM, text encoder, or VAE). Understanding organizes the representatio...

</details>

<details>
<summary><b>26. Learning Decomposed Visibility for Efficient Active Exploration of Cluttered Scenes</b> ⭐ 3</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2611.36923) • [📄 arXiv](https://arxiv.org/abs/2611.36923) • [📥 PDF](https://arxiv.org/pdf/2611.36923)

**💻 Code:** [⭐ Code](https://github.com/lee-su-yun/DiVE) • [⭐ Code](https://github.com/huggingface)

> Hi all, author here! We're excited to share DiVE, our work published at CoRL 2026. When a robot explores a cluttered shelf, it has to decide how to reveal what's hidden: change its viewpoint or push objects out of the way. Existing belief maps tel...

</details>

<details>
<summary><b>27. ProgramGen: Scalable Environment Construction for Long-Horizon Coding Agents</b> ⭐ 8</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.03336) • [📄 arXiv](https://arxiv.org/abs/2612.03336) • [📥 PDF](https://arxiv.org/pdf/2612.03336)

**💻 Code:** [⭐ Code](https://github.com/LegoX/ProgramGen) • [⭐ Code](https://github.com/huggingface)

> ProgramGen turns real repositories into training environments for long-horizon agent training: in forward mode the agent implements a repository from a specification and the repository's tests grade it; in reverse mode it reimplements a working pr...

</details>

<details>
<summary><b>28. StereoViT: Stereo Vision Transformer for Robust Robot Manipulation</b> ⭐ 69</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.07985) • [📄 arXiv](https://arxiv.org/abs/2612.07985) • [📥 PDF](https://arxiv.org/pdf/2612.07985)

**💻 Code:** [⭐ Code](https://github.com/cvg/stereovit) • [⭐ Code](https://github.com/huggingface)

> A streamlined stereo vision transformer that predicts disparity in a single feed-forward pass and provides transferable stereo features for robust robot manipulation.

</details>

<details>
<summary><b>29. BLIP-3D: Fully Open Recipe and Data for Unified Text-to-3D and Image-to-3D Generation</b> ⭐ 10</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.04855) • [📄 arXiv](https://arxiv.org/abs/2612.04855) • [📥 PDF](https://arxiv.org/pdf/2612.04855)

**💻 Code:** [⭐ Code](https://github.com/SalesforceAIResearch/BLIP-3D) • [⭐ Code](https://github.com/huggingface)

> We are excited to release BLIP-3D — a fully open, unified native 3D generator for Text-to-3D , Image-to-3D , and Multi-view-to-3D with full PBR materials! Highlights One Unified Model for Three Tasks : Conditions a shared native 3D generator on co...

</details>

<details>
<summary><b>30. WebVibe: Multimodal Interactive Website Generation via Reverse Synthesis and Visual Self-Distillation</b> ⭐ 7</summary>

<br/>

**👥 Authors:** Kanghui Tian, Yilin Long, Sheng Xia, DIYIN, Eurayka

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2611.34292) • [📄 arXiv](https://arxiv.org/abs/2611.34292) • [📥 PDF](https://arxiv.org/pdf/2611.34292)

**💻 Code:** [⭐ Code](https://github.com/Tencent/WebVibe) • [⭐ Code](https://github.com/huggingface)

> ✨ Highlights Reverse synthesis ( Y → X ) with browser replay. Instead of fixing specifications before code execution, WebVibe compiles planned routes and stateful widgets into executable contracts, verifies non-trivial DOM and visual state changes...

</details>

<details>
<summary><b>31. Synthetic Triangulation Matting for Translucent Color-Key Assets</b> ⭐ 0</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.02063) • [📄 arXiv](https://arxiv.org/abs/2612.02063) • [📥 PDF](https://arxiv.org/pdf/2612.02063)

**💻 Code:** [⭐ Code](https://github.com/miyang-ai/synthetic-triangulation-matting) • [⭐ Code](https://github.com/huggingface)

> Hi everyone! Author here 👋 Single-screen keying can't recover translucency: each pixel gives 3 equations for 4 unknowns (RGB foreground + alpha), so veils, glass, and sheer fabric come out either erased or as an opaque green sheet. Classical trian...

</details>

<details>
<summary><b>32. Xiaomi-Robotics-U1: Controllable Multi-View Generation and Editing for Embodied Intelligence</b> ⭐ 29</summary>

<br/>

**👥 Authors:** Jiaxi Song, Jingen Qu, Jun Guo, Jiahang Cao, Xinghang Li

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.01730) • [📄 arXiv](https://arxiv.org/abs/2612.01730) • [📥 PDF](https://arxiv.org/pdf/2612.01730)

**💻 Code:** [⭐ Code](https://github.com/XiaomiRobotics/Xiaomi-Robotics-U1) • [⭐ Code](https://github.com/huggingface)

> Xiaomi-Robotics-U1 is the first embodied multi-view editing model that unifies transfer, replace, add, remove, and spatial editing. U1 could improve data efficiency, generalization, and instruction following by editing the collected trajectories. ...

</details>

<details>
<summary><b>33. O-JAT: Object-centric Reasoning-Action-Observation Joint Agentic Training for Video Understanding</b> ⭐ 1</summary>

<br/>

**👥 Authors:** Lei Wang, Yizhou Zhao, Mei Yuan, Ziyi Rong, QiLong26

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.06478) • [📄 arXiv](https://arxiv.org/abs/2612.06478) • [📥 PDF](https://arxiv.org/pdf/2612.06478)

**💻 Code:** [⭐ Code](https://github.com/o-jat/O-JAT) • [⭐ Code](https://github.com/huggingface)

> Excited to share our new work‼️ O-JAT: Object-centric Reasoning-Action-Observation Joint Agentic Training for Video Understanding 📖 https://arxiv.org/abs/2612.06478 🌐 https://o-jat.github.io Best agentic recipe for physics-grounded and human-objec...

</details>

<details>
<summary><b>34. Probing Pretrained Image Generators for Universal Vision Tasks</b> ⭐ 2</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.04585) • [📄 arXiv](https://arxiv.org/abs/2612.04585) • [📥 PDF](https://arxiv.org/pdf/2612.04585)

**💻 Code:** [⭐ Code](https://github.com/tiangexiang/vgi_code) • [⭐ Code](https://github.com/huggingface)

> Modern image generators are trained to follow text instructions, yet text alone struggles on vision tasks that demand exact pixel layouts and output formats. We hypothesize that such large-scale pretraining already gives these models broad visual ...

</details>

<details>
<summary><b>35. InterPlay: Bridging Physical Simulation and Flexible Video Generation</b> ⭐ 0</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.05419) • [📄 arXiv](https://arxiv.org/abs/2612.05419) • [📥 PDF](https://arxiv.org/pdf/2612.05419)

**💻 Code:** [⭐ Code](https://github.com/huggingface)

> New paper on physically-grounded video generation.

</details>

<details>
<summary><b>36. Evidential Graph Reasoning for LLM Factuality: A Belief-Function Fusion of Retrieved Triples</b> ⭐ 1</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.06456) • [📄 arXiv](https://arxiv.org/abs/2612.06456) • [📥 PDF](https://arxiv.org/pdf/2612.06456)

**💻 Code:** [⭐ Code](https://github.com/afshinsadeghi/gbf-evidential-graph-reasoning) • [⭐ Code](https://github.com/huggingface)

> Paper is accepted at Findings of EACL 2027 Dataset is available in here: https://huggingface.co/datasets/afshinsadeghi/evidential-graph-reasoning-kgs

</details>

<details>
<summary><b>37. EventWorld: Forecasting Future Geometry from Events Alone</b> ⭐ 8</summary>

<br/>

**👥 Authors:** Xiaoyan Sun, Dachun Kai, yanjunhao

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.03691) • [📄 arXiv](https://arxiv.org/abs/2612.03691) • [📥 PDF](https://arxiv.org/pdf/2612.03691)

**💻 Code:** [⭐ Code](https://github.com/yan391/EventWorld) • [⭐ Code](https://github.com/huggingface)

> EventWorld forecasts future geometry from events alone, without RGB input. The key insight is that geometry forecasting needs scene structure and motion rather than appearance, and events carry both: they respond to motion and also occur at scene ...

</details>

<details>
<summary><b>38. WebRelay: Plan-First Synthesis of Verifiable Long-Horizon Tasks for Browser Agents</b> ⭐ 25</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.02298) • [📄 arXiv](https://arxiv.org/abs/2612.02298) • [📥 PDF](https://arxiv.org/pdf/2612.02298)

**💻 Code:** [⭐ Code](https://github.com/ACE-Prism/WebRelay) • [⭐ Code](https://github.com/huggingface)

> I’d love to see WebRelay featured on Daily Papers. It uses a plan-first approach to build multi-step browser tasks where evaluators can verify that agents gathered evidence from live websites and carried it through to the final deliverable. The re...

</details>

<details>
<summary><b>39. Beyond Generative Modeling: Harnessing Visual Latent Dynamics for Action Learning</b> ⭐ 3</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.07087) • [📄 arXiv](https://arxiv.org/abs/2612.07087) • [📥 PDF](https://arxiv.org/pdf/2612.07087)

**💻 Code:** [⭐ Code](https://github.com/robbyant-research/VLD-WAM) • [⭐ Code](https://github.com/huggingface)

> VLD-WAM: a more efficient and effective paradigm for world-action model

</details>

<details>
<summary><b>40. ProxyCam: Extreme-View Video Reshooting with Proxy Representation</b> ⭐ 4</summary>

<br/>

**👥 Authors:** Tien-Tsin Wong, Cunjian Chen, sgko1

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.00794) • [📄 arXiv](https://arxiv.org/abs/2612.00794) • [📥 PDF](https://arxiv.org/pdf/2612.00794)

**💻 Code:** [⭐ Code](https://github.com/SeonggwanKo/ProxyCam) • [⭐ Code](https://github.com/huggingface)

> No abstract available.

</details>

<details>
<summary><b>41. AgentMixerBench: Characterizing Privacy-Utility Tradeoffs in Open-Ended Multi-Agent Ecosystems</b> ⭐ 1</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.06945) • [📄 arXiv](https://arxiv.org/abs/2612.06945) • [📥 PDF](https://arxiv.org/pdf/2612.06945)

**💻 Code:** [⭐ Code](https://github.com/Jasper-Burns/AgentMixerBench) • [⭐ Code](https://github.com/huggingface)

> What happens when AI agents interact on behalf of their users without knowing what opportunities they might discover—or what private information they might need to disclose? We introduce AgentMixerBench , a benchmark for evaluating privacy–utility...

</details>

<details>
<summary><b>42. Beyond Pixels: Grounding Video World Models with State-Centric Information</b> ⭐ 0</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.07837) • [📄 arXiv](https://arxiv.org/abs/2612.07837) • [📥 PDF](https://arxiv.org/pdf/2612.07837)

**💻 Code:** [⭐ Code](https://github.com/kyutai-labs/beyondpixels) • [⭐ Code](https://github.com/huggingface)

> Video world models are trained to predict future video frames from a stream of input actions, with the hope of unlocking fast, interactive and physics-accurate simulation environments from video data only. Many state-of-the-art world models rely o...

</details>

<details>
<summary><b>43. Learned Behavior as Ambient Authority: Confining Cross-Context Disclosure Drift in Self-Evolving LLM Agents</b> ⭐ 1</summary>

<br/>

**👥 Authors:** Ranwa Al Mallah, Alejandro Quintero, Faouzi El Yagoubi

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.07857) • [📄 arXiv](https://arxiv.org/abs/2612.07857) • [📥 PDF](https://arxiv.org/pdf/2612.07857)

**💻 Code:** [⭐ Code](https://github.com/yagobski/EvoPrivacy) • [⭐ Code](https://github.com/huggingface)

> Ordinary task feedback can change what a learning agent discloses in contexts it never learned from. Filtering learned notes by authorization scope returned behavior outside those contexts to the pre-learning baseline in our controlled study.

</details>

<details>
<summary><b>44. The Style of Thinking: Linguistic Fingerprints of Reasoning Traces</b> ⭐ 0</summary>

<br/>

**👥 Authors:** Giulia Venturi, Felice Dell'Orletta, Cristiano Ciaccio, alemiaschi

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.07718) • [📄 arXiv](https://arxiv.org/abs/2612.07718) • [📥 PDF](https://arxiv.org/pdf/2612.07718)

**💻 Code:** [⭐ Code](https://github.com/huggingface)

> Findings of EACL 2027 paper "The Style of Thinking: Linguistic Fingerprints of Reasoning Traces"

</details>

<details>
<summary><b>45. A symplectic genus 2 surface in an exotic CP^2#2mathbb{CP}^2 with simply connected complement</b> ⭐ 0</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.00541) • [📄 arXiv](https://arxiv.org/abs/2612.00541) • [📥 PDF](https://arxiv.org/pdf/2612.00541)

**💻 Code:** [⭐ Code](https://github.com/huggingface)

> New paper on physically-grounded video generation.

</details>

<details>
<summary><b>46. Unlocking Hidden Skills of Generalist Robot Policies by Steering Them in the Right Direction</b> ⭐ 5</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2611.39249) • [📄 arXiv](https://arxiv.org/abs/2611.39249) • [📥 PDF](https://arxiv.org/pdf/2611.39249)

**💻 Code:** [⭐ Code](https://github.com/berkegokmen1/contrastive-direction-steering) • [⭐ Code](https://github.com/huggingface)

> Generalist robot policies often can produce the right motion but don't choose it. Contrastive Direction Steering (CDS) learns reusable, unsupervised steering directions in flow matching space and nudges a frozen policy at every denoising step towa...

</details>

<details>
<summary><b>47. Motion-Language Alignment Without Paired Motion-Text Supervision</b> ⭐ 0</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.06960) • [📄 arXiv](https://arxiv.org/abs/2612.06960) • [📥 PDF](https://arxiv.org/pdf/2612.06960)

**💻 Code:** [⭐ Code](https://github.com/huggingface)

> Our code and pretrained models will be made publicly available.

</details>

<details>
<summary><b>48. One2multi Learning</b> ⭐ 1</summary>

<br/>

**👥 Authors:** Su Liu, Shaobo Ma, Tingyi Chen, Dequan Gong, hengtian

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2611.35696) • [📄 arXiv](https://arxiv.org/abs/2611.35696) • [📥 PDF](https://arxiv.org/pdf/2611.35696)

**💻 Code:** [⭐ Code](https://github.com/t1anhen9/one2multi-learning) • [⭐ Code](https://github.com/huggingface)

> In One2multi Learning, we ask whether a few labeled images of individual objects are enough to recognize and localize those objects in scenes with multiple objects. We evaluate this across classification, detection, and semantic and instance segme...

</details>

<details>
<summary><b>49. BennuFork: Scaling Agent Forks at Development Time for LLM-Free Robot Policies</b> ⭐ 3</summary>

<br/>

**👥 Authors:** Rui Zhang, Ziyue Zhu, Mingkai Jia, Ge Wang, Zheng Sun

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.07080) • [📄 arXiv](https://arxiv.org/abs/2612.07080) • [📥 PDF](https://arxiv.org/pdf/2612.07080)

**💻 Code:** [⭐ Code](https://github.com/Embodion/BennuFork) • [⭐ Code](https://github.com/huggingface)

> BennuFork spends compute at development time instead of at inference: coding agents write the robot controllers, and we scale per-task effort by forking parallel agent sessions (Sprout-and-Graft), grafting a fork back only if it clears a paired ga...

</details>

<details>
<summary><b>50. Bench-DoReMi: Can LLMs Repair Domain Models with Missing Information?</b> ⭐ 3</summary>

<br/>

**👥 Authors:** Xiuying Chen, Chenxi Wang, Jinghui Zhang, Shangxuan Chen, LangGao

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.04093) • [📄 arXiv](https://arxiv.org/abs/2612.04093) • [📥 PDF](https://arxiv.org/pdf/2612.04093)

**💻 Code:** [⭐ Code](https://github.com/HeartyHaven/Bench-DoReMi) • [⭐ Code](https://github.com/huggingface)

> Can LLMs repair a faulty domain model by editing its weights directly, with no retraining? We introduce Bench-DoReMi : 65 faulty models across 7 domains and 3 modalities, with tool access and information disclosure varied systematically. Key findi...

</details>

---

## 📅 Historical Archives

### 📊 Quick Access

| Type | Link | Papers |
|------|------|--------|
| 🕐 Latest | [`latest.json`](data/latest.json) | 50 |
| 📅 Today | [`2026-12-07.json`](data/daily/2026-12-07.json) | 50 |
| 📆 This Week | [`2026-W49.json`](data/weekly/2026-W49.json) | 50 |
| 🗓️ This Month | [`2026-12.json`](data/monthly/2026-12.json) | 359 |

### 📜 Recent Days

| Date | Papers | Link |
|------|--------|------|
| 📌 2026-12-07 | 50 | [View JSON](data/daily/2026-12-07.json) |
| 📄 2026-12-06 | 78 | [View JSON](data/daily/2026-12-06.json) |
| 📄 2026-12-05 | 78 | [View JSON](data/daily/2026-12-05.json) |
| 📄 2026-12-04 | 34 | [View JSON](data/daily/2026-12-04.json) |
| 📄 2026-12-03 | 27 | [View JSON](data/daily/2026-12-03.json) |
| 📄 2026-12-02 | 92 | [View JSON](data/daily/2026-12-02.json) |

### 📚 Weekly Archives

| Week | Papers | Link |
|------|--------|------|
| 📅 2026-W49 | 50 | [View JSON](data/weekly/2026-W49.json) |
| 📅 2026-W48 | 370 | [View JSON](data/weekly/2026-W48.json) |
| 📅 2026-W47 | 247 | [View JSON](data/weekly/2026-W47.json) |
| 📅 2026-W46 | 268 | [View JSON](data/weekly/2026-W46.json) |

### 🗂️ Monthly Archives

| Month | Papers | Link |
|------|--------|------|
| 🗓️ 2026-12 | 359 | [View JSON](data/monthly/2026-12.json) |
| 🗓️ 2026-11 | 1039 | [View JSON](data/monthly/2026-11.json) |
| 🗓️ 2026-10 | 1640 | [View JSON](data/monthly/2026-10.json) |
| 🗓️ 2026-09 | 781 | [View JSON](data/monthly/2026-09.json) |
| 🗓️ 2026-08 | 709 | [View JSON](data/monthly/2026-08.json) |
| 🗓️ 2026-07 | 583 | [View JSON](data/monthly/2026-07.json) |

---

## ✨ Features

- 🔄 **Automated Daily Updates** - Runs every day at midnight UTC
- 📊 **Comprehensive Data** - Abstracts, authors, links, and metadata
- 🗄️ **Historical Archives** - Daily, weekly, and monthly snapshots
- 🔗 **Direct Links** - arXiv, PDF, GitHub repos, and HuggingFace pages
- 📈 **Trending Papers** - Star counts and popularity metrics
- 💾 **JSON Format** - Easy to parse and integrate into your projects
- 🎨 **Clean Interface** - Beautiful, organized README

---

## 🚀 Usage

### View Papers

- **Latest Papers**: Check this README (updated daily)
- **JSON Data**: Download from [`data/latest.json`](data/latest.json)
- **Historical Data**: Browse the [`data/`](data/) directory

### Integrate Into Your Project

```python
import requests

# Get latest papers
response = requests.get('https://raw.githubusercontent.com/AtharvaDomale/Daily-HuggingFace-AI-Papers/main/data/latest.json')
papers = response.json()

for paper in papers:
    print(f"Title: {paper['title']}")
    print(f"arXiv: {paper['details']['arxiv_page_url']}")
    print(f"PDF: {paper['details']['pdf_url']}")
```

### Use as RSS Alternative

Monitor this repo for daily AI paper updates:
- ⭐ Star this repository
- 👀 Watch for notifications
- 🔔 Enable "All Activity" for daily updates

---

## 📊 Data Structure

```
data/
├── daily/              # Individual day snapshots
│   ├── 2024-12-04.json
│   ├── 2024-12-05.json
│   └── ...
├── weekly/             # Cumulative weekly papers
│   ├── 2024-W48.json
│   └── ...
├── monthly/            # Cumulative monthly papers
│   ├── 2024-12.json
│   └── ...
└── latest.json         # Most recent scrape
```

### JSON Schema

```json
{
  "title": "Paper Title",
  "paper_url": "https://huggingface.co/papers/...",
  "authors": ["Author 1", "Author 2"],
  "stars": "42",
  "scraped_date": "2024-12-04",
  "details": {
    "abstract": "Paper abstract...",
    "arxiv_page_url": "https://arxiv.org/abs/...",
    "pdf_url": "https://arxiv.org/pdf/...",
    "github_links": ["https://github.com/..."],
    "metadata": {}
  }
}
```

---

## 🛠️ How It Works

This repository uses:

- **[Crawl4AI](https://github.com/unclecode/crawl4ai)** - Modern web scraping framework
- **[BeautifulSoup4](https://www.crummy.com/software/BeautifulSoup/)** - HTML parsing
- **[GitHub Actions](https://github.com/features/actions)** - Automated daily runs
- **Python 3.11+** - Data processing and generation

### Workflow

1. 🕐 GitHub Actions triggers at 00:00 UTC daily
2. 🔍 Scrapes HuggingFace Papers page
3. 📥 Downloads detailed info for each paper
4. 💾 Saves to daily/weekly/monthly archives
5. 📝 Generates this beautiful README
6. ✅ Commits and pushes updates

---

## 🤝 Contributing

Found a bug or have a feature request? 

- 🐛 [Report Issues](https://github.com/AtharvaDomale/Daily-HuggingFace-AI-Papers/issues)
- 💡 [Submit Ideas](https://github.com/AtharvaDomale/Daily-HuggingFace-AI-Papers/discussions)
- 🔧 [Pull Requests Welcome](https://github.com/AtharvaDomale/Daily-HuggingFace-AI-Papers/pulls)

---

## 📜 License

MIT License - feel free to use this data for your own projects!

See [LICENSE](LICENSE) for more details.

---

## 🌟 Star History

If you find this useful, please consider giving it a star! ⭐

[![Star History Chart](https://api.star-history.com/svg?repos=AtharvaDomale/Daily-HuggingFace-AI-Papers&type=Date)](https://star-history.com/#AtharvaDomale/Daily-HuggingFace-AI-Papers&Date)

---

## 📬 Contact & Support

- 💬 [GitHub Discussions](https://github.com/AtharvaDomale/Daily-HuggingFace-AI-Papers/discussions)
- 🐛 [Issue Tracker](https://github.com/AtharvaDomale/Daily-HuggingFace-AI-Papers/issues)
- ⭐ Don't forget to star this repo!

---

<div align="center">

**Made with ❤️ for the AI Community**

[⬆ Back to Top](#-daily-huggingface-ai-papers)

</div>
