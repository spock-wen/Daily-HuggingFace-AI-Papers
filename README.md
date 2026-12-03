<div align="center">

# 🤖 Daily HuggingFace AI Papers

### 📊 Your Automated AI Research Companion

> **Never miss groundbreaking AI research again!** Get daily updates on the hottest papers from HuggingFace, automatically curated and archived. Perfect for researchers, ML engineers, and AI enthusiasts. 🔥

[![Update Daily](https://img.shields.io/badge/Update-Daily-brightgreen?style=for-the-badge&logo=github-actions)](https://github.com/AtharvaDomale/Daily-HuggingFace-AI-Papers/actions)
[![Papers Today](https://img.shields.io/badge/Papers%20Today-27-blue?style=for-the-badge&logo=arxiv)](data/latest.json)
[![Total Papers](https://img.shields.io/badge/Total%20Papers-10559+-orange?style=for-the-badge&logo=academia)](data/)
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
<td align="center"><b>📅 This Week</b><br/><font size="5">180</font><br/>papers</td>
<td align="center"><b>📆 This Month</b><br/><font size="5">119</font><br/>papers</td>
<td align="center"><b>🗄️ Total Archive</b><br/><font size="5">10559+</font><br/>papers</td>
</tr>
</table>

**Last Updated:** December 03, 2026

---

## 🔥 Today's Trending Papers

> Latest AI research papers from HuggingFace Papers, updated daily

<details>
<summary><b>1. Beers: Unlocking Pixel-Space Generation in Pretrained Vision-Language Model</b> ⭐ 7</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.03216) • [📄 arXiv](https://arxiv.org/abs/2612.03216) • [📥 PDF](https://arxiv.org/pdf/2612.03216)

**💻 Code:** [⭐ Code](https://github.com/ernie-research/Beers) • [⭐ Code](https://github.com/huggingface)

> Cheers for Beers!

</details>

<details>
<summary><b>2. 3AGameFactory-GameBench: A Benchmark for Evaluating LLMs' Real-World Game Development Capabilities</b> ⭐ 1.56k</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.01413) • [📄 arXiv](https://arxiv.org/abs/2612.01413) • [📥 PDF](https://arxiv.org/pdf/2612.01413)

**💻 Code:** [⭐ Code](https://github.com/OpenDCAI/GameFactory-3A) • [⭐ Code](https://github.com/huggingface)

> Recent advances in large language models (LLMs) and multimodal generative models have made automated game creation increasingly promising. However, it remains unclear whether current systems can build a complete, complex game, because the long pro...

</details>

<details>
<summary><b>3. DriveBlox: Driving Video Generation from Code-Defined Blocks World with Instance-Level Memory</b> ⭐ 4</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.04169) • [📄 arXiv](https://arxiv.org/abs/2612.04169) • [📥 PDF](https://arxiv.org/pdf/2612.04169)

**💻 Code:** [⭐ Code](https://github.com/minseop-kwak/DriveBlox) • [⭐ Code](https://github.com/huggingface)

> We present DriveBlox, a driving video diffusion model conditioned on a code-defined blocks world, a controllable abstraction of the world defined in code that a closed-loop coding agent builds from a single image or video. This representation dens...

</details>

<details>
<summary><b>4. DiffusionPOND: Scalable and Online Reinforcement Learning for Few-step Diffusion Models</b> ⭐ 3</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.03900) • [📄 arXiv](https://arxiv.org/abs/2612.03900) • [📥 PDF](https://arxiv.org/pdf/2612.03900)

**💻 Code:** [⭐ Code](https://github.com/Tencent-TEXCH/DiffusionPOND) • [⭐ Code](https://github.com/huggingface)

> If you want native autoregressive/causal video RL, work on few-step RL. ⚡ Direct few-step RL avoids costly rollouts & distillation erosion: Multi-step diffusion RL spends 16–50 denoising steps per rollout, and distilling afterward erodes hard-earn...

</details>

<details>
<summary><b>5. MemRSI: Learning Self-Improving Memory Agents via Recursive Policy-Harness Evolution</b> ⭐ 0</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2611.36706) • [📄 arXiv](https://arxiv.org/abs/2611.36706) • [📥 PDF](https://arxiv.org/pdf/2611.36706)

**💻 Code:** [⭐ Code](https://github.com/huggingface)

> MemRSI: a memory agent that finds its own bottleneck and rewrites its own harness, with no stronger model proposing the changes. A memory agent's harness covers how memory is stored and read, what feedback is measured, and how the policy is update...

</details>

<details>
<summary><b>6. WAMderer: Spatially Grounded World-Action Model for Coherent Traversals</b> ⭐ 0</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.04359) • [📄 arXiv](https://arxiv.org/abs/2612.04359) • [📥 PDF](https://arxiv.org/pdf/2612.04359)

**💻 Code:** [⭐ Code](https://github.com/cvlab-kaist/WAMderer) • [⭐ Code](https://github.com/huggingface)

> Imagining traversals from sparse egocentric observations and a goal image requires predicting where to move and what to see. Yet joint generation can produce camera trajectories that disagree with viewpoint changes in the video. We introduce WAMde...

</details>

<details>
<summary><b>7. Neso: Unlocking Robot-Use Capability in LLMs Efficiently via Reinforcement Learning</b> ⭐ 16</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.02557) • [📄 arXiv](https://arxiv.org/abs/2612.02557) • [📥 PDF](https://arxiv.org/pdf/2612.02557)

**💻 Code:** [⭐ Code](https://github.com/sgl-project/sglang) • [⭐ Code](https://github.com/THUDM/slime) • [⭐ Code](https://github.com/molinx-ai/Neso)

> Unlocking Robot-Use Capability in LLMs Efficiently via Reinforcement Learning MolinX Team 🌐 Homepage | 📄 Paper | 🤗 Hugging Face Introduction Neso is a family of 4B and 27B robot-use agents for closed-loop manipulation. From task instructions, RGB ...

</details>

<details>
<summary><b>8. WASP: Continual Weight Adaptation for Streaming LLM Personalization</b> ⭐ 0</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2611.30134) • [📄 arXiv](https://arxiv.org/abs/2611.30134) • [📥 PDF](https://arxiv.org/pdf/2611.30134)

**💻 Code:** [⭐ Code](https://github.com/huggingface) • [⭐ Code](https://github.com/LafouCC/WASP)

> Personalized large language models (LLMs) should continually adapt to users' evolving preferences. Yet extracting preference changes from noisy interaction histories while supporting inexpensive updates remains challenging. We introduce WASP (Weig...

</details>

<details>
<summary><b>9. AgentAssemble: Self-Improving Agents for Articulated 3D Asset Assembly</b> ⭐ 5</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2611.40798) • [📄 arXiv](https://arxiv.org/abs/2611.40798) • [📥 PDF](https://arxiv.org/pdf/2611.40798)

**💻 Code:** [⭐ Code](https://github.com/AlayaLab/AgentAssemble) • [⭐ Code](https://github.com/huggingface)

> Hi everyone, I am one of the authors. Here is a short tour of the paper. The problem. Articulated 3D assets such as cabinets, appliances, and tools are expensive to author, because every part needs the right pose and scale and every joint needs th...

</details>

<details>
<summary><b>10. STLoD-GS: Spatio-Temporal Level-of-Detail 4D Gaussian Splatting via On-Demand Test-Time Densification</b> ⭐ 0</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.03230) • [📄 arXiv](https://arxiv.org/abs/2612.03230) • [📥 PDF](https://arxiv.org/pdf/2612.03230)

**💻 Code:** [⭐ Code](https://github.com/huggingface) • [⭐ Code](https://github.com/CMLab-Korea/arXiv-STLoD-GS)

> 4D Gaussian Splatting (4DGS) synthesizes novel views of dynamic scenes in real time, but the Level-of-Detail (LoD) of its renderings is fixed to the spatio-temporal resolution of the training videos. In practice, however, users demand more than no...

</details>

<details>
<summary><b>11. PaddleOCR-VL-1.8: Higher Accuracy, Faster Inference and Broader Language Coverage for Document Parsing</b> ⭐ 93.6k</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.04209) • [📄 arXiv](https://arxiv.org/abs/2612.04209) • [📥 PDF](https://arxiv.org/pdf/2612.04209)

**💻 Code:** [⭐ Code](https://github.com/huggingface) • [⭐ Code](https://github.com/PaddlePaddle/PaddleOCR)

> PaddleOCR-VL-1.8 keeps the two-stage design and the 0.9B recognition model of the PaddleOCR-VL series and targets the errors that remain: layout mistakes on photographed and deformed pages, and long-tail content the recognizer rarely sees. Its new...

</details>

<details>
<summary><b>12. Exceeding Structural Pruning for Diffusion Transformers without Training</b> ⭐ 0</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2611.40797) • [📄 arXiv](https://arxiv.org/abs/2611.40797) • [📥 PDF](https://arxiv.org/pdf/2611.40797)

**💻 Code:** [⭐ Code](https://github.com/huggingface)

> Hi everyone! We introduce XSP, a framework for structurally compressing pretrained diffusion transformers without gradient-based fine-tuning or distillation. XSP combines architecture-aware pruning with calibration-based local weight reconstructio...

</details>

<details>
<summary><b>13. GRAVITY: Physically Grounded Audio-Visual Object Removal</b> ⭐ 10</summary>

<br/>

**👥 Authors:** Saksham Singh Kushwaha, Kai Wang, Weiguo Pian, ytian92, ZijunCui

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.00215) • [📄 arXiv](https://arxiv.org/abs/2612.00215) • [📥 PDF](https://arxiv.org/pdf/2612.00215)

**💻 Code:** [⭐ Code](https://github.com/huggingface) • [⭐ Code](https://github.com/ZijunCui02/GRAVITY)

> For the past 6 months, we have been working on audio simulation in Isaac Sim. We define a new task: Physically Grounded Audio-Visual Object Removal, which requires a model to remove an object and rewrite the consequences of the removal. We use onl...

</details>

<details>
<summary><b>14. MemE-WAM: Memory-Efficient World Action Models with Multiscale Context and Latent Transition Supervision</b> ⭐ 0</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.03426) • [📄 arXiv](https://arxiv.org/abs/2612.03426) • [📥 PDF](https://arxiv.org/pdf/2612.03426)

**💻 Code:** [⭐ Code](https://github.com/huggingface)

> MemE-WAM combines multiscale visual context with training-only latent transition supervision for efficient long-term memory modeling, achieving state-of-the-art success rates of 87.0% on RMBench and 69.5% on RoboMME, with an optimized inference la...

</details>

<details>
<summary><b>15. VideoBanana: Agentic Multi-Turn Conversational Video Editing</b> ⭐ 2</summary>

<br/>

**👥 Authors:** Ryan A. Rossi, Franck Dernoncourt, Vardhan Dongre, Xiangbo Gao, Jiayi Zhang

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2611.35928) • [📄 arXiv](https://arxiv.org/abs/2611.35928) • [📥 PDF](https://arxiv.org/pdf/2611.35928)

**💻 Code:** [⭐ Code](https://github.com/huggingface) • [⭐ Code](https://github.com/taco-group/VideoBanana)

> No abstract available.

</details>

<details>
<summary><b>16. Open-OmniCoach: Evidence-Enhanced Trajectory Learning for Omni Video Agents</b> ⭐ 10</summary>

<br/>

**👥 Authors:** Zhaoxiang Zhang, Haiquan Wen, Haochen Wang, Xiangtai Li, maxLWSv2

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2611.31891) • [📄 arXiv](https://arxiv.org/abs/2611.31891) • [📥 PDF](https://arxiv.org/pdf/2611.31891)

**💻 Code:** [⭐ Code](https://github.com/huggingface) • [⭐ Code](https://github.com/Open-OmniCoach/omnicoach)

> Hi everyone! We're excited to share Open-OmniCoach , an open framework for training evidence-seeking omni (audio-visual) video agents that actively find, connect, and correct evidence across long videos. Highlights Active Multi-Span Omni-Perceptio...

</details>

<details>
<summary><b>17. DexUnison: A Benchmark and Automated Data Engine for Dexterous Manipulation</b> ⭐ 0</summary>

<br/>

**👥 Authors:** Shuhan Fang, Zhenwei Wu, Naiyu Fang, Haiyang Sun, Zhongjin Luo

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.03165) • [📄 arXiv](https://arxiv.org/abs/2612.03165) • [📥 PDF](https://arxiv.org/pdf/2612.03165)

**💻 Code:** [⭐ Code](https://github.com/huggingface)

> The project page is available at https://dexunison.github.io/

</details>

<details>
<summary><b>18. VERVE: Verified Visual Search</b> ⭐ 2</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.00589) • [📄 arXiv](https://arxiv.org/abs/2612.00589) • [📥 PDF](https://arxiv.org/pdf/2612.00589)

**💻 Code:** [⭐ Code](https://github.com/ExplainableML/verve) • [⭐ Code](https://github.com/huggingface)

> Visual search training can teach VLMs to hallucinate. We find that leading visual search methods improve fine-grained perception but become worse at recognizing when the queried target doesn’t exist, even underperforming their own base models. We ...

</details>

<details>
<summary><b>19. Crashtral: A Foundation Model for Full-Vehicle Crash Simulation</b> ⭐ 0</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.04257) • [📄 arXiv](https://arxiv.org/abs/2612.04257) • [📥 PDF](https://arxiv.org/pdf/2612.04257)

**💻 Code:** [⭐ Code](https://github.com/huggingface)

> No abstract available.

</details>

<details>
<summary><b>20. Do AI Assistants Fetch Empty Pages More? A Pre-Specified Log Study of ChatGPT-User Fetches, Referred Visits and Index Crawls on a Long-Tail Site</b> ⭐ 0</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2611.41860) • [📄 arXiv](https://arxiv.org/abs/2611.41860) • [📥 PDF](https://arxiv.org/pdf/2611.41860)

**💻 Code:** [⭐ Code](https://github.com/huggingface)

> Site owners see two separate events in their logs: an AI assistant fetching a page for a user (ChatGPT-User), and a person arriving from the assistant. Prior work counts one or the other. We follow both on the same pages: tens of thousands of YouT...

</details>

<details>
<summary><b>21. Radio2Map: Reading 3D Cities from Sparse Radio Measurements with an Image Editor</b> ⭐ 0</summary>

<br/>

**👥 Authors:** Chau Yuen, Yiyang Zhu, Xin Li

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.03464) • [📄 arXiv](https://arxiv.org/abs/2612.03464) • [📥 PDF](https://arxiv.org/pdf/2612.03464)

**💻 Code:** [⭐ Code](https://github.com/huggingface)

> Project page: https://lixin.ai/Radio2Map/

</details>

<details>
<summary><b>22. Simulate, Render, Measure: A Video Generation Agent That Measures Its Own Physics</b> ⭐ 0</summary>

<br/>

**👥 Authors:** Jia-Wang Bian, Wei Chow, Hao Jiang, Yuchen Xie, Xin Li

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.03471) • [📄 arXiv](https://arxiv.org/abs/2612.03471) • [📥 PDF](https://arxiv.org/pdf/2612.03471)

**💻 Code:** [⭐ Code](https://github.com/huggingface)

> Project page: https://lixin.ai/PhysVideo/

</details>

<details>
<summary><b>23. PROPS: Can Visual Generators Keep the Current Look of a Prop?</b> ⭐ 0</summary>

<br/>

**👥 Authors:** Zefeng Zhang, Yiqian Zhang, Keyan Zhou, Dianyi Wang, Xiangzhao Hao

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2611.29665) • [📄 arXiv](https://arxiv.org/abs/2611.29665) • [📥 PDF](https://arxiv.org/pdf/2611.29665)

**💻 Code:** [⭐ Code](https://github.com/huggingface)

> Swap a prop two shots ago, then ask a visual generator what happens next without restating how that prop looks. Closed image generators execute the new action on 87.5% to 89.4% of sides yet score only 39.3% to 50.4% overall. On PROPS, 2,257 pairs ...

</details>

<details>
<summary><b>24. AnyH: One Action-Chunking Policy for Any Execution Horizon</b> ⭐ 1</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.04360) • [📄 arXiv](https://arxiv.org/abs/2612.04360) • [📥 PDF](https://arxiv.org/pdf/2612.04360)

**💻 Code:** [⭐ Code](https://github.com/huggingface) • [⭐ Code](https://github.com/Enderfga/AnyH)

> AnyH makes the execution horizon of an action-chunking policy a runtime input. One set of weights generates a chunk for any horizon in [2, 32] in a single network pass, including horizons never seen in training, so a controller can lengthen the ho...

</details>

<details>
<summary><b>25. Characterizing Latent Reasoning Dynamics in LLMs</b> ⭐ 0</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.02425) • [📄 arXiv](https://arxiv.org/abs/2612.02425) • [📥 PDF](https://arxiv.org/pdf/2612.02425)

**💻 Code:** [⭐ Code](https://github.com/huggingface)

> We characterize the latent computational dynamics underlying CoT reasoning in LLMs, bridging the gap between autoregressive token generation and looped latent reasoning. Through this lens, we study how reasoning trajectories evolve, how they relat...

</details>

<details>
<summary><b>26. Supervise Relations, Not Answers: Relational State Identification for Spatial World Models</b> ⭐ 0</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2611.41228) • [📄 arXiv](https://arxiv.org/abs/2611.41228) • [📥 PDF](https://arxiv.org/pdf/2611.41228)

**💻 Code:** [⭐ Code](https://github.com/huggingface)

> Spatial answers do not uniquely determine the world they describe: two visual histories can agree on when a sink and a plant appeared together but not on which way the observer turned. Trained on one answer at a time, a model can therefore merge h...

</details>

<details>
<summary><b>27. Pattern Recognition of Battery Material Dynamics in Global Trade Data</b> ⭐ 0</summary>

<br/>

**👥 Authors:** Muhammad Sukri Bin Ramli

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.02530) • [📄 arXiv](https://arxiv.org/abs/2612.02530) • [📥 PDF](https://arxiv.org/pdf/2612.02530)

**💻 Code:** [⭐ Code](https://github.com/huggingface)

> Rapid industrial electrification has reorganized global trade in lithium, cobalt, nickel, graphite, manganese, and finished lithium-ion accumulators into a tightly coupled, multi-tier network. Integrating 157,608 annual bilateral trade flows (2017...

</details>

---

## 📅 Historical Archives

### 📊 Quick Access

| Type | Link | Papers |
|------|------|--------|
| 🕐 Latest | [`latest.json`](data/latest.json) | 27 |
| 📅 Today | [`2026-12-03.json`](data/daily/2026-12-03.json) | 27 |
| 📆 This Week | [`2026-W48.json`](data/weekly/2026-W48.json) | 180 |
| 🗓️ This Month | [`2026-12.json`](data/monthly/2026-12.json) | 119 |

### 📜 Recent Days

| Date | Papers | Link |
|------|--------|------|
| 📌 2026-12-03 | 27 | [View JSON](data/daily/2026-12-03.json) |
| 📄 2026-12-02 | 92 | [View JSON](data/daily/2026-12-02.json) |
| 📄 2026-11-30 | 61 | [View JSON](data/daily/2026-11-30.json) |
| 📄 2026-11-29 | 22 | [View JSON](data/daily/2026-11-29.json) |
| 📄 2026-11-28 | 22 | [View JSON](data/daily/2026-11-28.json) |
| 📄 2026-11-27 | 19 | [View JSON](data/daily/2026-11-27.json) |

### 📚 Weekly Archives

| Week | Papers | Link |
|------|--------|------|
| 📅 2026-W48 | 180 | [View JSON](data/weekly/2026-W48.json) |
| 📅 2026-W47 | 247 | [View JSON](data/weekly/2026-W47.json) |
| 📅 2026-W46 | 268 | [View JSON](data/weekly/2026-W46.json) |
| 📅 2026-W45 | 193 | [View JSON](data/weekly/2026-W45.json) |

### 🗂️ Monthly Archives

| Month | Papers | Link |
|------|--------|------|
| 🗓️ 2026-12 | 119 | [View JSON](data/monthly/2026-12.json) |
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
