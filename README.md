# Hi, I’m Ruthvik Reddy Veerannagari

**AI & Machine Learning · Graph Neural Networks · Reinforcement Learning · Full-Stack Development**

[**Portfolio**](https://ruthvik-portfolio-gules.vercel.app/#projects) · [**Interactive demos**](#interactive-demos) · [**All projects**](#all-projects) · [**Showcase**](#visualization-showcase) · [**Research**](#research) · [**GitHub activity**](#github-activity)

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
| **[Field to Family](https://field-to-family.vercel.app/)** | Browse produce in English, Telugu, and Hindi, then preview the WhatsApp order handoff. |
| **[ArchViz-XR](https://archviz-xr-nlp.vercel.app/)** | Explore the Transformer example or upload a diagram to inspect its 3D graph. |
| **[Contact Sheet](https://photo-sharing-platform-five.vercel.app/)** | Explore the workflow for team uploads, photo curation, and PIN-protected galleries. |
| **[MoodNest](https://mental-health-tracker-rosy.vercel.app/)** | Try a mood check-in or browse the guided breathing and grounding exercises. |
| **[EduChain](https://educhain-blush.vercel.app/)** | Try the document workflow with a synthetic, text-based credential PDF. |
| **[Seva Pravaham](https://seva-pravaham.vercel.app/)** | Explore the Telugu-first demo for fictional applications or open the Telangana directory. |
| **[Opollo Medical](https://opollo-medical-vantimamidi.vercel.app/)** | Search the product catalog and explore the availability enquiry flow. |

The V2X explorers illustrate concepts with simulated traffic scenes. The ParkEase browser demo uses a saved occupancy snapshot.

## All projects

| Project | Area | Demo or overview | Source |
| --- | --- | --- | --- |
| [ArchViz-XR](#archviz-xr) | Scientific visualization | [Open](https://archviz-xr-nlp.vercel.app/) | [GitHub](https://github.com/ruthvikreddyv/archviz-xr) |
| [GNN-SPN](#gnn-spn) | C-V2X research | [Open](https://ruthvik-portfolio-gules.vercel.app/research/gnn-spn.html) | [GitHub](https://github.com/ruthvikreddyv/gnn-spn) |
| [GNN-D3QN](#gnn-d3qn) | C-V2X research | [Open](https://ruthvik-portfolio-gules.vercel.app/research/gnn-d3qn.html) | Private |
| [EduChain](#educhain) | Credential verification | [Open](https://educhain-blush.vercel.app/) | [GitHub](https://github.com/ruthvikreddyv/educhain) |
| [ParkEase](#parkease) | Computer vision | [Open](https://parkease-demo-iota.vercel.app/) | [GitHub](https://github.com/ruthvikreddyv/parkease) |
| [MoodNest](#moodnest) | Personal reflection | [Open](https://mental-health-tracker-rosy.vercel.app/) | [GitHub](https://github.com/ruthvikreddyv/mental-health-tracker) |
| [Contact Sheet](#contact-sheet) | Photo sharing | [Open](https://photo-sharing-platform-five.vercel.app/) | [GitHub](https://github.com/ruthvikreddyv/photo-sharing-platform) |
| [Field to Family](#field-to-family) | Local commerce | [Open](https://field-to-family.vercel.app/) | [GitHub](https://github.com/ruthvikreddyv/field-to-family) |
| [LendFundz](#lendfundz) | Personal-finance education | [Open](https://lendfundz.vercel.app/) | Private |
| [Seva Pravaham](#seva-pravaham) | Civic technology | [Open](https://seva-pravaham.vercel.app/) | Private |
| [Opollo Medical](#opollo-medical) | Local commerce | [Open](https://opollo-medical-vantimamidi.vercel.app/) | Private |
| [SkyGuard AI](#skyguard-ai) | Simulated RF research | [Overview](https://ruthvik-portfolio-gules.vercel.app/#projects) | Private |
| [Personal Portfolio](#personal-portfolio) | Research and software portfolio | [Open](https://ruthvik-portfolio-gules.vercel.app/) | [GitHub](https://github.com/ruthvikreddyv/ruthvik-portfolio) |

## Visualization showcase

### ArchViz-XR

Turns a research diagram into an interactive 3D graph with contextual questions and a quiz.

[**Open ArchViz-XR**](https://archviz-xr-nlp.vercel.app/) · [**Browse source**](https://github.com/ruthvikreddyv/archviz-xr)

~~~mermaid
flowchart TD
    A["Research diagram"] --> B["Text and layout extraction"]
    B --> C["Semantic graph"]
    C --> D["3D layout"]
    D --> E["WebXR viewer"]
    C --> F["Voice Q&A"]
    C --> G["Quiz"]
    classDef input fill:#DBEAFE,stroke:#2563EB,color:#1E3A8A
    classDef process fill:#EDE9FE,stroke:#7C3AED,color:#4C1D95
    classDef output fill:#CCFBF1,stroke:#0D9488,color:#134E4A
    class A,B input
    class C,D process
    class E,F,G output
~~~

<details>
<summary>Workflow and project preview</summary>

OCR extracts labels from an uploaded image or PDF. The pipeline identifies concepts and relationships, then assigns spatial coordinates to the resulting graph. Try the Transformer example to see how the same graph supports the viewer, questions, and quiz.

![Portfolio preview for ArchViz-XR](https://raw.githubusercontent.com/ruthvikreddyv/ruthvik-portfolio/main/public/work/archviz-xr.svg)

**Built with** Python, FastAPI, Tesseract, NetworkX, React, Three.js, WebXR

</details>

### GNN-SPN

Learns radio channel and transmit-power choices for simulated vehicle links through supervised pretraining and PPO.

[**Open the V2X explorer**](https://ruthvik-portfolio-gules.vercel.app/research/gnn-spn.html) · [**Browse source**](https://github.com/ruthvikreddyv/gnn-spn)

<details>
<summary>Workflow and project preview</summary>

Bit-error-rate-constrained labels guide the first training phase. PPO then fine-tunes the policy with simulator rewards. The repository includes a DDQN baseline and a density sweep across 20–100 vehicles.

![Portfolio preview for GNN-SPN](https://raw.githubusercontent.com/ruthvikreddyv/ruthvik-portfolio/main/public/work/gnn-spn.svg)

~~~mermaid
flowchart TD
    A["Simulated vehicle links"] --> B["Graph attention encoder"]
    C["Feasible action labels"] --> D["Supervised pretraining"]
    B --> D
    D --> E["PPO fine-tuning"]
    F["Simulator rewards"] --> E
    E --> G["Channel and power policy"]
~~~

**Built with** Python, TensorFlow, graph attention, PPO

</details>

### GNN-D3QN

Uses graph learning and a dueling value network to allocate radio resources in simulated traffic.

[**Open the V2X explorer**](https://ruthvik-portfolio-gules.vercel.app/research/gnn-d3qn.html)

<details>
<summary>Workflow and project preview</summary>

The graph encoder represents relationships among vehicle links. The dueling Q-network scores channel and power choices, and the simulator provides rewards for training. In the explorer, step through Connect, Estimate, and Select.

![Portfolio preview for GNN-D3QN](https://raw.githubusercontent.com/ruthvikreddyv/ruthvik-portfolio/main/public/work/gnn-d3qn.svg)

~~~mermaid
flowchart TD
    A["Vehicle link state"] --> B["Graph encoder"]
    B --> C["State value"]
    B --> D["Action advantages"]
    C --> E["Action scores"]
    D --> E
    E --> F["Channel and power choice"]
~~~

**Built with** Python, TensorFlow, graph neural networks, Dueling Double DQN

</details>

### EduChain

Extracts fields from academic PDFs and calculates fingerprints for an optional wallet-connected registry.

[**Open EduChain**](https://educhain-blush.vercel.app/) · [**Browse source**](https://github.com/ruthvikreddyv/educhain) · [**Research guide**](https://github.com/ruthvikreddyv/educhain/tree/main/research)

<details>
<summary>Workflow and project preview</summary>

The app extracts labelled fields from text-based PDFs and returns a SHA-256 fingerprint. A separate research prototype explores how shared sources, missing observations, or contradictions affect a credential decision.

![Portfolio preview for EduChain](https://raw.githubusercontent.com/ruthvikreddyv/ruthvik-portfolio/main/public/work/educhain.svg)

~~~mermaid
flowchart TD
    A["Text-based credential PDF"] --> B["PDF parser"]
    B --> C["Extracted credential fields"]
    A --> D["Document fingerprint"]
    D --> E["Optional registry lookup"]
    E --> F["Registration and revocation status"]
~~~

**Built with** Next.js, FastAPI, pypdf, Solidity, Hardhat

</details>

### ParkEase

Visualizes parking bay occupancy and recommends the closest available space from a saved snapshot.

[**Try the parking simulation**](https://parkease-demo-iota.vercel.app/) · [**Browse source**](https://github.com/ruthvikreddyv/parkease)

<details>
<summary>Workflow and project preview</summary>

Change a bay’s occupancy to simulate an arrival or departure and see the recommendation update. The repository also documents an optional local camera worker and a separate account-backed reservation service.

![Portfolio preview for ParkEase](https://raw.githubusercontent.com/ruthvikreddyv/ruthvik-portfolio/main/public/work/parkease.webp)

~~~mermaid
flowchart TD
    A["Selected parking bay"] --> B{"Simulated event"}
    B -->|Arrival| C["Mark occupied"]
    B -->|Departure| D["Mark available"]
    C --> E["Recompute available bays"]
    D --> E
    E --> F["Recommend nearest bay"]
~~~

**Built with** Python, OpenCV, Flask, JavaScript

</details>

### MoodNest

Offers account-free mood check-ins, journaling, guided breathing, and grounding exercises.

[**Open MoodNest**](https://mental-health-tracker-rosy.vercel.app/) · [**Browse source**](https://github.com/ruthvikreddyv/mental-health-tracker)

<details>
<summary>Workflow and project preview</summary>

A quick check-in stores a mood. An expanded check-in adds optional context. The seven-day view lists entries for the selected date, and JSON export lets users keep a copy of their browser-local data.

![Portfolio preview for MoodNest](https://raw.githubusercontent.com/ruthvikreddyv/ruthvik-portfolio/main/public/work/mental-health-tracker.svg)

~~~mermaid
flowchart TD
    A["Mood check-in"] --> B{"Add context?"}
    B -->|Quick log| C["Save mood"]
    B -->|Optional notes| D["Save mood and context"]
    C --> E["Browser storage"]
    D --> E
    E --> F["Seven-day history"]
    E --> G["JSON export"]
~~~

**Built with** Python, Django, JavaScript, browser storage

</details>

### Contact Sheet

Lets event teams collaborate on uploads and send customers a PIN-protected gallery.

[**Open Contact Sheet**](https://photo-sharing-platform-five.vercel.app/) · [**Browse source**](https://github.com/ruthvikreddyv/photo-sharing-platform)

<details>
<summary>Workflow and project preview</summary>

Team members upload photos to assigned events. When the lead publishes a selection, customers get a link and PIN for that snapshot. A later selection takes effect when the gallery is published again.

![Portfolio preview for Contact Sheet](https://raw.githubusercontent.com/ruthvikreddyv/ruthvik-portfolio/main/public/work/photo-sharing-platform.svg)

~~~mermaid
flowchart TD
    A["Team uploads"] --> B["Lead selects photos"]
    B --> C["Publish gallery snapshot"]
    C --> D{"Customer enters PIN"}
    D -->|Accepted| E["Show published photos"]
    D -->|Rejected| F["Ask again"]
~~~

**Built with** React, TypeScript, Express, Prisma

</details>

### Field to Family

A Hyderabad produce storefront with English, Telugu, and Hindi product labels.

[**Browse the produce storefront**](https://field-to-family.vercel.app/) · [**Browse source**](https://github.com/ruthvikreddyv/field-to-family)

<details>
<summary>Workflow and project preview</summary>

Customers build a basket, check delivery eligibility, and finalize the handoff in WhatsApp. When the shop connects Google Sheets, staff can manage the catalog and review order references.

![Portfolio preview for Field to Family](https://raw.githubusercontent.com/ruthvikreddyv/ruthvik-portfolio/main/public/work/field-to-family.svg)

~~~mermaid
flowchart TD
    A["Product catalog"] --> B["Customer basket"]
    B --> C{"Delivery check"}
    C -->|Serviceable| D["Prepare order"]
    C -->|Outside area| E["Review address"]
    D --> F["WhatsApp draft"]
    D --> G["Order sheet when connected"]
~~~

**Built with** Next.js, React, Google Sheets, Apps Script

</details>

### LendFundz

Offers calculators and guides for comparing loans, investments, insurance, credit cards, and budgets.

[**Explore the calculators**](https://lendfundz.vercel.app/)

<details>
<summary>Workflow and project preview</summary>

Visitors can compare scenarios without an account. Signed-in users can save shortcuts to guides and calculators. The Vercel and AWS builds have separate accounts and saved pages.

![Portfolio preview for LendFundz](https://raw.githubusercontent.com/ruthvikreddyv/ruthvik-portfolio/main/public/work/lendfundz.svg)

~~~mermaid
flowchart TD
    A["Finance topic"] --> B["Pick a calculator"]
    A --> C["Read a guide"]
    B --> D["Enter scenario values"]
    D --> E["Review the estimate"]
    B --> F["Optional saved shortcut"]
    C --> F
~~~

**Built with** Django, JavaScript, Node.js, Vercel, AWS Amplify

</details>

### Seva Pravaham

A Telugu-first demo for reviewing, verifying, and deciding fictional income certificate applications.

[**Open the fictional-data demo**](https://seva-pravaham.vercel.app/) · [**Browse the directory**](https://seva-pravaham.vercel.app/telangana)

<details>
<summary>Workflow and project preview</summary>

Each staff role has a separate review stage. Decisions and returns are recorded in an audit history. The public demo also includes a browsable Telangana directory.

![Portfolio preview for Seva Pravaham](https://raw.githubusercontent.com/ruthvikreddyv/ruthvik-portfolio/main/public/work/seva-pravaham.svg)

~~~mermaid
flowchart TD
    A["Clerk review"] --> B["Field or desk verification"]
    B --> C{"Officer decision"}
    C -->|Approve| D["Watermarked demo acknowledgement"]
    C -->|Reject| E["Recorded decision"]
    C -->|Return| F["Record correction request"]
    F --> G["Resume at recorded stage"]
~~~

**Built with** Next.js, TypeScript, SQLite, PostgreSQL

</details>

### Opollo Medical

A searchable storefront and order-enquiry workflow for a local pharmacy and general store.

[**Browse the storefront**](https://opollo-medical-vantimamidi.vercel.app/)

<details>
<summary>Workflow and project preview</summary>

Customers browse a public catalog and request a product size or quantity. Store staff check availability and price before confirming the request.

![Portfolio preview for Opollo Medical](https://raw.githubusercontent.com/ruthvikreddyv/ruthvik-portfolio/main/public/work/opollo-medical.svg)

~~~mermaid
flowchart TD
    A["Product catalog"] --> B["Customer enquiry"]
    B --> C["Staff check stock and price"]
    C --> D{"Can fulfil?"}
    D -->|Yes| E["Confirm request"]
    D -->|No| F["Follow up with customer"]
~~~

**Built with** JavaScript, Python, Excel, Vercel

</details>

### SkyGuard AI

A hackathon proof of concept for classifying simulated radio-frequency spectrograms and replaying results in a dashboard.

[**See the portfolio overview**](https://ruthvik-portfolio-gules.vercel.app/#projects)

<details>
<summary>Workflow and project preview</summary>

The replay shows recorded classifications and anomaly indicators for scripted events. The evaluation uses synthetic data. A project overview is available in the public portfolio.

![Portfolio preview for SkyGuard AI](https://raw.githubusercontent.com/ruthvikreddyv/ruthvik-portfolio/main/public/work/skyguard-ai.svg)

~~~mermaid
flowchart TD
    A["Simulated RF data"] --> B["Spectrograms"]
    B --> C["Classification output"]
    B --> D["Anomaly indicators"]
    C --> E["Scripted replay"]
    D --> E
    E --> F["Browser dashboard"]
~~~

**Built with** Python, PyTorch, browser dashboard

</details>

### Personal Portfolio

Collects my software projects, publications, experience, and interactive C-V2X explainers in one site.

[**Visit the portfolio**](https://ruthvik-portfolio-gules.vercel.app/) · [**Browse source**](https://github.com/ruthvikreddyv/ruthvik-portfolio)

<details>
<summary>Workflow and project preview</summary>

The project catalog links to live demos and public repositories. The standalone V2X explorers illustrate policy decisions with simulated traffic scenes and can be opened directly.

![Portfolio preview for Personal Portfolio](https://raw.githubusercontent.com/ruthvikreddyv/ruthvik-portfolio/main/public/work/ruthvik-portfolio.svg)

~~~mermaid
flowchart TD
    A["Portfolio"] --> B["Project catalog"]
    A --> C["Research record"]
    B --> D["Demos and source"]
    C --> E["Publication details"]
    B --> F["V2X explainers"]
    C --> F
~~~

**Built with** Next.js, React, TypeScript, Tailwind CSS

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

~~~mermaid
flowchart TD
    A["srsRAN gNB and USRP B210"] -->|E2SM-KPM reports| B["Near-RT RIC telemetry"]
    C["Simulated channel inputs"] --> D["GNN association scores"]
    D --> E["Sequential greedy decoding"]
    D --> F["Hungarian decoding"]
    E --> G["Simulation comparison"]
    F --> G
~~~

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
