<div align="center">

<img src="https://capsule-render.vercel.app/api?type=soft&color=0:123484,100:17409F&height=230&section=header&text=Yash%20Choudhary&fontSize=62&fontColor=FFFFFF&fontAlignY=42&desc=Models%20are%20components.%20Systems%20are%20the%20product.&descSize=22&descAlignY=68" width="100%" alt="Yash Choudhary. Models are components. Systems are the product.">

<b>B.Tech CSE (AI/ML) at SGT University</b> · Now building <a href="https://github.com/Yash-200608/UDCS">UDCS</a>, a campus compute pool

<a href="mailto:yashkadyan2008@gmail.com"><img src="https://img.shields.io/badge/Email-me-17409F?style=for-the-badge&logo=gmail&logoColor=white&labelColor=123484" alt="Email me"></a>
<a href="https://www.linkedin.com/in/yash-choudhary-a0a070381/"><img src="https://img.shields.io/badge/LinkedIn-connect-17409F?style=for-the-badge&labelColor=123484" alt="Connect on LinkedIn"></a>
<a href="#demos"><img src="https://img.shields.io/badge/Live-demos-FFD447?style=for-the-badge&labelColor=123484" alt="See live demos"></a>

</div>

I build the parts around a model that make it useful: the scheduler that runs it, the memory it draws on, the hardware it reaches, and the tests that show whether it works. I like to build things from scratch first, then compare them with the best existing tool.

## 🧩 What I build

<table>
<tr>
<td width="25%" align="center" valign="top">
<h3>🖥️ Compute</h3>
<sub>Scheduling · Sandboxing · GPU kernels · Geometry</sub>
</td>
<td width="25%" align="center" valign="top">
<h3>🔬 ML</h3>
<sub>Autograd · Quantization · Baselines · Evaluation</sub>
</td>
<td width="25%" align="center" valign="top">
<h3>🧠 Agents</h3>
<sub>Memory · Planning · Tool use · Human approval</sub>
</td>
<td width="25%" align="center" valign="top">
<h3>📡 Edge AI</h3>
<sub>LoRa · MQTT · Sensors · Vision · Voice</sub>
</td>
</tr>
</table>

## 🚀 Selected engineering work

<table>
<tr>
<td width="50%" valign="top">

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#123484","primaryTextColor":"#F2F6FF","primaryBorderColor":"#B4C8F8","lineColor":"#6E93E8","textColor":"#F2F6FF","edgeLabelBackground":"#17409F","fontSize":"18px"}}}%%
flowchart LR
R[Researcher] -->|job| C[Controller]
C --> A[Idle PC]:::hot
C --> B[Idle PC]:::hot
C -.->|waits| P[PC in use]
classDef hot fill:#FFD447,stroke:#FFD447,color:#123484
```

<h3><a href="https://github.com/Yash-200608/UDCS">UDCS</a></h3>
<strong>University Distributed Compute System</strong>
<p>Turns idle lab PCs into a shared CPU and GPU pool for researchers. <b>The person at the keyboard always comes first.</b></p>
<img src="https://img.shields.io/badge/Python-FastAPI%20%7C%20PostgreSQL-17409F?style=flat-square&labelColor=123484" alt="Python, FastAPI, PostgreSQL">
<img src="https://img.shields.io/badge/Status-working%20on%20one%20PC-FFD447?style=flat-square&labelColor=123484" alt="Status: working on one PC">
<p><code>Submit → Schedule → Pull → Sandbox → Verify</code></p>
<ul>
<li>Pull-based scheduler with leases and requeue</li>
<li>Governor that pauses or evicts work for local users</li>
<li>AppContainer and Job Object isolation</li>
<li>Checkpoints that move a job between PCs</li>
<li>Task arrays and all-or-nothing gang jobs</li>
<li>Results verified by hash before download</li>
</ul>
<a href="https://github.com/Yash-200608/UDCS">View repository →</a>
</td>
<td width="50%" valign="top">

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#123484","primaryTextColor":"#F2F6FF","primaryBorderColor":"#B4C8F8","lineColor":"#6E93E8","textColor":"#F2F6FF","edgeLabelBackground":"#17409F","fontSize":"18px"}}}%%
flowchart LR
C[Circuit] --> K[GPU kernels]:::hot
K --> S[Samples]
K --> E[Expectations]
Q[Qiskit] <--> C
classDef hot fill:#FFD447,stroke:#FFD447,color:#123484
```

