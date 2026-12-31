<div align="center">

# 🤖 Daily HuggingFace AI Papers

### 📊 Your Automated AI Research Companion

> **Never miss groundbreaking AI research again!** Get daily updates on the hottest papers from HuggingFace, automatically curated and archived. Perfect for researchers, ML engineers, and AI enthusiasts. 🔥

[![Update Daily](https://img.shields.io/badge/Update-Daily-brightgreen?style=for-the-badge&logo=github-actions)](https://github.com/AtharvaDomale/Daily-HuggingFace-AI-Papers/actions)
[![Papers Today](https://img.shields.io/badge/Papers%20Today-44-blue?style=for-the-badge&logo=arxiv)](data/latest.json)
[![Total Papers](https://img.shields.io/badge/Total%20Papers-11790+-orange?style=for-the-badge&logo=academia)](data/)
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
<td align="center"><b>📄 Today</b><br/><font size="5">44</font><br/>papers</td>
<td align="center"><b>📅 This Week</b><br/><font size="5">119</font><br/>papers</td>
<td align="center"><b>📆 This Month</b><br/><font size="5">1398</font><br/>papers</td>
<td align="center"><b>🗄️ Total Archive</b><br/><font size="5">11790+</font><br/>papers</td>
</tr>
</table>

**Last Updated:** December 31, 2026

---

## 🔥 Today's Trending Papers

> Latest AI research papers from HuggingFace Papers, updated daily

<details>
<summary><b>1. WoRV-0: Native Robot Control with Memory and Reasoning from Simulated Demonstrations</b> ⭐ 1</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.47164) • [📄 arXiv](https://arxiv.org/abs/2612.47164) • [📥 PDF](https://arxiv.org/pdf/2612.47164)

**💻 Code:** [⭐ Code](https://github.com/worv-ai/WoRV-0) • [⭐ Code](https://github.com/huggingface)

> Frontier vision-language models can control robots through their native text interface, even on tasks that need memory and reasoning. Open-weight robot control VLMs do not transfer the same way. WoRV-0 is a 9B VLM trained in simulation to remember...

</details>

<details>
<summary><b>2. Omni Agents' Last Exam</b> ⭐ 3</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.48994) • [📄 arXiv](https://arxiv.org/abs/2612.48994) • [📥 PDF](https://arxiv.org/pdf/2612.48994)

**💻 Code:** [⭐ Code](https://github.com/NJU-LINK/OmniALE) • [⭐ Code](https://github.com/huggingface)

> Hi everyone! We are the authors of OmniALE (Omni Agents' Last Exam) — a benchmark evaluating whether autonomous multimodal agents can turn raw sight and sound into verifiable, production-ready deliverables. Highlights: 88 long-horizon audio-visual...

</details>

<details>
<summary><b>3. Reelvolve: Recursively Self-Evolving Code-Video Agents</b> ⭐ 11</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.45391) • [📄 arXiv](https://arxiv.org/abs/2612.45391) • [📥 PDF](https://arxiv.org/pdf/2612.45391)

**💻 Code:** [⭐ Code](https://github.com/merrick-lei/reelvolve) • [⭐ Code](https://github.com/huggingface)

> Can code-video agents improve themselves? Reelvolve enables code-video agents to autonomously discover what code should control and what the video model should generate through controlled experiments and recursive program evolution, improving both...

</details>

<details>
<summary><b>4. Learning the dynamics of clinical trajectories during hospitalization</b> ⭐ 0</summary>

<br/>

**👥 Authors:** The LYNIC Project Team

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.47620) • [📄 arXiv](https://arxiv.org/abs/2612.47620) • [📥 PDF](https://arxiv.org/pdf/2612.47620)

**💻 Code:** [⭐ Code](https://github.com/huggingface)

> Can patient representation capture how clinical states evolve over time, supporting both inpatient care and medical research? We built LYNIC, a medical world model pretrained on 2.09 million hospital stays that learns to predict future events and ...

</details>

<details>
<summary><b>5. SkyCUA: Towards Real-Time Computer-Use Agents</b> ⭐ 2</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.48821) • [📄 arXiv](https://arxiv.org/abs/2612.48821) • [📥 PDF](https://arxiv.org/pdf/2612.48821)

**💻 Code:** [⭐ Code](https://github.com/Accio-org/SkyCUA) • [⭐ Code](https://github.com/Accio-org/SkyCUA/blob/main/LICENSE) • [⭐ Code](https://github.com/huggingface)

> 📄 arXiv Paper · 🌐 Project Page · 💻 GitHub · 🤗 Models Real-Time Demos All clips play at 1× real-time speed . Watch all 35 HD demos on the Project Page . Reflexes & Games Click Grid · 3.65× Skydive's click rate Marsh Shot · 8.7× faster than Skydive ...

</details>

<details>
<summary><b>6. Youtu-VL-GUI: A Compact GUI-Only Agent Toward High-Performance Computer Use</b> ⭐ 0</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.48633) • [📄 arXiv](https://arxiv.org/abs/2612.48633) • [📥 PDF](https://arxiv.org/pdf/2612.48633)

**💻 Code:** [⭐ Code](https://github.com/huggingface)

> We present Youtu-VL-GUI, an open GUI-only computer-use agent that uses a compact model and controls macOS, Windows, and Ubuntu through screenshots, a mouse, and a keyboard alone. Large language models are increasingly asked not only to answer ques...

</details>

<details>
<summary><b>7. PreciseGen: Enabling Precise Image Generation and Editing in Unified Multimodal Models</b> ⭐ 18</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.47191) • [📄 arXiv](https://arxiv.org/abs/2612.47191) • [📥 PDF](https://arxiv.org/pdf/2612.47191)

**💻 Code:** [⭐ Code](https://github.com/luo0207/PreciseGen) • [⭐ Code](https://github.com/huggingface)

> TL;DR: PreciseGen enables precise image generation and editing in unified multimodal models by planning object boxes and captions, routing each caption solely to visual tokens inside its box, and shifting boundary tokens' RoPE indices to the exact...

</details>

<details>
<summary><b>8. VisualFD-27k: Building 27k-Hour Audio-Visual Full-Duplex Dialogue with Streaming Causal Vision-Speech Rollout</b> ⭐ 4</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.46430) • [📄 arXiv](https://arxiv.org/abs/2612.46430) • [📥 PDF](https://arxiv.org/pdf/2612.46430)

**💻 Code:** [⭐ Code](https://github.com/SLAI-AITP-Team/VisualFD-27K) • [⭐ Code](https://github.com/huggingface)

> A Large-Scale Audio-Visual Full-Duplex Dialogue Dataset

</details>

<details>
<summary><b>9. R-DiT: Recursive Diffusion Transformers</b> ⭐ 1</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.48479) • [📄 arXiv](https://arxiv.org/abs/2612.48479) • [📥 PDF](https://arxiv.org/pdf/2612.48479)

**💻 Code:** [⭐ Code](https://github.com/cosmosjhj/R-DiT) • [⭐ Code](https://github.com/huggingface)

> How far can a 1-layer DiT go? We introduce R-DiT (Recursive Diffusion Transformers) , which explores recursion depth as a complementary scaling axis for diffusion models alongside sampling depth and model size. The idea is simple: repeatedly refin...

</details>

<details>
<summary><b>10. Learning Motion Correspondence for Generative Line-Art Inbetweening</b> ⭐ 6</summary>

<br/>

**👥 Authors:** Yue Ma, Haoran Mo, Xuyi Yang, Yinhan Zhang, anyirao

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.47616) • [📄 arXiv](https://arxiv.org/abs/2612.47616) • [📥 PDF](https://arxiv.org/pdf/2612.47616)

**💻 Code:** [⭐ Code](https://github.com/YinHan-Zhang/SketchIn-between) • [⭐ Code](https://github.com/huggingface)

> Generating intermediate frames from keyframes can reduce the manual workload of hand-drawn animation, but it requires preserving clean lines during the transition to support downstream applications. Sparse line structures make reliable endpoint co...

</details>

<details>
<summary><b>11. Does Looping Really Reduce Chain-of-Thought Length in Reasoning LLMs?</b> ⭐ 1</summary>

<br/>

**👥 Authors:** Dehong Zheng, Yunkai Chai, Xinyu Zhang, yhx12, chenxiaoyang893

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.45939) • [📄 arXiv](https://arxiv.org/abs/2612.45939) • [📥 PDF](https://arxiv.org/pdf/2612.45939)

**💻 Code:** [⭐ Code](https://github.com/Lankshdj/Loop) • [⭐ Code](https://github.com/huggingface)

> We observe no accuracy or CoT-length gains from parameter reuse alone. Instead, looping works as memory-efficient compute scaling.

</details>

<details>
<summary><b>12. VisionCoder: Reinforcing Physical Understanding by Reconstructing the World as Executable Code</b> ⭐ 0</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.48731) • [📄 arXiv](https://arxiv.org/abs/2612.48731) • [📥 PDF](https://arxiv.org/pdf/2612.48731)

**💻 Code:** [⭐ Code](https://github.com/huggingface)

> We propose Code as Generator, a paradigm in which an MLLM reconstructs an interactive 3D object from video as an executable simulation program. Executing it in a physics engine verifies feasibility, appearance, and dynamics, strengthening the mode...

</details>

<details>
<summary><b>13. WorldBind: Surfel-Anchored Memory for Persistent World Generation</b> ⭐ 6</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.47186) • [📄 arXiv](https://arxiv.org/abs/2612.47186) • [📥 PDF](https://arxiv.org/pdf/2612.47186)

**💻 Code:** [⭐ Code](https://github.com/TencentARC/WorldBind) • [⭐ Code](https://github.com/huggingface)

> Hi everyone! We're excited to share WorldBind: Surfel-Anchored Memory for Persistent World Generation (arXiv:2612.47186). Motivation: Why Existing World Memories Compound Drift In closed-loop world generation, generated frames inevitably suffer fr...

</details>

<details>
<summary><b>14. WeaveWAM: Weaving Public Human and Robotic Data into a Causal World Action Model</b> ⭐ 0</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.48085) • [📄 arXiv](https://arxiv.org/abs/2612.48085) • [📥 PDF](https://arxiv.org/pdf/2612.48085)

**💻 Code:** [⭐ Code](https://github.com/huggingface)

> https://arxiv.org/pdf/2612.48085

</details>

<details>
<summary><b>15. StreamingR2V: Towards Long and Interactive Reference-to-Video Generation</b> ⭐ 0</summary>

<br/>

**👥 Authors:** Junwen Pan, Dengsheng Chen, Rongchang Xie, Nan Chen, Yiyang Cai

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.46912) • [📄 arXiv](https://arxiv.org/abs/2612.46912) • [📥 PDF](https://arxiv.org/pdf/2612.46912)

**💻 Code:** [⭐ Code](https://github.com/huggingface)

> TL;DR: StreamingR2V generates long videos with interaction of reference condition. References can be inserted or removed during autoregressive generation, so subjects enter and leave on cue smoothly without a cut.

</details>

<details>
<summary><b>16. GoodRUA: A Practical Recipe for Efficient Post-Training of Robot-Use Agents</b> ⭐ 0</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.44628) • [📄 arXiv](https://arxiv.org/abs/2612.44628) • [📥 PDF](https://arxiv.org/pdf/2612.44628)

**💻 Code:** [⭐ Code](https://github.com/huggingface)

> GoodRUA: a systematic study of best practices for online reinforcement learning of code-based robotic agents

</details>

<details>
<summary><b>17. OCR Without Neural Nets</b> ⭐ 4</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.47867) • [📄 arXiv](https://arxiv.org/abs/2612.47867) • [📥 PDF](https://arxiv.org/pdf/2612.47867)

**💻 Code:** [⭐ Code](https://github.com/YesianRohn/ocr-without-neural-nets) • [⭐ Code](https://github.com/huggingface)

> OCR Without Neural Nets is an ambitious experiment in making the entire act of reading open to inspection.

</details>

<details>
<summary><b>18. Dory2.0 4B: A Looped Language Model That Teaches Itself</b> ⭐ 0</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.47240) • [📄 arXiv](https://arxiv.org/abs/2612.47240) • [📥 PDF](https://arxiv.org/pdf/2612.47240)

**💻 Code:** [⭐ Code](https://github.com/huggingface)

> This is a technical report for Dory2.0-4B. Dory2.0 is a 4B-parameter looped language model developed by NVIDIA. Built on a hybrid Gated DeltaProduct (GDP) and attention architecture and trained with Elastic Latent Recurrence, Dory2.0 scales infere...

</details>

<details>
<summary><b>19. PAMPA: Photos And Multilingual Polygon Annotations</b> ⭐ 0</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.48898) • [📄 arXiv](https://arxiv.org/abs/2612.48898) • [📥 PDF](https://arxiv.org/pdf/2612.48898)

**💻 Code:** [⭐ Code](https://github.com/NoeFlandre/PAMPA) • [⭐ Code](https://github.com/huggingface)

> Vision-language models (VLMs) are gaining traction across many computer vision applications, including remote sensing (RS). However, most existing geocoded text datasets used for RS-VLMs stem from either captions of very high resolution imagery or...

</details>

<details>
<summary><b>20. CineLong: Consistent Long-Horizon Multi-Shot Audio-Visual Generation</b> ⭐ 4</summary>

<br/>

**👥 Authors:** Peiwen Sun, Xiao Fu, Kaixin Ding, Zhenhao Yang, Minghong Cai

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.48799) • [📄 arXiv](https://arxiv.org/abs/2612.48799) • [📥 PDF](https://arxiv.org/pdf/2612.48799)

**💻 Code:** [⭐ Code](https://github.com/onevfall/CineLong) • [⭐ Code](https://github.com/huggingface)

> We introduce CineLong for multi-shot audio-visual generation. It uses short-term memory to carry motion and speech across cuts. For longer-range consistency, a memory agent uses the next prompt to retrieve relevant keyframes and their accompanying...

</details>

<details>
<summary><b>21. Multi-Turn FlowBalance: Outcome-Grounded Self-Improvement for Interactive Agents</b> ⭐ 0</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.48151) • [📄 arXiv](https://arxiv.org/abs/2612.48151) • [📥 PDF](https://arxiv.org/pdf/2612.48151)

**💻 Code:** [⭐ Code](https://github.com/huggingface)

> We introduce Multi-Turn FlowBalance and FlowRL for agents that improve from their own interactions, preserving complete-episode feedback across long action–observation histories and segmented training. FlowRL improves task success over GRPO by up ...

</details>

<details>
<summary><b>22. InMem: Your VLM Already Knows What to Remember in Streaming Video</b> ⭐ 0</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.28931) • [📄 arXiv](https://arxiv.org/abs/2612.28931) • [📥 PDF](https://arxiv.org/pdf/2612.28931)

**💻 Code:** [⭐ Code](https://github.com/huggingface)

> Hi everyone! I'm the author of InMem . Thanks for checking out our paper! 👋 Motivation: Most streaming video memory pipelines rely heavily on external encoders, captioners, or hand-crafted retrieval heuristics—missing out on the rapidly improving ...

</details>

<details>
<summary><b>23. PanoExchange: Consistent Multi-Agent World Modeling with a Shared Panoramic State</b> ⭐ 17</summary>

<br/>

**👥 Authors:** Wenzhao Zheng, Ruian Zeng, Yiwei Zhang, Haowen Sun, Yanran21

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.47118) • [📄 arXiv](https://arxiv.org/abs/2612.47118) • [📥 PDF](https://arxiv.org/pdf/2612.47118)

**💻 Code:** [⭐ Code](https://github.com/sunboy0617/PanoExchange) • [⭐ Code](https://github.com/huggingface)

> Multi-agent world models aim to generate consistent observations of a shared, evolving environment from different viewpoints. However, the limited coverage of individual perspective views makes it difficult to maintain global consistency across ag...

</details>

<details>
<summary><b>24. From Pixels to Sounds -- Towards Native Omni-Modal Understanding</b> ⭐ 19</summary>

<br/>

**👥 Authors:** Haiwen Diao, Hewei Guo, Wenwen Tong, Zhiyuan Han, nn-wang

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.46057) • [📄 arXiv](https://arxiv.org/abs/2612.46057) • [📥 PDF](https://arxiv.org/pdf/2612.46057)

**💻 Code:** [⭐ Code](https://github.com/BeierLab/NEO-Omni) • [⭐ Code](https://github.com/huggingface)

> Hi everyone! I'm one of the authors of NEO-Omni . Can a single Transformer natively understand audio, images, video, and text without separate modality encoders? We introduce NEO-Omni (2B & 9B) , a family of native omni-modal models that develops ...

</details>

<details>
<summary><b>25. Rethinking Scene Graphs in the Foundation Model Era: From Visual Relations to World-State Abstractions</b> ⭐ 735</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.41457) • [📄 arXiv](https://arxiv.org/abs/2612.41457) • [📥 PDF](https://arxiv.org/pdf/2612.41457)

**💻 Code:** [⭐ Code](https://github.com/scene-graph/Awesome-Scene-Graph-Generation) • [⭐ Code](https://github.com/huggingface)

> Scene graphs were introduced to describe the objects in an image and the relations between them. Researchers have since extended them to environments observed from many viewpoints, to scenes that change over time, and to states over which embodied...

</details>

<details>
<summary><b>26. BlenderWorks: Can Multimodal Agents Do Real Work in Blender?</b> ⭐ 2</summary>

<br/>

**👥 Authors:** Zhen Fang, Yiran Zhu, Haodong Li, Minhao Jing, rentianfei122

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.43824) • [📄 arXiv](https://arxiv.org/abs/2612.43824) • [📥 PDF](https://arxiv.org/pdf/2612.43824)

**💻 Code:** [⭐ Code](https://github.com/nopnor/BlenderWorks) • [⭐ Code](https://github.com/huggingface)

> Hi everyone — sharing BlenderWorks , an engineering-grounded benchmark for end-to-end 3D work in Blender 5.1. 67 archival tasks curated from 61 primary engineering records (342 reference sheets) and 45 CC0 starter .blend scenes (up to 690 objects)...

</details>

<details>
<summary><b>27. WEAVE: Warp Every Angle via 3D Geometry for Reference-Guided Image Completion</b> ⭐ 0</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.31360) • [📄 arXiv](https://arxiv.org/abs/2612.31360) • [📥 PDF](https://arxiv.org/pdf/2612.31360)

**💻 Code:** [⭐ Code](https://github.com/huggingface)

> What if we could reconstruct the missing parts of a photograph using other photos of the same scene? Introducing WEAVE (ICLR 2027) , a collaboration between Netflix and PLAN Lab at UIUC. WEAVE combines 3D geometry with diffusion through two comple...

</details>

<details>
<summary><b>28. TOWER: A Physically Grounded Benchmark for Contact-Rich, Long-Horizon Bimanual Manipulation</b> ⭐ 5</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.47800) • [📄 arXiv](https://arxiv.org/abs/2612.47800) • [📥 PDF](https://arxiv.org/pdf/2612.47800)

**💻 Code:** [⭐ Code](https://github.com/tower-benchmark/TOWER) • [⭐ Code](https://github.com/huggingface)

> Can a robot pull a block from the middle of a tower and stack it on top without knocking the tower over? We built TOWER (ICLR 2027) to study how each move changes what a two-armed robot can do next. The benchmark pairs six tasks on a real robot an...

</details>

<details>
<summary><b>29. Harvesting SWE Benchmarks from Wild Vibe Coding Sessions</b> ⭐ 0</summary>

<br/>

**👥 Authors:** Jiacheng Bao, Sijie Xu, Shaocheng Lan, Yuanhao Zeng, Great-Luso

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2611.02440) • [📄 arXiv](https://arxiv.org/abs/2611.02440) • [📥 PDF](https://arxiv.org/pdf/2611.02440)

**💻 Code:** [⭐ Code](https://github.com/huggingface)

> Check out the videos above for a quick overview of what SessionFarmer does and why it matters. Both English and Chinese versions are available!

</details>

<details>
<summary><b>30. The Data Foundations of Multimodal Intelligence: Part 1 Constructing Text and Visual Data for Pretraining and Mid-training</b> ⭐ 0</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.39124) • [📄 arXiv](https://arxiv.org/abs/2612.39124) • [📥 PDF](https://arxiv.org/pdf/2612.39124)

**💻 Code:** [⭐ Code](https://github.com/huggingface)

> The Data Foundations of Multimodal Intelligence

</details>

<details>
<summary><b>31. Improving Audio Grounding in Referring Audio-Visual Segmentation via Counterfactual Audio-Text Intervention</b> ⭐ 3</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.44220) • [📄 arXiv](https://arxiv.org/abs/2612.44220) • [📥 PDF](https://arxiv.org/pdf/2612.44220)

**💻 Code:** [⭐ Code](https://github.com/kyoyachuan/CATI) • [⭐ Code](https://github.com/huggingface)

> Published in Transactions on Machine Learning Research (TMLR), 12/2026.

</details>

<details>
<summary><b>32. Image Generation Is Not Pixel Reconstruction</b> ⭐ 0</summary>

<br/>

**👥 Authors:** Chee Seng Chan, Zhong Ken Hew, Kam Woh Ng

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.49053) • [📄 arXiv](https://arxiv.org/abs/2612.49053) • [📥 PDF](https://arxiv.org/pdf/2612.49053)

**💻 Code:** [⭐ Code](https://github.com/huggingface)

> If image generation is already stochastic, why train a VAE to reconstruct images pixel by pixel just so diffusion can model its latents? Why not generate a compact 17-token scene state in frozen representation space, and stochastically render the ...

</details>

<details>
<summary><b>33. RoboVIF: Do Robots Follow What They Are Shown?</b> ⭐ 8</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.35352) • [📄 arXiv](https://arxiv.org/abs/2612.35352) • [📥 PDF](https://arxiv.org/pdf/2612.35352)

**💻 Code:** [⭐ Code](https://github.com/robovif/robovif) • [⭐ Code](https://github.com/huggingface)

> Hi everyone! We're the authors of RoboVIF: Do Robots Follow What They Are Shown? (IIIS, Tsinghua University). Visual demonstrations can specify both what to do and how to do it—including spatial relations, action order, and approach manner—that ar...

</details>

<details>
<summary><b>34. The Data Foundations of Multimodal Intelligence: Part 2 Constructing Speech, Audio-Visual, and Embodied Data for Pretraining and Mid-training</b> ⭐ 0</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.47699) • [📄 arXiv](https://arxiv.org/abs/2612.47699) • [📥 PDF](https://arxiv.org/pdf/2612.47699)

**💻 Code:** [⭐ Code](https://github.com/huggingface)

> The Data Foundations of Multimodal Intelligence

</details>

<details>
<summary><b>35. Kinvas: Grounding World Action Models with Kinematic Canvases</b> ⭐ 0</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.44926) • [📄 arXiv](https://arxiv.org/abs/2612.44926) • [📥 PDF](https://arxiv.org/pdf/2612.44926)

**💻 Code:** [⭐ Code](https://github.com/huggingface)

> Kinvas-WAM grounds world action models in the robot's own kinematics and camera geometry. We render the robot's geometry and per-pixel camera rays into a kinematic canvas, and predict it jointly with future video and actions. Results: consistent g...

</details>

<details>
<summary><b>36. Instant-RUA: Less Reasoning through Skill and Program Reuse</b> ⭐ 7</summary>

<br/>

**👥 Authors:** Choo Sin Wai, Wenxuan Zeng, Boyi Sun, Xiangyu Li, Kangjie Chen

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.46283) • [📄 arXiv](https://arxiv.org/abs/2612.46283) • [📥 PDF](https://arxiv.org/pdf/2612.46283)

**💻 Code:** [⭐ Code](https://github.com/chenkangjie1123/Instant-RUA) • [⭐ Code](https://github.com/huggingface)

> When the bowl moves but the stove stays put, the robot needs a new grasp point. It already knows where to put the bowl. In Instant-RUA , we move from faster reasoning to less reasoning . The robot reuses a successful program, aligns each contact i...

</details>

<details>
<summary><b>37. DECAF: Cost-based Dynamic Agentic Planning under Budget Constraints</b> ⭐ 0</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.47551) • [📄 arXiv](https://arxiv.org/abs/2612.47551) • [📥 PDF](https://arxiv.org/pdf/2612.47551)

**💻 Code:** [⭐ Code](https://github.com/huggingface)

> Searching for a cheaper plan can consume the budget needed to execute it. DECAF coordinates three decisions on a plan graph under one budget. It reserves funds for execution before expanding the graph, prices feasible paths, and requests repairs w...

</details>

<details>
<summary><b>38. Weight-Space Programming as Compilation</b> ⭐ 15</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.46094) • [📄 arXiv](https://arxiv.org/abs/2612.46094) • [📥 PDF](https://arxiv.org/pdf/2612.46094)

**💻 Code:** [⭐ Code](https://github.com/ahmedehabb/wsp-compiler) • [⭐ Code](https://github.com/huggingface)

> Instead of asking closed-source frontier LLMs to guess or edit raw neural network weights directly, we separate writing readable Python / declarative rules from deterministic PyTorch weight generation — with zero SGD, zero LLM float-writing, and z...

</details>

<details>
<summary><b>39. DofiAvatar: Towards Cost-Efficient and Deployable Real-Time Avatar Generation</b> ⭐ 11</summary>

<br/>

**👥 Authors:** Huaxin Zhang, Shujie Luo, Taiheng Zhang, Yuanhang Li, zxl1127

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.47762) • [📄 arXiv](https://arxiv.org/abs/2612.47762) • [📥 PDF](https://arxiv.org/pdf/2612.47762)

**💻 Code:** [⭐ Code](https://github.com/dofiavatar/dofiavatar.github.io) • [⭐ Code](https://github.com/huggingface)

> DofiAvatar turns a single image into a speaking or singing avatar. Audio drives lip movements and facial expressions, while a text prompt can direct a gesture, like holding a rose up to the camera. 5B · Real-time streaming — On a single Huawei Asc...

</details>

<details>
<summary><b>40. ENCORE: Training-Free Few-Step Diffusion Sampling with Terminal Moment Correction</b> ⭐ 1</summary>

<br/>

**👥 Authors:** Defang Chen, Joon-Hyuk Chang, DongHoon Lim, summerjinwoo

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.47778) • [📄 arXiv](https://arxiv.org/abs/2612.47778) • [📥 PDF](https://arxiv.org/pdf/2612.47778)

**💻 Code:** [⭐ Code](https://github.com/jinwoo0302/ENCORE) • [⭐ Code](https://github.com/huggingface)

> Our paper ENCORE got accepted to ICLR 2027! 🎉 Taking fewer sampling steps makes diffusion models faster, but sample quality drops. So we take the final sample and fix it once: rescale its frequency bands, then add a weighted mix of the last few de...

</details>

<details>
<summary><b>41. When Offline Evaluation Picks the Wrong In-Context Agent</b> ⭐ 0</summary>

<br/>

**👥 Authors:** kyrozepto

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.45616) • [📄 arXiv](https://arxiv.org/abs/2612.45616) • [📥 PDF](https://arxiv.org/pdf/2612.45616)

**💻 Code:** [⭐ Code](https://github.com/kyrozepto/offline-agent-selection) • [⭐ Code](https://github.com/huggingface)

> When an offline evaluation has high reliability, does it actually pick the best in-context agent for deployment? Often agents are screened on fixed logged histories, even though they have to collect and read their own trajectories once deployed. T...

</details>

<details>
<summary><b>42. Paidex: Dense Interaction Caption is All You Need</b> ⭐ 131</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.44304) • [📄 arXiv](https://arxiv.org/abs/2612.44304) • [📥 PDF](https://arxiv.org/pdf/2612.44304)

**💻 Code:** [⭐ Code](https://github.com/primotion-ai/Paidex) • [⭐ Code](https://github.com/huggingface)

> Paidex in 90 seconds · 4K film · Project · GitHub · Models Paidex learns dexterous manipulation from 200,000 hours of first-person human demonstrations. Here’s what to look for in the film. 00:12 · One napkin, seven captions. Each caption tracks w...

</details>

<details>
<summary><b>43. CIPS: Correct-Incorrect Prefix Score as a Baseline for RL with Verifiable Rewards</b> ⭐ 0</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.36549) • [📄 arXiv](https://arxiv.org/abs/2612.36549) • [📥 PDF](https://arxiv.org/pdf/2612.36549)

**💻 Code:** [⭐ Code](https://github.com/aweers/cips) • [⭐ Code](https://github.com/huggingface)

> Outcome-only RL assigns one scalar reward to an entire reasoning trace. CIPS (Correct-Incorrect Prefix Score) uses the failed rollouts already sampled in each group as a control: a reasoning prefix counts as progress only when it raises the likeli...

</details>

<details>
<summary><b>44. Soft-Matte Sky Purification for Low-Frequency Mottling in AI-Generated Images</b> ⭐ 0</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.46857) • [📄 arXiv](https://arxiv.org/abs/2612.46857) • [📥 PDF](https://arxiv.org/pdf/2612.46857)

**💻 Code:** [⭐ Code](https://github.com/miyang-ai/soft-matte-sky-purification) • [⭐ Code](https://github.com/huggingface)

> Soft-Matte Sky Purification (SMSP) is a training-free method for reducing low-frequency mottling in AI-generated skies while preserving treetop details. Project page and interactive demo: https://lab.miyang.cn/sky/ Code: https://github.com/miyang-...

</details>

---

## 📅 Historical Archives

### 📊 Quick Access

| Type | Link | Papers |
|------|------|--------|
| 🕐 Latest | [`latest.json`](data/latest.json) | 44 |
| 📅 Today | [`2026-12-31.json`](data/daily/2026-12-31.json) | 44 |
| 📆 This Week | [`2026-W52.json`](data/weekly/2026-W52.json) | 119 |
| 🗓️ This Month | [`2026-12.json`](data/monthly/2026-12.json) | 1398 |

### 📜 Recent Days

| Date | Papers | Link |
|------|--------|------|
| 📌 2026-12-31 | 44 | [View JSON](data/daily/2026-12-31.json) |
| 📄 2026-12-30 | 33 | [View JSON](data/daily/2026-12-30.json) |
| 📄 2026-12-29 | 25 | [View JSON](data/daily/2026-12-29.json) |
| 📄 2026-12-28 | 17 | [View JSON](data/daily/2026-12-28.json) |
| 📄 2026-12-27 | 42 | [View JSON](data/daily/2026-12-27.json) |
| 📄 2026-12-26 | 42 | [View JSON](data/daily/2026-12-26.json) |
| 📄 2026-12-25 | 40 | [View JSON](data/daily/2026-12-25.json) |

### 📚 Weekly Archives

| Week | Papers | Link |
|------|--------|------|
| 📅 2026-W52 | 119 | [View JSON](data/weekly/2026-W52.json) |
| 📅 2026-W51 | 270 | [View JSON](data/weekly/2026-W51.json) |
| 📅 2026-W50 | 317 | [View JSON](data/weekly/2026-W50.json) |
| 📅 2026-W49 | 383 | [View JSON](data/weekly/2026-W49.json) |

### 🗂️ Monthly Archives

| Month | Papers | Link |
|------|--------|------|
| 🗓️ 2026-12 | 1398 | [View JSON](data/monthly/2026-12.json) |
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
