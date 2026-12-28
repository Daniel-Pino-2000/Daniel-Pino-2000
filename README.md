<div align="center">

# Hi, I'm Daniel Pino 👋

**Software Engineer · Android & Full-Stack**<br>
Kotlin · Jetpack Compose · Ktor · TypeScript · Python

[![Portfolio](assets/badges/portfolio.svg)](https://portfolio-site-psi-sand.vercel.app/)
[![Resume](assets/badges/resume.svg)](https://portfolio-site-psi-sand.vercel.app/Daniel_Pino_Resume.pdf)
[![LinkedIn](assets/badges/linkedin.svg)](https://www.linkedin.com/in/daniel-pino-dev)
[![Email](assets/badges/email.svg)](mailto:pinoponedaniel@gmail.com)

</div>

## About

- 🎓 B.S. in Computer Science, Florida International University (August 2026), Magna Cum Laude, GPA 3.8
- 💼 Interned as a Software Developer at Archangel Education + Technology (August to October 2026) on PixelEDU, a campus communications and device management platform: built its classroom screen-scheduling feature and Canva integration, fixed an API race condition with a request queue, and co-developed a Claude-powered assistant that turns requests into screen commands
- 📜 Certifications: OutSystems Associate Developer (ODC), February 2026, and Professional Communications from Southwest Airlines, June 2026
- 📱 I build and ship complete products: Android apps in Kotlin and Jetpack Compose, the backends behind them, and full-stack web apps
- 🤖 I've shipped LLM features to real users, with versioned prompts, an evaluation harness and safety checks
- 🧰 I build tool-calling AI agents with MCP, test them with trajectory evals, and design them so a model fooled by a prompt injection still can't act without the user's confirmation
- 🌎 Fluent in English and Spanish, based in Homestead, FL, and open to software engineering roles

## What I'm building

**[TreasuredWord](https://github.com/Daniel-Pino-2000/TreasuredWord)** is an offline-first Android Bible app, live on [Google Play](https://play.google.com/store/apps/details?id=com.treasuredword.app) at v1.9 and available in 10 languages. It has account sync through a Ktor + PostgreSQL backend I built and deployed, licensed NASB/AMP versions, chapter audio, verse memorization, home-screen widgets, search by meaning on pgvector, and an AI "Bible Helper" on Cloudflare Workers AI that streams its answers. Embedding-based routing to reviewed topic guides raised the Helper's blind-graded Good answers from 45% to 85%. It's backed by 1,000+ unit tests and CI.

**[CodeHired](https://github.com/Daniel-Pino-2000/CodeHired)** is a US tech-jobs board, [live on Vercel](https://codehired.vercel.app) at $0/month with 10,000+ jobs from 12 official or public APIs, ingested on GitHub Actions with deduplication and per-source budgets. It has an Express 5 + TypeScript API, a React 19 web app, accounts, application tracking, full-text search and resume upload, with 800+ tests in CI.

Its Python job-search agent (FastAPI, MCP) has 5 tools and never saves anything without the user's confirmation: the evals recorded 0 unconfirmed writes in any run, even when an injected job posting fooled the model. A 30-task trajectory eval showed that revising the tool schemas raised correct tool choice from 73% to 92% on a small local model (granite4:tiny-h), and the hosted model (gpt-oss-120b) resisted all 24 prompt-injection tests across four runs. Its "Am I a good fit?" check quotes each deal-breaker from the posting: on 24 labeled postings, Groq's gpt-oss-120b found 19 of 20 with none wrong.<br>
🚧 *In progress: tailored resume and cover letter drafts with no claim missing from the user's resume, a daily digest of jobs worth applying to, one model read per posting for all users, a Gemini Flash Lite fallback when Groq's free budget runs out, and the tool-schema eval on gpt-oss-120b.*

## Tech I work with

**Languages**<br>
![Kotlin](assets/badges/kotlin.svg)
![TypeScript](assets/badges/typescript.svg)
![JavaScript](assets/badges/javascript.svg)
![Python](assets/badges/python.svg)
![Java](assets/badges/java.svg)
![SQL](assets/badges/sql.svg)
![C](assets/badges/c.svg)
![C++](assets/badges/cpp.svg)

**Mobile**<br>
![Android](assets/badges/android.svg)
![Jetpack Compose](assets/badges/jetpack-compose.svg)
![Room](assets/badges/room.svg)
![WorkManager](assets/badges/workmanager.svg)
![Firebase](assets/badges/firebase.svg)
![Google Play](assets/badges/google-play.svg)

**Backend & Web**<br>
![Ktor](assets/badges/ktor.svg)
![FastAPI](assets/badges/fastapi.svg)
![Node.js](assets/badges/nodejs.svg)
![Express](assets/badges/express.svg)
![React](assets/badges/react.svg)
![Next.js](assets/badges/nextjs.svg)
![Vite](assets/badges/vite.svg)
![Tailwind CSS](assets/badges/tailwind-css.svg)
![PostgreSQL](assets/badges/postgresql.svg)
![MySQL](assets/badges/mysql.svg)

**AI, DevOps & Testing**<br>
![Cloudflare Workers AI](assets/badges/cloudflare-workers-ai.svg)
![Groq](assets/badges/groq.svg)
![Ollama](assets/badges/ollama.svg)
![MCP](assets/badges/mcp.svg)
![Claude Code](assets/badges/claude-code.svg)
![Docker](assets/badges/docker.svg)
![AWS](assets/badges/aws.svg)
![GitHub Actions](assets/badges/github-actions.svg)
![Render](assets/badges/render.svg)
![Vercel](assets/badges/vercel.svg)
![Gradle](assets/badges/gradle.svg)
![Git](assets/badges/git.svg)

## Projects

My pinned repositories are below ↓. Full write-ups, tech stacks and my résumé are on my
**[portfolio site](https://portfolio-site-psi-sand.vercel.app/)**.
