<div align="center">

# 🤖 Daily HuggingFace AI Papers

### 📊 Your Automated AI Research Companion

> **Never miss groundbreaking AI research again!** Get daily updates on the hottest papers from HuggingFace, automatically curated and archived. Perfect for researchers, ML engineers, and AI enthusiasts. 🔥

[![Update Daily](https://img.shields.io/badge/Update-Daily-brightgreen?style=for-the-badge&logo=github-actions)](https://github.com/AtharvaDomale/Daily-HuggingFace-AI-Papers/actions)
[![Papers Today](https://img.shields.io/badge/Papers%20Today-36-blue?style=for-the-badge&logo=arxiv)](data/latest.json)
[![Total Papers](https://img.shields.io/badge/Total%20Papers-11547+-orange?style=for-the-badge&logo=academia)](data/)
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
<td align="center"><b>📄 Today</b><br/><font size="5">36</font><br/>papers</td>
<td align="center"><b>📅 This Week</b><br/><font size="5">146</font><br/>papers</td>
<td align="center"><b>📆 This Month</b><br/><font size="5">1155</font><br/>papers</td>
<td align="center"><b>🗄️ Total Archive</b><br/><font size="5">11547+</font><br/>papers</td>
</tr>
</table>

**Last Updated:** December 24, 2026

---

## 🔥 Today's Trending Papers

> Latest AI research papers from HuggingFace Papers, updated daily

<details>
<summary><b>1. Learning What to Remember: Dedicated Memory Writers for Long-Term AI Agents</b> ⭐ 0</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.37536) • [📄 arXiv](https://arxiv.org/abs/2612.37536) • [📥 PDF](https://arxiv.org/pdf/2612.37536)

**💻 Code:** [⭐ Code](https://github.com/huggingface)

> 👋 Hi everyone! We're the MemoraX AI team. 🧠 What should an AI agent actually remember? Most long-term memory systems rely on general-purpose LLMs to write memories through prompting. We explore a different approach: training dedicated models to le...

</details>

<details>
<summary><b>2. Parallelizing Flows for One-Pass Action Generation</b> ⭐ 6</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.37079) • [📄 arXiv](https://arxiv.org/abs/2612.37079) • [📥 PDF](https://arxiv.org/pdf/2612.37079)

**💻 Code:** [⭐ Code](https://github.com/huggingface) • [⭐ Code](https://github.com/ky-ji/OneFlow)

> No abstract available.

</details>

<details>
<summary><b>3. Concentrated Gradients Amplify Forgetting: Dominant-direction Projection for Continual Multimodal Learning</b> ⭐ 3</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.32044) • [📄 arXiv](https://arxiv.org/abs/2612.32044) • [📥 PDF](https://arxiv.org/pdf/2612.32044)

**💻 Code:** [⭐ Code](https://github.com/huggingface) • [⭐ Code](https://github.com/AMAP-ML/DiGPro) • [⭐ Code](https://github.com/AMAP-ML/DiGPro#try-the-core-algorithm)

> We put the example from the video in AMAP-ML/DiGPro . It runs on a CPU, so you can try it without downloading a model or dataset. After setup , run python -m examples.gradient_projection . Watch what happens to [1, 1] . After two gradients pointin...

</details>

<details>
<summary><b>4. Agent-Venus: Advancing the Capability-Safety Frontier in Efficient Agentic Intelligence</b> ⭐ 27</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.39625) • [📄 arXiv](https://arxiv.org/abs/2612.39625) • [📥 PDF](https://arxiv.org/pdf/2612.39625)

**💻 Code:** [⭐ Code](https://github.com/huggingface) • [⭐ Code](https://github.com/inclusionAI/Agent-Venus)

> 🛡️ Why Agent-Venus? Stronger agents aren’t automatically safer, and safety alignment often comes with a “safety tax” of over-refusal and capability drops. We think compact agents should advance capability and intrinsic safety together—completing l...

</details>

<details>
<summary><b>5. WebsiteBench: Can AI Agents Rebuild Websites Through Browser Exploration?</b> ⭐ 1.19k</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.39766) • [📄 arXiv](https://arxiv.org/abs/2612.39766) • [📥 PDF](https://arxiv.org/pdf/2612.39766)

**💻 Code:** [⭐ Code](https://github.com/huggingface) • [⭐ Code](https://github.com/TIGER-AI-Lab/WebsiteBench)

> WebsiteBench evaluates whether AI agents can reverse-engineer and rebuild live, black-box full-stack websites through browser exploration alone. Benchmark: 70 expert-built websites across 9 categories, 46,916 hidden tests : Request (T1: 2,841), Br...

</details>

<details>
<summary><b>6. EmbodiGrade: Benchmarking Embodied Generalization from Lab Skills to Real-World Works</b> ⭐ 22</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.34004) • [📄 arXiv](https://arxiv.org/abs/2612.34004) • [📥 PDF](https://arxiv.org/pdf/2612.34004)

**💻 Code:** [⭐ Code](https://github.com/huggingface) • [⭐ Code](https://github.com/meituan-longcat/EmbodiGrade)

> EmbodiGrade benchmarks embodied generalization from isolated lab skills to real-world work. • 568 laboratory tasks and 50 real-world work tasks, spanning 45 actions and 416 objects. • 10 controlled generalization dimensions across three evaluation...

</details>

<details>
<summary><b>7. Touch-AoE: Joint Tactile and Geometric Modeling of Egocentric Hand Manipulation</b> ⭐ 6</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.37032) • [📄 arXiv](https://arxiv.org/abs/2612.37032) • [📥 PDF](https://arxiv.org/pdf/2612.37032)

**💻 Code:** [⭐ Code](https://github.com/ant-research/Touch-AoE) • [⭐ Code](https://github.com/huggingface)

> Can we predict touch from first-person video? 🤗 Touch-AoE introduces the Ego Hand Interface (EHI). Our model, FeelFormer, jointly predicts 3D hand pose, vectors to the nearest object surface (SIF), contact, and relative tactile response. We used i...

</details>

<details>
<summary><b>8. WorldRUA: Zero-Shot Robot-Use Agents with a Built-in World Model</b> ⭐ 1</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.38306) • [📄 arXiv](https://arxiv.org/abs/2612.38306) • [📥 PDF](https://arxiv.org/pdf/2612.38306)

**💻 Code:** [⭐ Code](https://github.com/huggingface) • [⭐ Code](https://github.com/WURO-AI/WorldRUA)

> One hand holds. The other looks. With WorldRUA, an off-the-shelf LLM can operate a robot zero-shot: the robot looks where it needs to and rehearses every move in its own world model before making it. RoboTwin 2.0 (50 tasks, 500 episodes): 90.6% su...

</details>

<details>
<summary><b>9. LiveGeneBench: Evaluating Autonomous AI Agents on Prospective Human Genetic Discovery and Mechanistic Translation</b> ⭐ 18</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.34691) • [📄 arXiv](https://arxiv.org/abs/2612.34691) • [📥 PDF](https://arxiv.org/pdf/2612.34691)

**💻 Code:** [⭐ Code](https://github.com/huggingface) • [⭐ Code](https://github.com/ShuqiLu/LiveGeneBench)

> Hi everyone! Sharing LiveGeneBench , a benchmark and 40 GB pre-2022 multiomics research environment testing whether AI agents can rediscover 2022–2026 human disease genes and functional variants and verify their biological mechanisms with code. Ac...

</details>

<details>
<summary><b>10. Confucius4-T3PO: simulTaneous Translation via pareTo Policy Optimization</b> ⭐ 135</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.36232) • [📄 arXiv](https://arxiv.org/abs/2612.36232) • [📥 PDF](https://arxiv.org/pdf/2612.36232)

**💻 Code:** [⭐ Code](https://github.com/huggingface) • [⭐ Code](https://github.com/netease-youdao/Confucius4-T3PO)

> 1/4｜Announcement 📄 The Confucius4-T3PO technical report is out! We have already open-sourced the model. Now see how we built it: a text-to-text LLM for simultaneous translation between Chinese and English, trained to advance the quality–latency Pa...

</details>

<details>
<summary><b>11. See2Work: Benchmarking Working Agents in Realistic Visual Workspaces</b> ⭐ 2</summary>

<br/>

**👥 Authors:** Qisheng Su, Yiran Zhu, Zhiming Zhang, Lxinyyy, CostaliyA

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.39200) • [📄 arXiv](https://arxiv.org/abs/2612.39200) • [📥 PDF](https://arxiv.org/pdf/2612.39200)

**💻 Code:** [⭐ Code](https://github.com/huggingface) • [⭐ Code](https://github.com/CostaliyA/See2Work)

> We introduce See2Work , a benchmark of 120 realistic visual working tasks across 9 occupational domains and 24 scenarios. It evaluates agents' ability to transform image and video observations into professional judgments and usable deliverables. A...

</details>

<details>
<summary><b>12. ZPressor++: Adaptive Bottleneck-Aware Compression for Scalable Feed-Forward NVS</b> ⭐ 186</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.38455) • [📄 arXiv](https://arxiv.org/abs/2612.38455) • [📥 PDF](https://arxiv.org/pdf/2612.38455)

**💻 Code:** [⭐ Code](https://github.com/huggingface) • [⭐ Code](https://github.com/ziplab/ZPressor)

> ZPressor++, a pose-free and query-agnostic view compression framework applicable to both explicit 3DGS and latent NVS.

</details>

<details>
<summary><b>13. JevBot: Embodied Decision Models as Efficient Robot-Use Agents</b> ⭐ 1</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.38446) • [📄 arXiv](https://arxiv.org/abs/2612.38446) • [📥 PDF](https://arxiv.org/pdf/2612.38446)

**💻 Code:** [⭐ Code](https://github.com/huggingface) • [⭐ Code](https://github.com/AIGeeksGroup/JevBot)

> How many tokens does a robot need to generate to decide its next move? With JevBot, the answer is zero. 🤖 Introducing JevBot, an embodied decision model that rethinks how vision-language models operate robots. By answering eight multiple-choice qu...

</details>

<details>
<summary><b>14. Imagining: Text-Only Training for Streaming Omni-Modal Interaction</b> ⭐ 2</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.38500) • [📄 arXiv](https://arxiv.org/abs/2612.38500) • [📥 PDF](https://arxiv.org/pdf/2612.38500)

**💻 Code:** [⭐ Code](https://github.com/huggingface) • [⭐ Code](https://github.com/HarlandZZC/Imagining)

> Our new method for training a streaming omni-modal interaction model using pure text!

</details>

<details>
<summary><b>15. SunyaWM: Dissolving Platonic Forms into Co-Arising State-Action Flow</b> ⭐ 1</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.38982) • [📄 arXiv](https://arxiv.org/abs/2612.38982) • [📥 PDF](https://arxiv.org/pdf/2612.38982)

**💻 Code:** [⭐ Code](https://github.com/huggingface) • [⭐ Code](https://github.com/Thrillcrazyer/SunyaWM) • [⭐ Code](https://github.com/Thrillcrazyer/BuddhaWM)

> Honestly this project started from a weird observation. Higher effective rank and better linear probes don't mean better control in visual world models, and sometimes it's literally the opposite! So we ditched the usual state first setup and built...

</details>

<details>
<summary><b>16. Memory as Program: Should Agents Run Their Experience Instead of Rereading It?</b> ⭐ 0</summary>

<br/>

**👥 Authors:** Haiyan Yin, Jie-Jing Shao, Yuyang Li, haorentang

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.38570) • [📄 arXiv](https://arxiv.org/abs/2612.38570) • [📥 PDF](https://arxiv.org/pdf/2612.38570)

**💻 Code:** [⭐ Code](https://github.com/MemoryAsProgram/MemAP-code) • [⭐ Code](https://github.com/huggingface)

> Most LLM agents reread their memories as context. MemAP runs them instead: accumulated experience configures executable programs that decide which actions are admissible and how much each one is worth. On WebArena, MemAP reaches 61.9% success with...

</details>

<details>
<summary><b>17. Video Editing is a Coding Problem: Editing Videos via 3D Scene Programs</b> ⭐ 0</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.39604) • [📄 arXiv](https://arxiv.org/abs/2612.39604) • [📥 PDF](https://arxiv.org/pdf/2612.39604)

**💻 Code:** [⭐ Code](https://github.com/huggingface)

> Most video editors modify pixels or latents directly, which makes viewpoint changes, rigid-body physics, and coupled multi-instruction edits difficult to control or debug. Instead, we lift a source video into an executable 3D Blender scene program...

</details>

<details>
<summary><b>18. Environment-Free Learning from Agent Trajectories with Bottleneck Upsampling</b> ⭐ 0</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.38896) • [📄 arXiv](https://arxiv.org/abs/2612.38896) • [📥 PDF](https://arxiv.org/pdf/2612.38896)

**💻 Code:** [⭐ Code](https://github.com/huggingface) • [⭐ Code](https://github.com/tim-siu/cdup)

> 🤔 Deployed LLM agents collect a lot of trajectories. How can we turn them into a data flywheel that improves the model? Even better, can we do this without recreating the environment or relying on expensive RL? 💡 Introducing CDUP. We study context...

</details>

<details>
<summary><b>19. Memor: Scaling Flexible Memory Decoding for Spatial Intelligence</b> ⭐ 75</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.38632) • [📄 arXiv](https://arxiv.org/abs/2612.38632) • [📥 PDF](https://arxiv.org/pdf/2612.38632)

**💻 Code:** [⭐ Code](https://github.com/huggingface) • [⭐ Code](https://github.com/facebookresearch/memor)

> Memor is a visual encoder that turns images into a shared set of Memory Tokens, whether it sees all views at once or receives them as a stream. Lightweight decoders use cross-attention to read from the same tokens: they reconstruct scenes in 3D, t...

</details>

<details>
<summary><b>20. Understanding Active Perception in MLLM-Based Robot Policies</b> ⭐ 0</summary>

<br/>

**👥 Authors:** Cho-Jui Hsieh, Tong Xie, Sohyun An

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.20083) • [📄 arXiv](https://arxiv.org/abs/2612.20083) • [📥 PDF](https://arxiv.org/pdf/2612.20083)

**💻 Code:** [⭐ Code](https://github.com/huggingface)

> For general-purpose robotic agents, perception should be an active process rather than a passive input. In this work, we investigate how MLLMs can actively acquire visual information during robotic manipulation. By leveraging 3D scene reconstructi...

</details>

<details>
<summary><b>21. SegScale: Exploring Scaling Laws for Generalizable Medical Image Segmentation</b> ⭐ 0</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.39464) • [📄 arXiv](https://arxiv.org/abs/2612.39464) • [📥 PDF](https://arxiv.org/pdf/2612.39464)

**💻 Code:** [⭐ Code](https://github.com/huggingface) • [⭐ Code](https://github.com/script-Yang/SegScale)

> TL;DR: Method. SegScale adapts Qwen3.5-9B to segment medical images by generating boundary coordinates directly as text through next-token prediction, without a dedicated mask decoder. Dataset. Our study spans 270 datasets across 12 imaging modali...

</details>

<details>
<summary><b>22. Roll-JEPA: Compressing the World Without Losing Control</b> ⭐ 604</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.37438) • [📄 arXiv](https://arxiv.org/abs/2612.37438) • [📥 PDF](https://arxiv.org/pdf/2612.37438)

**💻 Code:** [⭐ Code](https://github.com/huggingface) • [⭐ Code](https://github.com/teee000/Roll-JEPA)

> No abstract available.

</details>

<details>
<summary><b>23. Gated and Higher-Rank Delta Learning</b> ⭐ 8</summary>

<br/>

**👥 Authors:** Hossein Valavi, Jianyi Zhang, Shuzhen Li, Steve Ta, yifAI

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.38228) • [📄 arXiv](https://arxiv.org/abs/2612.38228) • [📥 PDF](https://arxiv.org/pdf/2612.38228)

**💻 Code:** [⭐ Code](https://github.com/huggingface) • [⭐ Code](https://github.com/nanogptpro/nanogptpro)

> Gated and Higher-Rank Delta Learning

</details>

<details>
<summary><b>24. Sandswap: Compute-Disk Decoupled tinyVM Pooling for Millisecond AI Agent Sandboxes</b> ⭐ 26</summary>

<br/>

**👥 Authors:** Gangyi Luo, chaoyihuang

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.29884) • [📄 arXiv](https://arxiv.org/abs/2612.29884) • [📥 PDF](https://arxiv.org/pdf/2612.29884)

**💻 Code:** [⭐ Code](https://github.com/ChaoyiHuang/sandswap) • [⭐ Code](https://github.com/huggingface)

> Hi! Author of Sandswap here. Instead of paying a 500+ ms suspend/pause/snapshot/resume microVM tax on every agent tool call, Sandswap decouples compute from disk via stateless tinyVM((minimal guest kernel + PID 1 warden) pooling + dynamic rootfs(S...

</details>

<details>
<summary><b>25. ALBUM: Asset Localization By Unified Matching</b> ⭐ 6</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.39740) • [📄 arXiv](https://arxiv.org/abs/2612.39740) • [📥 PDF](https://arxiv.org/pdf/2612.39740)

**💻 Code:** [⭐ Code](https://github.com/huggingface) • [⭐ Code](https://github.com/Inception3D/ALBUM)

> We introduce ALBUM, a feed-forward model for instancelevel geometric reconstruction from multi-view RGB images, point prompts, and an asset library. Each reconstructed object is represented by a library asset placed in a shared scene coordinate fr...

</details>

<details>
<summary><b>26. DMap: Efficient Dense Matching and Bundle Adjustment for Accurate 3D Reconstruction</b> ⭐ 71</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.35478) • [📄 arXiv](https://arxiv.org/abs/2612.35478) • [📥 PDF](https://arxiv.org/pdf/2612.35478)

**💻 Code:** [⭐ Code](https://github.com/huggingface) • [⭐ Code](https://github.com/cvg/dmap)

> Meet DMap (ICLR 2027): efficient dense matching and GPU bundle adjustment for any feedforward or looped 3D model, scaling to thousands of images. You wouldn't ask an LLM to do matrix inversion in its thinking tokens. Why burn a large patch-token t...

</details>

<details>
<summary><b>27. Aligning Agent Policies with Preferences: Human-Centered Interpretable Reinforcement Learning</b> ⭐ 0</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.32469) • [📄 arXiv](https://arxiv.org/abs/2612.32469) • [📥 PDF](https://arxiv.org/pdf/2612.32469)

**💻 Code:** [⭐ Code](https://github.com/huggingface)

> An unaddressed challenge in interpretable reinforcement learning (RL) is to enable AI agents to integrate preference feedback into the policy generation process. Existing methods collect feedback only after training is complete, neglecting opportu...

</details>

<details>
<summary><b>28. Meta-Learning Adaptations for Pretrained Language Models</b> ⭐ 0</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.23287) • [📄 arXiv](https://arxiv.org/abs/2612.23287) • [📥 PDF](https://arxiv.org/pdf/2612.23287)

**💻 Code:** [⭐ Code](https://github.com/huggingface)

> Can a frozen model learn from experience without fine tuning? Our Experience Updater, a small 7.9M network, rewrites one layer from a handful of examples, and removing the update gives back the original model. With 32 examples it beats prompting o...

</details>

<details>
<summary><b>29. What Attention Attends to in Hyperbolic PDE Operator Learning with PITT</b> ⭐ 0</summary>

<br/>

**👥 Authors:** Shuyang Xiang

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.39322) • [📄 arXiv](https://arxiv.org/abs/2612.39322) • [📥 PDF](https://arxiv.org/pdf/2612.39322)

**💻 Code:** [⭐ Code](https://github.com/huggingface)

> Transformers such as the Physics-Informed Token Transformer (PITT) are increasingly applied to time-dependent PDEs, yet what their attention actually does, or whether it is even used, is rarely tested. Attention maps offer only correlational evide...

</details>

<details>
<summary><b>30. The Geometry of Action-Induced Change in World Models</b> ⭐ 1</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.39633) • [📄 arXiv](https://arxiv.org/abs/2612.39633) • [📥 PDF](https://arxiv.org/pdf/2612.39633)

**💻 Code:** [⭐ Code](https://github.com/huggingface) • [⭐ Code](https://github.com/yupuyao/l2wm)

> Does a high-dimensional world require high-dimensional dynamics? We introduce L²WM , a world model that exploits locally low-rank, state-dependent dynamics, achieving 93.3% planning success and 9.66× faster planning than LeWM across four visual co...

</details>

<details>
<summary><b>31. B2B-Parts-Rec: A Novel Dataset to Study Business-to-Business Recommendation Problems</b> ⭐ 0</summary>

<br/>

**👥 Authors:** Dietmar Jannach, Francesco Zanichelli, frastefra

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.36801) • [📄 arXiv](https://arxiv.org/abs/2612.36801) • [📥 PDF](https://arxiv.org/pdf/2612.36801)

**💻 Code:** [⭐ Code](https://github.com/huggingface) • [⭐ Code](https://github.com/Infraste03/B2B-Parts-Rec)

> 🚀 We are excited to introduce B2B-Parts-Rec , the first publicly available large-scale dataset of real-world Business-to-Business (B2B) industrial procurement transactions! While recommender systems research has traditionally focused on B2C scenar...

</details>

<details>
<summary><b>32. Who Is on the Pitch Matters: Skill-Aware Intention Forecasting from Broadcast Tracking in Soccer</b> ⭐ 1</summary>

<br/>

**👥 Authors:** Nikita Vasyukhin, Kirill Klem, Andrei Shelopugin

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.37769) • [📄 arXiv](https://arxiv.org/abs/2612.37769) • [📥 PDF](https://arxiv.org/pdf/2612.37769)

**💻 Code:** [⭐ Code](https://github.com/huggingface) • [⭐ Code](https://github.com/andreyshelopugin/WhoIsOnThePitch)

> Players as individual agents: pre-tournament descriptors improve action and receiver forecasts in soccer, on World Cup 2022 tracking.

</details>

<details>
<summary><b>33. The Economic and Financial Foundational Ontology: From Economic Claims to Warranted Conclusions</b> ⭐ 0</summary>

<br/>

**👥 Authors:** Hicham El Kaissi

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.39004) • [📄 arXiv](https://arxiv.org/abs/2612.39004) • [📥 PDF](https://arxiv.org/pdf/2612.39004)

**💻 Code:** [⭐ Code](https://github.com/hichamelkaissi/effo) • [⭐ Code](https://github.com/huggingface)

> Economics and financial ontology that uses epistemic guardials to reason and build KGs.

</details>

<details>
<summary><b>34. The Geometry of Identity: Geometry-Anchored Instance Segmentation for Every Gaussian</b> ⭐ 5</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.33904) • [📄 arXiv](https://arxiv.org/abs/2612.33904) • [📥 PDF](https://arxiv.org/pdf/2612.33904)

**💻 Code:** [⭐ Code](https://github.com/huggingface) • [⭐ Code](https://github.com/SaintExup3ry/GAIN-GS)

> TL;DR: Does accurate 2D mask rendering guarantee complete 3D instance segmentation? We introduce GAIN-GS, a geometry-anchored framework that reformulates 3D instance segmentation for Gaussian Splatting as a direct, in-scene Gaussian classification...

</details>

<details>
<summary><b>35. Session Master Kit: Running a Long-Lived Autonomous Loop</b> ⭐ 13</summary>

<br/>

**👥 Authors:** Leszek Sliwko

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.39690) • [📄 arXiv](https://arxiv.org/abs/2612.39690) • [📥 PDF](https://arxiv.org/pdf/2612.39690)

**💻 Code:** [⭐ Code](https://github.com/huggingface) • [⭐ Code](https://github.com/lsliwko/session-master-kit)

> Coding agents based on large language models (LLMs) can work for hours, but a session ends or is summarized when its context window is full, and every later request processes the text in the window again. This paper presents Session Master Kit, an...

</details>

<details>
<summary><b>36. Motion-Equivariant Pseudo-Video Augmentation: Video-Style Generalization from a Single Static Polyp Dataset</b> ⭐ 1</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.39286) • [📄 arXiv](https://arxiv.org/abs/2612.39286) • [📥 PDF](https://arxiv.org/pdf/2612.39286)

**💻 Code:** [⭐ Code](https://github.com/huggingface) • [⭐ Code](https://github.com/ReaganWu/MEPVA)

> Hi, author here. Polyp segmentation models are trained on still images, but in the clinic they have to run on video, where the camera moves and frames blur. MEPVA turns one annotated image into a short pseudo-video whose motion is known exactly, a...

</details>

---

## 📅 Historical Archives

### 📊 Quick Access

| Type | Link | Papers |
|------|------|--------|
| 🕐 Latest | [`latest.json`](data/latest.json) | 36 |
| 📅 Today | [`2026-12-24.json`](data/daily/2026-12-24.json) | 36 |
| 📆 This Week | [`2026-W51.json`](data/weekly/2026-W51.json) | 146 |
| 🗓️ This Month | [`2026-12.json`](data/monthly/2026-12.json) | 1155 |

### 📜 Recent Days

| Date | Papers | Link |
|------|--------|------|
| 📌 2026-12-24 | 36 | [View JSON](data/daily/2026-12-24.json) |
| 📄 2026-12-23 | 43 | [View JSON](data/daily/2026-12-23.json) |
| 📄 2026-12-22 | 40 | [View JSON](data/daily/2026-12-22.json) |
| 📄 2026-12-21 | 27 | [View JSON](data/daily/2026-12-21.json) |
| 📄 2026-12-20 | 58 | [View JSON](data/daily/2026-12-20.json) |
| 📄 2026-12-19 | 58 | [View JSON](data/daily/2026-12-19.json) |
| 📄 2026-12-18 | 45 | [View JSON](data/daily/2026-12-18.json) |

### 📚 Weekly Archives

| Week | Papers | Link |
|------|--------|------|
| 📅 2026-W51 | 146 | [View JSON](data/weekly/2026-W51.json) |
| 📅 2026-W50 | 317 | [View JSON](data/weekly/2026-W50.json) |
| 📅 2026-W49 | 383 | [View JSON](data/weekly/2026-W49.json) |
| 📅 2026-W48 | 370 | [View JSON](data/weekly/2026-W48.json) |

### 🗂️ Monthly Archives

| Month | Papers | Link |
|------|--------|------|
| 🗓️ 2026-12 | 1155 | [View JSON](data/monthly/2026-12.json) |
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
