<h1 align="center">Hi, I'm Nassim (Nimo) 👋</h1>

<p align="center">
  Software engineer focused on <b>Java and Spring Boot</b>. I like building things you can actually play with:<br>
  3D browser games, multi-agent AI pipelines, graphics from scratch, and solid Spring backends.
</p>

<p align="center">
  <a href="https://nassimouali.github.io"><img src="https://img.shields.io/badge/portfolio-nassimouali.github.io-2ea043?style=for-the-badge" alt="Portfolio"></a>
</p>

---

## ⭐ Featured projects

### 🛡️ [VeriClaim](https://github.com/theogreson/HackShield-Graduate-Hackathon-2026-Data-AI-Challenge/tree/BRANCH_2bsy) · team 2bsy, AXA HackShield Graduate Hackathon 2026
A deterministic multi-agent pipeline that turns a car insurance claim (form, repair estimate, photos, policy) into a decision a claims handler can check line by line: coverage decision, explainable fraud score, verified citations and a draft letter.
- Four specialist agents run in parallel; a **blind arbiter** only sees the evidence store, so prompt injections hidden in a claim can't reach it
- **200/200** fresh test cases correct, **0 invalid citations** out of 1,005, **21/21** attacks passed
- ~100 ms per claim on one CPU, no API key, no LLM cost
- Review portal in Streamlit with a 3D car showing where each source places the damage

**[▶ Live demo](https://vericlaim-2bsy.streamlit.app/)** · `Python` `Streamlit` `RAG` `YOLO` `multi-agent`

### 💬 [MNT-RH Assistant](https://github.com/theogreson/mednumtrust-hr-challenge/tree/BRANCH_2bsy) · team 2bsy, 1st place in the AXA HackShield 2026 final, Data & AI track
An HR chatbot in French and English that answers from an SQL database and 16 documents, cites its sources, and only shows what each person is allowed to see. Built in a team of two, for a fictional company.
- Access rights live in **PostgreSQL**, not in the prompt, so a tricked model still can't read a forbidden row
- **0 of 34** red-team attacks succeeded after fixes (7 got through on the first run), with no data leaked
- Also runs with **no language model at all**, using fixed rules and document search
- My main parts: document search and reranking, the output filter for private data, the red-team set, and the monitoring dashboard

`Python` `PostgreSQL` `pgvector` `RAG` `NL2SQL` `Docker Compose`

### 🎮 [ENXA GAME: The Fight for Agadir](https://github.com/NassimOUALI/ENXA_GAME)
A 3D browser game set on a recreation of the ENSA Agadir campus. The director has turned the students into the *Graded*, and you have to fight your way through campus to stop him.
- Wave survival, boss fights against corrupt teachers, shops, perks and walkable interior maps
- Online **co-op (1–4 players)** with revives, and **PvP** first-to-10 K.O.

**[▶ Play it](https://nassimouali.github.io/ENXA_GAME/)** · `TypeScript` `React Three Fiber` `Rapier` `PartyKit` `Zustand`

### 🎬 [SceneCraft](https://github.com/saadelmaataoui/SceneCraft) · team project
Turns a silent video clip into a fully sounded scene: one model spots what should make noise, SAM tracks it frame by frame, and AudioGen generates sound synced to the motion, mixed back into the video with stems, a cue sheet and a QC report.

`Python` `SAM` `AudioGen` `ffmpeg` `Modal`

### 🗺️ [Fogline](https://github.com/NassimOUALI/Fogline)
An offline, game-agnostic interactive map viewer. Import a "pack" for any game (tiles, categories, markers) and it displays the map and tracks your progress. Designed around a documented pack format and a clean, layered monorepo.

`TypeScript` `Tauri` `React` `pnpm monorepo` `Vitest`

### 🧱 [C Raycasting](https://github.com/NassimOUALI/C_Raycasting)
A Wolfenstein-style raycasting engine written from scratch in C with OpenGL/GLUT, with textured walls.

`C` `OpenGL` `GLUT`

---

## 🛠️ More things I've built

| Project | What it is | Stack |
|---|---|---|
| [BacklogManager](https://github.com/NassimOUALI/BacklogManager) | Scrum backlog API with roles, sprints, epics and pluggable prioritization strategies | Spring Boot, Spring Security (JWT), JPA, Docker |
| [PFA_LEONI](https://github.com/NassimOUALI/PFA_LEONI) | Procurement platform: purchase requests, approval workflow, budgets, suppliers, exports | Spring Boot, JWT, Docker, Jenkins |
| [convexity](https://github.com/NassimOUALI/convexity) | Interactive visualization of function convexity | p5.js |
| [binary-conversion-project](https://github.com/NassimOUALI/binary-conversion-project) | Desktop tool for base conversion, sign-magnitude / one's / two's complement and IEEE 754 | Python, CustomTkinter |
| [Chat-live](https://github.com/NassimOUALI/Chat-live) | Real-time chat with rooms and auth | React, Node.js, Socket.io, MongoDB |
| [neetcode-submissions](https://github.com/NassimOUALI/neetcode-submissions) | My data structures & algorithms practice, synced from NeetCode | — |

---

## 🧰 Tech I use

![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Three.js](https://img.shields.io/badge/Three.js-000000?style=flat-square&logo=threedotjs&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![C](https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=black)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=flat-square&logo=jenkins&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