<h3><a href="https://github.com/Yash-200608/gpu-quantum-sim">qsim</a></h3>
<strong>GPU Quantum Circuit Simulator</strong>
<p>A state-vector simulator with gate kernels written from scratch on CUDA tensors. <b>Over 2× faster than Qiskit Aer on a 29-qubit QFT.</b></p>
<img src="https://img.shields.io/badge/Python-PyTorch%20%7C%20CUDA-17409F?style=flat-square&labelColor=123484" alt="Python, PyTorch, CUDA">
<img src="https://img.shields.io/badge/Status-benchmarked-FFD447?style=flat-square&labelColor=123484" alt="Status: benchmarked">
<p><code>Circuit → Kernels → State → Sample / Expect</code></p>
<ul>
<li>29 qubits on a 12 GB GPU</li>
<li>Own kernels for one-qubit, two-qubit, controlled, diagonal and swap gates</li>
<li>Random circuits checked against Qiskit</li>
<li>Refuses circuits that won't fit in memory</li>
<li>Converts to and from Qiskit</li>
<li>That lead is in single precision; Aer wins on GHZ and in double precision</li>
</ul>
<a href="https://github.com/Yash-200608/gpu-quantum-sim">View repository →</a>
</td>
</tr>
<tr>
<td width="50%" valign="top">

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#123484","primaryTextColor":"#F2F6FF","primaryBorderColor":"#B4C8F8","lineColor":"#6E93E8","textColor":"#F2F6FF","edgeLabelBackground":"#17409F","fontSize":"18px"}}}%%
flowchart LR
X[x] --> M((×))
W[w] --> M
M <-->|values, gradients| R[ReLU]
R <--> L[Loss]:::hot
classDef hot fill:#FFD447,stroke:#FFD447,color:#123484
```

<h3><a href="https://github.com/Yash-200608/Minitorch">MiniTorch</a></h3>
<strong>Glass-Box Deep Learning Framework</strong>
<p>Autograd, training and compression built from first principles on NumPy, so <b>every gradient can be inspected.</b></p>
<img src="https://img.shields.io/badge/Python-NumPy-17409F?style=flat-square&labelColor=123484" alt="Python, NumPy">
<img src="https://img.shields.io/badge/Status-core%20complete-FFD447?style=flat-square&labelColor=123484" alt="Status: core complete">
<p><code>Tensor → Graph → Backward → Explain → Compress</code></p>
<ul>
<li>Reverse-mode autograd with gradient checks</li>
<li>SGD, Adam, trainer and checkpoints</li>
<li>Tools that trace where a gradient came from</li>
<li>Uniform, codebook and mixed-precision quantization</li>
<li>Quantization-aware training (experimental)</li>
<li>Experiment Lab for same-seed comparisons</li>
</ul>
<a href="https://github.com/Yash-200608/Minitorch">View repository →</a>
</td>
<td width="50%" valign="top">

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#123484","primaryTextColor":"#F2F6FF","primaryBorderColor":"#B4C8F8","lineColor":"#6E93E8","textColor":"#F2F6FF","edgeLabelBackground":"#17409F","fontSize":"18px"}}}%%
flowchart LR
B[Brain]:::hot <-->|signed MQTT| J[Jarvis]
J --> P[PC]
J --> H[Phone]
J --> A[Arduino]
classDef hot fill:#FFD447,stroke:#FFD447,color:#123484
```

