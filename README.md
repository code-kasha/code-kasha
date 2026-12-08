<h1 align="center">Hi, I'm Akash Damle</h1>

<p align="center">
  <b>Backend engineer · 8+ years · author of <a href="https://github.com/code-kasha/sk8r">sk8r</a></b><br>
  Django first, with Node.js and TypeScript alongside. Typed API contracts, tests that run in CI,<br>
  and servers I provision, back up and upgrade myself.
</p>

<p align="center">
  <a href="https://www.akashdamle.in"><img src="https://img.shields.io/badge/akashdamle.in-2E7D32?style=flat-square&logo=googlechrome&logoColor=white" alt="Website"></a>
  <a href="mailto:akashdamle07@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=flat-square&logo=gmail&logoColor=white" alt="Email"></a>
  <a href="https://www.linkedin.com/in/akash-damle-58a808258/"><img src="https://img.shields.io/badge/LinkedIn-0077B5?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="https://www.akashdamle.in/Resume.pdf"><img src="https://img.shields.io/badge/R%C3%A9sum%C3%A9-1%20page-555555?style=flat-square&logo=readdotcv&logoColor=white" alt="Résumé"></a>
  <a href="https://www.akashdamle.in/Resume%28Long%29.pdf"><img src="https://img.shields.io/badge/R%C3%A9sum%C3%A9-full-555555?style=flat-square&logo=readdotcv&logoColor=white" alt="Full résumé"></a>
</p>

<p align="center">Badlapur, India · Freelance since 2021 · Open to remote backend roles</p>

---

## sk8r

<p align="center">
  <a href="https://github.com/code-kasha/sk8r">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/code-kasha/sk8r/main/assets/brand/logo-light.png">
      <img alt="sk8r" src="https://raw.githubusercontent.com/code-kasha/sk8r/main/assets/brand/logo.png" width="320">
    </picture>
  </a>
</p>

<p align="center"><b>Your AI chats forget. Your project shouldn't.</b></p>

