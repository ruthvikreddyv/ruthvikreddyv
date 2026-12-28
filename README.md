# Hi, I’m Ruthvik Reddy Veerannagari
**AI & Machine Learning · Graph Neural Networks · Reinforcement Learning · Full-Stack Development**

[**Portfolio**](https://ruthvik-portfolio-gules.vercel.app/#projects) · [**Interactive demos**](#interactive-demos) · [**All projects**](#all-projects) · [**Research**](#research) · [**GitHub activity**](#github-activity)

![Profile views](https://komarev.com/ghpvc/?username=ruthvikreddyv&label=Profile%20views&color=6D28D9&style=flat-square)

I’m a Computer Science and Engineering graduate based in Hyderabad, India. I work on graph-based learning and decision-making, and I build web applications and interactive tools that make technical ideas easier to explore.

| Background | Details |
| :--- | :--- |
| **Education** | B.Tech in Computer Science and Engineering, specializing in Data Science · 2026 |
| **Research experience** | IIIT Naya Raipur · Worked with Prof. Rajarshi Mahapatra on graph-based resource allocation for cellular vehicle-to-everything (C-V2X) networks |
| **Software experience** | Completed a Software Development Internship at Cypwng |
| **Research interests** | Graph neural networks, deep reinforcement learning, document intelligence, computer vision, and interactive scientific visualization |

## Interactive demos

| Open a demo | What to try |
| :--- | :--- |
| **[GNN-SPN V2X Explorer](https://ruthvik-portfolio-gules.vercel.app/research/gnn-spn.html)** | Pin an open-road scene, switch to rush hour, adjust the number of vehicles, and toggle roadside tower links. |
| **[GNN-D3QN V2X Explorer](https://ruthvik-portfolio-gules.vercel.app/research/gnn-d3qn.html)** | Step through **Connect → Estimate → Select** to see how graph learning and a dueling Q-network guide channel and power choices. |
| **[ParkEase](https://parkease-demo-iota.vercel.app/)** | Simulate an arrival or departure and see which available parking bay is closest to the entrance. |
| **[LendFundz](https://lendfundz.vercel.app/)** | Explore calculators for loans, investments, credit cards, insurance, and budgets. |
| **[Field to Family](https://field-to-family.vercel.app/)** | Browse produce in English, Telugu, and Hindi and preview the WhatsApp order handoff. |
| **[ArchViz-XR](https://archviz-xr-nlp.vercel.app/)** | Explore the Transformer example or upload a diagram to inspect its 3D graph. |
| **[Contact Sheet](https://photo-sharing-platform-five.vercel.app/)** | Explore the workflow for team uploads, photo curation, and PIN-protected galleries. |
| **[MoodNest](https://mental-health-tracker-rosy.vercel.app/)** | Try a mood check-in or browse the guided breathing and grounding exercises. |

The V2X explorers illustrate concepts with simulated traffic scenes. The ParkEase browser demo uses a saved occupancy snapshot.

## All projects

### Public repositories

| Project | What it does | Link |
| :--- | :--- | :--- |
| **ArchViz-XR** | Converts research-paper diagrams into interactive 3D scenes using OCR, semantic graphs, and WebXR. Includes contextual voice Q&A and quizzes. | [Source](https://github.com/ruthvikreddyv/archviz-xr) |
| **GNN-SPN** | Uses graph attention, supervised pretraining, and PPO fine-tuning for V2X resource allocation. Includes baseline and evaluation scripts. | [Source](https://github.com/ruthvikreddyv/gnn-spn) |
| **EduChain** | Academic credential verification application with a research prototype for tracing evidence provenance, identifying contradictions, and testing decisions when evidence is removed. | [Source](https://github.com/ruthvikreddyv/educhain) · [Research docs](https://github.com/ruthvikreddyv/educhain/tree/main/research) |
| **ParkEase** | Uses OpenCV to detect parking occupancy and an interactive dashboard to explore how arrivals and departures affect availability. | [Source](https://github.com/ruthvikreddyv/parkease) |
| **MoodNest** | Account-free mood tracker and journal with a seven-day view, guided breathing, grounding exercises, and JSON export. Journal entries are stored in the current browser. | [Source](https://github.com/ruthvikreddyv/mental-health-tracker) |
| **Contact Sheet** | Photo-sharing platform where event teams upload and curate photos, then publish a PIN-protected gallery for customers. Built with React, Express, TypeScript, and Prisma. | [Source](https://github.com/ruthvikreddyv/photo-sharing-platform) |
| **Field to Family** | Mobile-first produce ordering site with English, Telugu, and Hindi product names, a Google Sheets catalog, and a WhatsApp order handoff. | [Source](https://github.com/ruthvikreddyv/field-to-family) |
| **Personal Portfolio** | A collection of my software projects, research, and interactive V2X explainers. | [Source](https://github.com/ruthvikreddyv/ruthvik-portfolio) · [Website](https://ruthvik-portfolio-gules.vercel.app/#projects) |
| **GitHub Profile** | The project directory and research overview displayed on this GitHub profile. | [Source](https://github.com/ruthvikreddyv/ruthvikreddyv) |

### Projects with private source

| Project | What it does | Public link |
| :--- | :--- | :--- |
| **GNN-D3QN** | Combines graph representations of wireless links with a Dueling Double DQN policy for channel and power allocation. | [Interactive explorer](https://ruthvik-portfolio-gules.vercel.app/research/gnn-d3qn.html) |
| **LendFundz** | A personal finance education site with calculators and guides for comparing scenarios. | [Website](https://lendfundz.vercel.app/) |
| **SkyGuard AI** | Hackathon proof of concept for classifying simulated drone radio-frequency signals and visualizing the classifications. | — |
| **Seva Pravaham** | Telugu-first civic technology prototype that demonstrates application review, verification, and decision handoffs using fictional case records. | [Demo](https://seva-pravaham.vercel.app/) |
| **Opollo Medical** | Digital storefront with a searchable product catalog and an order-request workflow for a local store. | [Storefront](https://opollo-medical-vantimamidi.vercel.app/) |

## Visualization showcase

### ArchViz-XR · From a paper diagram to a 3D scene

~~~mermaid
flowchart TD
    A[Research diagram] --> B[Text extraction]
    B --> C[Semantic graph]
    C --> D[3D layout]
    D --> E[WebXR viewer]
    C --> F["Voice Q&A"]
    C --> G[Quiz]

    classDef input fill:#DBEAFE,stroke:#2563EB,color:#1E3A8A
    classDef process fill:#EDE9FE,stroke:#7C3AED,color:#4C1D95
    classDef output fill:#CCFBF1,stroke:#0D9488,color:#134E4A
    class A,B input
    class C,D process
    class E,F,G output
~~~

<details>
<summary><strong>How ArchViz-XR works</strong></summary>

Tesseract and OpenCV extract text from a research diagram. The backend identifies concepts and relationships, then NetworkX assigns 3D coordinates to graph nodes. A React interface uses Three.js and WebXR to display the scene.

[**Read the setup and try the Transformer example →**](https://github.com/ruthvikreddyv/archviz-xr)

</details>

## Research

<details open>
<summary><strong>C-V2X · Graph-based radio resource allocation</strong></summary>

I study how vehicle links and their interference relationships can be represented as a graph for resource allocation. **GNN-SPN** learns a policy through supervised pretraining and PPO fine-tuning. **GNN-D3QN** uses a dueling value architecture and Double DQN updates to learn from environment rewards.

[**GNN-SPN implementation and evaluation scripts →**](https://github.com/ruthvikreddyv/gnn-spn)

</details>

<details>
<summary><strong>SDR/O-RAN · Antenna–UE association</strong></summary>

I built an SDR testbed with srsRAN, USRP B210 hardware, and an O-RAN Near-RT RIC and confirmed E2SM-KPM telemetry over E2. In simulation, I compared sequential greedy and Hungarian decoding for graph-based antenna–UE association.

</details>

<details>
<summary><strong>EduChain · Evidence and provenance</strong></summary>

I explore how credential verification can account for shared sources, contradicting evidence, and observations that change a decision when removed. The prototype includes a local test suite and a synthetic evaluation.

[**Method, tests, and evaluation commands →**](https://github.com/ruthvikreddyv/educhain/tree/main/research)

</details>

## Tech stack

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-B85500?style=flat-square&logo=tensorflow&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-087EA4?style=flat-square&logo=react&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-007D70?style=flat-square&logo=fastapi&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-1460AA?style=flat-square&logo=docker&logoColor=white)

| Area | Tools |
| :--- | :--- |
| **Machine learning and data** | PyTorch, TensorFlow, scikit-learn, NumPy, pandas, OpenCV |
| **Web and back end** | Python, Django, FastAPI, React, Next.js, Node.js, TypeScript, PostgreSQL |
| **Visualization and experiments** | Matplotlib, NetworkX, Three.js, WebXR, LaTeX |
| **Development and deployment** | Git, Docker, Vercel, AWS Amplify |

## GitHub activity

[![GitHub contribution streak for ruthvikreddyv](https://streak-stats.demolab.com/?user=ruthvikreddyv&theme=dark&hide_border=true)](https://github.com/ruthvikreddyv)

<details>
<summary><strong>Show more GitHub statistics</strong></summary>

[![GitHub activity statistics](https://github-profile-summary-cards.vercel.app/api/cards/stats?username=ruthvikreddyv&theme=github_dark)](https://github.com/ruthvikreddyv?tab=repositories)

</details>

---

I’m interested in collaborating on **graph learning, applied reinforcement learning, and interactive tools for research and education**.

[**Visit my portfolio**](https://ruthvik-portfolio-gules.vercel.app/#projects) · [**Browse my public repositories**](https://github.com/ruthvikreddyv?tab=repositories)