<h3><a href="https://github.com/Yash-200608/Brain">Brain</a> + <a href="https://github.com/Yash-200608/Jarvis-2.0">Jarvis 2.0</a></h3>
<strong>Local-First Assistant, Split in Two</strong>
<p>Brain remembers, plans and gives permission. Jarvis is the voice and hands. <b>Risky actions wait for separate approval.</b></p>
<img src="https://img.shields.io/badge/Python-FastAPI%20%7C%20Ollama%20%7C%20MQTT-17409F?style=flat-square&labelColor=123484" alt="Python, FastAPI, Ollama, MQTT">
<img src="https://img.shields.io/badge/Status-in%20development-FFD447?style=flat-square&labelColor=123484" alt="Status: in development">
<p><code>Understand → Plan → Retrieve → Reason → Act → Learn</code></p>
<ul>
<li>Vector, structured, episodic and graph memory</li>
<li>Planner, executor, research and critic agents</li>
<li>Separate approver keys for risky actions</li>
<li>Signed messages between Brain and devices</li>
<li>Wake word, PC control and phone control</li>
<li>Jarvis extends Microsoft's <a href="https://github.com/microsoft/JARVIS">HuggingGPT</a></li>
</ul>
<a href="https://github.com/Yash-200608/Brain">View repository →</a>
</td>
</tr>
<tr>
<td width="50%" valign="top">

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#123484","primaryTextColor":"#F2F6FF","primaryBorderColor":"#B4C8F8","lineColor":"#6E93E8","textColor":"#F2F6FF","edgeLabelBackground":"#17409F","fontSize":"18px"}}}%%
flowchart LR
I[Incident report] --> F[Facts + quotes]
F --> H[Hypotheses]
H --> P[Person decides]:::hot
classDef hot fill:#FFD447,stroke:#FFD447,color:#123484
```

<h3><a href="https://github.com/Yash-200608/rca-copilot">RCA Copilot</a></h3>
<strong>AI-Assisted Root Cause Analysis</strong>
<p>Turns a drug-manufacturing incident report into a draft investigation, with <b>each value checked against a quote in the source.</b></p>
<img src="https://img.shields.io/badge/LangGraph-FastAPI%20%7C%20React-17409F?style=flat-square&labelColor=123484" alt="LangGraph, FastAPI, React">
<img src="https://img.shields.io/badge/Status-prototype-FFD447?style=flat-square&labelColor=123484" alt="Status: prototype">
<p><code>Report → Extract → Ground → Hypothesise → Review</code></p>
<ul>
<li>5 Whys, fishbone and corrective actions</li>
<li>Evidence for and against each hypothesis</li>
<li>Limits checked in code, not by the model</li>
<li>Search for similar past investigations</li>
<li>AI never overwrites a human edit</li>
<li>Only a person can confirm a cause</li>
</ul>
<a href="https://github.com/Yash-200608/rca-copilot">View repository →</a>
</td>
<td width="50%" valign="top">

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#123484","primaryTextColor":"#F2F6FF","primaryBorderColor":"#B4C8F8","lineColor":"#6E93E8","textColor":"#F2F6FF","edgeLabelBackground":"#17409F","fontSize":"18px"}}}%%
flowchart LR
A[Sensor node] -->|LoRa| G[Gateway]:::hot
B[Sensor node] -->|LoRa| G
G --> D[Dashboard]
classDef hot fill:#FFD447,stroke:#FFD447,color:#123484
```

<h3><a href="https://github.com/Yash-200608/AEIOS">AEIOS</a></h3>
<strong>Environmental Intelligence for Remote Places</strong>
<p>Air and climate sensing for forests and mountains, designed for <b>solar power and no internet.</b> Built with <a href="https://github.com/Rao-Piyush-Yadav">Rao Piyush Yadav</a>.</p>
<img src="https://img.shields.io/badge/ESP--IDF-LoRa%20%7C%20TypeScript-17409F?style=flat-square&labelColor=123484" alt="ESP-IDF, LoRa, TypeScript">
<img src="https://img.shields.io/badge/Status-in%20development-FFD447?style=flat-square&labelColor=123484" alt="Status: in development">
<p><code>Sense → Transmit → Ingest → Detect → Display</code></p>
<ul>
<li>ESP-IDF firmware with host-side tests</li>
<li>Own binary radio protocol, frozen at v1</li>
<li>Edge gateway with local storage</li>
<li>Simulator that needs no hardware</li>
<li>Web dashboard for operators</li>
<li>Requirements traced through to tests</li>
</ul>
<a href="https://github.com/Yash-200608/AEIOS">View repository →</a>
</td>
</tr>
</table>

## 📏 What I measured

I publish the result even when my idea loses.

