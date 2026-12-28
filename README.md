<div align="center">

# 🤖 Daily HuggingFace AI Papers

### 📊 Your Automated AI Research Companion

> **Never miss groundbreaking AI research again!** Get daily updates on the hottest papers from HuggingFace, automatically curated and archived. Perfect for researchers, ML engineers, and AI enthusiasts. 🔥

[![Update Daily](https://img.shields.io/badge/Update-Daily-brightgreen?style=for-the-badge&logo=github-actions)](https://github.com/AtharvaDomale/Daily-HuggingFace-AI-Papers/actions)
[![Papers Today](https://img.shields.io/badge/Papers%20Today-17-blue?style=for-the-badge&logo=arxiv)](data/latest.json)
[![Total Papers](https://img.shields.io/badge/Total%20Papers-11688+-orange?style=for-the-badge&logo=academia)](data/)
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
<td align="center"><b>📄 Today</b><br/><font size="5">17</font><br/>papers</td>
<td align="center"><b>📅 This Week</b><br/><font size="5">17</font><br/>papers</td>
<td align="center"><b>📆 This Month</b><br/><font size="5">1296</font><br/>papers</td>
<td align="center"><b>🗄️ Total Archive</b><br/><font size="5">11688+</font><br/>papers</td>
</tr>
</table>

**Last Updated:** December 28, 2026

---

## 🔥 Today's Trending Papers

> Latest AI research papers from HuggingFace Papers, updated daily

<details>
<summary><b>1. One Native MLLM to Unify Streaming Spatial Reasoning and Reconstruction</b> ⭐ 18</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.41456) • [📄 arXiv](https://arxiv.org/abs/2612.41456) • [📥 PDF](https://arxiv.org/pdf/2612.41456)

**💻 Code:** [⭐ Code](https://github.com/H-EmbodVis/Uspace) • [⭐ Code](https://github.com/huggingface)

> Hi everyone! 👋 We’re excited to share Uspace, a native multimodal LLM that unifies streaming spatial reasoning and 3D reconstruction in a single model. As video frames arrive, Uspace can simultaneously see, answer, and reconstruct. It can even rem...

</details>

<details>
<summary><b>2. Angle-Scheduled Muon: Replacing Implicit Step Decay with an Explicit Schedule</b> ⭐ 27</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.34357) • [📄 arXiv](https://arxiv.org/abs/2612.34357) • [📥 PDF](https://arxiv.org/pdf/2612.34357)

**💻 Code:** [⭐ Code](https://github.com/AMAP-ML/ASM) • [⭐ Code](https://github.com/AMAP-ML/ASM/blob/main/STUDY.md) • [⭐ Code](https://github.com/huggingface)

> I went back to the logs from our 170M FineWeb runs to count tokens at three points on Muon’s validation curve. Muon got to the first target a little earlier. At the last target, ASM used 29.2% fewer tokens and took 27.8% less time . We chose the t...

</details>

<details>
<summary><b>3. Speak, Plan, Switch: A Benchmark and Interactive Agent Harness for Acting on Evolving User Intent</b> ⭐ 0</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.37610) • [📄 arXiv](https://arxiv.org/abs/2612.37610) • [📥 PDF](https://arxiv.org/pdf/2612.37610)

**💻 Code:** [⭐ Code](https://github.com/huggingface)

> Project Page: https://geyi-fan.github.io/Talk2Switch/

</details>

<details>
<summary><b>4. NumericBridge: Mitigating Numerical Discrepancies in Existing GPU and NPU Stacks at Scale</b> ⭐ 18</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.41334) • [📄 arXiv](https://arxiv.org/abs/2612.41334) • [📥 PDF](https://arxiv.org/pdf/2612.41334)

**💻 Code:** [⭐ Code](https://github.com/FreedomIntelligence/NumericBridge) • [⭐ Code](https://github.com/huggingface)

> 👋 Hi everyone! We're the authors of NumericBridge. Same model, same weights, different hardware — different predictions. Why? We introduce NumericBridge, an open-source framework and community for numerical alignment across GPU and NPU stacks, cov...

</details>

<details>
<summary><b>5. Don't Just Flag Errors, Show Models a Way Forward - SteerGen: Steering LLM agents with data-temporal policies</b> ⭐ 2</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.39241) • [📄 arXiv](https://arxiv.org/abs/2612.39241) • [📥 PDF](https://arxiv.org/pdf/2612.39241)

**💻 Code:** [⭐ Code](https://github.com/uiuc-focal-lab/steergen) • [⭐ Code](https://github.com/huggingface)

> LLM agents can be shortsighted. They may commit to actions, such as placing an erroneous order, before realizing that they can no longer recover. SteerGen’s symbolic monitoring engine gives the model lookahead before it commits , helping it antici...

</details>

<details>
<summary><b>6. Skydive Duo: Bridge, Don't Swallow -- Differentiable Latent Bridging for Drift-Free Multimodality and Full-Duplex Speech</b> ⭐ 10</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.27098) • [📄 arXiv](https://arxiv.org/abs/2612.27098) • [📥 PDF](https://arxiv.org/pdf/2612.27098)

**💻 Code:** [⭐ Code](https://github.com/Skywalker-yqz/SkydiveDuo) • [⭐ Code](https://github.com/huggingface)

> 🚀 What If OpenAI’s Skydive Could Talk Back? Meet Skydive Duo — Full-Duplex Speech with 160 ms to First Audio Inspired by OpenAI’s Skydive, we asked ourselves a bigger question: Can we give a powerful LLM the ability to listen, think, speak, see, a...

</details>

<details>
<summary><b>7. Obs2Act: Co-Evolving Reusable Tools and Task Experience from Structured Execution Feedback</b> ⭐ 0</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.40783) • [📄 arXiv](https://arxiv.org/abs/2612.40783) • [📥 PDF](https://arxiv.org/pdf/2612.40783)

**💻 Code:** [⭐ Code](https://github.com/huggingface)

> Obs2Act, a co-evolution framework that separates execution experience by function into a text memory for task strategies and validated, self-checking executable tools for perception.

</details>

<details>
<summary><b>8. Love an Elephant, Write Larger Numbers: Subliminal Traces Carry the Meaning of a Trait</b> ⭐ 0</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.40074) • [📄 arXiv](https://arxiv.org/abs/2612.40074) • [📥 PDF](https://arxiv.org/pdf/2612.40074)

**💻 Code:** [⭐ Code](https://github.com/kkt94/trait-meaning) • [⭐ Code](https://github.com/huggingface)

> When a model is told it loves an animal and then asked only to continue lists of numbers, the lists carry a hidden trace of that animal. Such traces are usually described as statistical patterns with no semantic relation to the trait. We show that...

</details>

<details>
<summary><b>9. UniVA-Skill: A Full-Stack Agent Harness for Video Production Automation</b> ⭐ 9</summary>

<br/>

**👥 Authors:** Bobo Li, Meng Luo, Linghao Liu, scofield7419, Guomh0707

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.37753) • [📄 arXiv](https://arxiv.org/abs/2612.37753) • [📥 PDF](https://arxiv.org/pdf/2612.37753)

**💻 Code:** [⭐ Code](https://github.com/UniVA-Verse/Univa-Skill) • [⭐ Code](https://github.com/huggingface)

> How do you keep a multi-shot video faithful to a creative brief while giving the director control over each shot? We built UniVA-Skill, an open-source system that turns a brief into a storyboard you can review and revise. The agent runs only the m...

</details>

<details>
<summary><b>10. Basil 1B: Building a Reasoning Diffusion Language Model with Resource-Efficient Training</b> ⭐ 54</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.37545) • [📄 arXiv](https://arxiv.org/abs/2612.37545) • [📥 PDF](https://arxiv.org/pdf/2612.37545)

**💻 Code:** [⭐ Code](https://github.com/Rhine-AI-Lab/basil) • [⭐ Code](https://github.com/huggingface)

> 🌿 Introducing Basil-1B, a 1B-parameter uniform diffusion language model trained from scratch for reasoning, with a fraction of the training budget of existing diffusion LMs. Beyond the final model, we release intermediate checkpoints, the full tra...

</details>

<details>
<summary><b>11. TRACER: Temporal Response-Aware Calibration for Error Reduction in Quantized Causal World Models</b> ⭐ 7</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.35525) • [📄 arXiv](https://arxiv.org/abs/2612.35525) • [📥 PDF](https://arxiv.org/pdf/2612.35525)

**💻 Code:** [⭐ Code](https://github.com/robbyant-research/TRACER) • [⭐ Code](https://github.com/huggingface)

> Hi everyone! 👋 We're excited to share TRACER , a lightweight calibration method that makes low-bit causal world models more efficient while preserving visual quality over long-horizon rollouts. Why does quantization break world models over time? W...

</details>

<details>
<summary><b>12. Towards Everyday Egocentric Assistants: Benchmarking Memory Across Recurring Daily Experiences</b> ⭐ 0</summary>

<br/>

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.32646) • [📄 arXiv](https://arxiv.org/abs/2612.32646) • [📥 PDF](https://arxiv.org/pdf/2612.32646)

**💻 Code:** [⭐ Code](https://github.com/huggingface)

> Can AI assistants remember what makes today different from yesterday, when most of our daily experiences look alike? We're excited to introduce EgoSandbox and EgoDays , a framework and benchmark for evaluating egocentric memory across recurring da...

</details>

<details>
<summary><b>13. Motion World Models for Robot Control</b> ⭐ 9</summary>

<br/>

**👥 Authors:** Michael S. Ryoo, Ryan Burgert, Kanchana Ranasinghe, Yichi Zhang, Xiang Li

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.41448) • [📄 arXiv](https://arxiv.org/abs/2612.41448) • [📥 PDF](https://arxiv.org/pdf/2612.41448)

**💻 Code:** [⭐ Code](https://github.com/LostXine/MWMs) • [⭐ Code](https://github.com/huggingface)

> Adapt a pretrained video diffusion model into a robot policy through view tiling: arrange camera views and RGB, dense pixel motion, and relative-depth images in one image grid, jointly predict their futures with RGB-only visual conditioning, and l...

</details>

<details>
<summary><b>14. BenchSage: Building Executable Agent Benchmarks from Plain-Language Requests</b> ⭐ 2</summary>

<br/>

**👥 Authors:** Yi Yang, Yixuan Tang

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.40707) • [📄 arXiv](https://arxiv.org/abs/2612.40707) • [📥 PDF](https://arxiv.org/pdf/2612.40707)

**💻 Code:** [⭐ Code](https://github.com/yixuantt/BenchSage) • [⭐ Code](https://github.com/huggingface)

> [ "User Prompt" ] ──▶ (ﾉ◕ヮ◕)ﾉ✧･ﾟ BenchSage ──▶ [ Env + Tasks + Grader ✓ ] Hi everyone! Happy to share BenchSage . We distilled 1,167 existing benchmarks into 269 reusable skills and paired them with a 4-role pipeline (plan, review, build, executio...

</details>

<details>
<summary><b>15. UniLatent: Scalable Latent Alignment Across Heterogeneous Image and Video VAEs</b> ⭐ 6</summary>

<br/>

**👥 Authors:** Songhua Liu, Zihao He

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.40750) • [📄 arXiv](https://arxiv.org/abs/2612.40750) • [📥 PDF](https://arxiv.org/pdf/2612.40750)

**💻 Code:** [⭐ Code](https://github.com/RedRoman/unilatent) • [⭐ Code](https://github.com/huggingface)

> UniLatent is a canonical-space O(N) latent hub enabling pixel-free interoperability across 13 heterogeneous 2D image and 3D video VAEs via anchor-only onboarding, continuous-phase basis cores, symmetric grafting, and offline spectral pullback. Cod...

</details>

<details>
<summary><b>16. Where Ribs Meet Walls: Junction Evidence for CAD Agents on Partially Scanned Thin-Walled Parts</b> ⭐ 0</summary>

<br/>

**👥 Authors:** Dan Xu, Ping Yin, Lihe Ding, Xiangjun Gao, dscdyc

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.40423) • [📄 arXiv](https://arxiv.org/abs/2612.40423) • [📥 PDF](https://arxiv.org/pdf/2612.40423)

**💻 Code:** [⭐ Code](https://github.com/huggingface)

> The orange CAD model in the clip scores 0.936 mesh IoU, yet its rib stops short of the wall. Watch the cross section reach the tip of the rib. JunctionAgent checks each junction in a candidate CAD model against a partial 3D scan. It flags missing ...

</details>

<details>
<summary><b>17. HOI-World: Joint Video and 4D Geometry Generation for Hand-Object Interaction</b> ⭐ 0</summary>

<br/>

**👥 Authors:** Li Yi, Chenxiao Yang, Feiyu Yao, Lihe Ding, dscdyc

**🔗 Links:** [🤗 HuggingFace](https://huggingface.co/papers/2612.40471) • [📄 arXiv](https://arxiv.org/abs/2612.40471) • [📥 PDF](https://arxiv.org/pdf/2612.40471)

**💻 Code:** [⭐ Code](https://github.com/huggingface)

> The same opening image, two different futures. In one, the right hand picks up the kettle. In the other, the left hand reaches for the milk carton. We built HOI-World to predict both the video and the 3D motion behind it. Given the first image, it...

</details>

---

## 📅 Historical Archives

### 📊 Quick Access

| Type | Link | Papers |
|------|------|--------|
| 🕐 Latest | [`latest.json`](data/latest.json) | 17 |
| 📅 Today | [`2026-12-28.json`](data/daily/2026-12-28.json) | 17 |
| 📆 This Week | [`2026-W52.json`](data/weekly/2026-W52.json) | 17 |
| 🗓️ This Month | [`2026-12.json`](data/monthly/2026-12.json) | 1296 |

### 📜 Recent Days

| Date | Papers | Link |
|------|--------|------|
| 📌 2026-12-28 | 17 | [View JSON](data/daily/2026-12-28.json) |
| 📄 2026-12-27 | 42 | [View JSON](data/daily/2026-12-27.json) |
| 📄 2026-12-26 | 42 | [View JSON](data/daily/2026-12-26.json) |
| 📄 2026-12-25 | 40 | [View JSON](data/daily/2026-12-25.json) |
| 📄 2026-12-24 | 36 | [View JSON](data/daily/2026-12-24.json) |
| 📄 2026-12-23 | 43 | [View JSON](data/daily/2026-12-23.json) |
| 📄 2026-12-22 | 40 | [View JSON](data/daily/2026-12-22.json) |

### 📚 Weekly Archives

| Week | Papers | Link |
|------|--------|------|
| 📅 2026-W52 | 17 | [View JSON](data/weekly/2026-W52.json) |
| 📅 2026-W51 | 270 | [View JSON](data/weekly/2026-W51.json) |
| 📅 2026-W50 | 317 | [View JSON](data/weekly/2026-W50.json) |
| 📅 2026-W49 | 383 | [View JSON](data/weekly/2026-W49.json) |

### 🗂️ Monthly Archives

| Month | Papers | Link |
|------|--------|------|
| 🗓️ 2026-12 | 1296 | [View JSON](data/monthly/2026-12.json) |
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
