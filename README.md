<div align="center">

# 🤖 Daily HuggingFace AI Papers

### 📊 Your Automated AI Research Companion

> **Never miss groundbreaking AI research again!** Get daily updates on the hottest papers from HuggingFace, automatically curated and archived. Perfect for researchers, ML engineers, and AI enthusiasts. 🔥

[![Update Daily](https://img.shields.io/badge/Update-Daily-brightgreen?style=for-the-badge&logo=github-actions)](https://github.com/AtharvaDomale/Daily-HuggingFace-AI-Papers/actions)
[![Papers Today](https://img.shields.io/badge/Papers%20Today-34-blue?style=for-the-badge&logo=arxiv)](data/latest.json)
[![Total Papers](https://img.shields.io/badge/Total%20Papers-10593+-orange?style=for-the-badge&logo=academia)](data/)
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
<td align="center"><b>📄 Today</b><br/><font size="5">34</font><br/>papers</td>
<td align="center"><b>📅 This Week</b><br/><font size="5">214</font><br/>papers</td>
<td align="center"><b>📆 This Month</b><br/><font size="5">153</font><br/>papers</td>
<td align="center"><b>🗄️ Total Archive</b><br/><font size="5">10593+</font><br/>papers</td>
</tr>
</table>

**Last Updated:** December 04, 2026

---

## 🔥 Today's Trending Papers

> Latest AI research papers from HuggingFace Papers, updated daily

<details>
<summary><b>1. Seoul World Model 2: Agentic Simulation of a Real City from Ground to Sky</b> ⭐ 11</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.05086) • [📄 arXiv](https://arxiv.org/abs/2612.05086) • [📥 PDF](https://arxiv.org/pdf/2612.05086)

**💻 Code:** [⭐ Code](https://github.com/huggingface) • [⭐ Code](https://github.com/naver-ai/seoul-world-model-2)

> “What if this district floods? Show me the areas likely to be affected.” Answering that question requires understanding the place, reasoning about the event, and choosing a viewpoint that reveals its consequences. Introducing Seoul World Model 2 (...

</details>

<details>
<summary><b>2. Time to Ground: Can GUI Grounding Match Human Efficiency?</b> ⭐ 15</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2611.41659) • [📄 arXiv](https://arxiv.org/abs/2611.41659) • [📥 PDF](https://arxiv.org/pdf/2611.41659)

**💻 Code:** [⭐ Code](https://github.com/DANG-ai/ScreenSpot-Efficiency-Code) • [⭐ Code](https://github.com/huggingface)

> Time to Ground: Can GUI Grounding Match Human Efficiency? GUI agents locate targets on screen again and again, so every grounding step adds to task time. Existing grounding benchmarks mostly report accuracy. We ask whether agents can ground as fas...

</details>

<details>
<summary><b>3. USDCraft v2: Self-Improving Physics-Typed Programmatic Modeling of Everyday Objects for Simulation</b> ⭐ 78</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.03411) • [📄 arXiv](https://arxiv.org/abs/2612.03411) • [📥 PDF](https://arxiv.org/pdf/2612.03411)

**💻 Code:** [⭐ Code](https://github.com/huggingface) • [⭐ Code](https://github.com/NVlabs/USDCraft)

> 🧸 USDCraft v2 turns a photo or a text prompt into a simulation-ready everyday object, from towels, plush toys and squeeze bottles to headphones, cables and bags that combine rigid, rod, shell and volume parts in one asset. All kinds of everyday ob...

</details>

<details>
<summary><b>4. Recurloop Transformer: Superposition Across Depth and Tokens</b> ⭐ 3</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.03907) • [📄 arXiv](https://arxiv.org/abs/2612.03907) • [📥 PDF](https://arxiv.org/pdf/2612.03907)

**💻 Code:** [⭐ Code](https://github.com/zgcagi/Recurloop) • [⭐ Code](https://github.com/huggingface)

> Hi everyone! We are the authors of Recurloop Transformer ( arXiv:2612.03907 ) from Zhongguancun Academy, ZGCI, USTC, PKU, UCAS, and NJU. How far can we push parameter efficiency at fixed parameter count? Recurloop unifies vertical depth loops (Loo...

</details>

<details>
<summary><b>5. From Visual Questions to Execution: Learning Embodied Agents via Evidence-Grounded Agentic Post-Training</b> ⭐ 0</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.05163) • [📄 arXiv](https://arxiv.org/abs/2612.05163) • [📥 PDF](https://arxiv.org/pdf/2612.05163)

**💻 Code:** [⭐ Code](https://github.com/huggingface)

> This paper introduces EviPilot, an embodied agent system trained to gather and reason over visual evidence through a unified code-based harness. By combining supervised fine-tuning with agentic reinforcement learning on visual question-answering t...

</details>

<details>
<summary><b>6. WBench-Long: Benchmarking Interactive World Models from Minute to Hour</b> ⭐ 1</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.05396) • [📄 arXiv](https://arxiv.org/abs/2612.05396) • [📥 PDF](https://arxiv.org/pdf/2612.05396)

**💻 Code:** [⭐ Code](https://github.com/huggingface) • [⭐ Code](https://github.com/meituan-longcat/WBench-Long)

> WBench-Long benchmarks interactive world models on continuous first-person navigation from 1 minute to 1 hour. 840 sessions over 120 scenes, across 7 duration tiers (1, 3, 5, 10, 20, 40, 60 min) Planned revisits built from inverse action sequences...

</details>

<details>
<summary><b>7. Rethinking Active Perception with Passive VLMs</b> ⭐ 1</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.03306) • [📄 arXiv](https://arxiv.org/abs/2612.03306) • [📥 PDF](https://arxiv.org/pdf/2612.03306)

**💻 Code:** [⭐ Code](https://github.com/huggingface) • [⭐ Code](https://github.com/Leesangoh/rethinking-active-perception-code)

> Pretrained VLMs already know how to explore. They just need to be asked the right way. Deciding where to look is often handed to a separate exploration strategy, and the VLM only answers. We let the VLM make that decision itself. Before each move,...

</details>

<details>
<summary><b>8. Dream-Folding-Bench: Can Coding Agents Fold Proteins on Their Own?</b> ⭐ 4</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.05675) • [📄 arXiv](https://arxiv.org/abs/2612.05675) • [📥 PDF](https://arxiv.org/pdf/2612.05675)

**💻 Code:** [⭐ Code](https://github.com/huggingface) • [⭐ Code](https://github.com/google-research/dream-folding-bench)

> The blog: https://zhengkid.github.io/dream-folding-bench/ https://zhengkid.github.io/dream-folding-bench-rna/

</details>

<details>
<summary><b>9. DR Tulu 2: Scaling Simulated Environments for Deep Research Agents</b> ⭐ 68</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.02821) • [📄 arXiv](https://arxiv.org/abs/2612.02821v1) • [📥 PDF](https://arxiv.org/pdf/2612.02821)

**💻 Code:** [⭐ Code](https://github.com/huggingface) • [⭐ Code](https://github.com/allenai/dr-tulu2)

> We’re releasing DR Tulu 2, a fully open 4B deep research agent trained entirely in simulation with long-horizon RL, without live web access or teacher distillation! We introduce DR-Anything, a framework that automatically turns document collection...

</details>

<details>
<summary><b>10. TTT-Drive: Test-Time Scene Memory for Feed-Forward Dynamic Urban Reconstruction</b> ⭐ 8</summary>

<br/>

**👥 Authors:** Jia-Wang Bian, Huanyi Zheng, Donny Y. Chen, Weijie Wang, Duochao Shi

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.04347) • [📄 arXiv](https://arxiv.org/abs/2612.04347) • [📥 PDF](https://arxiv.org/pdf/2612.04347)

**💻 Code:** [⭐ Code](https://github.com/huggingface) • [⭐ Code](https://github.com/aim-uofa/TTT-Drive)

> We present TTT-Drive , a feed-forward framework for long-horizon dynamic urban scene reconstruction using Test-Time Training (TTT) scene memory. Key highlights: Local-to-Global TTT Scene Memory : Consolidates synchronized multi-camera views locall...

</details>

<details>
<summary><b>11. AirViewCars: Aerial Views for Active Fine-Grained Vehicle Recognition</b> ⭐ 0</summary>

<br/>

**👥 Authors:** Xue Jiang, Ziqi Ye, Jue Chen, Haojia Wei, Lan Luo

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.05439) • [📄 arXiv](https://arxiv.org/abs/2612.05439) • [📥 PDF](https://arxiv.org/pdf/2612.05439)

**💻 Code:** [⭐ Code](https://github.com/huggingface)

> 🚀 Elon Musk wants to make cars fly. But is AI ready to recognize cars from the sky? Introducing AirViewCars, a real-world multi-view aerial benchmark for fine-grained vehicle recognition and active perception. 🚗 68 brands, 315 car models, 1,998 re...

</details>

<details>
<summary><b>12. Grounded Policy Learning for Computer Use Agents</b> ⭐ 1</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.04357) • [📄 arXiv](https://arxiv.org/abs/2612.04357) • [📥 PDF](https://arxiv.org/pdf/2612.04357)

**💻 Code:** [⭐ Code](https://github.com/yanghyeonseo/GPL) • [⭐ Code](https://github.com/huggingface)

> No abstract available.

</details>

<details>
<summary><b>13. TensorLean: Formal Verification of Production GPU Kernels</b> ⭐ 174</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.05654) • [📄 arXiv](https://arxiv.org/abs/2612.05654) • [📥 PDF](https://arxiv.org/pdf/2612.05654)

**💻 Code:** [⭐ Code](https://github.com/huggingface) • [⭐ Code](https://github.com/TensorLean/TensorLean)

> GPU kernels are the computational core of modern AI, yet a single correctness bug can silently corrupt frontier models and ML frameworks, putting training and inference at risk. Formal verification promises correctness across all inputs, launch co...

</details>

<details>
<summary><b>14. Native Autoregressive Few-step Video Diffusion Model</b> ⭐ 17</summary>

<br/>

**👥 Authors:** Yaowei Li, Jun-hao Zhuang, Sijin Chen, Wayne-King, Haoyuwu

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.04334) • [📄 arXiv](https://arxiv.org/abs/2612.04334) • [📥 PDF](https://arxiv.org/pdf/2612.04334)

**💻 Code:** [⭐ Code](https://github.com/huggingface) • [⭐ Code](https://github.com/CIntellifusion/Native-AR-Video)

> 𝐖𝐡𝐚𝐭 𝐢𝐟 causal video models never needed bidirectional video pretraining? Meet 𝐍𝐀𝐑, the first complete native AR video pipeline from pretraining to few-step distillation.

</details>

<details>
<summary><b>15. PuzzleMixEscape: Let Multimodal Large Language Models Explore, Think, and Act</b> ⭐ 2</summary>

<br/>

**👥 Authors:** Haojian Huang, Haodong Wang, r1234chen

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.00725) • [📄 arXiv](https://arxiv.org/abs/2612.00725) • [📥 PDF](https://arxiv.org/pdf/2612.00725)

**💻 Code:** [⭐ Code](https://github.com/huggingface) • [⭐ Code](https://github.com/r1234chen/PuzzleMixEscape)

> PuzzleMixEscape is a 3D escape-room benchmark designed for multimodal large models, featuring 94 interactive levels. Models must explore rooms from a first-person perspective, utilizing discovered clues and items to solve puzzles and ultimately es...

</details>

<details>
<summary><b>16. PixelProof: Visual Question Generation through Forward-Inverse Agreement</b> ⭐ 0</summary>

<br/>

**👥 Authors:** Anh Totti Nguyen, JP Lewis, Logan Bolton, Brandon Collins, Mohammad Reza Taesiri

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.04657) • [📄 arXiv](https://arxiv.org/abs/2612.04657) • [📥 PDF](https://arxiv.org/pdf/2612.04657)

**💻 Code:** [⭐ Code](https://github.com/huggingface)

> No abstract available.

</details>

<details>
<summary><b>17. What and Where: Side-Decoupled Language-Image Pre-Training</b> ⭐ 15</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.02243) • [📄 arXiv](https://arxiv.org/abs/2612.02243) • [📥 PDF](https://arxiv.org/pdf/2612.02243)

**💻 Code:** [⭐ Code](https://github.com/huggingface) • [⭐ Code](https://github.com/hku-sail/SdLIP)

> SdLIP, a vision encoder that decouples visual representation into composer tokens for semantic inforamtion ("what") and patch tokens for spatial inforamtion ("where") — two token pathways, one visual representation. With the same controlled traini...

</details>

<details>
<summary><b>18. Sol^{3}: Accelerating Video Diffusion for Free via Hierarchical Sparse Attention Routing</b> ⭐ 26</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2611.32562) • [📄 arXiv](https://arxiv.org/abs/2611.32562) • [📥 PDF](https://arxiv.org/pdf/2611.32562)

**💻 Code:** [⭐ Code](https://github.com/huggingface) • [⭐ Code](https://github.com/FofGofx/sol3)

> Sol³ is a training-free sparse attention method for video diffusion models. It uses block relevance and variation in keys and values to decide where a block-level approximation is sufficient. For blocks that need a closer look, Sol³ selects indivi...

</details>

<details>
<summary><b>19. Agentic Geometric Perception</b> ⭐ 0</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.06322) • [📄 arXiv](https://arxiv.org/abs/2612.06322) • [📥 PDF](https://arxiv.org/pdf/2612.06322)

**💻 Code:** [⭐ Code](https://github.com/huggingface)

> Existing geometric perception methods rely on a fixed inference procedure designed in advance, limiting their ability to handle challenging or unexpected inputs. Instead, we let an agent search over the inference procedure itself . Given a single ...

</details>

<details>
<summary><b>20. Dynamics-Claw: Harnessing Streaming Video in the Physical 4D World</b> ⭐ 0</summary>

<br/>

**👥 Authors:** Liang Fan, Li Luo, Gaohui Liang, Peiwei Lin, Runyu Chen

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2611.41695) • [📄 arXiv](https://arxiv.org/abs/2611.41695) • [📥 PDF](https://arxiv.org/pdf/2611.41695)

**💻 Code:** [⭐ Code](https://github.com/huggingface) • [⭐ Code](https://github.com/RunyuChen/Dynamics-Claw)

> Where is the cable now if it stayed inside a pouch that moved from the desk to the shelf? Dynamics-Claw follows changes like this in streaming first-person video, even when the object leaves the camera's view. A 4D state graph connects persistent ...

</details>

<details>
<summary><b>21. Training Expressive Video Diffusion World Models from Scratch in Under 50 GPU Hours</b> ⭐ 0</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.06312) • [📄 arXiv](https://arxiv.org/abs/2612.06312) • [📥 PDF](https://arxiv.org/pdf/2612.06312)

**💻 Code:** [⭐ Code](https://github.com/huggingface) • [⭐ Code](https://github.com/PLAN-Lab/WDDQ)

> TL;DR: We train an expressive, action-controllable world model from scratch in under 50 GPU hours on a single GH200 , with no pretrained video model and no privileged game-engine state. ⚡ WDDQ ( W orld D iffusion D one Q uick) generates Minecraft ...

</details>

<details>
<summary><b>22. KnowinAgent-for-RoboDojo Technical Report</b> ⭐ 11</summary>

<br/>

**👥 Authors:** Wenqian Li, Haojian Huang, Yehang Zhang, Chenxu Wang, Chunyang Zhang

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.01893) • [📄 arXiv](https://arxiv.org/abs/2612.01893) • [📥 PDF](https://arxiv.org/pdf/2612.01893)

**💻 Code:** [⭐ Code](https://github.com/huggingface) • [⭐ Code](https://github.com/Robo-Harness/KnowinAgent-for-RoboDojo)

> We present KnowinAgent-for-RoboDojo (KARD), an embodied-agent harness for bimanual manipulation built around a fixed vision-language model (VLM) without demonstrations or weight updates. A coding agent controls both arms through short Python progr...

</details>

<details>
<summary><b>23. InSync: Aligning System 1 and System 2 in Agentic Robotics via Reinforcement Learning</b> ⭐ 26</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.04415) • [📄 arXiv](https://arxiv.org/abs/2612.04415) • [📥 PDF](https://arxiv.org/pdf/2612.04415)

**💻 Code:** [⭐ Code](https://github.com/huggingface) • [⭐ Code](https://github.com/InSync-robotics/InSync)

> Modern agentic robotics combines System 2 (slow reasoning) and System 1 (fast execution). Yet the two often fall out of sync, with planners issuing commands inconsistent with the evolving world state as System 1 executes actions. InSync trains Sys...

</details>

<details>
<summary><b>24. Not All Tokens Are Worth Seeing: The Role of Background Tokens in Object-Centric Video Reasoning</b> ⭐ 1</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.06293) • [📄 arXiv](https://arxiv.org/abs/2612.06293) • [📥 PDF](https://arxiv.org/pdf/2612.06293)

**💻 Code:** [⭐ Code](https://github.com/huggingface) • [⭐ Code](https://github.com/insait-institute/halotok)

> Not all tokens in a VLM are worth seeing, and we narrow down which ones you can get rid of in object centric VQA tasks!

</details>

<details>
<summary><b>25. ScaleTok: How Should Latent Token Budgets Scale for Diffusion Transformers?</b> ⭐ 0</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.06314) • [📄 arXiv](https://arxiv.org/abs/2612.06314) • [📥 PDF](https://arxiv.org/pdf/2612.06314)

**💻 Code:** [⭐ Code](https://github.com/huggingface)

> Higher-resolution images typically mean more visual tokens and more expensive diffusion transformers. ScaleTok studies how quickly that token budget actually needs to grow. A controlled comparison across image geometries. Using Continuous Aspect-A...

</details>

<details>
<summary><b>26. Toward Agentic Robotics: A Large-Scale Study of Harness Design for Robot-Use Agents</b> ⭐ 46</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2611.34778) • [📄 arXiv](https://arxiv.org/abs/2611.34778) • [📥 PDF](https://arxiv.org/pdf/2611.34778)

**💻 Code:** [⭐ Code](https://github.com/google-research/x-as-policies) • [⭐ Code](https://github.com/huggingface)

> Hi everyone — first author here! Just as coding and computer-use agents discovered that harness engineering matters as much as the base model, robot-use agents face an even harder interface problem: bridging high-level VLM reasoning with fast, con...

</details>

<details>
<summary><b>27. Predict the Product, Not the Observation: Product-Level World Models for Coding Agents</b> ⭐ 1</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.04946) • [📄 arXiv](https://arxiv.org/abs/2612.04946) • [📥 PDF](https://arxiv.org/pdf/2612.04946)

**💻 Code:** [⭐ Code](https://github.com/SIMONLQY/PreVision) • [⭐ Code](https://github.com/huggingface)

> We introduce PreVision , a training approach that internalizes product-level world modeling directly into a coding agent's reasoning, forecasting official test outcomes and rendered product behavior rather than noisy tool observations. On ProWM-Be...

</details>

<details>
<summary><b>28. D^2RO: Local-Global Dual-Relation Reading Order Prediction in End-to-End Document Layout Analysis</b> ⭐ 0</summary>

<br/>

**👥 Authors:** Changda Zhou, Tingquan Gao, Cheng Cui, Yongkun Du, Jiyu Zhuang

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.03383) • [📄 arXiv](https://arxiv.org/abs/2612.03383) • [📥 PDF](https://arxiv.org/pdf/2612.03383)

**💻 Code:** [⭐ Code](https://github.com/huggingface)

> D2RO, a hierarchical dual-relation framework on a purely visual, query-based analyzer: it jointly predicts both relations from shared element queries and coordinates local paths with global order via a Successor-to-Relative (S2R) module, while a f...

</details>

<details>
<summary><b>29. Learning to Speak Before Learning to Read: Conversational Speech Pretraining for Text-to-Speech</b> ⭐ 2</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.05410) • [📄 arXiv](https://arxiv.org/abs/2612.05410) • [📥 PDF](https://arxiv.org/pdf/2612.05410)

**💻 Code:** [⭐ Code](https://github.com/huggingface) • [⭐ Code](https://github.com/Manifestro/caesura)

> Author here. Caesura learns to speak before it learns to read. A 515M speech LM is first pretrained on ~96k hours of conversational audio with no text, then fine-tuned as TTS on 7k hours of transcribed speech. Every new input starts at zero, so fi...

</details>

<details>
<summary><b>30. Native Draft Architectures for Speculative Decoding in the Coding Era</b> ⭐ 0</summary>

<br/>

**👥 Authors:** Weiran Huang, Haoyang Su

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.05048) • [📄 arXiv](https://arxiv.org/abs/2612.05048) • [📥 PDF](https://arxiv.org/pdf/2612.05048)

**💻 Code:** [⭐ Code](https://github.com/huggingface) • [⭐ Code](https://github.com/Hoyant-Su/Spancast)

> No abstract available.

</details>

<details>
<summary><b>31. GameStation: Benchmarking Multimodal Agents on Long-Horizon Modern Games</b> ⭐ 1</summary>

<br/>

**👥 Authors:** Qizhi Pei, Tianyao Cai, Zonglin Li, Zhenyu Wu, Xiaoran Shang

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.05164) • [📄 arXiv](https://arxiv.org/abs/2612.05164) • [📥 PDF](https://arxiv.org/pdf/2612.05164)

**💻 Code:** [⭐ Code](https://github.com/huggingface) • [⭐ Code](https://github.com/xrose3159/GameStation)

> We introduce GameStation, a benchmark for fine-grained evaluation of multimodal agents on long-horizon tasks in modern video games. It comprises 130 tasks across nine games covering puzzle and spatial reasoning, strategic planning, compositional e...

</details>

<details>
<summary><b>32. SpecWAM: Unlocking Real-Time World Action Models in One GPU-Hour with Draft-and-Correct Decoding</b> ⭐ 0</summary>

<br/>

**👥 Authors:** Wei-Shi Zheng, Guanghui Ren, Ruoyu Qi, Liulei Li, Yuye Li

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.05210) • [📄 arXiv](https://arxiv.org/abs/2612.05210) • [📥 PDF](https://arxiv.org/pdf/2612.05210)

**💻 Code:** [⭐ Code](https://github.com/huggingface)

> TL;DR: By pairing a cache-aware draft student with a single batched teacher step ( Draft-and-Correct Decoding ), SpecWAM cuts 10-step WAM inference down to 1 teacher call ( 23.7× faster ) while costing <1 GPU-hour and 3.3M parameters to train— ove...

</details>

<details>
<summary><b>33. Complete3D: Unified 3D Scene Reconstruction and Completion</b> ⭐ 0</summary>

<br/>

**👥 Authors:** James M. Rehg, Xiang Li, Jieyu Zhang, Weikai Huang, wwwwzr409

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.03578) • [📄 arXiv](https://arxiv.org/abs/2612.03578) • [📥 PDF](https://arxiv.org/pdf/2612.03578)

**💻 Code:** [⭐ Code](https://github.com/Ziruiwang409/Complete3D) • [⭐ Code](https://github.com/huggingface)

> 🚀 Excited to introduce Complete3D, a unified framework for faithful 3D scene reconstruction and completion from incomplete real-world observations. Beyond 3D reconstruction, we demonstrate its applications in laser scan completion and embodied nav...

</details>

<details>
<summary><b>34. DStreamer: Acceptance-Aligned Diffusion Streaming for High-Throughput Serving and Online RLVR</b> ⭐ 19</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.04814) • [📄 arXiv](https://arxiv.org/abs/2612.04814) • [📥 PDF](https://arxiv.org/pdf/2612.04814)

**💻 Code:** [⭐ Code](https://github.com/huggingface) • [⭐ Code](https://github.com/apple-aiml-research/ml-dStreamer)

> The problem. Speculative decoding is hard to make work in the settings where generation is most expensive: High-throughput serving. At large batch sizes, the drafter's compute and its separate draft KV cache compete with the target for the same GP...

</details>

---

## 📅 Historical Archives

### 📊 Quick Access

| Type | Link | Papers |
|------|------|--------|
| 🕐 Latest | [`latest.json`](data/latest.json) | 34 |
| 📅 Today | [`2026-12-04.json`](data/daily/2026-12-04.json) | 34 |
| 📆 This Week | [`2026-W48.json`](data/weekly/2026-W48.json) | 214 |
| 🗓️ This Month | [`2026-12.json`](data/monthly/2026-12.json) | 153 |

### 📜 Recent Days

| Date | Papers | Link |
|------|--------|------|
| 📌 2026-12-04 | 34 | [View JSON](data/daily/2026-12-04.json) |
| 📄 2026-12-03 | 27 | [View JSON](data/daily/2026-12-03.json) |
| 📄 2026-12-02 | 92 | [View JSON](data/daily/2026-12-02.json) |
| 📄 2026-11-30 | 61 | [View JSON](data/daily/2026-11-30.json) |
| 📄 2026-11-29 | 22 | [View JSON](data/daily/2026-11-29.json) |
| 📄 2026-11-28 | 22 | [View JSON](data/daily/2026-11-28.json) |

### 📚 Weekly Archives

| Week | Papers | Link |
|------|--------|------|
| 📅 2026-W48 | 214 | [View JSON](data/weekly/2026-W48.json) |
| 📅 2026-W47 | 247 | [View JSON](data/weekly/2026-W47.json) |
| 📅 2026-W46 | 268 | [View JSON](data/weekly/2026-W46.json) |
| 📅 2026-W45 | 193 | [View JSON](data/weekly/2026-W45.json) |

### 🗂️ Monthly Archives

| Month | Papers | Link |
|------|--------|------|
| 🗓️ 2026-12 | 153 | [View JSON](data/monthly/2026-12.json) |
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
