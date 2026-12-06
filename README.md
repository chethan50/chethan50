<h1 align="center">Hi, I'm Chethan P 👋</h1>
<h3 align="center">Voice AI & Agentic LLM systems · Edge computer vision · ML-backed web services</h3>

<p align="center">
  B.E. Computer Science and Engineering, <b>RNS Institute of Technology</b>, Bengaluru (2023–2027) · CGPA 8.51
</p>

<p align="center">
  <a href="https://leetcode.com/u/chethan9480772896/"><img src="https://img.shields.io/badge/LeetCode-FFA116?style=for-the-badge&logo=leetcode&logoColor=black"/></a>
  <a href="https://drive.google.com/drive/folders/1mtjlwBA5kjA2n6lPHgAErPeBddZ_P1Lg"><img src="https://img.shields.io/badge/Project_Demo_Videos-4285F4?style=for-the-badge&logo=googledrive&logoColor=white"/></a>
  <a href="https://github.com/chethan50?tab=repositories"><img src="https://img.shields.io/badge/All_Projects-181717?style=for-the-badge&logo=github"/></a>
</p>

I'm a Computer Science undergraduate who builds complete AI products: voice-enabled LLM agents, computer vision on edge devices and ML-backed web services. I've been a finalist in 3 national competitions, and I enjoy turning ideas into working systems that real users can rely on.

### 🏆 Achievements
- 🥇 **Vishwakarma Awards 2025 (IIT Indore)**: Rank 4 ([Object Reorientation System](https://github.com/chethan50/object-reorientation-system))
- ☀️ **L&T Techgium**: Semi-Finalist ([Solar Farm Fault Detection](https://github.com/chethan50/solar-farm-fault-detection))
- ⚖️ **OdooX Hackathon 2025**: Finalist ([Odoo Legal Case Management](https://github.com/chethan50/odoo-legal-case-management))
- 📜 NPTEL Ethical Hacking (IIT Kharagpur) · NPTEL Demystifying Networking (IIT Bombay) · Coursera Algorithmic Solutions

### 🚀 Featured projects

#### 🛡️ [VaaniShield: Voice-First AI Banking Assistant](https://github.com/chethan50/vaanishield)
`Gnani.ai` `Python` `FastAPI` `Groq` `Gemini`
- **Vaani** is an AI banking assistant that customers can simply talk to in **English, Hindi or Kannada**. It uses **Gnani.ai Prisma** to understand speech and **Gnani.ai Timbre** to reply in a natural voice.
- It completes **30 banking services** (transfers, FDs, cards, loans, support) just from a request. Vaani fills in the form itself and acts **only after the user says "confirm"**.
- It can also show **live IPOs (real-time NSE data)** and **spending insights**, **raise a support ticket**, block a card or pay an EMI, all by voice, and it sends **real-time scam alerts** for suspicious SMS and transactions.
- Every amount is checked against real account data, and personal details are removed before any AI call. A 5-model Groq/Gemini backup chain keeps it running if a model is unavailable. Hands-free voice chat supports interruptions, and **voice ID** makes Vaani respond only to the account owner.

#### ☀️ [Drone-Based Solar Farm Fault Detection](https://github.com/chethan50/solar-farm-fault-detection)
`Python` `YOLOv8` `Raspberry Pi` `Ollama (Phi-3)` · Feb 2026 – May 2026
- A dashboard shows the whole farm in **green / orange / red** (healthy / needs a check / critical). When a row underperforms, an **alert names that row** and a **drone** flies to it.
- The drone photographs every panel with **RGB and thermal cameras**. A **Raspberry Pi** checks each panel for **4 faults**: dust or bird droppings, leaves, uneven heating and circuit failure.
- **Phi-3 on Ollama** explains why a panel is failing and how to fix it. Each scan appears on the website, and a **repair ticket is assigned to an available technician** and closed once the panel is fixed.
- *My part:* collected and annotated **1,500+ images**, fine-tuned **YOLOv8** for panel detection, and built the GenAI layer.

#### 🤖 [Automated Object Reorientation System](https://github.com/chethan50/object-reorientation-system)
`Python` `YOLOv8` `OpenCV` `Raspberry Pi` `GPIO` · 2025
- Makes sure every product on a production line **reaches the end in the right orientation**. A camera over the conveyor checks each product as it passes.
- When a product is wrongly placed, a **vacuum gripper** picks it up and a **stepper motor** turns it to the correct angle by the shortest path. The product goes back on the conveyor, which restarts at once.
- *My part:* computer vision and model training. I trained **YOLOv8** on **1,000+ self-annotated images** for 4 orientations, reaching **80–85% test accuracy**.

#### 🧰 [WorkTap: Hyperlocal Temporary Job Marketplace](https://github.com/chethan50/worktap)
`Python` `Flask` `SQLAlchemy` `SQLite` · Aug 2026 – Present
- Local businesses post short-term jobs and nearby workers apply. Workers are **paid directly through UPI** (30% advance, 70% on completion), so the platform never holds money.
- Includes on-site **one-time-code check-in**, phone verification, login protection, ratings and dispute handling.

#### 🔐 [CyberDefence AI: Network Intrusion Detection](https://github.com/chethan50/CyberDefenseAI) *(ongoing)*
`Python` `Scikit-learn` `Flask` `JavaScript`
- Flags attacks in network traffic and names the attack type (DDoS, port scan, web attack and more). Trained on **2.8M real traffic records** (CIC-IDS2017).
- Reaches about **80% accuracy** on traffic from days it has never seen. **Work in progress:** improving detection of new attack types.

<details>
<summary><b>More projects</b></summary>

- [Prompt Lab for Documents](https://github.com/chethan50/prompt-lab-for-documents): RAG workspace with prompt enhancement, blind LLM judging and cited answers
- [AI Resume Screener](https://github.com/chethan50/ai-resume-screener): resume parsing, ATS scoring (TF-IDF + embeddings), candidate ranking
- [Odoo Legal Case Management](https://github.com/chethan50/odoo-legal-case-management): Odoo 18 module built at the OdooX Hackathon
- [ML-Powered Vulnerability Scanner](https://github.com/chethan50/ML-Powered-Scanner): recon → ML severity → XAI → lab attack validation in Docker
- [Study Planner](https://github.com/chethan50/study-planner): deadline-aware study scheduling
</details>

### 🧠 Skills

**Languages:** Python · Java (Intermediate) · JavaScript (Intermediate) · C · SQL

**GenAI & Voice AI:** Agentic AI · LLM Tool Calling · Groq · Gemini · Ollama · Gnani.ai Prisma (STT) & Timbre (TTS)

**AI / ML:** PyTorch · YOLOv8 · OpenCV · Scikit-learn · NumPy · Pandas · SciPy

**Backend & Data:** FastAPI · Flask · Flask-SocketIO · Pydantic · REST APIs · WebSockets · PostgreSQL · SQLite · Streamlit · Git · Linux

**Embedded & Edge:** Raspberry Pi · GPIO · I2C · ESP32 · MLX90640 Thermal Camera · Stepper Motors · Sensor Fusion

<p align="center">
  <img height="160" src="https://github-readme-stats.vercel.app/api?username=chethan50&show_icons=true&hide_border=true&count_private=true"/>
  <img height="160" src="https://github-readme-stats.vercel.app/api/top-langs/?username=chethan50&layout=compact&hide_border=true"/>
</p>
