<a href="https://lorengrz.github.io/">
  <img src="./assets/header.svg" alt="Lorenzo Graizzaro — Software Developer & AI Engineer" width="100%" />
</a>

<p align="center">
  <a href="https://lorengrz.github.io/"><img src="https://img.shields.io/badge/Portfolio-lorengrz.github.io-f97316?style=flat-square&labelColor=14171d" alt="Portfolio" /></a>
  <a href="https://linkedin.com/in/lorenzo-graizzaro"><img src="https://img.shields.io/badge/LinkedIn-lorenzo--graizzaro-ececea?style=flat-square&logo=linkedin&logoColor=f97316&labelColor=14171d" alt="LinkedIn" /></a>
  <a href="https://leetcode.com/u/LorenGrz/"><img src="https://img.shields.io/badge/LeetCode-LorenGrz-ececea?style=flat-square&logo=leetcode&logoColor=f97316&labelColor=14171d" alt="LeetCode" /></a>
  <a href="mailto:lorenzograizzaro55@gmail.com"><img src="https://img.shields.io/badge/Email-lorenzograizzaro55%40gmail.com-ececea?style=flat-square&logo=gmail&logoColor=f97316&labelColor=14171d" alt="Email" /></a>
  <a href="https://lorengrz.github.io/Lorenzo-Graizzaro-CV-ES.pdf"><img src="https://img.shields.io/badge/CV-ES-22c55e?style=flat-square&labelColor=14171d" alt="CV en español" /></a>
  <a href="https://lorengrz.github.io/Lorenzo-Graizzaro-CV-EN.pdf"><img src="https://img.shields.io/badge/CV-EN-22c55e?style=flat-square&labelColor=14171d" alt="CV in English" /></a>
</p>

## Sobre mí

Software Developer y AI Engineer en Buenos Aires. Construyo aplicaciones con IA integrada en su flujo: agentes con **Amazon Bedrock** y **Strands Agents**, generación con LLMs, RAG y servidores MCP. Defino la arquitectura con criterio propio y armo mis propios entornos agénticos (Claude Code con subagentes) para gestionar el contexto.

- 🎓 Técnico en Programación Informática (UNSAM, 2026), cursando la **Licenciatura en Desarrollo de Software**.
- 🧑‍🏫 Ayudante de cátedra en Algoritmos 3 y PHM (UNSAM).
- 💼 Freelance: aplicaciones a medida con IA y automatizaciones como parte del proceso.
- 🟢 Disponible para nuevas oportunidades: presencial, híbrido o remoto.

## Cómo trabajo

```text
› pedido
  scout     → lee el repo y mapea convenciones        (rápido, solo lectura)
  reasoner  → decide arquitectura, contratos y riesgos (el modelo grande)
  worker    → implementa con un check objetivo         (lint, typecheck, tests)
✓ verificación  ✓ commit convencional  ✓ deploy
```

