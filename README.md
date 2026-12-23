<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://capsule-render.vercel.app/api?type=waving&color=0:0f172a%2C50:1e293b%2C100:2563eb&height=210&section=header&text=Yash%20Choudhary&fontSize=52&fontColor=ffffff&fontAlignY=38&desc=AI%20Systems%20%7C%20ML%20Infrastructure%20%7C%20Edge%20%26amp%3B%20Distributed%20Systems&descAlignY=64&descSize=18">
  <source media="(prefers-color-scheme: light)" srcset="https://capsule-render.vercel.app/api?type=waving&color=0:0f172a%2C50:1e293b%2C100:2563eb&height=210&section=header&text=Yash%20Choudhary&fontSize=52&fontColor=ffffff&fontAlignY=38&desc=AI%20Systems%20%7C%20ML%20Infrastructure%20%7C%20Edge%20%26amp%3B%20Distributed%20Systems&descAlignY=64&descSize=18">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f172a%2C50:1e293b%2C100:2563eb&height=210&section=header&text=Yash%20Choudhary&fontSize=52&fontColor=ffffff&fontAlignY=38&desc=AI%20Systems%20%7C%20ML%20Infrastructure%20%7C%20Edge%20%26amp%3B%20Distributed%20Systems&descAlignY=64&descSize=18" width="100%" alt="Yash Choudhary"/>
</picture>

<br>

<h3>I build AI systems, not just AI models.</h3>

</div>

A model can answer a question. It can't remember you, share a computer politely or tell you when it's wrong. Those missing parts are what I work on, and this page is the story of how I got there.

## 🌱 It started with C

