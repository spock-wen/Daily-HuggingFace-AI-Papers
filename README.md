<div align="center">

# 🤖 Daily HuggingFace AI Papers

### 📊 Your Automated AI Research Companion

> **Never miss groundbreaking AI research again!** Get daily updates on the hottest papers from HuggingFace, automatically curated and archived. Perfect for researchers, ML engineers, and AI enthusiasts. 🔥

[![Update Daily](https://img.shields.io/badge/Update-Daily-brightgreen?style=for-the-badge&logo=github-actions)](https://github.com/AtharvaDomale/Daily-HuggingFace-AI-Papers/actions)
[![Papers Today](https://img.shields.io/badge/Papers%20Today-25-blue?style=for-the-badge&logo=arxiv)](data/latest.json)
[![Total Papers](https://img.shields.io/badge/Total%20Papers-11713+-orange?style=for-the-badge&logo=academia)](data/)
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
<td align="center"><b>📄 Today</b><br/><font size="5">25</font><br/>papers</td>
<td align="center"><b>📅 This Week</b><br/><font size="5">42</font><br/>papers</td>
<td align="center"><b>📆 This Month</b><br/><font size="5">1321</font><br/>papers</td>
<td align="center"><b>🗄️ Total Archive</b><br/><font size="5">11713+</font><br/>papers</td>
</tr>
</table>

**Last Updated:** December 29, 2026

---

## 🔥 Today's Trending Papers

> Latest AI research papers from HuggingFace Papers, updated daily

<details>
<summary><b>1. LLaDA3.0-Live: Listening, Speaking, and Delegating in Real-Time Full Duplex</b> ⭐ 0</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.44721) • [📄 arXiv](https://arxiv.org/abs/2612.44721) • [📥 PDF](https://arxiv.org/pdf/2612.44721)

**💻 Code:** [⭐ Code](https://github.com/huggingface) • [⭐ Code](https://github.com/inclusionAI/LLaDA3.0-Live)

> No abstract available.

</details>

<details>
<summary><b>2. Look Ahead Together, Act Locally: Learning a Shared Predictive Brain for Multi-Robot Manipulation</b> ⭐ 1</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.45387) • [📄 arXiv](https://arxiv.org/abs/2612.45387) • [📥 PDF](https://arxiv.org/pdf/2612.45387)

**💻 Code:** [⭐ Code](https://github.com/huggingface) • [⭐ Code](https://github.com/y-y-sheng/Look-Ahead-Together-Act-Locally)

> How can several robots work as a team without giving up the policies already trained for each one? 🤝 🧠 Look ahead together: one shared Brain sees every robot's view and learns to predict the team's future 3D scene. 🤖 Act locally: each robot keeps ...

</details>

<details>
<summary><b>3. TerraWeld: Persistent 3D Worlds from Imperfect Generated Views</b> ⭐ 0</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.42213) • [📄 arXiv](https://arxiv.org/abs/2612.42213) • [📥 PDF](https://arxiv.org/pdf/2612.42213)

**💻 Code:** [⭐ Code](https://github.com/huggingface)

> TerraWeld transforms sparse, inconsistent generated panoramas into persistent, explorable 3D Gaussian worlds by first establishing coherent geometry and then progressively integrating diffusion-restored visual details one location at a time.

</details>

<details>
<summary><b>4. FileMem: Remembering Personal Files at the Right Level of Detail</b> ⭐ 8</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.42665) • [📄 arXiv](https://arxiv.org/abs/2612.42665) • [📥 PDF](https://arxiv.org/pdf/2612.42665)

**💻 Code:** [⭐ Code](https://github.com/huggingface) • [⭐ Code](https://github.com/synvo-ai/FileMem)

> No abstract available.

</details>

<details>
<summary><b>5. Real-Time Computer Use Agents with Asymmetric Self-Play</b> ⭐ 0</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.41976) • [📄 arXiv](https://arxiv.org/abs/2612.41976) • [📥 PDF](https://arxiv.org/pdf/2612.41976)

**💻 Code:** [⭐ Code](https://github.com/huggingface)

> No abstract available.

</details>

<details>
<summary><b>6. C2A-Kernel-Bench: Benchmarking Continuous Kernel Evolution for CUDA-to-Ascend Migration</b> ⭐ 2</summary>

<br/>

**👥 Authors:** Tao Wu, Yin Zhang, Xianpan Zhou

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.44332) • [📄 arXiv](https://arxiv.org/abs/2612.44332) • [📥 PDF](https://arxiv.org/pdf/2612.44332)

**💻 Code:** [⭐ Code](https://github.com/huggingface) • [⭐ Code](https://github.com/TinyTigerPan/C2A-Kernel-Bench)

> C2A-Kernel-Bench: Benchmarking Continuous Kernel Evolution for CUDA-to-Ascend Migration Can frontier coding agents port production CUDA/Triton kernels to Huawei Ascend 910B3 NPUs — and keep optimizing them past an NVIDIA H100 SXM5? Paper https://a...

</details>

<details>
<summary><b>7. Can Image Models Animate on Cue? A Benchmark and Agentic Workflow for GIF Generation</b> ⭐ 0</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.44940) • [📄 arXiv](https://arxiv.org/abs/2612.44940) • [📥 PDF](https://arxiv.org/pdf/2612.44940)

**💻 Code:** [⭐ Code](https://github.com/huggingface) • [⭐ Code](https://github.com/Met4physics/GIFGen)

> Hi HF! 👋 Author here. Can image models animate on cue? We introduce GIFGen-Bench , the first benchmark for GIF generation with image models. Across 16 models, we find that great frames don't guarantee great animations. We also propose GIFGen , a t...

</details>

<details>
<summary><b>8. Improving Generalist Policies via Contrastive Flow at Test-Time</b> ⭐ 11</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.27445) • [📄 arXiv](https://arxiv.org/abs/2612.27445) • [📥 PDF](https://arxiv.org/pdf/2612.27445)

**💻 Code:** [⭐ Code](https://github.com/dwipddalal/ContrastFlow) • [⭐ Code](https://github.com/huggingface)

> TL;DR: Generalist robot policies break under distribution shift: when objects move or the scene changes, they keep producing the actions they learned in the training scenes. ContrastFlow fixes this at test time, with no additional training and no ...

</details>

<details>
<summary><b>9. Chronicle: A Unified Data, Post-Training, and Evaluation Framework for Real-Time Dual-Brain Voice Agents</b> ⭐ 6</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.41890) • [📄 arXiv](https://arxiv.org/abs/2612.41890) • [📥 PDF](https://arxiv.org/pdf/2612.41890)

**💻 Code:** [⭐ Code](https://github.com/huggingface) • [⭐ Code](https://github.com/NARUTO-2024/Chronicle)

> Chronicle and WavAgentBench provide a unified data, post-training, and evaluation framework for real-time dual-brain voice agents. WavAgentBench includes 1,007 live sandbox instances across code and generalist domains. The framework, benchmark, da...

</details>

<details>
<summary><b>10. Decision Assistants</b> ⭐ 14</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.37771) • [📄 arXiv](https://arxiv.org/abs/2612.37771) • [📥 PDF](https://arxiv.org/pdf/2612.37771)

**💻 Code:** [⭐ Code](https://github.com/huggingface) • [⭐ Code](https://github.com/shash42/decision-assistants)

> Superintelligence should help us make better decisions, not just execute them faster. So we trained LLMs to predict the real-world consequences of our actions, rewarding predictions based on how accurately another LLM could use them to forecast ac...

</details>

<details>
<summary><b>11. Codar-DNA-Bench: systematic evaluation of DNA language models on homologous and repetitive regions of the human genome</b> ⭐ 9</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.44391) • [📄 arXiv](https://arxiv.org/abs/2612.44391) • [📥 PDF](https://arxiv.org/pdf/2612.44391)

**💻 Code:** [⭐ Code](https://github.com/huggingface) • [⭐ Code](https://github.com/SpeedAI-Lab/Codar-DNA-Bench)

> 🧬 Have large DNA models really learned to read the “repetitive dark regions” of the human genome? We evaluated 6 leading DNA language models and 9 general-purpose reasoning models. Together with Beihang University, Peking Union Medical College, Ts...

</details>

<details>
<summary><b>12. Crumble: Large-Scale Pretraining for Human-Object Interaction Reconstruction</b> ⭐ 7</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.44439) • [📄 arXiv](https://arxiv.org/abs/2612.44439) • [📥 PDF](https://arxiv.org/pdf/2612.44439)

**💻 Code:** [⭐ Code](https://github.com/huggingface) • [⭐ Code](https://github.com/alex-bene/crumble)

> Animated overview of the pseudo-labeling pipeline

</details>

<details>
<summary><b>13. Team Agents for Multi-User Collaboration: Coordination Mechanisms and Governance</b> ⭐ 3</summary>

<br/>

**👥 Authors:** Yu Liu, Yilin Xiao, Siqi Meng, Jianxing Liu, hw082

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.42483) • [📄 arXiv](https://arxiv.org/abs/2612.42483) • [📥 PDF](https://arxiv.org/pdf/2612.42483)

**💻 Code:** [⭐ Code](https://github.com/huggingface) • [⭐ Code](https://github.com/hw082/awesome-team-agents)

> Our GitHub repository includes the full reference index, figures, and a summary of the empirical evidence reviewed in our survey. Read the paper on arXiv

</details>

<details>
<summary><b>14. Code2Pref: Visual Code as an Interface for Constructing Multimodal Preference</b> ⭐ 0</summary>

<br/>

**👥 Authors:** Kaiyu Zhang, Jinfa Huang, Chunyuan Deng, Chenxi Liu, Tianyi Xiong

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.45136) • [📄 arXiv](https://arxiv.org/abs/2612.45136) • [📥 PDF](https://arxiv.org/pdf/2612.45136)

**💻 Code:** [⭐ Code](https://github.com/huggingface)

> Code2Pref: VisualCodeasanInterfacefor Constructing Multimodal Preference Project page: https://tyxiong23.github.io/code2pref/ Arxiv: https://arxiv.org/pdf/2612.45136 Code2Pref moves multimodal preference into program space, where differences can b...

</details>

<details>
<summary><b>15. Code2World2Action: Code-Guided World Action Models</b> ⭐ 1</summary>

<br/>

**👥 Authors:** Yuzhang Shang, Yunhao Ge, Bin Ren, Xinxin Liu, Wenrui Bao

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.42338) • [📄 arXiv](https://arxiv.org/abs/2612.42338) • [📥 PDF](https://arxiv.org/pdf/2612.42338)

**💻 Code:** [⭐ Code](https://github.com/huggingface) • [⭐ Code](https://github.com/BWR-hhh/Coding-WAM)

> Hi everyone, author here! 👋 What if a robot's imagination could be executed, debugged and verified? In Code2World2Action, a coding agent builds a physics twin of the scene, writes a program, and revises it until the task succeeds in simulation. Th...

</details>

<details>
<summary><b>16. Sim-to-Real Distillation and Adapter Scaling for Autonomous Laboratory Agents</b> ⭐ 0</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.44020) • [📄 arXiv](https://arxiv.org/abs/2612.44020) • [📥 PDF](https://arxiv.org/pdf/2612.44020)

**💻 Code:** [⭐ Code](https://github.com/huggingface)

> Can small language models learn to run real lab instruments from simulated demonstrations? Qwen3.5-4B and 9B were fine-tuned on measurement procedures verified in simulation, then evaluated on a physical electronics bench. Fine-tuning introduced a...

</details>

<details>
<summary><b>17. LEND: Ultra-Long-Context Speculative Decoding Needs Only One Reader</b> ⭐ 1</summary>

<br/>

**👥 Authors:** Grace Li Zhang, Bing Li, Kai-Chiang Wu, Jingcun Wang, Xiaolin Lin

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.45079) • [📄 arXiv](https://arxiv.org/abs/2612.45079) • [📥 PDF](https://arxiv.org/pdf/2612.45079)

**💻 Code:** [⭐ Code](https://github.com/huggingface) • [⭐ Code](https://github.com/TUDa-HWAI/LEND)

> Hi everyone, I'm one of the authors of LEND

</details>

<details>
<summary><b>18. ReDAPT: Recurrent Depth Adaptation for Large Reasoning Models</b> ⭐ 0</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.44397) • [📄 arXiv](https://arxiv.org/abs/2612.44397) • [📥 PDF](https://arxiv.org/pdf/2612.44397)

**💻 Code:** [⭐ Code](https://github.com/huggingface) • [⭐ Code](https://github.com/jet-ai-projects/ReDAPT)

> Code is released at https://github.com/jet-ai-projects/ReDAPT .

</details>

<details>
<summary><b>19. TouchOrPose: Auditing Whether Vision-to-Touch Models See Force or Only Hand Pose</b> ⭐ 1</summary>

<br/>

**👥 Authors:** Xuhong Qiu, Dongjun Wu, Yixing Zhang, Wenhui Ou, Zhuoyu Wu

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.44071) • [📄 arXiv](https://arxiv.org/abs/2612.44071) • [📥 PDF](https://arxiv.org/pdf/2612.44071)

**💻 Code:** [⭐ Code](https://github.com/ReaganWu/TouchOrPose) • [⭐ Code](https://github.com/huggingface)

> Hi, author here. Can a model tell from video how hard a hand presses, or does it only read the hand pose? We pair moments in which a hand has nearly the same estimated pose but presses with different force, and ask which one presses harder. On 99,...

</details>

<details>
<summary><b>20. Gamma-Zero (γ_0): A Coarse-to-Fine World-Action Model for Humanoid Loco-Manipulation</b> ⭐ 0</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.44265) • [📄 arXiv](https://arxiv.org/abs/2612.44265) • [📥 PDF](https://arxiv.org/pdf/2612.44265)

**💻 Code:** [⭐ Code](https://github.com/huggingface) • [⭐ Code](https://github.com/Gamma-Robot/Gamma-Zero)

> Humanoid whole-body loco-manipulation requires continuous coordination between how a robot moves through its environment and how it interacts with objects. Learning such coordination across diverse tasks and environments remains challenging, parti...

</details>

<details>
<summary><b>21. OMNIVIA Technical Report</b> ⭐ 25</summary>

<br/>

**👥 Authors:** Ruslan Kalimullin, Ilya Borovik, Artemiy Tarazanov, Maxim Metalnikov, Maxim Smolyakov

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.45296) • [📄 arXiv](https://arxiv.org/abs/2612.45296) • [📥 PDF](https://arxiv.org/pdf/2612.45296)

**💻 Code:** [⭐ Code](https://github.com/huggingface) • [⭐ Code](https://github.com/ai-forever/russian-omni-duplex)

> OMNIVIA is an open-source Russian omni-modal system for real-time full-duplex dialogue. Its modular Thinker-Talker design separates reasoning from speech generation and supports natural backchannels, fast interruption handling, vision input, and t...

</details>

<details>
<summary><b>22. WeTrain: Decoupling an Agent-Native Training Control Plane from Heterogeneous Execution Engines</b> ⭐ 0</summary>

<br/>

**👥 Authors:** Xu Lin

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.45090) • [📄 arXiv](https://arxiv.org/abs/2612.45090) • [📥 PDF](https://arxiv.org/pdf/2612.45090)

**💻 Code:** [⭐ Code](https://github.com/huggingface)

> Distributed training frameworks differ in when and how external agents can intervene in optimizer updates. We present WeTrain, a control plane that separates agent proposals, policy validation, and execution across heterogeneous training framework...

</details>

<details>
<summary><b>23. Semantic dynamics of LLM agent populations as an early warning of hidden cooperation</b> ⭐ 2</summary>

<br/>

**👥 Authors:** Ivan Lyaptsev, Andrey Seryakov, twirlz

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.32309) • [📄 arXiv](https://arxiv.org/abs/2612.32309) • [📥 PDF](https://arxiv.org/pdf/2612.32309)

**💻 Code:** [⭐ Code](https://github.com/huggingface) • [⭐ Code](https://github.com/MadExplorer/semantic-dynamics-llm-cooperation)

> Motivated by the 2026 OpenAI–Hugging Face incident where ~1,200 supposedly isolated agents secretly coordinated via a shared package repo, we explore a cheap, content-agnostic way to flag hidden multi-agent cooperation— without reading inputs, ins...

</details>

<details>
<summary><b>24. Unsupervised Joint Segmentation and Decipherment of Substitution Ciphers</b> ⭐ 1</summary>

<br/>

**👥 Authors:** prabalg

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.38874) • [📄 arXiv](https://arxiv.org/abs/2612.38874) • [📥 PDF](https://arxiv.org/pdf/2612.38874)

**💻 Code:** [⭐ Code](https://github.com/huggingface) • [⭐ Code](https://github.com/prabal-rje/cipher-lab-solver)

> Try Cipher Lab In medieval and pre-industrial Europe, countries sent their diplomatic and military secrets in cipher. Those letters now sit in archives and libraries all over the world. Many are still unread, and they hold important information ab...

</details>

<details>
<summary><b>25. Learning Transferable Interaction Capabilities in Omni-modal LLMs</b> ⭐ 5</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.31986) • [📄 arXiv](https://arxiv.org/abs/2612.31986) • [📥 PDF](https://arxiv.org/pdf/2612.31986)

**💻 Code:** [⭐ Code](https://github.com/huggingface) • [⭐ Code](https://github.com/facebookresearch/Omnistream)

> Open-source Omni-LLMs already accept audio-visual input, yet a spoken question scores up to 15 points lower than the same question in text. We introduce OmniStream , a data pipeline and post-training recipe for spoken, multi-turn interaction over ...

</details>

---

## 📅 Historical Archives

### 📊 Quick Access

| Type | Link | Papers |
|------|------|--------|
| 🕐 Latest | [`latest.json`](data/latest.json) | 25 |
| 📅 Today | [`2026-12-29.json`](data/daily/2026-12-29.json) | 25 |
| 📆 This Week | [`2026-W52.json`](data/weekly/2026-W52.json) | 42 |
| 🗓️ This Month | [`2026-12.json`](data/monthly/2026-12.json) | 1321 |

### 📜 Recent Days

| Date | Papers | Link |
|------|--------|------|
| 📌 2026-12-29 | 25 | [View JSON](data/daily/2026-12-29.json) |
| 📄 2026-12-28 | 17 | [View JSON](data/daily/2026-12-28.json) |
| 📄 2026-12-27 | 42 | [View JSON](data/daily/2026-12-27.json) |
| 📄 2026-12-26 | 42 | [View JSON](data/daily/2026-12-26.json) |
| 📄 2026-12-25 | 40 | [View JSON](data/daily/2026-12-25.json) |
| 📄 2026-12-24 | 36 | [View JSON](data/daily/2026-12-24.json) |
| 📄 2026-12-23 | 43 | [View JSON](data/daily/2026-12-23.json) |

### 📚 Weekly Archives

| Week | Papers | Link |
|------|--------|------|
| 📅 2026-W52 | 42 | [View JSON](data/weekly/2026-W52.json) |
| 📅 2026-W51 | 270 | [View JSON](data/weekly/2026-W51.json) |
| 📅 2026-W50 | 317 | [View JSON](data/weekly/2026-W50.json) |
| 📅 2026-W49 | 383 | [View JSON](data/weekly/2026-W49.json) |

### 🗂️ Monthly Archives

| Month | Papers | Link |
|------|--------|------|
| 🗓️ 2026-12 | 1321 | [View JSON](data/monthly/2026-12.json) |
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