Uso **Spec-Driven Development**: los cambios se especifican antes de escribirse (OpenSpec) y cada tarea llega a quien la implementa con su comando de aceptación. Mis skills para agentes son públicas en [claude-skills](https://github.com/LorenGrz/claude-skills).

## Proyectos destacados

Los mismos cinco que en el [portfolio](https://lorengrz.github.io/#projects) y el CV. Esta sección se regenera sola cada día desde [`resume.json`](https://lorengrz.github.io/resume.json).

<!-- PROJECTS:START -->
<!-- Generado desde https://lorengrz.github.io/resume.json por scripts/sync-projects.mjs. No editar a mano. -->

### Prioria

App Android que filtra el ruido de las notificaciones: un agente de IA decide cuáles importan y las anuncia por voz.

- Resuelve la sobrecarga de notificaciones: un agente de IA detecta lo urgente y lo lee en voz alta, sin necesidad de mirar el teléfono
- Aprende de cada respuesta del usuario (feedback positivo o negativo y conversación con el agente) para priorizar mejor con el tiempo

`React Native` `Expo` `TypeScript` `AWS serverless (Lambda, Bedrock, DynamoDB, Cognito, SQS, Polly, SAM)` `Strands Agents`

[landing ↗](https://lorengrz.github.io/landing-prioria/) · [código](https://github.com/LorenGrz/Prioria)

### StudyQuest

Plataforma de estudio colaborativo que convierte apuntes en quizzes con IA y permite competir en tiempo real.

- Convierte apuntes y PDFs en quizzes jugables en minutos, ahorrando el armado manual de material de práctica
- Estudio en grupo en tiempo real: matchmaking, salas y chat para practicar con otros estudiantes

`React` `TypeScript` `Node.js/NestJS` `Socket.IO` `Amazon Bedrock` `PostgreSQL` `DynamoDB` `AWS S3` `AWS Lightsail` `Docker Compose`

[landing ↗](https://lorengrz.github.io/landing-studyquest/) · [código](https://github.com/LorenGrz/StudyQuest)

### OpenRuleta

Sorteos para eventos sin fricción: los asistentes se inscriben desde el celular y el operador sortea en pantalla grande.

- Presentado y operado en vivo en KCD, Ekoparty y Data Saturday LATAM Argentina 2026 (en este último, ~300 inscripciones simultáneas desde el celular)
- Costo cero de infraestructura: todo corre sobre el plan gratuito de Supabase

`Next.js` `React` `TypeScript` `Supabase` `PostgreSQL` `Tailwind CSS` `pnpm workspaces`

[landing ↗](https://lorengrz.github.io/landing-openruleta/) · [código](https://github.com/LorenGrz/OpenRuleta)

### FraudDetector

Detección de fraude bancario sobre 100k+ transacciones con consenso de 3 modelos de ML y dashboard interactivo.

- Reduce ~35% las falsas alarmas frente a un modelo único: un cliente se marca como riesgo solo si al menos 2 de 3 modelos coinciden
- Respuestas en 40–150 ms por análisis, aptas para revisar casos en el momento

`Python` `FastAPI` `scikit-learn` `SQLAlchemy` `SQLite` `Plotly`

[landing ↗](https://lorengrz.github.io/landing-frauddetector/) · [código](https://github.com/LorenGrz/FraudDetector)

### BookLibre

Sistema de reserva y alquiler de libros full-stack, proyecto académico grupal (UNSAM).

- Trabajo en equipo con flujo de pull requests y revisiones de código, como en un equipo profesional
- Cada tipo de dato en la base que mejor le sirve (relacional, documentos y caché) para que la app responda rápido

`React` `TypeScript` `Kotlin` `Spring Boot` `PostgreSQL` `MongoDB` `Redis` `Docker Compose`

[landing ↗](https://lorengrz.github.io/landing-booklibre/) · [código](https://github.com/LorenGrz/BookLibre)

<!-- PROJECTS:END -->

## Stack

<p>
  <img src="https://img.shields.io/badge/TypeScript-14171d?style=for-the-badge&logo=typescript&logoColor=3178C6" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Python-14171d?style=for-the-badge&logo=python&logoColor=FFD43B" alt="Python" />
  <img src="https://img.shields.io/badge/Kotlin-14171d?style=for-the-badge&logo=kotlin&logoColor=7F52FF" alt="Kotlin" />
  <br />
  <img src="https://img.shields.io/badge/React%2FNext.js-14171d?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React/Next.js" />
  <img src="https://img.shields.io/badge/React_Native-14171d?style=for-the-badge&logo=expo&logoColor=ececea" alt="React Native" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-14171d?style=for-the-badge&logo=tailwindcss&logoColor=38BDF8" alt="Tailwind CSS" />
  <br />
  <img src="https://img.shields.io/badge/Node.js%2FNestJS-14171d?style=for-the-badge&logo=nestjs&logoColor=E0234E" alt="Node.js/NestJS" />
  <img src="https://img.shields.io/badge/FastAPI-14171d?style=for-the-badge&logo=fastapi&logoColor=009688" alt="FastAPI" />
  <img src="https://img.shields.io/badge/Spring_Boot-14171d?style=for-the-badge&logo=springboot&logoColor=6DB33F" alt="Spring Boot" />
  <img src="https://img.shields.io/badge/Socket.IO-14171d?style=for-the-badge&logo=socketdotio&logoColor=ececea" alt="Socket.IO" />
  <br />
  <img src="https://img.shields.io/badge/PostgreSQL-14171d?style=for-the-badge&logo=postgresql&logoColor=4169E1" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/MongoDB-14171d?style=for-the-badge&logo=mongodb&logoColor=47A248" alt="MongoDB" />
  <img src="https://img.shields.io/badge/Redis-14171d?style=for-the-badge&logo=redis&logoColor=FF4438" alt="Redis" />
  <img src="https://img.shields.io/badge/DynamoDB-14171d?style=for-the-badge&logo=data:image/svg%2bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI+PHBhdGggZmlsbD0iI2Y5NzMxNiIgZD0iTTE5LjM1IDEwLjA0QTcuNDkgNy40OSAwIDAgMCAxMiA0QzkuMTEgNCA2LjYgNS42NCA1LjM1IDguMDRBNS45OTQgNS45OTQgMCAwIDAgMCAxNGMwIDMuMzEgMi42OSA2IDYgNmgxM2MyLjc2IDAgNS0yLjI0IDUtNSAwLTIuNjQtMi4wNS00Ljc4LTQuNjUtNC45NnoiLz48L3N2Zz4=" alt="DynamoDB" />
  <img src="https://img.shields.io/badge/Supabase-14171d?style=for-the-badge&logo=supabase&logoColor=3FCF8E" alt="Supabase" />
  <br />
  <img src="https://img.shields.io/badge/AWS-14171d?style=for-the-badge&logo=data:image/svg%2bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI+PHBhdGggZmlsbD0iI2Y5NzMxNiIgZD0iTTE5LjM1IDEwLjA0QTcuNDkgNy40OSAwIDAgMCAxMiA0QzkuMTEgNCA2LjYgNS42NCA1LjM1IDguMDRBNS45OTQgNS45OTQgMCAwIDAgMCAxNGMwIDMuMzEgMi42OSA2IDYgNmgxM2MyLjc2IDAgNS0yLjI0IDUtNSAwLTIuNjQtMi4wNS00Ljc4LTQuNjUtNC45NnoiLz48L3N2Zz4=" alt="AWS" />
  <img src="https://img.shields.io/badge/Amazon_Bedrock-14171d?style=for-the-badge&logo=data:image/svg%2bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI+PHBhdGggZmlsbD0iI2Y5NzMxNiIgZD0iTTE5LjM1IDEwLjA0QTcuNDkgNy40OSAwIDAgMCAxMiA0QzkuMTEgNCA2LjYgNS42NCA1LjM1IDguMDRBNS45OTQgNS45OTQgMCAwIDAgMCAxNGMwIDMuMzEgMi42OSA2IDYgNmgxM2MyLjc2IDAgNS0yLjI0IDUtNSAwLTIuNjQtMi4wNS00Ljc4LTQuNjUtNC45NnoiLz48L3N2Zz4=" alt="Amazon Bedrock" />
  <img src="https://img.shields.io/badge/Docker-14171d?style=for-the-badge&logo=docker&logoColor=2496ED" alt="Docker" />
  <img src="https://img.shields.io/badge/GitHub_Actions-14171d?style=for-the-badge&logo=githubactions&logoColor=2088FF" alt="GitHub Actions" />
  <img src="https://img.shields.io/badge/Claude_Code-14171d?style=for-the-badge&logo=claude&logoColor=D97757" alt="Claude Code" />
</p>

---

<p align="center">
  <sub>Más proyectos, experiencia y el CV en <a href="https://lorengrz.github.io/">lorengrz.github.io</a></sub>
</p>
