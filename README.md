<div align="center">

# 🤖 Daily HuggingFace AI Papers

### 📊 Your Automated AI Research Companion

> **Never miss groundbreaking AI research again!** Get daily updates on the hottest papers from HuggingFace, automatically curated and archived. Perfect for researchers, ML engineers, and AI enthusiasts. 🔥

[![Update Daily](https://img.shields.io/badge/Update-Daily-brightgreen?style=for-the-badge&logo=github-actions)](https://github.com/AtharvaDomale/Daily-HuggingFace-AI-Papers/actions)
[![Papers Today](https://img.shields.io/badge/Papers%20Today-43-blue?style=for-the-badge&logo=arxiv)](data/latest.json)
[![Total Papers](https://img.shields.io/badge/Total%20Papers-11511+-orange?style=for-the-badge&logo=academia)](data/)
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
<td align="center"><b>📄 Today</b><br/><font size="5">43</font><br/>papers</td>
<td align="center"><b>📅 This Week</b><br/><font size="5">110</font><br/>papers</td>
<td align="center"><b>📆 This Month</b><br/><font size="5">1119</font><br/>papers</td>
<td align="center"><b>🗄️ Total Archive</b><br/><font size="5">11511+</font><br/>papers</td>
</tr>
</table>

**Last Updated:** December 23, 2026

---

## 🔥 Today's Trending Papers

> Latest AI research papers from HuggingFace Papers, updated daily

<details>
<summary><b>1. WorkX: A Privacy-first and Cost-efficient AI Assistant</b> ⭐ 50</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.36899) • [📄 arXiv](https://arxiv.org/abs/2612.36899) • [📥 PDF](https://arxiv.org/pdf/2612.36899)

**💻 Code:** [⭐ Code](https://github.com/AMAP-ML/WorkX) • [⭐ Code](https://github.com/huggingface)

> WorkX: A Privacy-first and Cost-efficient AI Assistant Github: https://github.com/AMAP-ML/WorkX Website: https://workx-app.pages.dev

</details>

<details>
<summary><b>2. MiniSkydive: Exploring Open-Source Full-Duplex Agents for Real-Time Computer Use and Interaction</b> ⭐ 701</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.35593) • [📄 arXiv](https://arxiv.org/abs/2612.35593) • [📥 PDF](https://arxiv.org/pdf/2612.35593)

**💻 Code:** [⭐ Code](https://github.com/MiG-NJU/MiniSkydive) • [⭐ Code](https://github.com/MiG-NJU/MiniSkydive/tree/main/skydive-arena) • [⭐ Code](https://github.com/huggingface)

> MiniSkydive: Exploring Open-Source Full-Duplex Agents for Real-Time Computer Use and Interaction Code: https://github.com/MiG-NJU/MiniSkydive arXiv: https://arxiv.org/pdf/2612.35593 Sky-Arena: https://github.com/MiG-NJU/MiniSkydive/tree/main/skydi...

</details>

<details>
<summary><b>3. Do as SIMON Says: Agentic Self-Improving Motion Synthesis for Humanoid Robots</b> ⭐ 0</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.35514) • [📄 arXiv](https://arxiv.org/abs/2612.35514) • [📥 PDF](https://arxiv.org/pdf/2612.35514)

**💻 Code:** [⭐ Code](https://github.com/huggingface)

> Do as SIMON Says: Agentic Self-Improving Motion Synthesis for Humanoid Robots Project page: https://simon-agentic-humanoid.github.io/ Blog: https://runpeidong.web.illinois.edu/blog/simon/index.html

</details>

<details>
<summary><b>4. AstraBrain-Agent: Real-Time Agentic Robotics for Concurrent Human Interaction and Standing Roles</b> ⭐ 0</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.30173) • [📄 arXiv](https://arxiv.org/abs/2612.30173) • [📥 PDF](https://arxiv.org/pdf/2612.30173)

**💻 Code:** [⭐ Code](https://github.com/huggingface)

> Can a robot reply while it plans? Imagine a robot welcoming visitors at a storefront. Someone asks a question while the robot is deciding whom to approach next. Should they have to wait for that plan to finish? In AstraBrain-Agent, one part of the...

</details>

<details>
<summary><b>5. Looping Can Improve LLM Self-Assessment</b> ⭐ 1</summary>

<br/>

**👥 Authors:** Jiafeng Guo, Sunhao Dai, kepingbi, StudentTang, Shiyunee

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.36998) • [📄 arXiv](https://arxiv.org/abs/2612.36998) • [📥 PDF](https://arxiv.org/pdf/2612.36998)

**💻 Code:** [⭐ Code](https://github.com/ShiyuNee/LoopConf) • [⭐ Code](https://github.com/huggingface)

> No abstract available.

</details>

<details>
<summary><b>6. BeyondDRC: Stress-Testing LLM Agents Against Human Experts in Analog IC Layout</b> ⭐ 8</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.35410) • [📄 arXiv](https://arxiv.org/abs/2612.35410) • [📥 PDF](https://arxiv.org/pdf/2612.35410)

**💻 Code:** [⭐ Code](https://github.com/LiixTT/BeyondDRC) • [⭐ Code](https://github.com/huggingface)

> A new benchmark evaluates LLM-generated analog circuit layouts beyond basic verification, showing that most passing layouts still degrade under physical stress tests, while concise guidelines reduce these losses more effectively than visual feedba...

</details>

<details>
<summary><b>7. Nested-MoE: Learning a Model Family Across Memory Budgets from One Pretrained MoE</b> ⭐ 8</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.37744) • [📄 arXiv](https://arxiv.org/abs/2612.37744) • [📥 PDF](https://arxiv.org/pdf/2612.37744)

**💻 Code:** [⭐ Code](https://github.com/Transl9/Nested-MoE) • [⭐ Code](https://github.com/huggingface)

> Nested-MoE adapts one pretrained mixture-of-experts model to many memory budgets in a single training run. At export time, choose how many experts to keep per layer. Each token still activates the same number of experts.

</details>

<details>
<summary><b>8. RwR: Reconstructing High-Resolution Features without Reconstruction Loss</b> ⭐ 5</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.36271) • [📄 arXiv](https://arxiv.org/abs/2612.36271) • [📥 PDF](https://arxiv.org/pdf/2612.36271)

**💻 Code:** [⭐ Code](https://github.com/2minkyulee/RwR) • [⭐ Code](https://github.com/huggingface)

> Project Page: https://2minkyulee.github.io/RwR-ProjectPage/

</details>

<details>
<summary><b>9. AlienLab: Discovering Counterfactual Scientific Laws through Visually Grounded Experimentation</b> ⭐ 0</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.37602) • [📄 arXiv](https://arxiv.org/abs/2612.37602) • [📥 PDF](https://arxiv.org/pdf/2612.37602)

**💻 Code:** [⭐ Code](https://github.com/AlienLab-Bench/AlienLab) • [⭐ Code](https://github.com/huggingface)

> We built AlienLab around one question: if the laws of nature changed, could an AI agent discover the new ones? AlienLab has 116 ray-traced 3D laboratories in physics, chemistry, biology and earth science. Each of its 348 instances replaces one to ...

</details>

<details>
<summary><b>10. AuroRUA: Training VLMs into Open-Source Robot-Use Agents with Reflective Fine-Tuning</b> ⭐ 1</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.31345) • [📄 arXiv](https://arxiv.org/abs/2612.31345) • [📥 PDF](https://arxiv.org/pdf/2612.31345)

**💻 Code:** [⭐ Code](https://github.com/ruili3/auro-rua) • [⭐ Code](https://github.com/huggingface)

> Can a robot policy trained entirely in simulation generalize to the real world and across different robot embodiments? We introduce AuroRUA, a generalist robot-use agent built by post-training an open-source Qwen vision-language model with a prope...

</details>

<details>
<summary><b>11. VOVR: Effective Vision-Only Video Restoration</b> ⭐ 26</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.37737) • [📄 arXiv](https://arxiv.org/abs/2612.37737) • [📥 PDF](https://arxiv.org/pdf/2612.37737)

**💻 Code:** [⭐ Code](https://github.com/PolyU-VCLab/VOVR) • [⭐ Code](https://github.com/yjsunnn/Awesome-video-super-resolution-diffusion) • [⭐ Code](https://github.com/huggingface)

> VOVR is a vision-only video restoration framework that learns generative priors directly from visual data, achieving high-quality and temporally consistent video restoration in a single diffusion step without relying on pretrained text-to-image or...

</details>

<details>
<summary><b>12. Scene-to-Scene Translation in 3D with Video Generative Priors</b> ⭐ 3</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.36757) • [📄 arXiv](https://arxiv.org/abs/2612.36757) • [📥 PDF](https://arxiv.org/pdf/2612.36757)

**💻 Code:** [⭐ Code](https://github.com/yuhengliu02/scene-to-scene) • [⭐ Code](https://github.com/huggingface)

> Scene-to-Scene Translation in 3D With brush and ink, painters of old captured the changing seasons, revealing the countless faces of a single landscape through spring, summer, autumn, and winter. Today, we seek to bring that same richness of trans...

</details>

<details>
<summary><b>13. States Before Pixels: Large-scale Text-to-Video Generation in Representation Space</b> ⭐ 22</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.35523) • [📄 arXiv](https://arxiv.org/abs/2612.35523) • [📥 PDF](https://arxiv.org/pdf/2612.35523)

**💻 Code:** [⭐ Code](https://github.com/KlingAIResearch/WorldFlow) • [⭐ Code](https://github.com/huggingface)

> Hi everyone! Sharing our recent work : States Before Pixels: Large-scale Text-to-Video Generation in Representation Space (ICLR 2027). We ask whether large-scale, open-domain text-to-video generation can be done directly in the native representati...

</details>

<details>
<summary><b>14. Exploiting Complementary Item Information for Generative Recommendation</b> ⭐ 0</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.35385) • [📄 arXiv](https://arxiv.org/abs/2612.35385) • [📥 PDF](https://arxiv.org/pdf/2612.35385)

**💻 Code:** [⭐ Code](https://github.com/FuCongResearchSquad/CVGR2) • [⭐ Code](https://github.com/huggingface)

> Semantic IDs (SIDs) compress continuous item representations into discrete codes for generative recommendation. However, relying solely on a single SID limits the information available for prediction in two respects: a single SID space struggles t...

</details>

<details>
<summary><b>15. ProxyEditor: Learning Task-Agnostic Video Editing via Edit-Local Executable 3D Proxies</b> ⭐ 3</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.10888) • [📄 arXiv](https://arxiv.org/abs/2612.10888) • [📥 PDF](https://arxiv.org/pdf/2612.10888)

**💻 Code:** [⭐ Code](https://github.com/Yuanhong-Zheng/proxyeditor) • [⭐ Code](https://github.com/huggingface)

> ProxyEditor separates video-editing planning from rendering. A multimodal agent writes executable 3D code to represent the requested change in motion, timing, or geometry. The rendered proxy guides a video generator while preserving the source vid...

</details>

<details>
<summary><b>16. Understanding the "Recursive" in Recursive Self-Improvement: Lessons from Automated Kernel Optimization</b> ⭐ 0</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.33075) • [📄 arXiv](https://arxiv.org/abs/2612.33075) • [📥 PDF](https://arxiv.org/pdf/2612.33075)

**💻 Code:** [⭐ Code](https://github.com/huggingface)

> Can a coding agent improve the way it improves code? RSI-Kernel explores recursive self-improvement through automated kernel optimization. An agent learns 16 search rules from three kernels, uses them to guide new experiments, and rewrites those v...

</details>

<details>
<summary><b>17. Benchmarking Multi-Teacher On-Policy Distillation for Practical Capability Consolidation</b> ⭐ 4</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.36522) • [📄 arXiv](https://arxiv.org/abs/2612.36522) • [📥 PDF](https://arxiv.org/pdf/2612.36522)

**💻 Code:** [⭐ Code](https://github.com/aim-uofa/MOPD-Bench) • [⭐ Code](https://github.com/huggingface)

> Hi everyone! 👋 Co-author here — excited to share our new paper, Benchmarking Multi-Teacher On-Policy Distillation for Practical Capability Consolidation ! In LLM post-training, multi-teacher on-policy distillation (MOPD) is widely adopted in indus...

</details>

<details>
<summary><b>18. Video-CER: Annotation-Free Grounded Video Understanding via Counterfactual Evidence Rewards</b> ⭐ 0</summary>

<br/>

**👥 Authors:** Hong Xu, Elias Stengel-Eskin, Melodramas, yeyaotao

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.16076) • [📄 arXiv](https://arxiv.org/abs/2612.16076) • [📥 PDF](https://arxiv.org/pdf/2612.16076)

**💻 Code:** [⭐ Code](https://github.com/huggingface)

> Video-CER: Annotation-Free Grounded Video Understanding via Counterfactual Evidence Rewards

</details>

<details>
<summary><b>19. Decentralized Agent Swarms: How Do Agents Communicate and Coordinate?</b> ⭐ 0</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.31265) • [📄 arXiv](https://arxiv.org/abs/2612.31265) • [📥 PDF](https://arxiv.org/pdf/2612.31265)

**💻 Code:** [⭐ Code](https://github.com/huggingface)

> Hi everyone! 👋 I'm one of the authors of this paper. When eight AI agents outperform one, how much of the gain comes from working together, and how much from exploring more ideas in parallel? We studied decentralized agent swarms across four model...

</details>

<details>
<summary><b>20. Mira-Action: Canonical Visual Action Maps for Robotic World Models</b> ⭐ 0</summary>

<br/>

**👥 Authors:** Rui Wang, Zehuan Huang, Yang-Tian Sun, Tianjia Liu, ZeyuanHE

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.36781) • [📄 arXiv](https://arxiv.org/abs/2612.36781) • [📥 PDF](https://arxiv.org/pdf/2612.36781)

**💻 Code:** [⭐ Code](https://github.com/huggingface)

> Mira-Action, a visual action representation that expresses robot motion as sequences of pixel-aligned canonical coordinate maps (CCMs).

</details>

<details>
<summary><b>21. PostTrainBench-Pro: How Well Can AI Agents Post-Train Domain-Level Capabilities under Controlled Compute?</b> ⭐ 0</summary>

<br/>

**👥 Authors:** Yongchao Chen, Yuanning Feng, jiarx, zx10086

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.33171) • [📄 arXiv](https://arxiv.org/abs/2612.33171) • [📥 PDF](https://arxiv.org/pdf/2612.33171)

**💻 Code:** [⭐ Code](https://github.com/jiaruixuan/PostTrainBench-Pro) • [⭐ Code](https://github.com/huggingface)

> While the original PostTrainBench pioneered autonomous LLM post-training by AI agents, real-world post-training faces three practical evaluation gaps: single-benchmark optimization fails to capture true domain capability, wall-clock budgets confla...

</details>

<details>
<summary><b>22. Contrastive Self-Distillation from User Feedback</b> ⭐ 3</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.35151) • [📄 arXiv](https://arxiv.org/abs/2612.35151) • [📥 PDF](https://arxiv.org/pdf/2612.35151)

**💻 Code:** [⭐ Code](https://github.com/bebr2/CoSD) • [⭐ Code](https://github.com/huggingface)

> Hi everyone! We are excited to share our ICLR 2027 paper, CoSD: Contrastive Self-Distillation from User Feedback ! 🔗 Code (minimal standalone training script) : https://github.com/bebr2/CoSD 🔍 The Hidden Confound in Feedback Self-Distillation Depl...

</details>

<details>
<summary><b>23. RepeatMem: Scope-Aware Retrieval for Scope-Complete Queries in Long-Horizon Agent Memory</b> ⭐ 1</summary>

<br/>

**👥 Authors:** Min-Soo Kim, asho1

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.34253) • [📄 arXiv](https://arxiv.org/abs/2612.34253) • [📥 PDF](https://arxiv.org/pdf/2612.34253)

**💻 Code:** [⭐ Code](https://github.com/asmath472/RepeatMem) • [⭐ Code](https://github.com/huggingface)

> Hi everyone! I'm one of the authors of RepeatMem . The Problem In long-horizon agent memory, scope-complete queries (like aggregations or knowledge updates) are surprisingly brittle: missing even a single relevant session can flip the final answer...

</details>

<details>
<summary><b>24. When the Model Holds the Scalpel: Breaking and Locking LLM Alignment in Weight Space</b> ⭐ 0</summary>

<br/>

**👥 Authors:** Yuanda Xu, Baiyang Dai

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.35476) • [📄 arXiv](https://arxiv.org/abs/2612.35476) • [📥 PDF](https://arxiv.org/pdf/2612.35476)

**💻 Code:** [⭐ Code](https://github.com/huggingface)

> WSP Safety

</details>

<details>
<summary><b>25. EgoUniVerse: Unified Egocentric World Modeling via Video-Like Embodied Representations</b> ⭐ 2</summary>

<br/>

**👥 Authors:** Hyunsoo Cha, Taeksoo Kim, Shengze Wang, Byungjun Kim, Kyungwon Cho

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.37754) • [📄 arXiv](https://arxiv.org/abs/2612.37754) • [📥 PDF](https://arxiv.org/pdf/2612.37754)

**💻 Code:** [⭐ Code](https://github.com/KyungWonCho/EgoUniVerse) • [⭐ Code](https://github.com/huggingface)

> We trained an egocentric video model that can also generate and capture the wearer's full-body motion! Meet EgoUniVerse: a unified world model for video, camera, and body motion. No head pose. No initial body pose. Just a video, or a frame + promp...

</details>

<details>
<summary><b>26. VS-Code Bench: Evaluating Coding Agents as General-Purpose Visual Problem Solvers</b> ⭐ 0</summary>

<br/>

**👥 Authors:** Jin Wang, Xing Wang, Junhao Zhou, Yatai Li, WaltonFuture

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.34255) • [📄 arXiv](https://arxiv.org/abs/2612.34255) • [📥 PDF](https://arxiv.org/pdf/2612.34255)

**💻 Code:** [⭐ Code](https://github.com/Zed-deZ/VS-Code-Bench) • [⭐ Code](https://github.com/huggingface)

> To study how well coding agents turn reasoning into visual outputs through code, we introduce ViSual-Code Bench (VS-Code Bench), extending multimodal evaluation beyond visual understanding to visual production and pixel-level prediction.

</details>

<details>
<summary><b>27. Whole-Body Coordination in Mobile Manipulation: When, How, and to What End?</b> ⭐ 2</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.37522) • [📄 arXiv](https://arxiv.org/abs/2612.37522) • [📥 PDF](https://arxiv.org/pdf/2612.37522)

**💻 Code:** [⭐ Code](https://github.com/captain-robotics/mobile-manipulation-survey) • [⭐ Code](https://github.com/huggingface)

> We focus on whole-body coordination, a central problem in mobile manipulation. Body motion shapes what the hands can reach and exert, while physical interaction constrains how the body can move. For example, a good position for reaching a door han...

</details>

<details>
<summary><b>28. Camsistency: Consistent Multi-Trajectory Video Re-Rendering via Training-Free Attention Routing</b> ⭐ 0</summary>

<br/>

**👥 Authors:** Sagie Benaim, Ianir Ideses, Ishay Be'ery, galfiebelman

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.37715) • [📄 arXiv](https://arxiv.org/abs/2612.37715) • [📥 PDF](https://arxiv.org/pdf/2612.37715)

**💻 Code:** [⭐ Code](https://github.com/huggingface)

> A training-free framework re-renders a video along multiple camera trajectories with consistent views by combining a grounding gate and cross-view attention routing on a frozen camera-controlled video diffusion model.

</details>

<details>
<summary><b>29. RUA-Arena: Benchmarking Recursive Self-Improvement for Robot-Use Agents</b> ⭐ 4</summary>

<br/>

**👥 Authors:** Duanyang Du, Fan Feng, Yuxi Wei, Jingyi Zhang, XingwuZhang

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.37516) • [📄 arXiv](https://arxiv.org/abs/2612.37516) • [📥 PDF](https://arxiv.org/pdf/2612.37516)

**💻 Code:** [⭐ Code](https://github.com/xwzhang221/RUA-Arena) • [⭐ Code](https://github.com/huggingface)

> We are excited to share RUA-Arena, a harness-centric benchmark for embodied recursive self-improvement (RSI) in Robot-Use Agents. Across 30 contact-rich single-arm and bimanual task families (539 verified OpenUSD instances, 4 robots, 8 indoor scen...

</details>

<details>
<summary><b>30. Reinforcing Memory-Based Search Agents via Retained-State Credit Assignment</b> ⭐ 2</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.34425) • [📄 arXiv](https://arxiv.org/abs/2612.34425) • [📥 PDF](https://arxiv.org/pdf/2612.34425)

**💻 Code:** [⭐ Code](https://github.com/yfsong00/MemCredit) • [⭐ Code](https://github.com/huggingface)

> ⚽ Meet Messi — teaching search agents what to remember. What if an agent finds the right evidence but forgets it in the very next turn? We introduce Messi (ICLR 2027) , a reinforcement learning framework that rewards search agents for retaining us...

</details>

<details>
<summary><b>31. Knowing That, Knowing How, Not Knowing When: Conditional Knowledge Failures in LLM Reasoning</b> ⭐ 0</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.28209) • [📄 arXiv](https://arxiv.org/abs/2612.28209) • [📥 PDF](https://arxiv.org/pdf/2612.28209)

**💻 Code:** [⭐ Code](https://github.com/huggingface)

> Language models can know a rule and how to use it, yet struggle to tell when it applies. We test this aspect of conditional knowledge across seven families of reasoning tasks. We pair problems where a familiar rule helps with similar ones where it...

</details>

<details>
<summary><b>32. Close encounters: decentralized multi-agent policy learning for contact-rich embodied interaction</b> ⭐ 0</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.37736) • [📄 arXiv](https://arxiv.org/abs/2612.37736) • [📥 PDF](https://arxiv.org/pdf/2612.37736)

**💻 Code:** [⭐ Code](https://github.com/robincourant/close-encounters) • [⭐ Code](https://github.com/huggingface)

> Close Encounters: Decentralized multi-agent policy learning for contact-rich embodied interaction Webpage Github

</details>

<details>
<summary><b>33. VAgentX: Unifying Video Agent Capabilities and Evaluation</b> ⭐ 2</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.37373) • [📄 arXiv](https://arxiv.org/abs/2612.37373) • [📥 PDF](https://arxiv.org/pdf/2612.37373)

**💻 Code:** [⭐ Code](https://github.com/YeyingLab/VAgentX-Bench) • [⭐ Code](https://github.com/huggingface)

> VAgentX is a process-aware benchmark that judges how a video agent works, not just its final film. It is built on 150 original task specifications and repair cases from 30 base films, covering video generation, recovery from injected tool failures...

</details>

<details>
<summary><b>34. Agreement Is Not Alignment: Measuring Shared Divergence in LLM Judge Panels</b> ⭐ 0</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.36354) • [📄 arXiv](https://arxiv.org/abs/2612.36354) • [📥 PDF](https://arxiv.org/pdf/2612.36354)

**💻 Code:** [⭐ Code](https://github.com/huggingface)

> Teams increasingly trust AI judges to decide which models and outputs are good, and they treat agreement between judges as proof. We found that on five of seven benchmarks, an estimated 19–48% of what the judges share isn't explained by human pref...

</details>

<details>
<summary><b>35. Generalization Beyond Coding: An Empirical Comparison of Coding Agents and Purpose-Built Agents</b> ⭐ 0</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.33016) • [📄 arXiv](https://arxiv.org/abs/2612.33016) • [📥 PDF](https://arxiv.org/pdf/2612.33016)

**💻 Code:** [⭐ Code](https://github.com/Orange23334/generalization-beyond-coding) • [⭐ Code](https://github.com/huggingface)

> Hi everyone! 👋 I’m Jiacheng, the first author of this paper. Excited to share our work, accepted at ICLR 2027! 🎉 We started with a simple question: Do we still need purpose-built agents as general coding agents become increasingly capable? We comp...

</details>

<details>
<summary><b>36. Looking Is Not Using: Training-Free LLM Reranking via OV-Circuit Attribution</b> ⭐ 0</summary>

<br/>

**👥 Authors:** Yi Yang, Yixuan Tang

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.34997) • [📄 arXiv](https://arxiv.org/abs/2612.34997) • [📥 PDF](https://arxiv.org/pdf/2612.34997)

**💻 Code:** [⭐ Code](https://github.com/yixuantt/OVHead) • [⭐ Code](https://github.com/huggingface)

> Hi everyone! Happy to share our new work, OVHead. We found that scoring what attention heads actually write toward the answer (OV circuit) works much better for training-free reranking than scoring where they look (QK attention). Code: https://git...

</details>

<details>
<summary><b>37. NeuraTensor: Binary Spikes as the Input of a Selective State-Space Layer, and the Cost of a Narrow Surrogate Gradient</b> ⭐ 0</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.36984) • [📄 arXiv](https://arxiv.org/abs/2612.36984) • [📥 PDF](https://arxiv.org/pdf/2612.36984)

**💻 Code:** [⭐ Code](https://github.com/Neuramorphic/neuratensor) • [⭐ Code](https://github.com/huggingface)

> Hi, author here. NeuraTensor feeds binary spikes from LIF neurons into a selective state-space layer. As released, the spiking model was the worst of the group on Tiny Shakespeare (2.650 bits per byte). Most of that gap came from how the neurons w...

</details>

<details>
<summary><b>38. Context, Not Craft: Situational Context Outweighs Prompting Techniques in LLM Decision Support</b> ⭐ 0</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.36623) • [📄 arXiv](https://arxiv.org/abs/2612.36623) • [📥 PDF](https://arxiv.org/pdf/2612.36623)

**💻 Code:** [⭐ Code](https://github.com/huggingface)

> Author here. I tested what helps more when managers ask an LLM for decision advice: better prompting or more context. Across 1,080 recommendations from three frontier models: About 95 words of situational detail raised decision-process quality by ...

</details>

<details>
<summary><b>39. When Shared Inputs Prevent Heavy Tails from Slowing Model Selection: A Minimax Separation</b> ⭐ 0</summary>

<br/>

**👥 Authors:** zzzth96

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.30107) • [📄 arXiv](https://arxiv.org/abs/2612.30107) • [📥 PDF](https://arxiv.org/pdf/2612.30107)

**💻 Code:** [⭐ Code](https://github.com/TenghanZhong/shared-inputs-es-selection) • [⭐ Code](https://github.com/huggingface)

> Should you compare models on the same inputs, or give each model its own random sample? For tail risk, this choice can change how fast the chosen model's gap to the best one shrinks as you run more evaluations, not just by a constant factor. My IC...

</details>

<details>
<summary><b>40. THIRD-ARC: Diagnosing Perceptual Bottlenecks of LLM Agents in Interactive Games with Unknown Rules</b> ⭐ 0</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.30616) • [📄 arXiv](https://arxiv.org/abs/2612.30616) • [📥 PDF](https://arxiv.org/pdf/2612.30616)

**💻 Code:** [⭐ Code](https://github.com/third-intelligence/THIRD-ARC) • [⭐ Code](https://github.com/huggingface)

> We introduce THIRD-ARC, a framework for evaluating LLM agents' perception of screen changes via their action-selection reports in ARC-AGI-3, a benchmark of interactive games with unknown rules, controls, and goals. Across four models, errors vary ...

</details>

<details>
<summary><b>41. MedTrace: Step-Verifiable Data and Reinforcement Learning for Medical Image Reasoning</b> ⭐ 3</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.36561) • [📄 arXiv](https://arxiv.org/abs/2612.36561) • [📥 PDF](https://arxiv.org/pdf/2612.36561)

**💻 Code:** [⭐ Code](https://github.com/csyifan/medtrace) • [⭐ Code](https://github.com/huggingface)

> Excited to share MedTrace, our latest work from the MBZUAI GenMI Lab! 🚀 The MedTrace Family includes four models, MedTrace-4B, MedTrace-9B, MedTrace-4B-Next, and MedTrace-9B-Next, along with the MedTrace-Data training dataset. Medical imaging reas...

</details>

<details>
<summary><b>42. RenderWeave: Toward Texture-Free Games through Object-Centric Neural Rendering</b> ⭐ 0</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.35623) • [📄 arXiv](https://arxiv.org/abs/2612.35623) • [📥 PDF](https://arxiv.org/pdf/2612.35623)

**💻 Code:** [⭐ Code](https://github.com/huggingface)

> Can games skip hand-made textures? RenderWeave is a neural renderer that takes the structure (depth and object IDs) straight from the engine and the appearance from a separate image reference for each object. Object-routed attention: each object a...

</details>

<details>
<summary><b>43. Plans, Not Positions: Discrete Step Codes as Compact, Editable Text Latents</b> ⭐ 0</summary>

<br/>

**👥 Authors:** Amit Sheth, Vasu Sharma, Soumyadeep Nag, tbhmohit

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.34680) • [📄 arXiv](https://arxiv.org/abs/2612.34680) • [📥 PDF](https://arxiv.org/pdf/2612.34680)

**💻 Code:** [⭐ Code](https://github.com/huggingface)

> Concept models first write a compact latent that fixes what an answer will say, then decode it into text. They are usually judged on the final text, so you cannot tell a bad latent from a bad generator. We measure the latent on its own: how many b...

</details>

---

## 📅 Historical Archives

### 📊 Quick Access

| Type | Link | Papers |
|------|------|--------|
| 🕐 Latest | [`latest.json`](data/latest.json) | 43 |
| 📅 Today | [`2026-12-23.json`](data/daily/2026-12-23.json) | 43 |
| 📆 This Week | [`2026-W51.json`](data/weekly/2026-W51.json) | 110 |
| 🗓️ This Month | [`2026-12.json`](data/monthly/2026-12.json) | 1119 |

### 📜 Recent Days

| Date | Papers | Link |
|------|--------|------|
| 📌 2026-12-23 | 43 | [View JSON](data/daily/2026-12-23.json) |
| 📄 2026-12-22 | 40 | [View JSON](data/daily/2026-12-22.json) |
| 📄 2026-12-21 | 27 | [View JSON](data/daily/2026-12-21.json) |
| 📄 2026-12-20 | 58 | [View JSON](data/daily/2026-12-20.json) |
| 📄 2026-12-19 | 58 | [View JSON](data/daily/2026-12-19.json) |
| 📄 2026-12-18 | 45 | [View JSON](data/daily/2026-12-18.json) |
| 📄 2026-12-17 | 31 | [View JSON](data/daily/2026-12-17.json) |

### 📚 Weekly Archives

| Week | Papers | Link |
|------|--------|------|
| 📅 2026-W51 | 110 | [View JSON](data/weekly/2026-W51.json) |
| 📅 2026-W50 | 317 | [View JSON](data/weekly/2026-W50.json) |
| 📅 2026-W49 | 383 | [View JSON](data/weekly/2026-W49.json) |
| 📅 2026-W48 | 370 | [View JSON](data/weekly/2026-W48.json) |

### 🗂️ Monthly Archives

| Month | Papers | Link |
|------|--------|------|
| 🗓️ 2026-12 | 1119 | [View JSON](data/monthly/2026-12.json) |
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
