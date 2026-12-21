<div align="center">

# 🤖 Daily HuggingFace AI Papers

### 📊 Your Automated AI Research Companion

> **Never miss groundbreaking AI research again!** Get daily updates on the hottest papers from HuggingFace, automatically curated and archived. Perfect for researchers, ML engineers, and AI enthusiasts. 🔥

[![Update Daily](https://img.shields.io/badge/Update-Daily-brightgreen?style=for-the-badge&logo=github-actions)](https://github.com/AtharvaDomale/Daily-HuggingFace-AI-Papers/actions)
[![Papers Today](https://img.shields.io/badge/Papers%20Today-27-blue?style=for-the-badge&logo=arxiv)](data/latest.json)
[![Total Papers](https://img.shields.io/badge/Total%20Papers-11428+-orange?style=for-the-badge&logo=academia)](data/)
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
<td align="center"><b>📄 Today</b><br/><font size="5">27</font><br/>papers</td>
<td align="center"><b>📅 This Week</b><br/><font size="5">27</font><br/>papers</td>
<td align="center"><b>📆 This Month</b><br/><font size="5">1036</font><br/>papers</td>
<td align="center"><b>🗄️ Total Archive</b><br/><font size="5">11428+</font><br/>papers</td>
</tr>
</table>

**Last Updated:** December 21, 2026

---

## 🔥 Today's Trending Papers

> Latest AI research papers from HuggingFace Papers, updated daily

<details>
<summary><b>1. Demystifying Thinking With Images</b> ⭐ 0</summary>

<br/>

**👥 Authors:** Di Fu, Haozheng Luo, Yunjie Tian, Xinyan Velocity Yu, Bingyang Wang

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.12272) • [📄 arXiv](https://arxiv.org/abs/2612.12272) • [📥 PDF](https://arxiv.org/pdf/2612.12272)

**💻 Code:** [⭐ Code](https://github.com/huggingface) • [⭐ Code](https://github.com/Irisicy4/DemystifyingTWI)

> Have you ever tried agentic post-training, only to find that it's incredibly hard to reproduce and tool calls keep collapsing? 😂 We tried reproducing 6 existing TWI paradigms, but 3 could not be reliably reproduced. We also found that some methods...

</details>

<details>
<summary><b>2. Delta3R: Delta Memory for Streaming 3D Reconstruction</b> ⭐ 0</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.31363) • [📄 arXiv](https://arxiv.org/abs/2612.31363) • [📥 PDF](https://arxiv.org/pdf/2612.31363)

**💻 Code:** [⭐ Code](https://github.com/huggingface) • [⭐ Code](https://github.com/Wang-pengfei/WorldMirror-3)

> Streaming 3D reconstruction recovers camera poses and scene geometry online from video streams. Its central challenge is to preserve long- and short-range geometric evidence with bounded memory and per-frame computation, while limiting error accum...

</details>

<details>
<summary><b>3. Can Video Generation Models Really Learn to Reason?</b> ⭐ 5</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.19990) • [📄 arXiv](https://arxiv.org/abs/2612.19990) • [📥 PDF](https://arxiv.org/pdf/2612.19990)

**💻 Code:** [⭐ Code](https://github.com/huggingface) • [⭐ Code](https://github.com/VideoGym/VideoGym)

> Hi everyone! Excited to share our new work: Can Video Generation Models Really Learn to Reason? Recently, using video generation as a medium for visual reasoning ( Thinking with Video ) has drawn growing excitement, and many studies apply post-tra...

</details>

<details>
<summary><b>4. TwinEnv-Bench: Beyond Greenhouse Sandboxes via Counterfactual Evaluation of Reactive and Proactive Environment Adaptation in Software Agents</b> ⭐ 2</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.28863) • [📄 arXiv](https://arxiv.org/abs/2612.28863) • [📥 PDF](https://arxiv.org/pdf/2612.28863)

**💻 Code:** [⭐ Code](https://github.com/TraceLite-AI/TwinEnv-Bench) • [⭐ Code](https://github.com/huggingface)

> Hi everyone — I'm the first author. TwinEnv-Bench asks a simple question: do software agents actually adapt to the host they run on, or do they just memorize the "greenhouse" sandbox they were trained in? We pair 93 scripting/systems/data-engineer...

</details>

<details>
<summary><b>5. Recursive Task Evolution: Learner-Guided Task Construction for Terminal Agents</b> ⭐ 0</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.10994) • [📄 arXiv](https://arxiv.org/abs/2612.10994) • [📥 PDF](https://arxiv.org/pdf/2612.10994)

**💻 Code:** [⭐ Code](https://github.com/huggingface) • [⭐ Code](https://github.com/Recursive-Task-Evolution/recursive-task-evolution.github.io)

> Can terminal agents tell us what training tasks they need next? We introduce Recursive Task Evolution (RTE) , a step toward recursive self-improvement (RSI) for terminal agents. RTE turns an agent’s own attempts into new executable training tasks ...

</details>

<details>
<summary><b>6. PrimePCB: Can Autonomous Agents Achieve Physical Design Closure for Circuit Boards?</b> ⭐ 0</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.31262) • [📄 arXiv](https://arxiv.org/abs/2612.31262) • [📥 PDF](https://arxiv.org/pdf/2612.31262)

**💻 Code:** [⭐ Code](https://github.com/huggingface)

> Thrilled to introduce PrimePCB! 🚀 Frontier models like GPT-6.3-Astra & Fable 5.2 have shown jaw-dropping skills in 3D modeling and circuit design. But it begs the billion-dollar question: Can LLM agents actually deliver production-grade physical h...

</details>

<details>
<summary><b>7. Web2LongTraj: Scaling Long-Horizon Agent Trajectories from Natural Web Corpora for Mid-Training</b> ⭐ 0</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.29491) • [📄 arXiv](https://arxiv.org/abs/2612.29491) • [📥 PDF](https://arxiv.org/pdf/2612.29491)

**💻 Code:** [⭐ Code](https://github.com/huggingface)

> Our paper Web2LongTraj has been accepted at ICLR 2027 with reviewer scores of 4, 4, 3, 3 (out of 4)! 🎉 I’ve completely solved agent trajectory synthesis. A new era—the agent era—is coming. Most existing methods for synthesizing long-horizon agent ...

</details>

<details>
<summary><b>8. WorldMirror 3: Scalable Feed-Forward 3D Reconstruction with Geometry-Aware Sparse Attention</b> ⭐ 0</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.30758) • [📄 arXiv](https://arxiv.org/abs/2612.30758) • [📥 PDF](https://arxiv.org/pdf/2612.30758)

**💻 Code:** [⭐ Code](https://github.com/huggingface)

> Can we reconstruct a 3D world from 2,000+ images in a single forward pass on one GPU? We introduce WorldMirror 3, a scalable feed-forward 3D reconstruction model powered by Geometry-Aware Sparse Attention. Our key insight is that 3D geometry emerg...

</details>

<details>
<summary><b>9. Native-RUA: Learning to Use Robots Beyond Action Policies</b> ⭐ 10</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.28879) • [📄 arXiv](https://arxiv.org/abs/2612.28879) • [📥 PDF](https://arxiv.org/pdf/2612.28879)

**💻 Code:** [⭐ Code](https://github.com/WZDTHU/NativeRUA) • [⭐ Code](https://github.com/huggingface)

> Models: https://huggingface.co/collections/Good-Fellow/nativerua Dataset: https://huggingface.co/datasets/Good-Fellow/NativeRUA-Dataset

</details>

<details>
<summary><b>10. PITA: Unified Multimodal Flow Modeling in Raw Pixel Space</b> ⭐ 8</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.30448) • [📄 arXiv](https://arxiv.org/abs/2612.30448) • [📥 PDF](https://arxiv.org/pdf/2612.30448)

**💻 Code:** [⭐ Code](https://github.com/huggingface) • [⭐ Code](https://github.com/yizhangagi/PITA)

> Introducing PITA: Unified Multimodal Flow Modeling in Raw Pixel Space . By operating directly on raw pixels, PITA removes the frozen visual bottleneck, enabling end-to-end representation learning while avoiding codec reconstruction loss and infere...

</details>

<details>
<summary><b>11. LQ-Molecule: Modeling all-atom biomolecular dynamics</b> ⭐ 15</summary>

<br/>

**👥 Authors:** Shimian Li, Sihao Yuan, zhaoty96, Zinc-X, SerenaYi

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.11317) • [📄 arXiv](https://arxiv.org/abs/2612.11317) • [📥 PDF](https://arxiv.org/pdf/2612.11317)

**💻 Code:** [⭐ Code](https://github.com/LingQiong-AI-Lab/LQ-Molecule) • [⭐ Code](https://github.com/huggingface)

> What can a single molecular structure tell us about how the molecule moves? We introduce LQ-Molecule , a model that generates all-atom trajectories for proteins, protein–ligand complexes and RNA. It remembers past conformations across multiple tim...

</details>

<details>
<summary><b>12. vHarness: Formally Verifying AI Agent Harnesses via a Microkernel Architecture</b> ⭐ 114</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.20556) • [📄 arXiv](https://arxiv.org/abs/2612.20556) • [📥 PDF](https://arxiv.org/pdf/2612.20556)

**💻 Code:** [⭐ Code](https://github.com/huggingface) • [⭐ Code](https://github.com/vharness/veriDSH)

> The first effort to formalize a real harness system like DeepSeek Harness. vHarness adopts a carefully designed microkernel architecture to decouple the minimal but critical core from the frequently evolving harness services, and can prevent lots ...

</details>

<details>
<summary><b>13. CoTWatch: Activation Oracles as Chain-of-Thought Monitors</b> ⭐ 0</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.30946) • [📄 arXiv](https://arxiv.org/abs/2612.30946) • [📥 PDF](https://arxiv.org/pdf/2612.30946)

**💻 Code:** [⭐ Code](https://github.com/namazifard/cotwatch) • [⭐ Code](https://github.com/huggingface)

> CoTWatch: can activation oracles (AOs) monitor a model's chain of thought? We introduce CoTWatch , a benchmark of 7 mid-reasoning monitoring tasks for Qwen3-8B: Tasks: backtracking, verification, answer change, forced answer, jailbreak, prompt lea...

</details>

<details>
<summary><b>14. Can Weight-Space Programming Replace GRPO for LLM Post-Training?</b> ⭐ 0</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.25872) • [📄 arXiv](https://arxiv.org/abs/2612.25872) • [📥 PDF](https://arxiv.org/pdf/2612.25872)

**💻 Code:** [⭐ Code](https://github.com/huggingface) • [⭐ Code](https://github.com/Day333/wsp-vs-grpo)

> Hi, author here. Weight-space programming (WSP), where an LLM agent edits a model's weights without gradients, has taken off since November. We asked whether it can replace RL post-training, and compared it with GRPO under one protocol: 5 models, ...

</details>

<details>
<summary><b>15. ActionMeshV2: Self-Supervised 3D Shape Factorization for Long 4D Generation</b> ⭐ 2</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.29558) • [📄 arXiv](https://arxiv.org/abs/2612.29558) • [📥 PDF](https://arxiv.org/pdf/2612.29558)

**💻 Code:** [⭐ Code](https://github.com/facebookresearch/actionmeshv2) • [⭐ Code](https://github.com/huggingface) • [⭐ Code](https://github.com/facebookresearch/ActionMeshV2)

> We present ActionMeshV2, a fast model that turns any video into a high-quality animated 3D asset! A single model to animate both meshes and 3D Gaussians Seamlessly importable into any 3D software Goes beyond the object: combined with a reconstruct...

</details>

<details>
<summary><b>16. Accounting for Seed Noise in Language Model Pretraining: From Checkpoint Spread to Proxy Recipe Rankings</b> ⭐ 0</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.30317) • [📄 arXiv](https://arxiv.org/abs/2612.30317) • [📥 PDF](https://arxiv.org/pdf/2612.30317)

**💻 Code:** [⭐ Code](https://github.com/huggingface)

> Can checkpoints from one pretraining run tell us what would change with a different random seed? Using checkpoint variation in place of independent runs can make error bars too wide or too narrow, depending on whether we measure accuracy or log-pe...

</details>

<details>
<summary><b>17. Cloning Atari Worlds: Learning Games in the Weights</b> ⭐ 0</summary>

<br/>

**👥 Authors:** Yubei Chen, Weyl Lu, Shawheen Naderi, xiazaishuo

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.13841) • [📄 arXiv](https://arxiv.org/abs/2612.13841) • [📥 PDF](https://arxiv.org/pdf/2612.13841)

**💻 Code:** [⭐ Code](https://github.com/huggingface) • [⭐ Code](https://github.com/sailab-ai/claws)

> Can a neural network really clone a world? Across 26 Atari games and 119 million frames, Claws achieves 99.999% exact next-state prediction accuracy. Now you can experience it yourself. Play 16 Atari games entirely inside learned neural networks, ...

</details>

<details>
<summary><b>18. SelfLoop-RL: Separating Accuracy Gains from Token Savings in Looped Language Models</b> ⭐ 1</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.28220) • [📄 arXiv](https://arxiv.org/abs/2612.28220) • [📥 PDF](https://arxiv.org/pdf/2612.28220)

**💻 Code:** [⭐ Code](https://github.com/huggingface) • [⭐ Code](https://github.com/shibing624/selfloop-rl)

> We ask a simple question about reasoning compression in looped language models: when RL makes <think> traces shorter and accuracy higher, do accuracy gains and token savings come from the same problems? Using SelfLoop-RL (rewarding shorter verifie...

</details>

<details>
<summary><b>19. Weight Averaging Silently Drops Exclusive Knowledge: Retention and Allocation in Language Model Merging</b> ⭐ 0</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.30467) • [📄 arXiv](https://arxiv.org/abs/2612.30467) • [📥 PDF](https://arxiv.org/pdf/2612.30467)

**💻 Code:** [⭐ Code](https://github.com/huggingface)

> A merged Llama-3-8B outscored both parent models on our test overall, yet lost 33–49% of the items that only one parent could answer. In controlled experiments, splitting a fixed number of training examples for each fact across both parents helped...

</details>

<details>
<summary><b>20. WorldWalker: Embodied Navigation as a Subtask for General-Purpose Agents</b> ⭐ 2</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.30215) • [📄 arXiv](https://arxiv.org/abs/2612.30215) • [📥 PDF](https://arxiv.org/pdf/2612.30215)

**💻 Code:** [⭐ Code](https://github.com/ZYT-AIM/WorldWalker) • [⭐ Code](https://github.com/huggingface)

> We introduce WorldWalker, a general-purpose embodied agent that can navigate unfamiliar spaces, use digital tools, and answer questions about its surroundings.

</details>

<details>
<summary><b>21. ExecWorld: Sim-Ready World Modeling from Embodied Videos via Task-Execution Feedback</b> ⭐ 1</summary>

<br/>

**👥 Authors:** Hui Li, Hongzhi Zhang, Zhixiong Ma, Zikai Wang, cszhilu1998

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.31059) • [📄 arXiv](https://arxiv.org/abs/2612.31059) • [📥 PDF](https://arxiv.org/pdf/2612.31059)

**💻 Code:** [⭐ Code](https://github.com/ExecWorld/execworld) • [⭐ Code](https://github.com/huggingface)

> In agentic real-to-sim, effective refinement depends on how well feedback reveals flaws in prior modeling decisions. Yet existing agents rely largely on visual checks and coarse execution signals, overlooking modeling flaws that surface only durin...

</details>

<details>
<summary><b>22. Remembering What Still Holds: Deploying Versioned Memory for Advertiser Support</b> ⭐ 17</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.30884) • [📄 arXiv](https://arxiv.org/abs/2612.30884) • [📥 PDF](https://arxiv.org/pdf/2612.30884)

**💻 Code:** [⭐ Code](https://github.com/shibing624/memhub) • [⭐ Code](https://github.com/huggingface)

> In production support assistants, long-term memory has a subtle failure mode: when a user references an old entity (e.g., an advertiser mentioning a retired account ID), deleting superseded records breaks lookup—yet serving them as active causes w...

</details>

<details>
<summary><b>23. TurboReflect: Infrastructure Optimization for Efficient Agentic Reflection</b> ⭐ 1</summary>

<br/>

**👥 Authors:** Dong Gong, Xinxin Tang, Zeyu Zhang, AriaAn416

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.27680) • [📄 arXiv](https://arxiv.org/abs/2612.27680) • [📥 PDF](https://arxiv.org/pdf/2612.27680)

**💻 Code:** [⭐ Code](https://github.com/Artificer-AI-Lab/TurboReflect) • [⭐ Code](https://github.com/huggingface)

> Hi @ akhaliq , could arXiv:2612.27680 (TurboReflect) please be considered for Monday's Daily Papers? It was originally submitted on Nov 15, 2026, but held in arXiv moderation for over a month and only announced on Dec 18, 2026, so the automatic 7-...

</details>

<details>
<summary><b>24. Drift-WAM: Tailoring Video and Action Objectives for One-Step World-Action Models</b> ⭐ 0</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.29867) • [📄 arXiv](https://arxiv.org/abs/2612.29867) • [📥 PDF](https://arxiv.org/pdf/2612.29867)

**💻 Code:** [⭐ Code](https://github.com/huggingface)

> Hi everyone 👋 I'm Juil, first author of Drift-WAM. Happy to answer questions here! TL;DR : We train one-step world-action models directly, without a pretrained multi-step teacher or a distillation stage. ⚡ One step per branch: 92.6% success on Rob...

</details>

<details>
<summary><b>25. CAESR-Bench: Benchmarking Coding Agents for Executable Scene Replication</b> ⭐ 0</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.19738) • [📄 arXiv](https://arxiv.org/abs/2612.19738) • [📥 PDF](https://arxiv.org/pdf/2612.19738)

**💻 Code:** [⭐ Code](https://github.com/lzhangbj/CAESR-Bench) • [⭐ Code](https://github.com/huggingface)

> We introduce CAESR-Bench, a benchmark for evaluating coding agents on executable scene replication. It covers 60 tasks across 12 task families and 15 domains, assessing reconstruction, simulation, control, and diagnosis through executable tests an...

</details>

<details>
<summary><b>26. Uni-MapX: Metric Point Clouds as Shared State for Robot-Use Agents</b> ⭐ 4</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.22483) • [📄 arXiv](https://arxiv.org/abs/2612.22483) • [📥 PDF](https://arxiv.org/pdf/2612.22483)

**💻 Code:** [⭐ Code](https://github.com/zhaolin-Sun-AI/Uni-MapX) • [⭐ Code](https://github.com/huggingface)

> Robot agents see in pixels and act in millimeters. What should connect the two? In Uni-MapX, perception, planning, and control share a single 3D map. The map persists across decisions, so the agent can still locate surfaces outside the current cam...

</details>

<details>
<summary><b>27. Learning Spatial-Pyramid Visual Representations for Autoregressive Image Generation</b> ⭐ 11</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.30465) • [📄 arXiv](https://arxiv.org/abs/2612.30465) • [📥 PDF](https://arxiv.org/pdf/2612.30465)

**💻 Code:** [⭐ Code](https://github.com/huggingface) • [⭐ Code](https://github.com/CVL-UESTC/SP-AR)

> 🚀 Introducing SP-AR (ICLR 2027) ! We rethink visual tokenization for autoregressive image generation through a spatial pyramid representation. SP-AR jointly learns the tokenizer and autoregressive model, enabling sequential global sampling and par...

</details>

---

## 📅 Historical Archives

### 📊 Quick Access

| Type | Link | Papers |
|------|------|--------|
| 🕐 Latest | [`latest.json`](data/latest.json) | 27 |
| 📅 Today | [`2026-12-21.json`](data/daily/2026-12-21.json) | 27 |
| 📆 This Week | [`2026-W51.json`](data/weekly/2026-W51.json) | 27 |
| 🗓️ This Month | [`2026-12.json`](data/monthly/2026-12.json) | 1036 |

### 📜 Recent Days

| Date | Papers | Link |
|------|--------|------|
| 📌 2026-12-21 | 27 | [View JSON](data/daily/2026-12-21.json) |
| 📄 2026-12-20 | 58 | [View JSON](data/daily/2026-12-20.json) |
| 📄 2026-12-19 | 58 | [View JSON](data/daily/2026-12-19.json) |
| 📄 2026-12-18 | 45 | [View JSON](data/daily/2026-12-18.json) |
| 📄 2026-12-17 | 31 | [View JSON](data/daily/2026-12-17.json) |
| 📄 2026-12-16 | 31 | [View JSON](data/daily/2026-12-16.json) |
| 📄 2026-12-15 | 46 | [View JSON](data/daily/2026-12-15.json) |

### 📚 Weekly Archives

| Week | Papers | Link |
|------|--------|------|
| 📅 2026-W51 | 27 | [View JSON](data/weekly/2026-W51.json) |
| 📅 2026-W50 | 317 | [View JSON](data/weekly/2026-W50.json) |
| 📅 2026-W49 | 383 | [View JSON](data/weekly/2026-W49.json) |
| 📅 2026-W48 | 370 | [View JSON](data/weekly/2026-W48.json) |

### 🗂️ Monthly Archives

| Month | Papers | Link |
|------|--------|------|
| 🗓️ 2026-12 | 1036 | [View JSON](data/monthly/2026-12.json) |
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
