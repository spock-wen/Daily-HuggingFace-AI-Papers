<div align="center">

# 🤖 Daily HuggingFace AI Papers

### 📊 Your Automated AI Research Companion

> **Never miss groundbreaking AI research again!** Get daily updates on the hottest papers from HuggingFace, automatically curated and archived. Perfect for researchers, ML engineers, and AI enthusiasts. 🔥

[![Update Daily](https://img.shields.io/badge/Update-Daily-brightgreen?style=for-the-badge&logo=github-actions)](https://github.com/AtharvaDomale/Daily-HuggingFace-AI-Papers/actions)
[![Papers Today](https://img.shields.io/badge/Papers%20Today-40-blue?style=for-the-badge&logo=arxiv)](data/latest.json)
[![Total Papers](https://img.shields.io/badge/Total%20Papers-11468+-orange?style=for-the-badge&logo=academia)](data/)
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
<td align="center"><b>📄 Today</b><br/><font size="5">40</font><br/>papers</td>
<td align="center"><b>📅 This Week</b><br/><font size="5">67</font><br/>papers</td>
<td align="center"><b>📆 This Month</b><br/><font size="5">1076</font><br/>papers</td>
<td align="center"><b>🗄️ Total Archive</b><br/><font size="5">11468+</font><br/>papers</td>
</tr>
</table>

**Last Updated:** December 22, 2026

---

## 🔥 Today's Trending Papers

> Latest AI research papers from HuggingFace Papers, updated daily

<details>
<summary><b>1. Self-Managing Agent Teams Achieve Collective Intelligence</b> ⭐ 0</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.34628) • [📄 arXiv](https://arxiv.org/abs/2612.34628) • [📥 PDF](https://arxiv.org/pdf/2612.34628)

**💻 Code:** [⭐ Code](https://github.com/huggingface)

> Hi everyone! We’ve been working on something exciting at Microsoft Research Asia called Self-Managing Agent Teams (SMAT). Humanity’s greatest breakthroughs have never been the work of a lone genius in a single afternoon. We wanted to find out whet...

</details>

<details>
<summary><b>2. CyberPlayground: A Controllable Benchmark for Repository-Level Agentic Vulnerability Discovery</b> ⭐ 25</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.18102) • [📄 arXiv](https://arxiv.org/abs/2612.18102) • [📥 PDF](https://arxiv.org/pdf/2612.18102)

**💻 Code:** [⭐ Code](https://github.com/cyberplayground-bench/cyberplayground) • [⭐ Code](https://github.com/huggingface)

> Hi everyone, first author here! Happy to share CyberPlayground. TL;DR: We built a controllable, contamination-free benchmark for repository-level agentic vulnerability discovery (graded via independently replayed executable proofs of vulnerability...

</details>

<details>
<summary><b>3. CoSiT: Construct, Simulate, and Transfer for Real-to-Sim-to-Real Robot Manipulation</b> ⭐ 4</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.34071) • [📄 arXiv](https://arxiv.org/abs/2612.34071) • [📥 PDF](https://arxiv.org/pdf/2612.34071)

**💻 Code:** [⭐ Code](https://github.com/cyw-3d/CoSiT) • [⭐ Code](https://github.com/huggingface)

> 🤖 What if robots could learn from their mistakes before making them in the real world? CoSiT lets robots explore and practice in physically grounded, photorealistic simulations, then transfer that experience to real-world tasks. 62% fewer action s...

</details>

<details>
<summary><b>4. SwiftWAM: Rolling Multi-Horizon Latent World-Action Models from Scratch for Real-Time Manipulation</b> ⭐ 2</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.29342) • [📄 arXiv](https://arxiv.org/abs/2612.29342) • [📥 PDF](https://arxiv.org/pdf/2612.29342)

**💻 Code:** [⭐ Code](https://github.com/huggingface) • [⭐ Code](https://github.com/DAGroup-PKU/SwiftWAM)

> project page: https://dagroup-pku.github.io/SwiftWAM/

</details>

<details>
<summary><b>5. Keep Moving, Robot</b> ⭐ 11</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.35234) • [📄 arXiv](https://arxiv.org/abs/2612.35234) • [📥 PDF](https://arxiv.org/pdf/2612.35234)

**💻 Code:** [⭐ Code](https://github.com/SuhZhang/AsyncRUA) • [⭐ Code](https://github.com/huggingface)

> AsyncRUA is an asynchronous framework that keeps native Robot-Use Agents moving: it forecasts the next command while the arm executes the current one, then corrects it with the new observation. Execution becomes smoother and 1.28-1.45x faster on L...

</details>

<details>
<summary><b>6. Ichnia: From General to Medical Deep Research</b> ⭐ 10</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.34550) • [📄 arXiv](https://arxiv.org/abs/2612.34550) • [📥 PDF](https://arxiv.org/pdf/2612.34550)

**💻 Code:** [⭐ Code](https://github.com/huggingface) • [⭐ Code](https://github.com/AQ-MedAI/Ichnia)

> We introduce Ichnia, a 35B-A3B family of deep research agents for general and medical tasks. Its structured research state tracks candidate answers, supporting and conflicting evidence, and open questions, with updates checked against tool outputs...

</details>

<details>
<summary><b>7. LLScenes: A Dataset of High-Fidelity 3D Scenes Modeled Agentically from Real-World Scans</b> ⭐ 2</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.34577) • [📄 arXiv](https://arxiv.org/abs/2612.34577) • [📥 PDF](https://arxiv.org/pdf/2612.34577)

**💻 Code:** [⭐ Code](https://github.com/huggingface) • [⭐ Code](https://github.com/lllab-org/llscenes)

> We’re excited to introduce LLScenes , a dataset of 2,000 editable 3D scenes modeled by coding agents from real-world scans. Our agents write Blender Python code, render the scenes, and iteratively refine them against the original photographs. Ever...

</details>

<details>
<summary><b>8. Hidden Positives: Why Code Retrieval Benchmarks Underestimate Model Quality</b> ⭐ 0</summary>

<br/>

**👥 Authors:** Dmitrii Babaev, Vitaly Kadulin, Maria Ivanova

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.33656) • [📄 arXiv](https://arxiv.org/abs/2612.33656) • [📥 PDF](https://arxiv.org/pdf/2612.33656)

**💻 Code:** [⭐ Code](https://github.com/huggingface)

> AI tools that help developers find code are often tested unfairly: if they return a correct solution that differs from the single answer listed in a test, they receive no credit. We examined six code-search tests and found that many results labele...

</details>

<details>
<summary><b>9. MiaodaBench: Benchmarking End-to-End Application Construction</b> ⭐ 0</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.32326) • [📄 arXiv](https://arxiv.org/abs/2612.32326) • [📥 PDF](https://arxiv.org/pdf/2612.32326)

**💻 Code:** [⭐ Code](https://github.com/huggingface) • [⭐ Code](https://github.com/baidubce/Miaoda-Bench)

> We present MiaodaBench, distilled under strict desensitization and deduplication from production traffic of Miaoda, a commercial no-code application-generation platform, across five categories: web apps, tools, games, mini programs, and mobile apps.

</details>

<details>
<summary><b>10. RealQ-Bench: Evaluating AI Agents on Core Tasks for Autonomous Quantum Laboratories</b> ⭐ 0</summary>

<br/>

**👥 Authors:** Xiaoxiao Hu, Xusheng Xu, Tianjie Hu, Xuanhe Zhou, wuuk

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.34082) • [📄 arXiv](https://arxiv.org/abs/2612.34082) • [📥 PDF](https://arxiv.org/pdf/2612.34082)

**💻 Code:** [⭐ Code](https://github.com/huggingface)

> Most agent benchmarks for quantum computing stop at circuit design. Running an experiment autonomously also means reading noisy measurements and inferring what the hardware is actually doing — and that turns out to be a different skill. RealQ-Benc...

</details>

<details>
<summary><b>11. Datum: A Simple yet Surprisingly Strong Baseline for Native Robot-Use Agents</b> ⭐ 2</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.35146) • [📄 arXiv](https://arxiv.org/abs/2612.35146) • [📥 PDF](https://arxiv.org/pdf/2612.35146)

**💻 Code:** [⭐ Code](https://github.com/bennidict23/Datum-4B) • [⭐ Code](https://github.com/huggingface)

> We tried supervised fine-tuning to give Qwen3.5-4B a head start on RL. Before the first RL update, it had already matched PEAR-27B on LIBERO (74.3% vs. 74.4%). All our robot demonstrations came from scripts. When a grasp misses, for example, the s...

</details>

<details>
<summary><b>12. ProgramBench Pro: Can Coding Agents Rebuild Real-World GUI Applications?</b> ⭐ 13</summary>

<br/>

**👥 Authors:** Chengxing Xie, Jiayi Jiang, Yuchun Chen, Yixuan Shi, Deyao Hong

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.33947) • [📄 arXiv](https://arxiv.org/abs/2612.33947) • [📥 PDF](https://arxiv.org/pdf/2612.33947)

**💻 Code:** [⭐ Code](https://github.com/Einsia/ProgramBench-Pro) • [⭐ Code](https://github.com/huggingface)

> Hi everyone! We're excited to introduce ProgramBench Pro , a benchmark asking: Can coding agents independently rebuild complete, real-world GUI applications from scratch? 🔗 Links : Paper (arXiv:2612.33947) · Project Page & Leaderboard · GitHub · H...

</details>

<details>
<summary><b>13. Riemann-8K: Mining a Riemann Hypothesis Formalization for High-Quality Verified Training Data</b> ⭐ 2</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.32252) • [📄 arXiv](https://arxiv.org/abs/2612.32252) • [📥 PDF](https://arxiv.org/pdf/2612.32252)

**💻 Code:** [⭐ Code](https://github.com/huggingface) • [⭐ Code](https://github.com/waltonfuture/Riemann-8K) • [⭐ Code](https://github.com/waltonfuture/Riemann-8K/)

> Riemann-8K contains 8,058 proof demonstrations for 4,782 exercises drawn from 4,139 intermediate theorems in a Lean formalization of the Riemann hypothesis. Each demonstration pairs a teacher model’s reasoning with a formal solution checked by Lea...

</details>

<details>
<summary><b>14. SyncStream: Implicit Two-View Video Streaming</b> ⭐ 0</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.35477) • [📄 arXiv](https://arxiv.org/abs/2612.35477) • [📥 PDF](https://arxiv.org/pdf/2612.35477)

**💻 Code:** [⭐ Code](https://github.com/huggingface) • [⭐ Code](https://github.com/ebartrum/syncstream)

> TL;DR: SyncStream streams two synchronised camera views of one dynamic scene, chunkwise, with the first frames ready in under a second. One few-step autoregressive model does both text-to-2-view generation and video re-angling , with no fixed vide...

</details>

<details>
<summary><b>15. Mind the Gap: Unraveling Cross-Modal Interference and Evidence Attribution in Omni Models</b> ⭐ 0</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.19105) • [📄 arXiv](https://arxiv.org/abs/2612.19105) • [📥 PDF](https://arxiv.org/pdf/2612.19105)

**💻 Code:** [⭐ Code](https://github.com/huggingface)

> Hi everyone! We are excited to introduce OEABench, a fine-grained benchmark for evaluating evidence attribution in omni models. Rather than only measuring whether a model can perceive audio and visual content, OEABench asks whether it can correctl...

</details>

<details>
<summary><b>16. Solving Tasks or Building Spaghetti Repositories? SpaghettiCodeBench: Benchmarking Repository Maintainability Beyond Task Completion</b> ⭐ 1</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.25624) • [📄 arXiv](https://arxiv.org/abs/2612.25624) • [📥 PDF](https://arxiv.org/pdf/2612.25624)

**💻 Code:** [⭐ Code](https://github.com/COOLPKU/SpaghettiCodeBench) • [⭐ Code](https://github.com/huggingface)

> Coding agents increasingly build repositories whose code becomes the starting point for future work, yet benchmarks usually score only passing immediate tests. This overlooks verbose, duplicated, or tangled spaghetti code until a later maintainer ...

</details>

<details>
<summary><b>17. Waifu2D: We Animate Illustrations For You</b> ⭐ 0</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.20310) • [📄 arXiv](https://arxiv.org/abs/2612.20310) • [📥 PDF](https://arxiv.org/pdf/2612.20310)

**💻 Code:** [⭐ Code](https://github.com/huggingface)

> We present Waifu2D, a method that brings static 2D illustrations to life. Given an anime-style illustration, we generate natural, expressive animations while preserving the 2D style. We hope this makes character animation accessible to creators wi...

</details>

<details>
<summary><b>18. Spatial Intelligence: Foundations, Architectures, Methodologies, Applications and Challenges</b> ⭐ 20</summary>

<br/>

**👥 Authors:** Bobo Li, Jundong Xu, Tianjie Ju, Yu Zhao, Shengqiong Wu

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.31362) • [📄 arXiv](https://arxiv.org/abs/2612.31362) • [📥 PDF](https://arxiv.org/pdf/2612.31362)

**💻 Code:** [⭐ Code](https://github.com/huggingface) • [⭐ Code](https://github.com/spatial-agi/awesome-spatial-intelligence)

> No abstract available.

</details>

<details>
<summary><b>19. SciDet-Bench: Benchmarking AI-Generated Text Detection in Academic Writing</b> ⭐ 1</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.35160) • [📄 arXiv](https://arxiv.org/abs/2612.35160) • [📥 PDF](https://arxiv.org/pdf/2612.35160)

**💻 Code:** [⭐ Code](https://github.com/huggingface) • [⭐ Code](https://github.com/SpeedAI-Lab/SciDet-Bench)

> In academic writing, researchers use large language models to draft new passages and revise existing prose. These diverse uses blur the boundary between human and AI writing, complicating the detection of AI-generated academic text. Despite extens...

</details>

<details>
<summary><b>20. UniMixer-V2: Co-Scaling Feature Interaction and Sequence Modeling in Recommenders</b> ⭐ 0</summary>

<br/>

**👥 Authors:** Guanchen Wang, Lei Liang, Linxun Chen, Jianxi Feng, Mingming Ha

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.34300) • [📄 arXiv](https://arxiv.org/abs/2612.34300) • [📥 PDF](https://arxiv.org/pdf/2612.34300)

**💻 Code:** [⭐ Code](https://github.com/huggingface)

> Ranking models in recommender systems have long been developed along two major directions: feature interaction and sequence modeling. However, they have largely developed independently. This separation makes their joint optimization difficult. The...

</details>

<details>
<summary><b>21. Reframing GUI Grounding as Intent-Level Object Detection</b> ⭐ 1</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.32063) • [📄 arXiv](https://arxiv.org/abs/2612.32063) • [📥 PDF](https://arxiv.org/pdf/2612.32063)

**💻 Code:** [⭐ Code](https://github.com/huggingface) • [⭐ Code](https://github.com/fansunqi/IntentLoc)

> Accepted as a conference paper at ICLR 2027

</details>

<details>
<summary><b>22. StateFlow: Modeling Out-of-Sight State Evolution of Video World Model</b> ⭐ 0</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.31529) • [📄 arXiv](https://arxiv.org/abs/2612.31529) • [📥 PDF](https://arxiv.org/pdf/2612.31529)

**💻 Code:** [⭐ Code](https://github.com/huggingface)

> We introduce StateFlow, a video world model for out-of-sight state evolution: when the camera looks away and returns, the world should keep evolving while preserving consistent static attributes. StateFlow combines Space-Time Aware Memory with a t...

</details>

<details>
<summary><b>23. From Failures to Evolution: Behavioral Rubrics for Self-Evolving Agent Harnesses</b> ⭐ 0</summary>

<br/>

**👥 Authors:** Jingang Wang, Bowen Ding, Huaisheng Zhu, Xin Ye, RuishanFang

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.33053) • [📄 arXiv](https://arxiv.org/abs/2612.33053) • [📥 PDF](https://arxiv.org/pdf/2612.33053)

**💻 Code:** [⭐ Code](https://github.com/huggingface)

> No abstract available.

</details>

<details>
<summary><b>24. Pixel Perceiver: Turning Latent Video Diffusion Transformers into Pixel-Space Generators</b> ⭐ 0</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.32684) • [📄 arXiv](https://arxiv.org/abs/2612.32684) • [📥 PDF](https://arxiv.org/pdf/2612.32684)

**💻 Code:** [⭐ Code](https://github.com/huggingface)

> Video diffusion models generate in the latent space from a separately trained autoencoder. Therefore, their outputs can never be sharper than what autoencoder reconstructs. Although generating raw pixels removes this ceiling, pixel-space models le...

</details>

<details>
<summary><b>25. GameCrafter: An Agentic Framework for Multi-Gameplay Game World Generation</b> ⭐ 8</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.31544) • [📄 arXiv](https://arxiv.org/abs/2612.31544) • [📥 PDF](https://arxiv.org/pdf/2612.31544)

**💻 Code:** [⭐ Code](https://github.com/huggingface) • [⭐ Code](https://github.com/YeyingLab/GameCrafter)

> GameCrafter is an agentic framework that turns a prompt into an editable Unreal Engine world, where exploration and boss combat run in one shared runtime with first-person, third-person, and 2.5D cameras. Specialist agents coordinate Tripo, Blende...

</details>

<details>
<summary><b>26. Embodied Studio: Benchmarking Robot-Use Agents with Agent-Driven Task Generation</b> ⭐ 4</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.33569) • [📄 arXiv](https://arxiv.org/abs/2612.33569) • [📥 PDF](https://arxiv.org/pdf/2612.33569)

**💻 Code:** [⭐ Code](https://github.com/YS-IMTech/EmbodiedStudio) • [⭐ Code](https://github.com/huggingface)

> arXiv: https://arxiv.org/abs/2612.33569 Code: https://github.com/YS-IMTech/EmbodiedStudio Project Page: https://ys-imtech.github.io/projects/EmbodiedStudio/ Leaderboard: https://ys-imtech.github.io/projects/EmbodiedStudio/#leaderboard RoboCha-40: ...

</details>

<details>
<summary><b>27. Supercharging Visual Generation: Observations, Insights, and Recipes for Scaling Diffusion Reinforcement Learning</b> ⭐ 0</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.26994) • [📄 arXiv](https://arxiv.org/abs/2612.26994) • [📥 PDF](https://arxiv.org/pdf/2612.26994)

**💻 Code:** [⭐ Code](https://github.com/huggingface)

> Observations, insights, and recipes for scaling diffusion reinforcement learning.

</details>

<details>
<summary><b>28. LiveAct: A Lightweight Agentic Full-Duplex Speech-to-Speech Framework</b> ⭐ 4</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.32383) • [📄 arXiv](https://arxiv.org/abs/2612.32383) • [📥 PDF](https://arxiv.org/pdf/2612.32383)

**💻 Code:** [⭐ Code](https://github.com/ictnlp/LiveAct) • [⭐ Code](https://github.com/huggingface)

> LiveAct is a lightweight, full-duplex speech-to-speech framework trained on just 1,082 hours of agentic and duplex data. By decoupling real-time interaction from asynchronous tool execution, it enables continuous listening, responsive interruption...

</details>

<details>
<summary><b>29. Measuring progress in embodied AI for autonomous scientific experimentation</b> ⭐ 5</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.35038) • [📄 arXiv](https://arxiv.org/abs/2612.35038) • [📥 PDF](https://arxiv.org/pdf/2612.35038)

**💻 Code:** [⭐ Code](https://github.com/CSU-JPG/LabAtlas) • [⭐ Code](https://github.com/huggingface)

> We're excited to share LabAtlas , a physics-grounded benchmark for embodied AI in autonomous scientific experimentation. Why LabAtlas? Scientific discovery with AI has evolved along two disconnected tracks: computational AI scientists that reason ...

</details>

<details>
<summary><b>30. Hy World 3: Towards High-Resolution, Large-Scale, and Editable 3D Worlds Generation</b> ⭐ 0</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.34622) • [📄 arXiv](https://arxiv.org/abs/2612.34622) • [📥 PDF](https://arxiv.org/pdf/2612.34622)

**💻 Code:** [⭐ Code](https://github.com/huggingface)

> Hy World model 3.0

</details>

<details>
<summary><b>31. Clicking the Past: When Screen History Misdirects Computer-Use Agents</b> ⭐ 0</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.33907) • [📄 arXiv](https://arxiv.org/abs/2612.33907) • [📥 PDF](https://arxiv.org/pdf/2612.33907)

**💻 Code:** [⭐ Code](https://github.com/huggingface)

> As computer-use agents move from static screenshots to desktop video streams, prepending screen history exposes a systematic spatial failure we call clicking the past : earlier frames pull clicks toward where a moved target used to be, even on com...

</details>

<details>
<summary><b>32. DNPMorph: Direct Noise-Path Optimization for Smooth and Consistent Diffusion Morphing</b> ⭐ 1</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.33102) • [📄 arXiv](https://arxiv.org/abs/2612.33102) • [📥 PDF](https://arxiv.org/pdf/2612.33102)

**💻 Code:** [⭐ Code](https://github.com/huggingface) • [⭐ Code](https://github.com/harel147/DNPMorph)

> No abstract available.

</details>

<details>
<summary><b>33. Sys0.5: Decoupling Action Generation from Physical Execution for Dexterous Manipulation</b> ⭐ 0</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.19876) • [📄 arXiv](https://arxiv.org/abs/2612.19876) • [📥 PDF](https://arxiv.org/pdf/2612.19876)

**💻 Code:** [⭐ Code](https://github.com/huggingface)

> What happens when a robot queries a slow remote API (~845 ms median latency) during contact-rich dexterous manipulation? Fingertip contacts shift in tens of milliseconds, so objects drop before the next action chunk arrives. We introduce Sys0.5: a...

</details>

<details>
<summary><b>34. Getting It Right, Under Constraint: Evaluating and Improving LLM Creativity</b> ⭐ 1</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.35267) • [📄 arXiv](https://arxiv.org/abs/2612.35267) • [📥 PDF](https://arxiv.org/pdf/2612.35267)

**💻 Code:** [⭐ Code](https://github.com/huggingface) • [⭐ Code](https://github.com/Zahra1998Dehghani/creativity-under-constraint)

> TL;DR: We evaluate LLM creativity as problem solving under constraint, by banning the usual method, capping length, or forbidding a character, and find that every model falls below its baseline. We improve it with a proposer-composer harness (PCH)...

</details>

<details>
<summary><b>35. ANCHOR Your Data: Grounded Synthetic Supervision with Unique Support for End-to-End Retrieval-Augmented Generation</b> ⭐ 0</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.32148) • [📄 arXiv](https://arxiv.org/abs/2612.32148) • [📥 PDF](https://arxiv.org/pdf/2612.32148)

**💻 Code:** [⭐ Code](https://github.com/FKarl/anchor) • [⭐ Code](https://github.com/huggingface)

> ANCHOR generates synthetic RAG training data that is accepted only if the answer follows from the positive passage and from none of its mined hard negatives, so one tuple trains both retriever and generator. With no human training labels, it beats...

</details>

<details>
<summary><b>36. Weight-Space Programming Doesn't Replace Thinking, But It Can Decide When to Think: Steerable Activation Nudge Decoding</b> ⭐ 1</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.35187) • [📄 arXiv](https://arxiv.org/abs/2612.35187) • [📥 PDF](https://arxiv.org/pdf/2612.35187)

**💻 Code:** [⭐ Code](https://github.com/huggingface) • [⭐ Code](https://github.com/johnhalloran321/sand-steer)

> Thinking-off drafts are cheap and usually right, so SAND runs thinking-on only when it's needed. It decodes two cheap thinking-off drafts, one of them nudged at the answer-start token by v_hard, a closed-form difference of means. If they agree, it...

</details>

<details>
<summary><b>37. Flash4DGS: Fast and Compact 4D Gaussian Splatting for Dynamic Scene Rendering</b> ⭐ 34</summary>

<br/>

**👥 Authors:** Zeke Xie, Haoran Wang, Zipeng Qi, Ge Gao, laputazz

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.30011) • [📄 arXiv](https://arxiv.org/abs/2612.30011) • [📥 PDF](https://arxiv.org/pdf/2612.30011)

**💻 Code:** [⭐ Code](https://github.com/huggingface) • [⭐ Code](https://github.com/BinCVER/Flash4DGS)

> Hi everyone! 👋 We are excited to share Flash4DGS: Fast and Compact 4D Gaussian Splatting for Dynamic Scene Rendering ( Accepted to ICLR 2027 ), along with our full CUDA codebase and all 16 pretrained checkpoints on Hugging Face! ⚡ TL;DR Standard e...

</details>

<details>
<summary><b>38. From Weight-Space Surgery to Contrastive Filtering: Post-Hoc Repair of LoRA Fine-Tuning Drift</b> ⭐ 0</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.31817) • [📄 arXiv](https://arxiv.org/abs/2612.31817) • [📥 PDF](https://arxiv.org/pdf/2612.31817)

**💻 Code:** [⭐ Code](https://github.com/SoheylM/ccf-lora) • [⭐ Code](https://github.com/huggingface)

> Hi! Author here 👋 We let agents directly edit weights in 4B–27B LLMs ( Apertus-8B , Qwen 4B/27B) and turned what they converged to into a closed-form operator: CCF , a single-step, trace-normalized RegMean solve on LoRA matrix A against the base m...

</details>

<details>
<summary><b>39. DragAV: Motion-Controllable Joint Audio-Video Generation</b> ⭐ 1</summary>

<br/>

**👥 Authors:** Xiufeng Song, Qingyan Wei, Huayu Zheng, Jiaming Wang, Guangzhao Li

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.34078) • [📄 arXiv](https://arxiv.org/abs/2612.34078) • [📥 PDF](https://arxiv.org/pdf/2612.34078)

**💻 Code:** [⭐ Code](https://github.com/huggingface) • [⭐ Code](https://github.com/guangzhaoli/DragAV)

> Hi, I'm one of the authors of DragAV 👋 Give DragAV a first frame, a caption and a few point trajectories, and it generates a video with synchronized stereo sound. The object follows the path you draw, and the sound follows the motion: when the clu...

</details>

<details>
<summary><b>40. The Evidence Is Not in the Pixels: Code-Rendered AI Video and the Limits of Artifact-Based Detection and Labeling</b> ⭐ 0</summary>

<br/>

**👥 Authors:** Shuwen Yang, ZouBo

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.32296) • [📄 arXiv](https://arxiv.org/abs/2612.32296) • [📥 PDF](https://arxiv.org/pdf/2612.32296)

**💻 Code:** [⭐ Code](https://github.com/boryzoo/code-rendered-video-evidence) • [⭐ Code](https://github.com/huggingface)

> Some AI video never comes from a video model: an LLM writes code, and a deterministic engine renders it. We show two structurally different programs that render to bit-identical MP4 files, so the pixels can't tell you who or what wrote the code. W...

</details>

---

## 📅 Historical Archives

### 📊 Quick Access

| Type | Link | Papers |
|------|------|--------|
| 🕐 Latest | [`latest.json`](data/latest.json) | 40 |
| 📅 Today | [`2026-12-22.json`](data/daily/2026-12-22.json) | 40 |
| 📆 This Week | [`2026-W51.json`](data/weekly/2026-W51.json) | 67 |
| 🗓️ This Month | [`2026-12.json`](data/monthly/2026-12.json) | 1076 |

### 📜 Recent Days

| Date | Papers | Link |
|------|--------|------|
| 📌 2026-12-22 | 40 | [View JSON](data/daily/2026-12-22.json) |
| 📄 2026-12-21 | 27 | [View JSON](data/daily/2026-12-21.json) |
| 📄 2026-12-20 | 58 | [View JSON](data/daily/2026-12-20.json) |
| 📄 2026-12-19 | 58 | [View JSON](data/daily/2026-12-19.json) |
| 📄 2026-12-18 | 45 | [View JSON](data/daily/2026-12-18.json) |
| 📄 2026-12-17 | 31 | [View JSON](data/daily/2026-12-17.json) |
| 📄 2026-12-16 | 31 | [View JSON](data/daily/2026-12-16.json) |

### 📚 Weekly Archives

| Week | Papers | Link |
|------|--------|------|
| 📅 2026-W51 | 67 | [View JSON](data/weekly/2026-W51.json) |
| 📅 2026-W50 | 317 | [View JSON](data/weekly/2026-W50.json) |
| 📅 2026-W49 | 383 | [View JSON](data/weekly/2026-W49.json) |
| 📅 2026-W48 | 370 | [View JSON](data/weekly/2026-W48.json) |

### 🗂️ Monthly Archives

| Month | Papers | Link |
|------|--------|------|
| 🗓️ 2026-12 | 1076 | [View JSON](data/monthly/2026-12.json) |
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