My first repository here was a set of [console games and small programs in C](https://github.com/Yash-200608/C-language-mini-projects). Next came tools that looked at other things: a [code reviewer](https://github.com/Yash-200608/AI_Code_Reviewer) that reads Python's syntax tree, and a [keylogger](https://github.com/Yash-200608/Python-keylogger) that asks for consent and stays visible, built to learn how they work.

## 🎙️ Then came software that could see and speak

<div align="center">

<table>
<tr>
<td width="50%" valign="top">

<h3>🦾 <a href="https://github.com/Yash-200608/Jarvis-2.0">Jarvis 2.0</a></h3>

<strong>The Voice and Hands</strong>

An assistant you talk to, which then <b>does the thing</b> on your PC or phone. It extends Microsoft's <a href="https://github.com/microsoft/JARVIS">HuggingGPT</a>.

<img src="https://img.shields.io/badge/Architecture-Voice%20Assistant-d97706?style=flat-square" alt="Architecture: Voice Assistant"/>
<img src="https://img.shields.io/badge/Built%20with-Python%20%7C%20MQTT%20%7C%20ADB-0f172a?style=flat-square" alt="Built with Python | MQTT | ADB"/>

<code>Wake → Listen → Understand → Act</code>

<ul>
<li>Wakes to “Hey Jarvis”</li>
<li>Clicks and types on the PC</li>
<li>Sends texts and makes calls</li>
<li>Talks to an Arduino</li>
</ul>

<a href="https://github.com/Yash-200608/Jarvis-2.0">View repository →</a>

</td>
<td width="50%" valign="top">

<h3>🎙️ <a href="https://github.com/Yash-200608/Voice-Cloning">Voice-Cloning</a></h3>

<strong>Persistent Voice Identity</strong>

An offline app where a voice is more than a sound file. It <b>keeps its own style and pronunciation</b> over time.

<img src="https://img.shields.io/badge/Architecture-Voice%20Runtime-ec4899?style=flat-square" alt="Architecture: Voice Runtime"/>
<img src="https://img.shields.io/badge/Built%20with-Chatterbox%20%7C%20Resemblyzer-0f172a?style=flat-square" alt="Built with Chatterbox | Resemblyzer"/>

<code>Identity → Expression → Context → Memory → Speech</code>

<ul>
<li>Versioned voice profiles</li>
<li>Delivery that suits the situation</li>
<li>Playback starts before generation ends</li>
<li>Latency measured on every run</li>
</ul>

<a href="https://github.com/Yash-200608/Voice-Cloning">View repository →</a>

</td>
</tr>
</table>

<table>
<tr>
<td width="33%" valign="top">
<h3>🚶 Mobility Assistant</h3>
<p>Watches how someone walks, detects falls and speaks up about obstacles.</p>
<code>MediaPipe</code> <code>YOLOv8</code> <code>Arduino</code>
<br><br>
<a href="https://github.com/Yash-200608/mobility-assistant">Explore →</a>
</td>
<td width="33%" valign="top">
<h3>🦷 DENTOVISION</h3>
<p>Marks possible decay and root-tip lesions on dental X-rays. A research prototype.</p>
<code>YOLOv8</code> <code>DICOM</code> <code>FastAPI</code>
<br><br>
<a href="https://github.com/Yash-200608/DENTOVISION">Explore →</a>
</td>
<td width="33%" valign="top">
<h3>🧍 Physio</h3>
<p>Tells you when you slouch. The video never leaves your computer.</p>
<code>MediaPipe</code> <code>OpenCV</code>
<br><br>
<a href="https://github.com/Yash-200608/Physio">Explore →</a>
</td>
</tr>
</table>

</div>

## 🧠 Senses weren't enough. It needed a mind.

Jarvis could act, but something had to remember, plan and sometimes say no. That became Brain. MiniTorch goes one level deeper, into how a model learns in the first place.

<div align="center">

<table>
<tr>
<td width="50%" valign="top">

<h3>🧠 <a href="https://github.com/Yash-200608/Brain">Brain</a></h3>

<strong>Cognitive Runtime</strong>

The half that <b>remembers, plans and gives permission</b>. Jarvis asks, Brain decides.

<img src="https://img.shields.io/badge/Architecture-Cognitive%20Runtime-2563eb?style=flat-square" alt="Architecture: Cognitive Runtime"/>
<img src="https://img.shields.io/badge/Built%20with-FastAPI%20%7C%20Ollama%20%7C%20MQTT-0f172a?style=flat-square" alt="Built with FastAPI | Ollama | MQTT"/>

<code>Understand → Plan → Retrieve → Reason → Act → Learn</code>

<ul>
<li>One owner for each conversation</li>
<li>Episodic, vector and graph memory</li>
<li>Risky actions wait for a separate approver</li>
<li>Refuses requests until its keys are set</li>
<li>Every step can be traced</li>
</ul>

<a href="https://github.com/Yash-200608/Brain">View repository →</a>

</td>
<td width="50%" valign="top">

<h3>🔬 <a href="https://github.com/Yash-200608/Minitorch">MiniTorch</a></h3>

<strong>Glass-Box Deep Learning</strong>

A deep-learning framework written from scratch, so <b>every gradient can be inspected</b>.

<img src="https://img.shields.io/badge/Architecture-From--Scratch%20ML-7c3aed?style=flat-square" alt="Architecture: From-Scratch ML"/>
<img src="https://img.shields.io/badge/Built%20with-Python%20%7C%20NumPy-0f172a?style=flat-square" alt="Built with Python | NumPy"/>

<code>Tensor → Graph → Backward → Explain → Compress</code>

<ul>
<li>Automatic differentiation</li>
<li>SGD, Adam and a training engine</li>
<li>Tools that trace a gradient to its source</li>
<li>Quantization and mixed precision</li>
<li>Side-by-side experiments</li>
</ul>

<a href="https://github.com/Yash-200608/Minitorch">View repository →</a>

</td>
</tr>
</table>

</div>

[GeoConstraint](https://github.com/Yash-200608/GeoConstraint) takes the same from-scratch approach to geometry: a C++20 solver for the kind of maths behind CAD sketches.

## 🌍 Then it had to survive the real world

On my desk, the power stays on and the computer is mine. These two projects give up both.

<div align="center">

<table>
<tr>
<td width="50%" valign="top">

<h3>🌲 <a href="https://github.com/Yash-200608/AEIOS">AEIOS</a></h3>

<strong>Environmental Intelligence</strong>

Air and climate sensing for forests and mountains, with <b>no internet and little power</b>. Built with <a href="https://github.com/Rao-Piyush-Yadav">Rao Piyush Yadav</a>.

<img src="https://img.shields.io/badge/Architecture-Cyber--Physical-16a34a?style=flat-square" alt="Architecture: Cyber-Physical"/>
<img src="https://img.shields.io/badge/Built%20with-ESP--IDF%20%7C%20LoRa%20%7C%20SQLite-0f172a?style=flat-square" alt="Built with ESP-IDF | LoRa | SQLite"/>

<code>Sense → Transmit → Store → Detect → Display</code>

<ul>
<li>Its own radio protocol, frozen at v1</li>
<li>Gateway that keeps working offline</li>
<li>Simulator for testing without hardware</li>
<li>Requirements traced through to tests</li>
<li>Still in development</li>
</ul>

<a href="https://github.com/Yash-200608/AEIOS">View repository →</a>

</td>
<td width="50%" valign="top">

<h3>🖥️ <a href="https://github.com/Yash-200608/UDCS">UDCS</a></h3>

<strong>University Distributed Compute</strong>

Lends idle lab PCs to researchers, and <b>gives them back the moment someone sits down</b>.

<img src="https://img.shields.io/badge/Architecture-Distributed%20Compute-ea580c?style=flat-square" alt="Architecture: Distributed Compute"/>
<img src="https://img.shields.io/badge/Built%20with-FastAPI%20%7C%20PostgreSQL%20%7C%20Windows-0f172a?style=flat-square" alt="Built with FastAPI | PostgreSQL | Windows"/>

<code>Submit → Schedule → Pull → Sandbox → Verify</code>

<ul>
<li>PCs fetch work and open no ports</li>
<li>Fair sharing between researchers</li>
<li>Each job runs in a sandbox</li>
<li>Lost jobs return to the queue</li>
<li>Tested on one PC so far</li>
</ul>

<a href="https://github.com/Yash-200608/UDCS">View repository →</a>

</td>
</tr>
</table>

</div>

## 🤝 And be useful to people

<div align="center">

<table>
<tr>
<td width="33%" valign="top">
<h3>🏢 HRM</h3>
<p>An HR platform where every company's data stays separate. Billing lives in its own service.</p>
<code>TypeScript</code> <code>MongoDB</code>
<br><br>
<a href="https://github.com/Yash-200608/-Subscription-Billing-Service">Billing service →</a><br><a href="https://github.com/Yash-200608/HRM">Explore →</a>
</td>
<td width="33%" valign="top">
<h3>🔎 RCA Copilot</h3>
<p>Drafts drug-manufacturing investigations with quotes as evidence. Only a person can confirm a cause.</p>
<code>LangGraph</code> <code>React</code> <code>PostgreSQL</code>
<br><br>
<a href="https://github.com/Yash-200608/rca-copilot">Explore →</a>
</td>
<td width="33%" valign="top">
<h3>🕵️ Fraud Investigator</h3>
<p>An agent that works fraud cases using only approved graph queries.</p>
<code>TigerGraph</code> <code>GraphRAG</code> <code>MCP</code>
<br><br>
<a href="https://github.com/Yash-200608/TigerGraph-Agentic-Fraud-Investigation">Explore →</a>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<h3>🩺 PERRY</h3>
<p>Turns lab reports into a health timeline, with answers in 13 languages. The demo uses made-up patients.</p>
<code>Ollama</code> <code>FHIR</code> <code>Streamlit</code>
<br><br>
<a href="https://bytexl-dkbehxqvatgepvl9agprgv.streamlit.app/"><b>Try it live →</b></a> · <a href="https://github.com/Yash-200608/ByteXL">Explore →</a>
</td>
<td width="33%" valign="top">
<h3>🌴 SplitGoa</h3>
<p>Type “Rahul paid twelve hundred for dinner, Aman owes 300” and see who pays whom.</p>
<code>JavaScript</code> <code>No dependencies</code>
<br><br>
<a href="https://yash-200608.github.io/SplitGoa/"><b>Try it live →</b></a> · <a href="https://github.com/Yash-200608/SplitGoa">Explore →</a>
</td>
<td width="33%" valign="top">
<h3>📚 Knowledge Database</h3>
<p>A searchable knowledge base, built with <a href="https://github.com/Amanrao301106">Aman</a>.</p>
<code>React</code> <code>Flask</code> <code>MySQL</code>
<br><br>
<a href="https://universal-knowledge-database.vercel.app"><b>Try it live →</b></a> · <a href="https://github.com/Yash-200608/Universal-Knowledge-Database">Explore →</a>
</td>
</tr>
</table>

</div>

## 📏 Now I ask for proof

Building something is half the job. My latest projects each start with a question, and I publish the answer even when I lose.

<div align="center">

<table>
<tr>
<td width="50%" valign="top">

<h3>⚛️ <a href="https://github.com/Yash-200608/gpu-quantum-sim">qsim</a></h3>

<strong>GPU Quantum Circuit Simulator</strong>

<b>Can my own GPU code beat Qiskit Aer?</b> On a 29-qubit QFT, yes: 5.70 s against 13.23 s. On GHZ circuits and in double precision, no.

<img src="https://img.shields.io/badge/Architecture-State%20Vector%20Engine-0891b2?style=flat-square" alt="Architecture: State Vector Engine"/>
<img src="https://img.shields.io/badge/Built%20with-PyTorch%20%7C%20CUDA-0f172a?style=flat-square" alt="Built with PyTorch | CUDA"/>

<code>Circuit → Kernels → State → Sample / Expect</code>

<ul>
<li>29 qubits on a 12 GB card</li>
<li>Results checked against Qiskit</li>
<li>Turns down circuits that won't fit</li>
</ul>

<a href="https://github.com/Yash-200608/gpu-quantum-sim">View repository →</a>

</td>
<td width="50%" valign="top">

<h3>⚖️ <a href="https://github.com/Yash-200608/llm-eval">LLM Eval</a></h3>

<strong>Judging the Judge</strong>

<b>Can a local 7B model tell whether a claim is supported?</b> Not well enough. It scored 0.48 kappa, and my pass mark was 0.60.

<img src="https://img.shields.io/badge/Architecture-Evaluation-be123c?style=flat-square" alt="Architecture: Evaluation"/>
<img src="https://img.shields.io/badge/Built%20with-Ollama%20%7C%20RAGAS%20%7C%20DeepEval-0f172a?style=flat-square" alt="Built with Ollama | RAGAS | DeepEval"/>

<code>Label → Judge → Compare → Decide</code>

<ul>
<li>Pass mark set in advance</li>
<li>Compared with human labels</li>
<li>RAGAS and DeepEval missed it too</li>
</ul>

<a href="https://github.com/Yash-200608/llm-eval">View repository →</a>

</td>
</tr>
</table>

<table>
<tr>
<td width="33%" valign="top">
<h3>💸 Mule Rings</h3>
<p>Finding money laundering in 5 million transfers. Boosted trees (0.58 PR-AUC) beat my graph network (0.32).</p>
<code>LightGBM</code> <code>GNN</code>
<br><br>
<a href="https://github.com/Yash-200608/mule-rings">Explore →</a>
</td>
<td width="33%" valign="top">
<h3>🖼️ Image Search</h3>
<p>Finds photos that share objects. 81% of the top 10 were relevant, against 9% at random (ignoring people).</p>
<code>CLIP</code> <code>FAISS</code>
<br><br>
<a href="https://github.com/Yash-200608/image-search">Explore →</a>
</td>
<td width="33%" valign="top">
<h3>⭐ Review Sentiment</h3>
<p>A fine-tuned multilingual model scored 0.929 F1. That's only 0.028 above a simple baseline.</p>
<code>XLM-RoBERTa</code> <code>TF-IDF</code>
<br><br>
<a href="https://github.com/Yash-200608/review-sentiment">Explore →</a>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<h3>📈 Insider Radar</h3>
<p>Do clusters of insider buying predict returns? For one trading session, yes. Over 60, no.</p>
<code>Event study</code> <code>Placebo tests</code>
<br><br>
<a href="https://github.com/Yash-200608/insider-radar">Explore →</a>
</td>
<td width="33%" valign="top">
<h3>🚢 Argos Atlas</h3>
<p>Looks for shipping trouble in public data. In one backtest, the first alert came 2 days early and the full warning 37 days late.</p>
<code>DuckDB</code> <code>Backtesting</code>
<br><br>
<a href="https://github.com/Yash-200608/argos-atlas">Explore →</a>
</td>
<td width="33%" valign="top">
<h3>🤖 Agent Reliability Lab</h3>
<p>288 simulated robot tasks. Guards cut unsafe attempts from 14 in 124 to zero. Rule-based agents only so far.</p>
<code>Python</code> <code>MCP</code>
<br><br>
<a href="https://github.com/Yash-200608/robot-agent-reliability-lab">Explore →</a>
</td>
</tr>
</table>

</div>

## ⚙️ What the journey taught me

<div align="center">

<table>
<tr>
<td align="center" width="16%"><b>01</b><br><br>Policy<br>≠<br>Mechanism</td>
<td align="center" width="16%"><b>02</b><br><br>Explicit<br>Contracts</td>
<td align="center" width="16%"><b>03</b><br><br>Replaceable<br>Dependencies</td>
<td align="center" width="16%"><b>04</b><br><br>Measured<br>Behavior</td>
<td align="center" width="16%"><b>05</b><br><br>Migration<br>Discipline</td>
<td align="center" width="20%"><b>06</b><br><br>System<br>Thinking</td>
</tr>
</table>

</div>

A successful prototype answers “can it work?” A good system can also be tested, measured, maintained and replaced, and it fails safely. So I plan for the whole life of a project:

<div align="center">

<code>Prototype → Domain Model → Architecture → Tests & Simulation → Observability → Deployment → Maintenance → Retirement</code>

Correctness > Hype   ·   Reproducibility > “Works on my machine”

</div>

## 🛠️ What I build with

<div align="center">

<img src="https://skillicons.dev/icons?i=python,c,cpp,typescript,javascript,pytorch,opencv,fastapi,nodejs,react,mongodb,redis,postgres,docker,arduino,git&perline=8" alt="Python, C, C++, TypeScript, JavaScript, PyTorch, OpenCV, FastAPI, Node.js, React, MongoDB, Redis, PostgreSQL, Docker, Arduino, Git"/>

<br><br>

<table>
<tr>
<td width="25%" align="center" valign="top">
<h3>🧠 Cognitive AI</h3>
<sub>LangGraph · ChromaDB · GraphRAG · MCP</sub>
</td>
<td width="25%" align="center" valign="top">
<h3>🔬 ML Systems</h3>
<sub>NumPy · CUDA · Transformers · LightGBM</sub>
</td>
<td width="25%" align="center" valign="top">
<h3>🎙️ Multimodal AI</h3>
<sub>YOLOv8 · MediaPipe · Chatterbox · CLIP</sub>
</td>
<td width="25%" align="center" valign="top">
<h3>🌐 Edge & Distributed</h3>
<sub>ESP-IDF · LoRa · MQTT · BullMQ</sub>
</td>
</tr>
</table>

</div>

## 🎓 Along the way

<div align="center">

<table>
<tr>
<td width="50%" valign="top">

<h3>Learning</h3>

<b>B.Tech, Computer Science & Engineering (AI/ML)</b><br>
SGT University · 🏆 100% Merit Scholarship

<b>Microsoft Azure</b><br>
AI-900 · AZ-900

<b>Job simulations</b><br>
Deloitte Data Analytics · Forage Investment Banking

</td>
<td width="50%" valign="top">

<h3>Working with others</h3>

<b>Colado</b><br>
Frontend and AI product work, including context retention and better LLM workflows.

<b>SGT Navigator</b><br>
Backend APIs, authentication and databases for university workflows.

</td>
</tr>
</table>

</div>

## 📊 GitHub Activity

<div align="center">

<a href="https://github.com/Yash-200608">
<img width="49%" src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=Yash-200608&theme=github_dark" alt="GitHub statistics"/>
</a>
<a href="https://github.com/Yash-200608">
<img width="49%" src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=Yash-200608&theme=github_dark&exclude=HTML,CSS,Jupyter%20Notebook" alt="Top languages"/>
</a>

<br><br>

<a href="https://github.com/Yash-200608">
<img width="98%" src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=Yash-200608&theme=github_dark" alt="GitHub activity"/>
</a>

</div>

## 🧭 The next chapter

<div align="center">

<b>REMEMBER → REASON → PERCEIVE → PLAN → ACT → ADAPT</b>

</div>

I've built these pieces one at a time. The goal is one system that does all six reliably. Next up:

- **UDCS:** run one training job across two PCs and measure the speedup
- **qsim:** reach 30 qubits
- **Argos Atlas:** run for a full week without supervision

<div align="center">

<br>

<b>Models are components. Systems are the product.</b>

Let's build something real.

<a href="mailto:yashkadyan2008@gmail.com">
<img src="https://img.shields.io/badge/Email-yashkadyan2008%40gmail.com-334155?style=for-the-badge&logo=gmail&logoColor=white"/>
</a>
<a href="https://www.linkedin.com/in/yash-choudhary-a0a070381/">
<img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"/>
</a>

<br><br>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:2563eb,50:1e293b,100:0f172a&height=110&section=footer" width="100%" alt="Footer"/>

</div>
