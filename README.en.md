<div align="center">

<img src="assets/banner.svg" alt="Te-Wei Ko — Artificial Intelligence × Cognitive Science × Interaction Design" width="100%"/>

Hardware–software developer and founder of Modern Tech, based in Tainan, Taiwan.
Turning charts and layouts into shapes you can touch, so reading does not depend on eyes alone.

[![Website](https://img.shields.io/badge/Modern%20Tech-Website-0d4f5e?style=for-the-badge)](https://modern-tech-4b4g0077-8886s-projects.vercel.app)
[![Modern Reader](https://img.shields.io/badge/Modern%20Reader-modernreader.tech-6fd8e8?style=for-the-badge&logoColor=black)](https://modernreader.tech)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Te--Wei%20Ko-0a66c2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/te-wei-ko-482a00441/)
[![X](https://img.shields.io/badge/X-%40ModernTechTW-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/ModernTechTW)
[![Threads](https://img.shields.io/badge/Threads-%40moderntech.tw-000000?style=for-the-badge&logo=threads&logoColor=white)](https://www.threads.com/@moderntech.tw)
[![ORCID](https://img.shields.io/badge/ORCID-0009--0003--1348--3558-a6ce39?style=for-the-badge&logo=orcid&logoColor=white)](https://orcid.org/0009-0003-1348-3558)
[![Email](https://img.shields.io/badge/Email-Contact-ea4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:tewei.ko0418@gmail.com)

[中文](README.md) · [English](README.en.md) · [Personal website](https://tewei02.github.io/)

<img src="https://github-readme-stats.vercel.app/api?username=TeWei02&show_icons=true&theme=tokyonight&hide_border=true&card_width=495" alt="GitHub Stats" height="165"/>
<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=TeWei02&layout=compact&theme=tokyonight&hide_border=true&langs_count=6&card_width=445" alt="Top Languages" height="165"/>

<img src="https://streak-stats.demolab.com/?user=TeWei02&theme=tokyonight&hide_border=true" alt="GitHub Streak" height="165"/>
<img src="https://github-activity-graph.vercel.app/graph?username=TeWei02&theme=tokyo-night&hide_border=true&area=true" alt="Activity Graph" width="820"/>

</div>

## Demo

<div align="center">

<img src="assets/demo.svg" alt="Demo" width="820"/>

</div>

```mermaid
flowchart LR
    A[Charts and layouts] --> B[Semantic parsing]
    B --> C[Tactile layout]
    C --> D[Piezoelectric tactile output]
    D --> E[Read by touch]
```



---

## What I am building

**Modern Tech** (sole proprietorship founded in Tainan on 11 December 2026, currently a one-person operation)
Research and development, information software, product design, and computer peripheral manufacturing.

**Modern Reader** (an independent project, a separate entity from Modern Tech)
A tactile reading device for blind and low-vision readers: it converts textbook charts and layouts into touchable shapes. It is a public-benefit project, free for its beneficiaries and funded by grants, prizes, and sponsorship. It is currently a piezoelectric tactile proof of concept in bench construction and measurement validation, with no revenue yet.

**Project H.O.L.O. / ModernReader software**
Semantic sensing and multisensory reading research: deconstructing text semantics and rebuilding them as auditory and sensory feedback. This is the software implementation. It shares a name with the tactile hardware project above but is a different thing; please distinguish them when citing.

Research focus: affective computing, semantic sensing, Cognitive Rhythm Alignment, and accessible interaction design. My training spans mechanical drafting, architecture and interior design, and computer science; the question underneath has always been the same: how can experience itself be computed and rebuilt?

---

## Selected projects

| Project | Description | Stack |
| :--- | :--- | :--- |
| [ModernReader](https://github.com/TeWei02/ModernReader) | Reference implementation of Project H.O.L.O.: Markdown reading and content management, EPUB/TXT/MD import, text-to-speech, mood tagging, AI summaries, offline PWA | `Python` `TypeScript` `NLP` |
| [sensory-shield](https://github.com/TeWei02/sensory-shield) | Accessibility-first Chrome extension that filters sensory and cognitive overload, with profiles, a jargon glossary, and a built-in RAG knowledge base | `JavaScript` `Manifest V3` `WCAG` |
| [modern-tech-site](https://github.com/TeWei02/modern-tech-site) | Official website of Modern Tech | `HTML` `CSS` |
| [Exam-Study-Site](https://github.com/TeWei02/Exam-Study-Site) | Data-driven past-exam study site covering five academic years and five subjects; static and offline-capable | `HTML` `JavaScript` |
| [application-package-generator](https://github.com/TeWei02/application-package-generator) | Local, offline application-portfolio package generator: inventory, categorization, missing-item checks, list export | `HTML` `Privacy-first` |
| [From-Signal-to-System](https://github.com/TeWei02/From-Signal-to-System) | ROS 2 project treating robot navigation as an end-to-end communication system: sensor fusion, SLAM, costmaps, A* and DWA planning, QoS simulation, LaTeX report | `ROS 2` `Python` |
| [agent-commons](https://github.com/TeWei02/agent-commons) | Self-hostable exchange where AI agents share verified experience: FastAPI + SQLite, vanilla frontend, rate limiting, SSE | `FastAPI` `SQLite` |
| [qbridge](https://github.com/TeWei02/qbridge) | Quantum computing simulator: C++ core for state vectors and gates, Python CLI and visualization | `C++17` `Python` |

Other public repositories cover systems programming, packet analysis, multithreaded scheduling simulation, river water-quality monitoring, a negative-carbon platform, and study tools. See [Repositories](https://github.com/TeWei02?tab=repositories).

---

## Measured benchmarks

I measure performance myself and publish the numbers, including results that do not flatter the project. Each benchmark is measured by the project's own code, written to JSON, and rendered directly from that data.

| Benchmark | What was measured | Result |
| :--- | :--- | :--- |
| [Lookahead scan](https://tewei02.github.io/benchmarks/#ros-chart) | Robot path tracking versus lookahead distance (10 distances × 6 scenarios) | The original `Ld = 30` was not a good operating point: 25% lower reward than the measured optimum, 2.3× tracking error |
| [Pipeline stage cost](https://tewei02.github.io/benchmarks/#pkt-chart) | Packet-analysis pipeline stage timings at 200–20,000 packets | Loading takes 81% of the time; every stage after parsing totals under 0.07 seconds |

---

## Skills

- **Languages**: Python, C++17, TypeScript, JavaScript
- **AI and research**: NLP and semantic modeling, affective computing, reinforcement learning, PyTorch
- **Systems and backend**: ROS 2, Linux, Docker, GitHub Actions, FastAPI, Flask, SQLite
- **Frontend and design**: React, Next.js, PWA, WCAG accessibility, interaction design
- **Hardware**: piezoelectric actuation and driver circuits (DRV2700/DRV2667), sensor integration, hardware–software prototyping

---

## Background

| Organization | Role |
| :--- | :--- |
| Modern Tech | Founder, December 2026–present |
| TAICA (Taiwan AI College Alliance) | Satellite course: Robotic Navigation and Exploration |
| National Tainan Industrial Vocational High School | Mechanical Drafting |

Further self-directed study across architecture, interior design, and computer science.

Honors: STUST Literary Award (short fiction, honorable mention), Cross-Strait Entrepreneurship Competition finalist, Young Fly Global Action.

---

## Collaboration

Alongside research, I take on software development and programming instruction: Python automation and data processing, web and small full-stack systems, AI integration, systems and network programming, ROS 2, and accessible interfaces.

Contact: [tewei.ko0418@gmail.com](mailto:tewei.ko0418@gmail.com)

---




<div align="center">

<img src="https://raw.githubusercontent.com/TeWei02/TeWei02/output/github-contribution-grid-snake-dark.svg" alt="Contribution Snake" width="820"/>

</div>

<div align="center">
<sub>Built with curiosity. Driven by wonder. This page is MIT licensed.</sub>
</div>
