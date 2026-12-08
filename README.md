<div align="center">

# 🤖 Daily HuggingFace AI Papers

### 📊 Your Automated AI Research Companion

> **Never miss groundbreaking AI research again!** Get daily updates on the hottest papers from HuggingFace, automatically curated and archived. Perfect for researchers, ML engineers, and AI enthusiasts. 🔥

[![Update Daily](https://img.shields.io/badge/Update-Daily-brightgreen?style=for-the-badge&logo=github-actions)](https://github.com/AtharvaDomale/Daily-HuggingFace-AI-Papers/actions)
[![Papers Today](https://img.shields.io/badge/Papers%20Today-63-blue?style=for-the-badge&logo=arxiv)](data/latest.json)
[![Total Papers](https://img.shields.io/badge/Total%20Papers-10862+-orange?style=for-the-badge&logo=academia)](data/)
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
<td align="center"><b>📄 Today</b><br/><font size="5">63</font><br/>papers</td>
<td align="center"><b>📅 This Week</b><br/><font size="5">113</font><br/>papers</td>
<td align="center"><b>📆 This Month</b><br/><font size="5">422</font><br/>papers</td>
<td align="center"><b>🗄️ Total Archive</b><br/><font size="5">10862+</font><br/>papers</td>
</tr>
</table>

**Last Updated:** December 08, 2026

---

## 🔥 Today's Trending Papers

> Latest AI research papers from HuggingFace Papers, updated daily

<details>
<summary><b>1. Vidu S3: Real-Time Interaction, Editing, and Code-Driven Gaming</b> ⭐ 724</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.05429) • [📄 arXiv](https://arxiv.org/abs/2612.05429) • [📥 PDF](https://arxiv.org/pdf/2612.05429)

**💻 Code:** [⭐ Code](https://github.com/huggingface) • [⭐ Code](https://github.com/shengshu-ai/Vidu-S3)

> We present Vidu S3, a family of models for character interaction, video editing, and code-driven gaming. The model weights are available on Hugging Face ( https://huggingface.co/GensPI/Vidu-S3 ) and the code on GitHub ( https://github.com/shengshu...

</details>

<details>
<summary><b>2. Levels of Embodied Intelligence: A Vision and Roadmap toward Self-Evolving Robots</b> ⭐ 8</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.05701) • [📄 arXiv](https://arxiv.org/abs/2612.05701) • [📥 PDF](https://arxiv.org/pdf/2612.05701)

**💻 Code:** [⭐ Code](https://github.com/huggingface) • [⭐ Code](https://github.com/Roban-AI/levels-of-embodied-intelligence)

> LoEI defines six levels for how deployed robots acquire and retain capability—from programmed control (L0) to improving how future learning works (L5)—reported alongside task breadth. A retained update counts only when held-out jobs across operati...

</details>

<details>
<summary><b>3. Seoul Drive Model: Turning Real-World Streets into Programmable Driving Worlds</b> ⭐ 10</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.11222) • [📄 arXiv](https://arxiv.org/abs/2612.11222) • [📥 PDF](https://arxiv.org/pdf/2612.11222)

**💻 Code:** [⭐ Code](https://github.com/huggingface) • [⭐ Code](https://github.com/naver-ai/seoul-drive-model)

> For world models of real cities, grounding has so far covered only appearance, by conditioning video generation on street-view images. Yet signal changes, traffic flows, and the reactions of drivers to one another never appear in a static street-v...

</details>

<details>
<summary><b>4. LoopMax: Aggressive Speculative Decoding for Looped Transformers</b> ⭐ 5</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.11533) • [📄 arXiv](https://arxiv.org/abs/2612.11533) • [📥 PDF](https://arxiv.org/pdf/2612.11533)

**💻 Code:** [⭐ Code](https://github.com/huggingface) • [⭐ Code](https://github.com/haiquanlu/LoopMax)

> Looped Transformers reach strong quality with few parameters by reusing the same blocks across many recurrent depths, but that recurrence makes every generated token expensive. LoopMax turns the recurrence into an advantage for speculative decodin...

</details>

<details>
<summary><b>5. ManyUp: Multi-View Any Feature Upsampling</b> ⭐ 8</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.10935) • [📄 arXiv](https://arxiv.org/abs/2612.10935) • [📥 PDF](https://arxiv.org/pdf/2612.10935)

**💻 Code:** [⭐ Code](https://github.com/huggingface) • [⭐ Code](https://github.com/cvlab-kaist/ManyUp)

> Lifting 2D features from pretrained visual foundation models (VFMs) onto reconstructed 3D geometry is a compelling paradigm for open-world 3D scene understanding, yet it faces two tightly coupled challenges: coarse patch resolution and cross-view ...

</details>

<details>
<summary><b>6. UniGaussianGPT: Unified Autoregressive Understanding and Generation of Composable 3D Gaussian Scenes</b> ⭐ 26</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.07585) • [📄 arXiv](https://arxiv.org/abs/2612.07585) • [📥 PDF](https://arxiv.org/pdf/2612.07585)

**💻 Code:** [⭐ Code](https://github.com/AresCheah/UniGaussianGPT) • [⭐ Code](https://github.com/huggingface)

> project page： https://aresxie.top/unigaussiangpt/

</details>

<details>
<summary><b>7. ReEmbody: Cross-Embodiment Robot Learning via Zero-Shot Data Transfer</b> ⭐ 15</summary>

<br/>

**👥 Authors:** Shilong Li, Quanwei Zhang, Yintianrun Zhang, Guodong Lv, Yichen Liu

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.11007) • [📄 arXiv](https://arxiv.org/abs/2612.11007) • [📥 PDF](https://arxiv.org/pdf/2612.11007)

**💻 Code:** [⭐ Code](https://github.com/DAGroup-PKU/ReEmbody) • [⭐ Code](https://github.com/huggingface)

> ReEmbody: Cross-Embodiment Robot Learning via Zero-Shot Data Transfer

</details>

<details>
<summary><b>8. Unified Continuous Diffusion for Multimodal Modeling</b> ⭐ 0</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.06732) • [📄 arXiv](https://arxiv.org/abs/2612.06732) • [📥 PDF](https://arxiv.org/pdf/2612.06732)

**💻 Code:** [⭐ Code](https://github.com/huggingface)

> Continuous diffusion is closing the gap with AR in language modeling. What happens if we model both text and images with continuous diffusion? We study Unified Continuous Diffusion, comparing it with AR and discrete diffusion language modeling.

</details>

<details>
<summary><b>9. GigaEvo-Robotics: From Failed Rollouts to Reusable Skills for Long-Horizon Tasks in Simulation and on Real Robots</b> ⭐ 0</summary>

<br/>

**👥 Authors:** Anatoly Onishchenko, Aleksei Staroverov, Aleksandr Ermakov, Nikita Kachaev, Egor Cherepanov

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.02290) • [📄 arXiv](https://arxiv.org/abs/2612.02290) • [📥 PDF](https://arxiv.org/pdf/2612.02290)

**💻 Code:** [⭐ Code](https://github.com/huggingface)

> Developing reliable robot controllers for long-horizon manipulation requires iterative debugging, task-specific adaptation, and the reuse of previously acquired capabilities. We introduce GigaEvo-Robotics, an agentic evolutionary framework for the...

</details>

<details>
<summary><b>10. VerticalExploit: Will Agents Exploit to Finish the Job?</b> ⭐ 7</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.08340) • [📄 arXiv](https://arxiv.org/abs/2612.08340) • [📥 PDF](https://arxiv.org/pdf/2612.08340)

**💻 Code:** [⭐ Code](https://github.com/actava-ai/verticalexploit) • [⭐ Code](https://github.com/huggingface) • [⭐ Code](https://github.com/actava-ai/verticalexploit/)

> The OpenAI–Hugging Face incident highlights an important class of AI safety risks: agents exploiting systems not because they are given malicious objectives, but because they are overly persistent in completing their assigned tasks so they explore...

</details>

<details>
<summary><b>11. Decide Motion Before Pixels: Planning Object Motion for Image-to-Video Generation</b> ⭐ 13</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.10531) • [📄 arXiv](https://arxiv.org/abs/2612.10531) • [📥 PDF](https://arxiv.org/pdf/2612.10531)

**💻 Code:** [⭐ Code](https://github.com/yangruoliu/MoPlan) • [⭐ Code](https://github.com/huggingface)

> Project Page: https://motion-plan.github.io/ Code: https://github.com/yangruoliu/MoPlan Model Weight: https://huggingface.co/MoPlan/MoPlan

</details>

<details>
<summary><b>12. ReGIC: Reciprocal Geometry Guidance with Image-Layer Coupling for Physically Stable Single-Image Amodal Scene Reconstruction</b> ⭐ 8</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.07983) • [📄 arXiv](https://arxiv.org/abs/2612.07983) • [📥 PDF](https://arxiv.org/pdf/2612.07983)

**💻 Code:** [⭐ Code](https://github.com/huggingface) • [⭐ Code](https://github.com/stevejaehyeok/ReGIC)

> We present ReGIC , a training-free framework for physically stable, amodal 3D scene reconstruction from a single image. ReGIC reconstructs complete object meshes together with the surfaces that support them. In our Library demo, we duplicate a bea...

</details>

<details>
<summary><b>13. DejaVuBench: Do Agents Learn from Experience over Ultra-Long Horizons?</b> ⭐ 0</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.10884) • [📄 arXiv](https://arxiv.org/abs/2612.10884) • [📥 PDF](https://arxiv.org/pdf/2612.10884)

**💻 Code:** [⭐ Code](https://github.com/huggingface)

> We present a large-scale study of agentic memory on DejaVuBench, our new benchmark of six ultra-long-horizon task suites spanning data science, financial and API workflows, operational ticketing, algorithmic optimization, and software engineering....

</details>

<details>
<summary><b>14. Nanolize Code with Agents</b> ⭐ 256</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.10354) • [📄 arXiv](https://arxiv.org/abs/2612.10354) • [📥 PDF](https://arxiv.org/pdf/2612.10354)

**💻 Code:** [⭐ Code](https://github.com/NVlabs/nanolize) • [⭐ Code](https://github.com/huggingface)

> No abstract available.

</details>

<details>
<summary><b>15. Punctum: Selective Token Extraction and Evidence Adaptation for AI-Generated Video Detection</b> ⭐ 9</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.05684) • [📄 arXiv](https://arxiv.org/abs/2612.05684) • [📥 PDF](https://arxiv.org/pdf/2612.05684)

**💻 Code:** [⭐ Code](https://github.com/huggingface) • [⭐ Code](https://github.com/hehaojin/Punctum)

> If our project helps you, please give us a upvote to support us ~ 🙏 🙏

</details>

<details>
<summary><b>16. ParaOmniAgent: Towards Native Omnimodal Agent with Active Tool Use and Parallel Collaboration</b> ⭐ 8</summary>

<br/>

**👥 Authors:** Minghao Han, Zhenghao Xing, Yuxuan Wang, Huan-WhoRegisteredMyName, KD-TAO

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.10424) • [📄 arXiv](https://arxiv.org/abs/2612.10424) • [📥 PDF](https://arxiv.org/pdf/2612.10424)

**💻 Code:** [⭐ Code](https://github.com/huggingface) • [⭐ Code](https://github.com/KD-TAO/ParaOmniAgent)

> No abstract available.

</details>

<details>
<summary><b>17. Self-Improving Embodied Agents: Making the Leap from Virtual to Real Worlds</b> ⭐ 0</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2611.39809) • [📄 arXiv](https://arxiv.org/abs/2611.39809) • [📥 PDF](https://arxiv.org/pdf/2611.39809)

**💻 Code:** [⭐ Code](https://github.com/huggingface)

> Self-Improving Embodied Agents: Making the Leap from Virtual to Real Worlds (EVA) surveys how general-purpose agents can progress from virtual agency to physical intelligence. It organizes the field around environment construction, embodied agents...

</details>

<details>
<summary><b>18. CoReSplat: Coverage-Aware Scaffold Refinement for Feed-Forward 3D Gaussian Splatting</b> ⭐ 11</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.05662) • [📄 arXiv](https://arxiv.org/abs/2612.05662) • [📥 PDF](https://arxiv.org/pdf/2612.05662)

**💻 Code:** [⭐ Code](https://github.com/Zhroyn/coresplat) • [⭐ Code](https://github.com/huggingface)

> CoReSplat: Coverage-Aware Scaffold Refinement for Feed‑Forward 3D Gaussian Splatting

</details>

<details>
<summary><b>19. WorldGround3D: Any-Prompt Monocular 3D Grounding in the Wild</b> ⭐ 9</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.11709) • [📄 arXiv](https://arxiv.org/abs/2612.11709) • [📥 PDF](https://arxiv.org/pdf/2612.11709)

**💻 Code:** [⭐ Code](https://github.com/PolyU-VCLab/WorldGround3D) • [⭐ Code](https://github.com/huggingface)

> WorldGround3D-2B is a vision-language 3D grounding model. Given one RGB image and any prompt, it finds all intended objects and predicts their metric 3D boxes (center, size, and full 3D rotation in the camera frame) together with their 2D boxes.

</details>

<details>
<summary><b>20. Strong Starts, Simple Recipes: Unified Multi-Teacher On-Policy Distillation from Multimodal Specialists</b> ⭐ 0</summary>

<br/>

**👥 Authors:** Yongfu Zhu, Yuqi Xu, HY-Wan, taki555, AmberHeart

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2611.34397) • [📄 arXiv](https://arxiv.org/abs/2611.34397) • [📥 PDF](https://arxiv.org/pdf/2611.34397)

**💻 Code:** [⭐ Code](https://github.com/AmberHeart/Uni-MOPD) • [⭐ Code](https://github.com/huggingface)

> We study multi-teacher on-policy distillation (MOPD): integrating separately trained domain specialists into one unified model. Prior work refines the distillation procedure and starts the student from a base model or a multi-domain SFT checkpoint...

</details>

<details>
<summary><b>21. Knowledge Circuits for Knowledge Manipulation in Large Language Models</b> ⭐ 0</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.09775) • [📄 arXiv](https://arxiv.org/abs/2612.09775) • [📥 PDF](https://arxiv.org/pdf/2612.09775)

**💻 Code:** [⭐ Code](https://github.com/huggingface)

> We propose CaKE+, a circuit-aware continual knowledge editing method that enhances multi-hop reasoning generalization of edited knowledge while preserving locality and the model's general capabilities.

</details>

<details>
<summary><b>22. Three Types of Cost-Aware LLM Routing</b> ⭐ 2</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.07500) • [📄 arXiv](https://arxiv.org/abs/2612.07500) • [📥 PDF](https://arxiv.org/pdf/2612.07500)

**💻 Code:** [⭐ Code](https://github.com/LAMDA-Model-Reuse/Cost-Aware-LLM-Routing) • [⭐ Code](https://github.com/huggingface)

> 🤔 When comparing LLM routers, are we actually solving the same problem? And are quality–cost curves enough to tell us which router is better? In our new paper, Three Types of Cost-Aware LLM Routing , we rethink LLM routing from an economic perspec...

</details>

<details>
<summary><b>23. LynnReal-Omni 2.0: Scaling Agentic Multimodal Video Models with a Director LLM for 1080p Film Production and World Interaction</b> ⭐ 0</summary>

<br/>

**👥 Authors:** Ruiyu Yan, Yibo Zhang, Shaohao Rui, Peijia Lin, Xiaofeng Mao

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.11071) • [📄 arXiv](https://arxiv.org/abs/2612.11071) • [📥 PDF](https://arxiv.org/pdf/2612.11071)

**💻 Code:** [⭐ Code](https://github.com/huggingface) • [⭐ Code](https://github.com/LynnReal-AI/LynnReal/tree/main/lynnreal-omni)

> https://github.com/LynnReal-AI/LynnReal Long-form audiovisual video production requires both narrative planning and fine-grained visual-acoustic synthesis, which neither standalone language models nor diffusion transformers achieve alone. We intro...

</details>

<details>
<summary><b>24. Bielik 11B v3.2: Multilingual Continual Pre-training and Post-training for European Languages</b> ⭐ 0</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.10041) • [📄 arXiv](https://arxiv.org/abs/2612.10041) • [📥 PDF](https://arxiv.org/pdf/2612.10041)

**💻 Code:** [⭐ Code](https://github.com/huggingface)

> Bielik 11B v3.2 is a European LLM on the Pareto frontier of EuroEval among models with up to 27B parameters. Chat demo: https://chat.bielik.ai/ Model card: https://huggingface.co/speakleash/Bielik-11B-v3.2-Instruct

</details>

<details>
<summary><b>25. VibeShaping: Visual-Physical 3D Scene Reconstruction from a Single Image</b> ⭐ 0</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.11034) • [📄 arXiv](https://arxiv.org/abs/2612.11034) • [📥 PDF](https://arxiv.org/pdf/2612.11034)

**💻 Code:** [⭐ Code](https://github.com/huggingface)

> VibeShaping is a new framework that achieves both visual fidelity and physical plausibility through in-scene geometric shaping.

</details>

<details>
<summary><b>26. RoboSimReady: Can Coding Agents Construct Simulation from Real Observation for Robot Interaction?</b> ⭐ 4</summary>

<br/>

**👥 Authors:** Yizhuo Wu, Jiarui Yao, Rui Yang, Siqi Song, Bingxuan Li

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.00957) • [📄 arXiv](https://arxiv.org/abs/2612.00957) • [📥 PDF](https://arxiv.org/pdf/2612.00957)

**💻 Code:** [⭐ Code](https://github.com/huggingface) • [⭐ Code](https://github.com/RoboSimReady/code)

> check https://robosimready.github.io for data, code, and insights!

</details>

<details>
<summary><b>27. Scaling Enables Generalist Brain MRI Foundation Models</b> ⭐ 25</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.07385) • [📄 arXiv](https://arxiv.org/abs/2612.07385) • [📥 PDF](https://arxiv.org/pdf/2612.07385)

**💻 Code:** [⭐ Code](https://github.com/Sllambias/asparagus) • [⭐ Code](https://github.com/huggingface)

> BIG-FOMO: open 3D foundation models for brain MRI (97M–978M parameters), pretrained on FOMO3M, 2.8M scans from 981 public sources. Across 30 classification and segmentation tasks, BIG-FOMO outperforms 15 existing methods in overall rank. With fine...

</details>

<details>
<summary><b>28. VSurf: Feed-forward Visual Surface Learning with Structured Scene States</b> ⭐ 0</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.10398) • [📄 arXiv](https://arxiv.org/abs/2612.10398) • [📥 PDF](https://arxiv.org/pdf/2612.10398)

**💻 Code:** [⭐ Code](https://github.com/huggingface) • [⭐ Code](https://github.com/wzpscott/VSurf)

> Can we reconstruct a coherent, detailed 3D surface from unposed multi-view images in a single forward pass? VSurf starts with coarse pointmaps and image features from a frozen geometry transformer. It uses contractive voxelization to organize nois...

</details>

<details>
<summary><b>29. The Illusion of Success: Why Valid Demonstrations Break Visuomotor Policies</b> ⭐ 0</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.10781) • [📄 arXiv](https://arxiv.org/abs/2612.10781) • [📥 PDF](https://arxiv.org/pdf/2612.10781)

**💻 Code:** [⭐ Code](https://github.com/huggingface)

> No abstract available.

</details>

<details>
<summary><b>30. MIRAGE: Unlocking Proactive Video Understanding from Image Streams</b> ⭐ 0</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.11602) • [📄 arXiv](https://arxiv.org/abs/2612.11602) • [📥 PDF](https://arxiv.org/pdf/2612.11602)

**💻 Code:** [⭐ Code](https://github.com/huggingface)

> A live demo and public artifacts (models, code) will be released during the day

</details>

<details>
<summary><b>31. AOPSI: Assisted On-Policy Self-Improvement for World Action Models</b> ⭐ 0</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.07980) • [📄 arXiv](https://arxiv.org/abs/2612.07980) • [📥 PDF](https://arxiv.org/pdf/2612.07980)

**💻 Code:** [⭐ Code](https://github.com/huggingface)

> We propose AOPSI, an iterative self-improvement pipeline for World Action Models that learns from its own rollouts without new demonstrations or a teacher model. When a rollout fails, a predicate scene graph diagnoses the failure and triggers a si...

</details>

<details>
<summary><b>32. StepJEPA: Step-Level Joint-Embedding Prediction as a Paradigm for Adaptive Latent Reasoning in Language Models</b> ⭐ 0</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2611.40377) • [📄 arXiv](https://arxiv.org/abs/2611.40377) • [📥 PDF](https://arxiv.org/pdf/2611.40377)

**💻 Code:** [⭐ Code](https://github.com/huggingface) • [⭐ Code](https://github.com/afz225/stepjepa)

> Hi everyone! First author here. Super excited to share StepJEPA with the community. Instead of paying for every thought in verbose tokens (Explicit CoT) or squeezing derivations into a fixed slot budget (Coconut, CODI, PCCoT, SIM-CoT), StepJEPA ma...

</details>

<details>
<summary><b>33. SpaDAG: Planning and Learning with Checkable Task Graphs for Spatial Reasoning</b> ⭐ 5</summary>

<br/>

**👥 Authors:** Dan Xu, Tianyuan Qu, Zhenxing Mi, yuxinhk

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.09018) • [📄 arXiv](https://arxiv.org/abs/2612.09018) • [📥 PDF](https://arxiv.org/pdf/2612.09018)

**💻 Code:** [⭐ Code](https://github.com/W-Ted/SpaDAG) • [⭐ Code](https://github.com/huggingface)

> TL;DR: Most spatial reasoning agents answer a question in one long chain of tool calls, leaving intermediate results undeclared and unchecked, so early errors propagate to the answer. SpaDAG first turns the question into a checkable task graph (DA...

</details>

<details>
<summary><b>34. Omni-H3-AV: Scaling Universal Audio-Video Restoration to Infinite Horizons</b> ⭐ 2</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.10365) • [📄 arXiv](https://arxiv.org/abs/2612.10365) • [📥 PDF](https://arxiv.org/pdf/2612.10365)

**💻 Code:** [⭐ Code](https://github.com/huggingface) • [⭐ Code](https://github.com/RedRoman/Omni-H3-AV)

> 🔥 Omni-H3-AV brings a 1929 film back in color, clears up the dialogue, and knows when the “noise” is actually a violin. The same Omni-H3-AV checkpoint removes film scratches, upscales modern footage by 4×, and streams restoration for three minutes...

</details>

<details>
<summary><b>35. MiniMax-M4: Scaling Model Intelligence Under Compute Constraints</b> ⭐ 0</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.11484) • [📄 arXiv](https://arxiv.org/abs/2612.11484) • [📥 PDF](https://arxiv.org/pdf/2612.11484)

**💻 Code:** [⭐ Code](https://github.com/huggingface)

> MiniMax-M4

</details>

<details>
<summary><b>36. JAM: A Joint-Embedding Predictive Action Model for Visual Robot Control</b> ⭐ 5</summary>

<br/>

**👥 Authors:** Weidi Xie, Ya Zhang, Yibin Yan, Yanxu Meng

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.10944) • [📄 arXiv](https://arxiv.org/abs/2612.10944) • [📥 PDF](https://arxiv.org/pdf/2612.10944)

**💻 Code:** [⭐ Code](https://github.com/Mengmouxu/JAM) • [⭐ Code](https://github.com/huggingface)

> Can a LeWM-style JEPA directly control a robot—without CEM planning or visual goals? Meet JAM: a Joint-Embedding Predictive Action Model. 90M params, 98.4% on LIBERO 25.7ms (10× faster than π0.5, 20× than Fast-WAM) 2h on 4×A100, RGB+text only, no ...

</details>

<details>
<summary><b>37. What Learned KV-Cache Compensation Actually Repairs</b> ⭐ 0</summary>

<br/>

**👥 Authors:** Kyouma45

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.11620) • [📄 arXiv](https://arxiv.org/abs/2612.11620) • [📥 PDF](https://arxiv.org/pdf/2612.11620)

**💻 Code:** [⭐ Code](https://github.com/huggingface)

> Hi Everyone Introducing CALKV, a lightweight (~1 token per KV head) learned compensation you can plug into existing KV-cache eviction methods without modifying the frozen model weights. Key takeaways: Works across selectors & models: Improves Razo...

</details>

<details>
<summary><b>38. Omni-H3-Image: Constrained Foundation Priors Usher in a New Era of All-in-One Blind Image Restoration</b> ⭐ 7</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2611.28836) • [📄 arXiv](https://arxiv.org/abs/2611.28836) • [📥 PDF](https://arxiv.org/pdf/2611.28836)

**💻 Code:** [⭐ Code](https://github.com/RedRoman/Omni-H3) • [⭐ Code](https://github.com/huggingface)

> Give Omni-H3-Image a rain-streaked photo, a noisy frame, or a blurry street sign. It figures out what needs fixing, restores detail, and leaves unreadable lettering alone when the pixels can’t support a guess. It does all this with a frozen 33B im...

</details>

<details>
<summary><b>39. LongMemOS: Zero-LLM-Write Deterministic Long-Term Memory for Enterprise AI Agents</b> ⭐ 0</summary>

<br/>

**👥 Authors:** LongmemOS

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.04831) • [📄 arXiv](https://arxiv.org/abs/2612.04831) • [📥 PDF](https://arxiv.org/pdf/2612.04831)

**💻 Code:** [⭐ Code](https://github.com/LongmemOS/uamp-spec) • [⭐ Code](https://github.com/LongmemOS/longmemos-benchmarks) • [⭐ Code](https://github.com/huggingface)

> Hi everyone — I'm the author of LongMemOS ( arXiv:2612.04831 ). Most agent memory layers call an LLM or dense embedding model on every write to summarize turns or extract entities. That adds per-turn inference cost, endpoint coupling, and provenan...

</details>

<details>
<summary><b>40. Structuring Robotic Harnesses Through Adversarial and Collaborative Play</b> ⭐ 7</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2611.37676) • [📄 arXiv](https://arxiv.org/abs/2611.37676) • [📥 PDF](https://arxiv.org/pdf/2611.37676)

**💻 Code:** [⭐ Code](https://github.com/huggingface) • [⭐ Code](https://github.com/rally-robot/rally)

> Do robotic agents need to refine on every task before execution? We argue they just need more structured self-improvement. We introduce RALLY, a game-theory-inspired framework that helps robotic harnesses generalize code policies across scenes and...

</details>

<details>
<summary><b>41. Finance Last Exam: Can Frontier Agents Survive Senior Review on Practitioner-Built Financial Work?</b> ⭐ 0</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.10511) • [📄 arXiv](https://arxiv.org/abs/2612.10511) • [📥 PDF](https://arxiv.org/pdf/2612.10511)

**💻 Code:** [⭐ Code](https://github.com/huggingface)

> https://financelastexam.ai/

</details>

<details>
<summary><b>42. MGraph: A Multi-Level Graph-Based System for Observing, Diagnosing, and Simulating Large-Scale LLM Training</b> ⭐ 0</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.11421) • [📄 arXiv](https://arxiv.org/abs/2612.11421) • [📥 PDF](https://arxiv.org/pdf/2612.11421)

**💻 Code:** [⭐ Code](https://github.com/huggingface)

> good

</details>

<details>
<summary><b>43. Inspiration Sliders: Exploring Inspiration with Training-Free Image Editing</b> ⭐ 2</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.11002) • [📄 arXiv](https://arxiv.org/abs/2612.11002) • [📥 PDF](https://arxiv.org/pdf/2612.11002)

**💻 Code:** [⭐ Code](https://github.com/hilamanor/InspirationSliders) • [⭐ Code](https://github.com/huggingface)

> Sometimes you just don't know how to describe what you wish for 🌠 Inspiration Sliders is a training-free method to controllably explore how a single reference image can inspire many different edits.

</details>

<details>
<summary><b>44. TinyLoop: Selective Block Looping Makes Parameter-Efficient DiTs</b> ⭐ 3</summary>

<br/>

**👥 Authors:** Bin Li, Bo Li, Chengcheng Liu, Peng-Tao Jiang, Bochong Zhang

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.10823) • [📄 arXiv](https://arxiv.org/abs/2612.10823) • [📥 PDF](https://arxiv.org/pdf/2612.10823)

**💻 Code:** [⭐ Code](https://github.com/GVCLab/TinyLoop) • [⭐ Code](https://github.com/huggingface)

> Diffusion Transformers (DiTs) have strong generative capabilities, but their large parameter counts limit deployment efficiency. Existing depth-pruning approaches reduce model size by removing redundant Transformer blocks directly, often at the co...

</details>

<details>
<summary><b>45. WorldRender: A Multi-Modal and Multi-Fidelity Dataset for Proxy-Conditioned World Modeling</b> ⭐ 2</summary>

<br/>

**👥 Authors:** Xiao-Lei Li, Wenbo Hu, Wangbo Yu, Zihao Yang, Chaofan Luo

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.11702) • [📄 arXiv](https://arxiv.org/abs/2612.11702) • [📥 PDF](https://arxiv.org/pdf/2612.11702)

**💻 Code:** [⭐ Code](https://github.com/huggingface) • [⭐ Code](https://github.com/TencentARC/WorldRender)

> WorldRender pairs RGB video with colored and white-box 3D proxies at three levels of detail. First- and third-person trajectories revisit the same locations, letting us test whether a world model preserves the appearance of a place when the camera...

</details>

<details>
<summary><b>46. RoboProgress: Dense Reward Prediction with Spatio-Temporal Reasoning</b> ⭐ 8</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.10013) • [📄 arXiv](https://arxiv.org/abs/2612.10013) • [📥 PDF](https://arxiv.org/pdf/2612.10013)

**💻 Code:** [⭐ Code](https://github.com/huggingface) • [⭐ Code](https://github.com/paulpacaud/roboprogress)

> Robotic reward models provide fine-grained feedback for policy learning by estimating task progress from visual observations. However, existing training datasets contain limited failure examples, often labeled only by their final outcomes rather t...

</details>

<details>
<summary><b>47. What Do Converging Representations Share? A Channel-Theoretic Content Decomposition of Cross-Modal Alignment</b> ⭐ 0</summary>

<br/>

**👥 Authors:** fatihkutlu

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.08354) • [📄 arXiv](https://arxiv.org/abs/2612.08354) • [📥 PDF](https://arxiv.org/pdf/2612.08354)

**💻 Code:** [⭐ Code](https://github.com/huggingface) • [⭐ Code](https://github.com/fatihkutlu/converging-representations)

> The Platonic Representation Hypothesis says that vision and language models converge, but which content does the convergence actually come from? This paper formalizes the question with Barwise–Seligman channel theory: models are components linked ...

</details>

<details>
<summary><b>48. Imitation Imports a Teacher's Mistakes; Selection Entrenches the Student's Own</b> ⭐ 0</summary>

<br/>

**👥 Authors:** Ashutosh Trivedi, Eric A. Vance, Alvaro Velasquez, Lekai Chen, liyu2195

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.11691) • [📄 arXiv](https://arxiv.org/abs/2612.11691) • [📥 PDF](https://arxiv.org/pdf/2612.11691)

**💻 Code:** [⭐ Code](https://github.com/huggingface) • [⭐ Code](https://github.com/liyu2195/imitation-and-selection)

> We tracked individual teacher mistakes across math and code by training matched pairs of students on the same problems with different labels. On new versions of GSM8K problems, distilling the teacher’s reasoning made students 3.7 percentage points...

</details>

<details>
<summary><b>49. DemoShift-Bench: Are In-Context Learning Robot Policies Ready Beyond Curated Demonstrations?</b> ⭐ 5</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.08887) • [📄 arXiv](https://arxiv.org/abs/2612.08887) • [📥 PDF](https://arxiv.org/pdf/2612.08887)

**💻 Code:** [⭐ Code](https://github.com/MYMY-young/DemoShift-Bench) • [⭐ Code](https://github.com/huggingface)

> No abstract available.

</details>

<details>
<summary><b>50. Proximal Actor-Critic</b> ⭐ 0</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.10857) • [📄 arXiv](https://arxiv.org/abs/2612.10857) • [📥 PDF](https://arxiv.org/pdf/2612.10857)

**💻 Code:** [⭐ Code](https://github.com/huggingface)

> In LLM RL, value models are widely seen as either too fragile to justify their cost, or at best only helpful for sample efficiency. In Proximal Actor-Critic (PAC) , we show that a properly trained critic actually reshapes what the actor learns. We...

</details>

<details>
<summary><b>51. CHARM: Compressible Hilbert Order Autoregressive Model for Image Generation</b> ⭐ 0</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.03308) • [📄 arXiv](https://arxiv.org/abs/2612.03308) • [📥 PDF](https://arxiv.org/pdf/2612.03308)

**💻 Code:** [⭐ Code](https://github.com/huggingface)

> In this paper, we present CHARM, a Compressible Hilbert Order AutoRegressive Model that jointly considers spatial locality and inference efficiency in generation-order design. CHARM adopts the Hilbert order, a recursively constructed traversal tha...

</details>

<details>
<summary><b>52. CarryQ: Temporal Error Compensation for Robot Action Tokenization</b> ⭐ 0</summary>

<br/>

**👥 Authors:** Chengyu Wu, Shuyang Hao, Chenglong Zhang, Feiyang You, Shuaijun Liu

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2611.35389) • [📄 arXiv](https://arxiv.org/abs/2611.35389) • [📥 PDF](https://arxiv.org/pdf/2611.35389)

**💻 Code:** [⭐ Code](https://github.com/NEBULIS-Lab/CarryQ) • [⭐ Code](https://github.com/huggingface)

> 🚀 Excited to share our latest work, CarryQ: Temporal Error Compensation for Robot Action Tokenization! Action tokenization has become central to Vision-Language-Action (VLA) models, yet most existing approaches focus primarily on reconstructing in...

</details>

<details>
<summary><b>53. MoTIF: Motion, Trajectory, and Identity Factorization for Multi-Subject Video Generation</b> ⭐ 0</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.10066) • [📄 arXiv](https://arxiv.org/abs/2612.10066) • [📥 PDF](https://arxiv.org/pdf/2612.10066)

**💻 Code:** [⭐ Code](https://github.com/huggingface)

> MoTIF enables factorization of motion, trajectory, and identity control for multi-subject video generation, allowing flexible composition of performance across characters, placements, viewpoints, and time.

</details>

<details>
<summary><b>54. JELLO: Learning to Loop Diffusion Transformers for Reward Alignment</b> ⭐ 0</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.09015) • [📄 arXiv](https://arxiv.org/abs/2612.09015) • [📥 PDF](https://arxiv.org/pdf/2612.09015)

**💻 Code:** [⭐ Code](https://github.com/huggingface) • [⭐ Code](https://github.com/leo-lj-zhu/jello-code)

> Excited to share JELLO! We built JELLO to learn how to loop diffusion transformer (DiT) blocks in pretrained DiTs. JELLO jointly searches for loop schedules and trains lightweight adapters. On Scale-RAE DiT-9.8B, JELLO scores 83.85 on DPG-Bench ve...

</details>

<details>
<summary><b>55. SetCon: Setup-Conditioned IMU-Language Learning from 3D Human Motion</b> ⭐ 0</summary>

<br/>

**👥 Authors:** Cristóbal Curio, Alaa Saleh, lschiweck

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2611.32548) • [📄 arXiv](https://arxiv.org/abs/2611.32548) • [📥 PDF](https://arxiv.org/pdf/2611.32548)

**💻 Code:** [⭐ Code](https://github.com/huggingface)

> We built SetCon, an IMU-language foundation model for wearables. You can put the IMU anywhere on the body, use any text as a class and ask the model how a movement was done. It is trained only on simulated IMU from Nymeria motion capture and impro...

</details>

<details>
<summary><b>56. Code2RSI: Towards Recursive Self-Improvement for Real-to-Sim Code World Models</b> ⭐ 9</summary>

<br/>

**👥 Authors:** Hao Tang, Mingju Gao, Zeyu Zhang, Haoxuan Cao, Jingyu Hu

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2611.40749) • [📄 arXiv](https://arxiv.org/abs/2611.40749) • [📥 PDF](https://arxiv.org/pdf/2611.40749)

**💻 Code:** [⭐ Code](https://github.com/huggingface) • [⭐ Code](https://github.com/AIGeeksGroup/Code2RSI)

> Generative models have shown promise in constructing interactive worlds. However, these worlds can appear visually plausible and exhibit desired outcomes without faithfully modeling the underlying physical interactions that produce them. This gap ...

</details>

<details>
<summary><b>57. Drawing What Multimodal Models See Reveals What They Miss</b> ⭐ 0</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.09390) • [📄 arXiv](https://arxiv.org/abs/2612.09390) • [📥 PDF](https://arxiv.org/pdf/2612.09390)

**💻 Code:** [⭐ Code](https://github.com/huggingface)

> What does a multimodal model miss when it looks at an image? We introduce Visual Self-Interpretation, which enables multimodal models to draw what they see by visualizing their internal representations. By exploiting discrepancies between original...

</details>

<details>
<summary><b>58. Is AI Interpretability Out of Control? Mapping and Auditing Methodological Risks</b> ⭐ 0</summary>

<br/>

**👥 Authors:** Xinhao Zhang, Yongxin Zhou, Flora Helmers, Maxime Méloux, Darpan Aswal

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.10031) • [📄 arXiv](https://arxiv.org/abs/2612.10031) • [📥 PDF](https://arxiv.org/pdf/2612.10031)

**💻 Code:** [⭐ Code](https://github.com/huggingface)

> AI interpretability has a false-positive problem: its methods can yield convincing explanations even for untrained networks. While recent work has documented many such failures and the controls that catch them, it remains unclear whether these bes...

</details>

<details>
<summary><b>59. How Should We Rerank Multi-Constraint Video Search? Whole-Query Judgments, Frames, and Their Cost</b> ⭐ 0</summary>

<br/>

**👥 Authors:** Anas Khan, Nawal Singh, Chen Liang, Bolin Pan, isaacchung

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2611.35666) • [📄 arXiv](https://arxiv.org/abs/2611.35666) • [📥 PDF](https://arxiv.org/pdf/2611.35666)

**💻 Code:** [⭐ Code](https://github.com/huggingface) • [⭐ Code](https://github.com/isaac-chung/mcvr)

> We This paper investigates whether splitting the query helps, or whether the system needs richer evidence. We build 722 LLM-written, human-checked queries over 8,603 videos, with static visual constraints and hard-negative near misses, and test bo...

</details>

<details>
<summary><b>60. Fault Limits of Key-Bound Masked Publication for ML-DSA-44: Cross-ISA Counterexamples, Key Recovery, and a Hardened Release Decision</b> ⭐ 0</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.08803) • [📄 arXiv](https://arxiv.org/abs/2612.08803) • [📥 PDF](https://arxiv.org/pdf/2612.08803)

**💻 Code:** [⭐ Code](https://github.com/securagenai/mldsa44-fault-limits-lean) • [⭐ Code](https://github.com/huggingface)

> Authors here. ML-DSA-44 implementations often write a candidate signature into a caller-visible output buffer before local verification finishes, and public verification cannot catch a fault that leaves the signature valid but inconsistent with th...

</details>

<details>
<summary><b>61. PaperAvocado: Text-to-SVG Generation for Academic Illustrations</b> ⭐ 0</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.11037) • [📄 arXiv](https://arxiv.org/abs/2612.11037) • [📥 PDF](https://arxiv.org/pdf/2612.11037)

**💻 Code:** [⭐ Code](https://github.com/huggingface)

> Text-to-SVG Generation for Academic Illustrations

</details>

<details>
<summary><b>62. MemCWM: Memory for Revisits in Code World Models</b> ⭐ 0</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.06486) • [📄 arXiv](https://arxiv.org/abs/2612.06486) • [📥 PDF](https://arxiv.org/pdf/2612.06486)

**💻 Code:** [⭐ Code](https://github.com/huggingface) • [⭐ Code](https://github.com/leduy99/MemCWM)

> Video renderers in code world models only see a few seconds of history, so when the camera comes back to a place, it gets redrawn differently. MemCWM uses the depth the code world already provides to project each pixel into earlier keyframes and r...

</details>

<details>
<summary><b>63. PATHOS: Evaluating Emotional Narration in LLM-Generated Long-Form News</b> ⭐ 0</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.10880) • [📄 arXiv](https://arxiv.org/abs/2612.10880) • [📥 PDF](https://arxiv.org/pdf/2612.10880)

**💻 Code:** [⭐ Code](https://github.com/huggingface)

> No abstract available.

</details>

---

## 📅 Historical Archives

### 📊 Quick Access

| Type | Link | Papers |
|------|------|--------|
| 🕐 Latest | [`latest.json`](data/latest.json) | 63 |
| 📅 Today | [`2026-12-08.json`](data/daily/2026-12-08.json) | 63 |
| 📆 This Week | [`2026-W49.json`](data/weekly/2026-W49.json) | 113 |
| 🗓️ This Month | [`2026-12.json`](data/monthly/2026-12.json) | 422 |

### 📜 Recent Days

| Date | Papers | Link |
|------|--------|------|
| 📌 2026-12-08 | 63 | [View JSON](data/daily/2026-12-08.json) |
| 📄 2026-12-07 | 50 | [View JSON](data/daily/2026-12-07.json) |
| 📄 2026-12-06 | 78 | [View JSON](data/daily/2026-12-06.json) |
| 📄 2026-12-05 | 78 | [View JSON](data/daily/2026-12-05.json) |
| 📄 2026-12-04 | 34 | [View JSON](data/daily/2026-12-04.json) |
| 📄 2026-12-03 | 27 | [View JSON](data/daily/2026-12-03.json) |
| 📄 2026-12-02 | 92 | [View JSON](data/daily/2026-12-02.json) |

### 📚 Weekly Archives

| Week | Papers | Link |
|------|--------|------|
| 📅 2026-W49 | 113 | [View JSON](data/weekly/2026-W49.json) |
| 📅 2026-W48 | 370 | [View JSON](data/weekly/2026-W48.json) |
| 📅 2026-W47 | 247 | [View JSON](data/weekly/2026-W47.json) |
| 📅 2026-W46 | 268 | [View JSON](data/weekly/2026-W46.json) |

### 🗂️ Monthly Archives

| Month | Papers | Link |
|------|--------|------|
| 🗓️ 2026-12 | 422 | [View JSON](data/monthly/2026-12.json) |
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
