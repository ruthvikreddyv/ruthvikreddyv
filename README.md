<h1 align="center">Hi, I’m Ruthvik Reddy Veerannagari 👋</h1>

<p align="center"><strong>AI & Machine Learning · Graph Neural Networks · Research Software</strong></p>

<p align="center">
  <a href="https://ruthvik-portfolio-gules.vercel.app/#projects"><strong>Portfolio</strong></a>
  &nbsp;·&nbsp;
  <a href="#interactive-demos"><strong>Try my demos</strong></a>
  &nbsp;·&nbsp;
  <a href="#research"><strong>Research</strong></a>
  &nbsp;·&nbsp;
  <a href="#github-activity"><strong>GitHub activity</strong></a>
</p>

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=ruthvikreddyv&amp;label=Profile%20views&amp;color=6D28D9&amp;style=flat-square" alt="Profile views">
</p>

I’m a Computer Science and Engineering graduate specializing in Data Science. I work on graph learning, reinforcement learning, and interactive tools for exploring technical ideas. At **IIIT Naya Raipur**, I researched graph-based resource allocation for cellular vehicle-to-everything (C-V2X) networks under **Prof. Rajarshi Mahapatra**. I also completed a software development internship at **Cypwng**.

## Interactive demos

| Demo | Try this |
| :--- | :--- |
| **[GNN-SPN V2X Explorer](https://ruthvik-portfolio-gules.vercel.app/research/gnn-spn.html)** | Pin an **Open road** scene, switch to **Rush hour**, and adjust the number of vehicles. Toggle roadside tower links to compare vehicle-to-vehicle and vehicle-to-infrastructure connections. |
| **[GNN-D3QN V2X Explorer](https://ruthvik-portfolio-gules.vercel.app/research/gnn-d3qn.html)** | Step through **Connect → Estimate → Select** to see how a graph represents interference and how a dueling Q-network guides channel and power choices. |
| **[ParkEase](https://parkease-demo-iota.vercel.app/)** | Simulate an arrival or departure and watch the nearest available parking bay change. |

The two V2X explorers illustrate how the methods work using simulated traffic scenes.

<details>
<summary><strong>Compare the two V2X approaches</strong></summary>

| | GNN-SPN | GNN-D3QN |
| :--- | :--- | :--- |
| **Learning signal** | Supervised labels for pretraining, followed by environment feedback during PPO fine-tuning | Environment rewards and temporal-difference targets |
| **Decision mechanism** | A graph attention encoder feeds a policy that selects an action | A dueling Q-network estimates state value and the relative advantage of each action |
| **What to explore** | How graph attention, pretraining, and policy refinement fit together | How interference relationships inform channel and power decisions |

**Start with the code** · [GNN-SPN implementation and evaluation scripts](https://github.com/ruthvikreddyv/gnn-spn)

</details>

## Visualization showcase

### [ArchViz-XR](https://github.com/ruthvikreddyv/archviz-xr) · From research diagram to interactive 3D scene

ArchViz-XR is a team project for exploring scientific diagrams in the browser. It extracts labels from a diagram, identifies how its concepts relate, and lays them out as a 3D scene. The project also includes contextual voice Q&A and a quiz.

```mermaid
flowchart LR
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
```

<details>
<summary><strong>See the implementation and run the Transformer demo locally</strong></summary>

- **Extraction and graph construction** · Tesseract and OpenCV extract text. spaCy, an LLM, and NetworkX help identify and represent concepts and relationships.
- **Spatial layout** · NetworkX positions graph nodes in three dimensions. The pipeline exports node coordinates, edge labels, explanations, and quiz questions as JSON.
- **Browser experience** · FastAPI serves the pipeline output. The React frontend uses Three.js and WebXR to present the scene.

Follow the repository setup to load the pre-cached Transformer diagram or analyze your own. [**ArchViz-XR setup →**](https://github.com/ruthvikreddyv/archviz-xr#setup--backend-python)

</details>

## Research

My main interests are **graph representation learning**, **deep reinforcement learning**, and **constrained decision-making**. I use wireless systems as one application of those methods, alongside projects in document intelligence and research visualization.

<details>
<summary><strong>C-V2X · Graph learning for resource allocation</strong></summary>

I study how a graph can represent relationships between wireless links and support channel and power allocation decisions. The public GNN-SPN repository includes supervised pretraining, PPO fine-tuning, DDQN baseline scripts, and a vehicle-density sweep for comparing policies.

[**Browse the implementation and experiments →**](https://github.com/ruthvikreddyv/gnn-spn)

</details>

<details>
<summary><strong>O-RAN · Graph-based antenna–UE association</strong></summary>

This work explores how an xApp can use graph learning to associate user equipment with candidate antennas. I built an SDR-based testbed with **srsRAN**, an **O-RAN Near-RT RIC**, and **USRP B210** hardware. The testbed received **E2SM-KPM telemetry over E2**. The antenna association policies were evaluated in simulation.

</details>

<details>
<summary><strong>EduChain · Evidence and provenance in credential verification</strong></summary>

EduChain includes an academic credential verification application and a research prototype for reasoning over evidence. The prototype looks for contradictions, tracks provenance, and checks how a decision changes when evidence is removed. Its repository includes tests and a reproducible synthetic evaluation.

[**Read the research documentation →**](https://github.com/ruthvikreddyv/educhain/tree/main/research)

</details>

## More projects

| Project | What I built |
| :--- | :--- |
| **[ParkEase](https://github.com/ruthvikreddyv/parkease)** | An OpenCV parking occupancy detector and a browser demo that shows which available bay is closest to the entrance. |
| **[Field to Family](https://github.com/ruthvikreddyv/field-to-family)** | A multilingual vegetable-ordering site with a Google Sheets catalog and a WhatsApp handoff for orders. |
| **[Personal portfolio](https://github.com/ruthvikreddyv/ruthvik-portfolio)** | A home for my software projects, research, and browser-based V2X explainers. |

## Tech stack

**Machine learning and data**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-EA8600?style=flat-square&logo=tensorflow&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-285A8E?style=flat-square&logo=scikitlearn&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)

**Software and visualization**

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-087EA4?style=flat-square&logo=react&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-007D70?style=flat-square&logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Three.js](https://img.shields.io/badge/Three.js-202630?style=flat-square&logo=threedotjs&logoColor=white)

## GitHub activity

[![GitHub contribution streak for ruthvikreddyv](https://streak-stats.demolab.com/?user=ruthvikreddyv&theme=dark&hide_border=true)](https://github.com/ruthvikreddyv)

<details>
<summary><strong>Show more GitHub statistics</strong></summary>

[![GitHub activity stats for ruthvikreddyv](https://github-profile-summary-cards.vercel.app/api/cards/stats?username=ruthvikreddyv&theme=github_dark)](https://github.com/ruthvikreddyv?tab=repositories)

</details>

---

I’m interested in collaborating on **graph learning**, **applied reinforcement learning**, and **interactive tools for research and education**.

[**Visit my portfolio**](https://ruthvik-portfolio-gules.vercel.app/#projects) · [**Browse my public repositories**](https://github.com/ruthvikreddyv?tab=repositories)
