<div align="center">

<img src="assets/banner.svg" alt="Te-Wei Ko — AI x Cognitive Science x Interaction Design" width="100%"/>

<img src="https://readme-typing-svg.demolab.com?font=Noto+Sans&weight=600&size=22&duration=2600&pause=900&color=6FD8E8&center=true&vCenter=true&width=760&lines=Turning+charts+and+layouts+into+shapes+you+can+touch;Reading+should+not+depend+on+eyes+alone;AI+x+Cognitive+Science+x+Interaction+Design" alt="Turning charts and layouts into shapes you can touch"/>

**Te-Wei Ko** · Software-hardware integration developer · Founder, Modern Tech · Tainan, Taiwan

[![Website](https://img.shields.io/badge/Modern%20Tech-Website-0d4f5e?style=for-the-badge)](https://modern-tech-4b4g0077-8886s-projects.vercel.app)
[![Modern Reader](https://img.shields.io/badge/Modern%20Reader-modernreader.tech-6fd8e8?style=for-the-badge&logoColor=black)](https://modernreader.tech)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Te--Wei%20Ko-0a66c2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/te-wei-ko-482a00441/)
[![X](https://img.shields.io/badge/X-%40ModernTechTW-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/ModernTechTW)
[![Threads](https://img.shields.io/badge/Threads-%40moderntech.tw-000000?style=for-the-badge&logo=threads&logoColor=white)](https://www.threads.com/@moderntech.tw)
[![ORCID](https://img.shields.io/badge/ORCID-0009--0003--1348--3558-a6ce39?style=for-the-badge&logo=orcid&logoColor=white)](https://orcid.org/0009-0003-1348-3558)
[![Email](https://img.shields.io/badge/Email-Contact-ea4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:tewei.ko0418@gmail.com)

[中文](README.md) · [English](README.en.md) · [Personal site](https://tewei02.github.io/)

</div>

## Now

| | |
| :--- | :--- |
| **Modern Tech** | Founded 11 December 2026 in Tainan, sole proprietorship, currently one person. R&D, software, product design, and computer peripheral manufacturing. |
| **Modern Reader** | A Modern Tech product in early concept / PoC: exploring textbook charts and layouts as shapes you could touch. **No finished hardware, not launched, not for sale, no users, no revenue**; the bench has not been assembled or measured. PZT / piezoelectric thin-film direct drive has been stopped; a mechanical pin module is now being evaluated. A public-good + commercial dual track is planned (future free version for blind readers and special-education schools, supported by a future commercial version); neither is available yet. Software results, fully disclosed: daily-mean temperature R²=0.960, RMSE 0.92°C; hourly temperature R²=0.722, RMSE 2.78°C; coda shape encoding balanced acc=0.734 (shape distinguishability only, not semantic translation); simulations are not measurements. |
| **Project H.O.L.O. / ModernReader software** | Semantic sensing and multisensory reading research: deconstructing text semantics and rebuilding them as auditory and sensory feedback. Same name as the tactile hardware, different thing; please distinguish when citing. |

Research threads: affective computing, semantic sensing, Cognitive Rhythm Alignment, accessible interaction design. Training across mechanical drafting, architecture and interior design, and computer science; the question stays the same: how can experience itself be computed and rebuilt?

<div align="center">

<img src="assets/demo.svg" alt="Modern Reader concept illustration (not a finished device or photo): chart to tactile layout" width="820"/>

<sub>Concept illustration only, not a finished device or photo; Modern Reader is not launched and not for sale.</sub>

</div>

```mermaid
flowchart LR
    A[Charts and layouts] --> B[Semantic parsing]
    B --> C[Tactile layout]
    C --> D[Mechanical pin output (planned)]
    D --> E[Blind reader reads by touch]
```

## Featured projects

| Project | What it is | Software page (not hardware for sale) |
| :--- | :--- | :--- |
| [ModernReader](https://github.com/TeWei02/ModernReader) | Project H.O.L.O. reference implementation: Markdown reading and content management, EPUB/TXT/MD import, text-to-speech, emotion tagging, AI summaries, offline PWA | [modernreader.tech](https://modernreader.tech) |
| [sensory-shield](https://github.com/TeWei02/sensory-shield) | Accessibility-first Chrome extension filtering sensory and cognitive overload, with context profiles, a terminology glossary, and a built-in RAG knowledge base | [Try it](https://tewei02.github.io/sensory-shield/) |
| [modern-tech-site](https://github.com/TeWei02/modern-tech-site) | Official website of Modern Tech | [Website](https://modern-tech-4b4g0077-8886s-projects.vercel.app) |
| [Exam-Study-Site](https://github.com/TeWei02/Exam-Study-Site) | Data-driven exam study site: five years, five subjects, fully static and offline-capable | [Try it](https://tewei02.github.io/Exam-Study-Site/) |
| [application-package-generator](https://github.com/TeWei02/application-package-generator) | Application package generator: fully local and offline, inventory, sorting, missing-item checks, checklist export | [Try it](https://tewei02.github.io/application-package-generator/) |
| [From-Signal-to-System](https://github.com/TeWei02/From-Signal-to-System) | ROS 2 project treating robot navigation as an end-to-end communication system: sensor fusion, SLAM, costmap, A* and DWA, QoS simulation, with a LaTeX report | — |
| [agent-commons](https://github.com/TeWei02/agent-commons) | Self-hostable exchange for AI agent experience: FastAPI + SQLite, vanilla frontend, rate limiting, SSE push | — |
| [qbridge](https://github.com/TeWei02/qbridge) | Quantum computing simulator: C++ core for state vectors and gates, Python CLI and visualization | — |

Other public repositories cover systems programming, packet analysis, multithreaded scheduling simulation, river water-quality monitoring, a negative-carbon platform, and study tools. See [Repositories](https://github.com/TeWei02?tab=repositories).

## Measured benchmarks

Numbers are measured and published by the projects themselves, including results that look bad. Each benchmark is written to JSON by the project code and rendered directly, so the page and the data cannot drift apart.

| Benchmark | What was measured | Result |
| :--- | :--- | :--- |
| [Lookahead distance sweep](https://tewei02.github.io/benchmarks/#ros-chart) | Robot path tracking response to lookahead distance (10 distances x 6 scenarios) | The original `Ld = 30` was a poor operating point: 25% below the measured best reward, 2.3x tracking error |
| [Pipeline stage cost](https://tewei02.github.io/benchmarks/#pkt-chart) | Packet analysis pipeline stage timings at 200-20,000 packets | Loading eats 81% of the time; every stage after parsing totals under 0.07 seconds |

## Tech

<div align="center">

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![C++](https://img.shields.io/badge/C%2B%2B17-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![ROS 2](https://img.shields.io/badge/ROS_2-22314E?style=flat-square&logo=ros&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)

</div>

- **AI and research**: NLP and semantic modeling, affective computing, reinforcement learning, PyTorch
- **Systems and backend**: ROS 2, Linux, Docker, GitHub Actions, FastAPI, Flask, SQLite
- **Frontend and design**: React, Next.js, PWA, WCAG accessibility, interaction design
- **Hardware**: mechanical pin module evaluation (PZT / piezoelectric thin-film direct drive stopped), sensor integration, software-hardware prototypes

## Background

| Organization | Role |
| :--- | :--- |
| Modern Tech | Founder, December 2026 to present |
| TAICA (Taiwan AI College Alliance) | AI satellite course, Robotic Navigation and Exploration |
| National Tainan Industrial High School | Mechanical drafting |

Further self-directed study across architecture, interior design, and computer science. Honors: STUST Literary Award short-story honorable mention, cross-strait entrepreneurship competition finalist, Young Fei Global Action.

## Work with me

Beyond research, I take software commissions and programming tutoring: Python automation and data processing, web and small full-stack builds, AI integration, systems and network programming, ROS 2, accessible interfaces.

Email: [tewei.ko0418@gmail.com](mailto:tewei.ko0418@gmail.com)

<div align="center">



<sub>Built with curiosity. Driven by wonder. MIT License.</sub>

</div>
