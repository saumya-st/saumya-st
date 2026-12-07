<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg?v=2">
  <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg?v=2">
  <img alt="Saumya Tiwari. Full-stack developer, third-year B.Tech CS.Open to software, full-stack and backend internships." src="assets/banner-light.svg?v=2" width="100%">
</picture>

<p align="center">
  <img src="https://img.shields.io/badge/Open_to-internships-2ea44f?style=flat-square" alt="Open to internships">
  <img src="https://img.shields.io/badge/AWS-Cloud_Practitioner-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white" alt="AWS Certified Cloud Practitioner">
  <br>
  <img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React">
  <img src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js">
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white" alt="Node.js">
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL">
  <img src="https://img.shields.io/badge/Prisma-2D3748?style=flat-square&logo=prisma&logoColor=white" alt="Prisma">
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Firebase-FFCA28?style=flat-square&logo=firebase&logoColor=black" alt="Firebase">
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker">
</p>

## 👋 Hey, I'm Saumya

**From the React button to the Postgres row, I build the whole thing.**

Most apps break in the gaps between frontend, backend and data.
I like owning all three, so there are fewer gaps.
And I add AI only where it earns its place.

## ✨ What you get when I build something

- **Measured, not promised.** Wren delivered 2,000 of 2,000 webhooks with zero duplicates while the receiver failed 20% of requests.
- **Proof, not vibes.** Defend changes your code, runs your real tests, and grades whether you understand what breaks.
- **Team player.** On KisanSathi, a four-person project, I wrote the 64 backend tests and the CI that runs them on every change.
- **Tested, not just coded.** Every project below runs its tests in GitHub Actions on each change.

## 🚀 Projects

| Project | Why it's cool | Stack | Try it |
| --- | --- | --- | --- |
| **Wren** | Webhook delivery that doesn't lose events. Signed requests, 8 retries over about a day, and a log of every attempt you can replay. The queue is a Postgres table with `SKIP LOCKED`, chaos-tested at 426 events/s. | TypeScript · Hono · PostgreSQL · React · Docker | [Source](https://github.com/saumya-st/wren) |
| **Defend** | A CLI that makes small changes to your code, runs your tests and asks which one fails. The real test run is the answer key, and spaced repetition tracks an "understanding coverage" score. | TypeScript · Node.js · Babel AST · Vitest | [Source](https://github.com/saumya-st/defend) |
| **KisanSathi** | Team project: farmers book a virtual token at the mandi and watch the queue move live, in Hindi or English. I wrote the 64 backend tests and the CI. | MongoDB · Express · React · Node.js · Socket.IO | [Live](https://kisan-sathi-bay.vercel.app) · [Source](https://github.com/TanyaVaish-17/KisanSathi) |

## 🔬 Research

**Where speech pipelines lose words**: separating the errors of the voice-activity gate from the errors of the recogniser.

Whisper pipelines put a voice activity detector (VAD) in front of the recogniser to skip silence. Word error rate then gives one number and can't say *who* made each mistake. I built an evaluation pipeline that assigns every error to its source at the word level: words the gate never passed, words the recogniser got wrong, and text invented inside noise.

- On a distant microphone, about **1 in 5 words never reach the recogniser**, and the gate adds about **20 times** the errors it adds on a close mic.
- Simulated rooms show it is **quiet speech and reverberation together** that cause the loss; neither alone explains it.
- Hallucinated text in silence, the usual worry, turned out to be negligible.

`Python` · `Whisper (faster-whisper)` · `Silero VAD` · `WebRTC VAD` · `pyroomacoustics` · `NumPy` · `SciPy` · `pandas` · `Matplotlib`

## 🧰 Tech Stack

| Layer | Tools |
| --- | --- |
| **Frontend** | React, Next.js, TypeScript, Tailwind CSS, Vite, Streamlit |
| **Languages** | Python, Java, JavaScript, TypeScript, C, C++, SQL, Bash |
| **Backend** | Node.js, Express.js, Hono, Socket.IO, Server Actions, REST APIs, NextAuth (JWT) |
| **Data** | PostgreSQL, Prisma, MongoDB, Firestore, SQLite, Supabase, IndexedDB |
| **AI & ML** | LangChain, LlamaIndex, RAG, LangGraph, CrewAI, MCP, scikit-learn, Pandas, OpenCV, Gemini API, Groq API |
| **Cloud & tools** | AWS, Vercel, Streamlit Cloud, GitHub Actions, Docker, Git |

## 🏁 Getting Started

Want to run one of my projects locally? Grab it here.

**You'll need:** Git and Node.js 22.18 or newer (Node.js 20 is enough for KisanSathi).

```bash
# Wren
git clone https://github.com/saumya-st/wren.git
cd wren
```

```bash
# Defend
npm install -g @saumya-st/defend
# or from source
git clone https://github.com/saumya-st/defend.git
cd defend
```

```bash
# KisanSathi
git clone https://github.com/TanyaVaish-17/KisanSathi.git
cd KisanSathi
```

Then follow the install and run steps in that repo's README.

## 🏅 Certifications

- AWS Certified Cloud Practitioner
- Training: NoSQL Databases and Java Spring (Infosys), Linux Fundamentals (Red Hat Academy)

## 🤝 Contributing

Spotted a bug or have an idea? Open an issue on that project's repo.
Pull requests are welcome too. Keep them small and explain the why.

## 📄 License

Wren and Defend are released under the MIT License. See the LICENSE file in each repo.

## 📬 Let's Build Something

If a project helped or inspired you, **drop a ⭐ on it**. It genuinely makes my day.
Hiring for software, full-stack or backend internships? Let's talk.

[saumyacodes02@gmail.com](mailto:saumyacodes02@gmail.com) · [LinkedIn](https://www.linkedin.com/in/saumya-tiwari-22909a330) · [Portfolio](https://saumya-tiwari.vercel.app)