[**sk8r**](https://akashdamle.in/sk8r) keeps your briefing, plan and next step in your project folder so you can start a fresh AI chat and pick up where you left off. Use one AI or several, in the cloud or on your computer. sk8r is free and runs locally. It’s made for T3 Code and works with Claude Code and Codex.

Install with uv. You’ll also need Git and an AI tool that can edit local files.

```bash
uv tool install sk8r
uv tool update-shell
```

[![PyPI](https://img.shields.io/pypi/v/sk8r?style=flat-square)](https://pypi.org/project/sk8r/) [![CI](https://github.com/code-kasha/sk8r/actions/workflows/ci.yml/badge.svg)](https://github.com/code-kasha/sk8r/actions/workflows/ci.yml)

Python 3.11+ · MIT
Windows and Linux are tested on every release. macOS runs in automated CI only, with support pending a test on a real Mac.

→ [Repository](https://github.com/code-kasha/sk8r) · [Website](https://akashdamle.in/sk8r) · [Write-up](https://www.akashdamle.in/projects/sk8r)

---

## Projects

The write-ups cover how each project is built and why.

**[Webhook Delivery](https://github.com/code-kasha/webhook-delivery)** · Fastify · TypeScript · PostgreSQL
[![CI](https://github.com/code-kasha/webhook-delivery/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/code-kasha/webhook-delivery/actions/workflows/ci.yml)
Signed webhooks with retries, replay and a full attempt history. Tested against a real PostgreSQL in CI on Node 22 and 24, plus a smoke test of the built image. [The design notes on explicit SQL](https://github.com/code-kasha/webhook-delivery/blob/main/docs/design.md).
[Demo](https://webhook-delivery-demo.onrender.com/docs) · [Write-up](https://www.akashdamle.in/projects/webhook-delivery)

**[Lead Platform](https://github.com/code-kasha/lead-platform)** · Django REST · React · TypeScript
[![CI](https://github.com/code-kasha/lead-platform/actions/workflows/ci.yml/badge.svg)](https://github.com/code-kasha/lead-platform/actions/workflows/ci.yml)
A lead pipeline with role-based access and TypeScript types generated from the OpenAPI schema. There are 99 backend and 74 frontend tests. CI fails if the schema or the generated types go stale.
[Demo](https://lead-platform-c3mw.onrender.com/) · [Write-up](https://www.akashdamle.in/projects/lead-platform)

**[Operations API](https://github.com/code-kasha/operations-api)** · Django REST · PostgreSQL
[![CI](https://github.com/code-kasha/operations-api/actions/workflows/ci.yml/badge.svg)](https://github.com/code-kasha/operations-api/actions/workflows/ci.yml)
Staff, shifts, leave and payroll for a small organisation. CI runs the tests, a Docker build and a smoke test on every push. [The architecture notes](https://github.com/code-kasha/operations-api/blob/main/docs/architecture.md) record the decisions and boundaries.
[Demo](https://operations-api-ji51.onrender.com/) · [Write-up](https://www.akashdamle.in/projects/operations-api)

**[bharat-post-dir](https://github.com/code-kasha/bharat-post-dir)** · Django REST · SQLite
[![CI](https://github.com/code-kasha/bharat-post-dir/actions/workflows/ci.yml/badge.svg)](https://github.com/code-kasha/bharat-post-dir/actions/workflows/ci.yml)
India's postal directory (155,599 offices) as a lookup page, API and one-file download. Tests use synthetic fixtures and never reach the network. [See measured response times.](https://github.com/code-kasha/bharat-post-dir/blob/main/docs/performance.md)
[Demo](https://bharat-post-dir.onrender.com/) · [Write-up](https://www.akashdamle.in/projects/bharat-post-dir)

**[Fuelora](https://github.com/code-kasha/fuelora)** · Python · HTMX · Tailwind
Fuel prices for India and the world, compared side by side, run locally. Offline parser tests on small synthetic snippets, so no third-party page is stored in the repo.
[Site](https://code-kasha.github.io/fuelora/) · [Write-up](https://www.akashdamle.in/projects/fuelora)

**Coming soon:** **Crono**, a CRM that arrives already set up for how your business works (sales, agency, real estate or field services). Built in a private repo; one part will go online free for everyone.

<sub>The four hosted demos are scheduled to end between 26 and 28 December 2026. Also built privately are <b>Rootstock</b> (a tested Django starter) and <b>Pro Meet Desk</b> (appointments for professionals in India).</sub>

---

## Experience

**Freelance Software Engineer** · Mar 2021 – Present  
Built and self-host Django CRM systems for **27+ clients** (schools, clinics and small businesses): employee management, payroll, attendance and reporting. I own the backend on every engagement, from schema and API to provisioning, release and support.

**Junior Software Developer** @ Matalli Infotech · Aug 2018 – Feb 2021  
Internal Django web apps, unit and database-level tests, CI/CD pipelines, and deployments to Linux, AWS and Heroku. (Started there as an intern in late 2017.)

**B.Sc Computer Science** · P V G's College Of Science, 2014 – 2018

<details>
<summary>Certifications & training</summary>

- **Full Stack Development** - Internshala (Oct 2025 - Apr 2026)
- **Master the Coding Interview: Data Structures + Algorithms** - Udemy (Apr 2025 - Jan 2026)
- **The Complete JavaScript Course** - Udemy (Jun 2025 - Nov 2025)
- **Microservices with Node.js and React** - Udemy (Apr 2024 - Sep 2025)
- **The Complete Full-Stack Web Development Bootcamp** - Udemy (Jun 2023 - Feb 2024)
- **Python Django: The Practical Guide** - Udemy (Jan 2021 - Aug 2021)

</details>

---

## Stack

![Django](https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![DRF](https://img.shields.io/badge/Django%20REST-ff1709?style=flat-square&logo=django&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Fastify](https://img.shields.io/badge/Fastify-000000?style=flat-square&logo=fastify&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-336791?style=flat-square&logo=postgresql&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-13AA52?style=flat-square&logo=mongodb&logoColor=white)
![Pytest](https://img.shields.io/badge/Pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white)
![Vitest](https://img.shields.io/badge/Vitest-6E9F18?style=flat-square&logo=vitest&logoColor=white)
![Zod](https://img.shields.io/badge/Zod-3E67B1?style=flat-square&logo=zod&logoColor=white)
![OpenAPI](https://img.shields.io/badge/OpenAPI-6BA539?style=flat-square&logo=openapiinitiative&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-FF9900?style=flat-square&logo=amazonaws&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