| Question | Result |
|---|---|
| [Can my own GPU kernels compete with Qiskit Aer?](https://github.com/Yash-200608/gpu-quantum-sim) | **Yes, on some circuits.** A 29-qubit QFT took 5.70 s, against 13.23 s for Aer on the same GPU. Aer won on GHZ circuits. |
| [Can a local 7B model judge whether a claim is supported?](https://github.com/Yash-200608/llm-eval) | **Not well enough.** Kappa was 0.48 and my bar was 0.60. RAGAS and DeepEval missed it too. |
| [Does a graph neural network beat boosted trees at finding money mules?](https://github.com/Yash-200608/mule-rings) | **No.** LightGBM with rules reached 0.58 PR-AUC. The GNN reached 0.32. |
| [How far does fine-tuning beat TF-IDF on multilingual reviews?](https://github.com/Yash-200608/review-sentiment) | **By 0.028 macro-F1.** XLM-RoBERTa scored 0.929 on 71,032 test reviews. |
| [Does CLIP find images that share objects with the query?](https://github.com/Yash-200608/image-search) | **Usually.** Precision@10 was 0.81 with the "person" category left out. Random picks got 0.09. |
| [Do clusters of insider buying predict returns?](https://github.com/Yash-200608/insider-radar) | **Only briefly.** Returns stood out from placebo dates over one session, but not over 60. |
| [Can public data flag shipping disruption early?](https://github.com/Yash-200608/argos-atlas) | **Partly.** In one backtest, a watch came 2 days before the Red Sea attacks. The full warning came 37 days after. |

<a name="demos"></a>

## ▶️ Live demos

<table>
<tr>
<td width="33%" valign="top">
<h3>SplitGoa</h3>
<p>Type "Rahul paid twelve hundred for dinner, Aman owes 300" and see who owes whom.</p>
<code>JavaScript</code> <code>No dependencies</code>
<br><br>
<a href="https://yash-200608.github.io/SplitGoa/"><b>Open the app →</b></a><br>
<a href="https://github.com/Yash-200608/SplitGoa">View code</a>
</td>
<td width="33%" valign="top">
<h3>PERRY</h3>
<p>Turns lab reports and prescriptions into a health timeline you can question in 13 languages. The demo uses synthetic data and no live model.</p>
<code>Ollama</code> <code>FHIR</code> <code>Streamlit</code>
<br><br>
<a href="https://bytexl-dkbehxqvatgepvl9agprgv.streamlit.app/"><b>Open the app →</b></a><br>
<a href="https://github.com/Yash-200608/ByteXL">View code</a>
</td>
<td width="33%" valign="top">
<h3>Knowledge Database</h3>
<p>A searchable knowledge base with live statistics, built with <a href="https://github.com/Amanrao301106">Aman</a>.</p>
<code>React</code> <code>Flask</code> <code>MySQL</code>
<br><br>
<a href="https://universal-knowledge-database.vercel.app"><b>Open the app →</b></a><br>
<a href="https://github.com/Yash-200608/Universal-Knowledge-Database">View code</a>
</td>
</tr>
</table>

## 🛠️ More engineering work

<table>
<tr>
<td width="33%" valign="top">
<h3><a href="https://github.com/Yash-200608/GeoConstraint">GeoConstraint</a></h3>
<p>A 3D geometry library and constraint solver, the kind of maths behind CAD sketches.</p>
<code>C++20</code> <code>Eigen</code> <code>CMake</code>
</td>
<td width="33%" valign="top">
<h3><a href="https://github.com/Yash-200608/mobility-assistant">Mobility Assistant</a></h3>
<p>Gait analysis, fall detection and spoken obstacle alerts from a camera and an IMU.</p>
<code>MediaPipe</code> <code>YOLOv8</code> <code>Arduino</code>
</td>
<td width="33%" valign="top">
<h3><a href="https://github.com/Yash-200608/Voice-Cloning">Voice Cloning</a></h3>
<p>Offline voice identities that remember pronunciation, style and context.</p>
<code>Chatterbox</code> <code>Resemblyzer</code>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<h3><a href="https://github.com/Yash-200608/HRM">HRM</a> + <a href="https://github.com/Yash-200608/-Subscription-Billing-Service">Billing</a></h3>
<p>A multi-tenant HR platform, with subscriptions and invoices kept in their own service.</p>
<code>TypeScript</code> <code>MongoDB</code> <code>Redis</code>
</td>
<td width="33%" valign="top">
<h3><a href="https://github.com/Yash-200608/robot-agent-reliability-lab">Agent Reliability Lab</a></h3>
<p>288 simulated robot tasks that test whether an agent picks the right tool and stays safe.</p>
<code>Python</code> <code>MCP</code> <code>Statistics</code>
</td>
<td width="33%" valign="top">
<h3><a href="https://github.com/Yash-200608/TigerGraph-Agentic-Fraud-Investigation">Fraud Investigator</a></h3>
<p>An agent that investigates fraud cases using only approved graph queries.</p>
<code>TigerGraph</code> <code>GraphRAG</code> <code>MCP</code>
</td>
</tr>
</table>

<details>
<summary><b>Smaller and earlier projects</b></summary>
<br>

- [DENTOVISION](https://github.com/Yash-200608/DENTOVISION): finds caries and periapical lesions in dental X-rays. Research prototype, not for clinical use.
- [Physio](https://github.com/Yash-200608/Physio): a posture monitor that runs entirely on your machine
- [AI Code Reviewer](https://github.com/Yash-200608/AI_Code_Reviewer): rule-based Python review using the syntax tree
- [Python Keylogger](https://github.com/Yash-200608/Python-keylogger): an educational tool that asks for consent and runs visibly
- [C Mini Projects](https://github.com/Yash-200608/C-language-mini-projects): my first college programs

</details>

## ⚙️ How I engineer

<table>
<tr>
<td width="33%" valign="top"><h3>Fail closed</h3>Brain refuses every protected request until its keys are set.</td>
<td width="33%" valign="top"><h3>Keep people in charge</h3>RCA Copilot suggests causes. Only a person can confirm one.</td>
<td width="33%" valign="top"><h3>Set the bar first</h3>My LLM judge gets one run on its test data, against a fixed pass mark.</td>
</tr>
<tr>
<td width="33%" valign="top"><h3>Beat a baseline</h3>qsim is timed against Qiskit Aer. Image search is scored against random.</td>
<td width="33%" valign="top"><h3>Separate ownership</h3>HRM never reads billing data. It asks the billing service.</td>
<td width="33%" valign="top"><h3>State the limits</h3>UDCS lists what is built, what is tested and what is still open.</td>
</tr>
</table>

## 🧰 Technical toolkit

| Area | Also working with |
|---|---|
| **ML and vision** | Transformers · LightGBM · FAISS · CLIP · YOLOv8 · MediaPipe |
| **LLM systems** | Ollama · LangGraph · MCP · GraphRAG · RAGAS |
| **Edge and devices** | ESP-IDF · LoRa · MQTT · IMU sensors |
| **Data** | TigerGraph · DuckDB · SQLite · BullMQ |

<div align="center">

<img src="https://skillicons.dev/icons?i=python,cpp,c,ts,js,pytorch,opencv,fastapi,flask,nodejs,react,postgres,mysql,mongodb,redis,docker,arduino,cmake,githubactions,git&perline=10" alt="Python, C++, C, TypeScript, JavaScript, PyTorch, OpenCV, FastAPI, Flask, Node.js, React, PostgreSQL, MySQL, MongoDB, Redis, Docker, Arduino, CMake, GitHub Actions, Git">

</div>

## 📊 GitHub activity

<div align="center">

<picture><source media="(prefers-color-scheme: dark)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=Yash-200608&theme=github_dark"><img width="98%" src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=Yash-200608&theme=github" alt="Contributions over the last year"></picture>

<picture><source media="(prefers-color-scheme: dark)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=Yash-200608&theme=github_dark&exclude=HTML%2CCSS"><img width="48%" src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=Yash-200608&theme=github&exclude=HTML%2CCSS" alt="Languages by repository"></picture>
<picture><source media="(prefers-color-scheme: dark)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=Yash-200608&theme=github_dark&exclude=HTML%2CCSS"><img width="48%" src="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=Yash-200608&theme=github&exclude=HTML%2CCSS" alt="Languages by commit"></picture>

</div>

## 🎓 Experience and learning

<table>
<tr>
<td width="50%" valign="top">
<h3>Education</h3>
<b>B.Tech, Computer Science and Engineering (AI/ML)</b><br>
SGT University · 100% merit scholarship
<h3>Certifications</h3>
Microsoft Azure AI Fundamentals (AI-900)<br>
Microsoft Azure Fundamentals (AZ-900)<br>
Deloitte Data Analytics Job Simulation<br>
Investment Banking Job Simulation, Forage
<br><br>
</td>
<td width="50%" valign="top">
<h3>Engineering contributions</h3>
<b>Colado</b><br>
Frontend and AI product work, including context retention and LLM workflows.
<br><br>
<b>SGT Navigator</b><br>
Backend work on APIs, authentication, databases and university workflows.
</td>
</tr>
</table>

## 🧭 Where I'm heading

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#123484","primaryTextColor":"#F2F6FF","primaryBorderColor":"#B4C8F8","lineColor":"#6E93E8","textColor":"#F2F6FF","edgeLabelBackground":"#17409F","fontSize":"18px"}}}%%
flowchart LR
A([Remember]) --> B([Reason]) --> C([Perceive]) --> D([Plan]) --> E([Act]) --> F([Adapt]):::hot
classDef hot fill:#FFD447,stroke:#FFD447,color:#123484
```

I want to build systems that can do all six reliably in the real world. The next steps:

| Project | Next test |
|---|---|
| **UDCS** | Run one training job across two physical PCs and measure the speedup |
| **qsim** | Gate fusion, faster double precision, then 30 qubits |
| **Argos Atlas** | A full week of live monitoring without supervision |
| **Agent Reliability Lab** | The first runs with a live LLM |

<div align="center">
<br>

**Let's build something real.**

<a href="mailto:yashkadyan2008@gmail.com">Email</a> · <a href="https://www.linkedin.com/in/yash-choudhary-a0a070381/">LinkedIn</a>

</div>
