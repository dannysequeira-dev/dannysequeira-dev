<div align="center">

<img src="./banner.png" width="100%" alt="Danny Sequeira — Software Engineering, Systems Architecture and Technical Leadership. OPERATE · DESIGN · BUILD." />

<br />

**I design, build, and operate software where correctness, reliability, and long-term evolution matter.**

Domain-heavy systems, developer tooling, thoughtful interfaces, and engineering practices built around the problems they solve.

**Costa Rica 🇨🇷 · Open to software architecture, software engineering, and technical leadership opportunities**

<br />

<a href="https://dannysequeira.dev">
  <img src="https://img.shields.io/badge/Portfolio-121212?style=for-the-badge&logo=safari&logoColor=C9A84C" alt="Portfolio" />
</a>
<a href="https://www.linkedin.com/in/dannysequeira-dev/">
  <img src="https://img.shields.io/badge/LinkedIn-121212?style=for-the-badge&logo=linkedin&logoColor=C9A84C" alt="LinkedIn" />
</a>
<a href="mailto:danny@dannysequeira.dev">
  <img src="https://img.shields.io/badge/Email-121212?style=for-the-badge&logo=maildotru&logoColor=C9A84C" alt="Email" />
</a>

</div>

---

## OPERATE · DESIGN · BUILD

| Principle | What it means in practice |
| --- | --- |
| **OPERATE** | Build with reliability, observability, recovery, and day-to-day operations in mind. A system is not finished simply because it compiles or deploys. |
| **DESIGN** | Understand the problem before choosing the architecture. Make invariants explicit, boundaries intentional, and complexity justified. |
| **BUILD** | Turn ideas into useful, maintainable software through disciplined implementation, testing, documentation, and continuous improvement. |

I believe good engineering is not about maximizing complexity. Some problems require independent services and strict financial invariants; others are better served by a modular monolith, a reproducible installer, or an offline terminal application.

Architecture is a means to solve problems, not the problem itself.

## Selected engineering work

### Business systems

<table>
  <tr>
    <td align="center" width="155">
      <a href="https://github.com/dannysequeira-dev/EBENYRA-BACKEND"><img src="https://raw.githubusercontent.com/dannysequeira-dev/EBENYRA-BACKEND/main/.github/assets/ebenyra-logo-slogan.svg" alt="EBENYRA" width="145" /></a>
      <br /><strong><a href="https://github.com/dannysequeira-dev/EBENYRA-BACKEND">EBENYRA</a></strong>
    </td>
    <td>
      <strong>Distributed systems · Active development</strong><br />
      A proprietary sportsbook core designed around financial integrity, domain autonomy, and recoverability. The financial kernel covers wallet, ledger, transactions, and reconciliation in a synthetic sandbox. Architecture decisions, domain invariants, test evidence, and operational recovery are first-class artifacts.
      <br /><br />
      <sub>Java · Spring Boot · PostgreSQL · DDD · Distributed workflows · Observability</sub>
      <br /><br />
      <a href="https://github.com/dannysequeira-dev/EBENYRA-BACKEND">Source</a> · <a href="https://github.com/dannysequeira-dev/EBENYRA-BACKEND/tree/main/docs/architecture">Architecture</a> · <a href="https://github.com/dannysequeira-dev/EBENYRA-BACKEND/blob/main/docs/delivery/implementation-progress.md">Implementation status</a>
    </td>
  </tr>
  <tr>
    <td align="center" width="155">
      <strong><a href="https://github.com/dannysequeira-dev/service-booking-platform">Service Booking Platform</a></strong>
    </td>
    <td>
      <strong>White-label business application · Local MVP</strong><br />
      A business-neutral appointment and client-management platform with availability, multi-service booking rules, authentication, granular roles, CRM, and notifications. A modular monolith deliberately favors operational simplicity while preserving domain boundaries.
      <br /><br />
      <sub>Rust · Axum · SQLx · PostgreSQL · Next.js · Neshel-UI</sub>
      <br /><br />
      <a href="https://github.com/dannysequeira-dev/service-booking-platform">Source</a> · <a href="https://github.com/dannysequeira-dev/service-booking-platform/blob/main/docs/02-architecture.md">Architecture</a> · <a href="https://github.com/dannysequeira-dev/service-booking-platform/blob/main/docs/implementation-status.md">Verification status</a>
    </td>
  </tr>
</table>

### Developer tooling & engineering environments

<table>
  <tr>
    <td align="center" width="155">
      <a href="https://github.com/dannysequeira-dev/ignideck"><img src="https://raw.githubusercontent.com/dannysequeira-dev/ignideck/main/assets/branding/logo.png" alt="Ignideck terminal and lightning emblem" width="90" /></a>
      <br /><strong><a href="https://github.com/dannysequeira-dev/ignideck">Ignideck</a></strong>
    </td>
    <td>
      <strong>Reproducible AI development workflows · Early alpha</strong><br />
      A local-first toolkit for declarative workstation configuration, managed tooling, native AI-assisted development, OS-backed credential storage, backups, rollback, and checkpointed task recovery. Optional model routing remains experimental and explicitly policy-gated.
      <br /><br />
      <sub>Node.js · JavaScript · CLI · Cross-platform automation · Developer experience</sub>
      <br /><br />
      <a href="https://github.com/dannysequeira-dev/ignideck">Source</a> · <a href="https://github.com/dannysequeira-dev/ignideck/blob/main/docs/architecture.md">Architecture</a> · <a href="https://github.com/dannysequeira-dev/ignideck/blob/main/docs/known-limitations.md">Known limitations</a>
    </td>
  </tr>
  <tr>
    <td align="center" width="155">
      <a href="https://github.com/dannysequeira-dev/Elkashyel"><img src="https://raw.githubusercontent.com/dannysequeira-dev/Elkashyel/main/modules/assets/.config/elkashyel/fastfetch/logo.png" alt="Elkashyel mountain and cross emblem" width="90" /></a>
      <br /><strong><a href="https://github.com/dannysequeira-dev/Elkashyel">Elkashyel</a></strong>
    </td>
    <td>
      <strong>Reproducible engineering workstations · v1.0.0</strong><br />
      A modular environment overlay for Omarchy covering the desktop, terminal, editor, and AI-assisted workflow. A manifest-driven installer separates staging from activation, detects conflicting changes, preserves ownership, and supports transactional rollback.
      <br /><br />
      <sub>Python · Shell · Linux · Declarative configuration · Installation and recovery</sub>
      <br /><br />
      <a href="https://github.com/dannysequeira-dev/Elkashyel">Source</a> · <a href="https://github.com/dannysequeira-dev/Elkashyel/blob/main/docs/architecture.md">Architecture</a> · <a href="https://github.com/dannysequeira-dev/Elkashyel/releases">Releases</a>
    </td>
  </tr>
</table>

### Design systems & creative engineering

<table>
  <tr>
    <td align="center" width="155">
      <a href="https://github.com/dannysequeira-dev/neshel-ui"><img src="https://raw.githubusercontent.com/dannysequeira-dev/neshel-ui/main/assets/brand/neshel-ui-mark-256.png" alt="Neshel-UI navy and gold rose emblem" width="90" /></a>
      <br /><strong><a href="https://github.com/dannysequeira-dev/neshel-ui">Neshel-UI</a></strong>
    </td>
    <td>
      <strong>Modular React design system · Five packages published on npm</strong><br />
      Independently installable packages for semantic design tokens, layout, typography, accessible components, and a build-time CLI. CSS-first theming, optional Tailwind v4, documented package boundaries, and consumer verification for reliable distribution.
      <br /><br />
      <sub>TypeScript · React · CSS · Accessibility · Library architecture</sub>
      <br /><br />
      <a href="https://github.com/dannysequeira-dev/neshel-ui">Source</a> · <a href="https://neshel-ui.vercel.app">Documentation</a> · <a href="https://www.npmjs.com/org/neshel-ui">npm</a>
    </td>
  </tr>
  <tr>
    <td align="center" width="155">
      <a href="https://github.com/dannysequeira-dev/nine-petals"><img src="https://raw.githubusercontent.com/dannysequeira-dev/nine-petals/main/assets/branding/logos/Nine_Petals_Emblem_Transparent.png" alt="Nine Petals blue flower and gold cross emblem" width="90" /></a>
      <br /><strong><a href="https://github.com/dannysequeira-dev/nine-petals">Nine Petals</a></strong>
    </td>
    <td>
      <strong>Creative coding · v1.0.0</strong><br />
      Nine personal, offline experiences combining a Python terminal studio, an independent native Rust CLI, and a TypeScript visual runtime that generates self-contained HTML gifts. Privacy by design, portability, low-motion alternatives, and no external runtime dependencies.
      <br /><br />
      <sub>Python · Rust · TypeScript · CLI · Offline-first interaction</sub>
      <br /><br />
      <a href="https://github.com/dannysequeira-dev/nine-petals">Source</a> · <a href="https://github.com/dannysequeira-dev/nine-petals/blob/main/VALIDATION.md">Validation</a>
    </td>
  </tr>
</table>

*EBENYRA and Service Booking Platform are development/sandbox projects, not approved for production use. Ignideck is an early alpha. Public visibility does not imply that proprietary source is open-source licensed.*

### Additional explorations

- **[Yawa Backend](https://github.com/dannysequeira-dev/yawa-backend)** — Java/Spring account-services project exploring DDD, hexagonal architecture, Saga, and transactional Outbox.
- **[Garage Platform](https://github.com/dannysequeira-dev/garage-platform)** — Architecture exploration for the vehicle lifecycle, ownership, maintenance, and event-driven integration; currently in the design phase.
- **[dannysequeira.dev](https://dannysequeira.dev)** — My personal portfolio and technical publication platform, built with Next.js, Strapi, PostgreSQL, and a bilingual content model.

## Architecture & engineering practice

| Area | Technologies and practices |
| --- | --- |
| **Business domains & backend** | Java, Spring Boot, Rust, Axum, REST APIs, domain-driven design, hexagonal architecture |
| **Distributed systems & data** | PostgreSQL, Redis, Kafka, transactional Outbox, Saga, idempotency, explicit consistency boundaries |
| **Frontend & developer experience** | TypeScript, React, React Router, Next.js, design systems, CLI tooling |
| **Platform & operations** | Linux, Docker, CI/CD, release automation, Grafana, observability, backup and recovery |
| **Engineering discipline** | Automated testing, architecture checks, API contracts, ADRs, documentation, evidence-driven delivery |

I select technologies and patterns based on the domain, trade-offs, operational requirements, and the team's ability to maintain them. No architecture is universally appropriate.

## Professional engineering & technical leadership

My professional work includes **Sports Pro**, a production sportsbook platform involving live sports data, player-facing betting experiences, odds-management workflows, service integration, and frontend architecture. The production source remains proprietary.

I have led and mentored engineers through coaching, 1:1s, engineering discussions, hiring, planning, and delivery coordination. I enjoy helping teams make architectural decisions explicit and build software they can understand, extend, and operate.

[Sports Pro case study](https://dannysequeira.dev/en/projects/sports-pro-betanythingproject) · [All professional work](https://dannysequeira.dev/en/projects)

## Technical writing

I write about software architecture, system design, engineering trade-offs, and the lessons that emerge from building real projects.

- [Designing for Evolution: How to Build for Today Without Overengineering Tomorrow](https://dannysequeira.dev/en/blog/designing-for-evolution-build-for-today-without-overengineering-tomorrow)
- [Odds Management and Live Updates: Building a Scalable System Without Losing Your Mind](https://dannysequeira.dev/en/blog/odds-management-and-live-updates)
- [Realtime Data Backend: designing systems that survive failure](https://dannysequeira.dev/en/blog/resilient-realtime-data-backend)
- [Realtime Data Frontend: rendering the impossible without sacrificing experience](https://dannysequeira.dev/en/blog/realtime-data-frontend-performance)

[All articles](https://dannysequeira.dev/en/blog)

## Beyond engineering

My Christian faith, piano, and motorcycles are also part of who I am. I believe the purpose behind what we build matters as much as the craft.

Not everything I build needs to scale to millions of users. Some projects solve complex business problems, others make developers' lives easier, and some simply exist to make someone smile.

## GitHub activity

<div align="center">

<img height="175" src="./profile/stats.svg" alt="Public GitHub activity statistics" />
<img height="175" src="./profile/top-langs.svg" alt="Languages across visible GitHub repositories" />

<br />

<img src="https://streak-stats.demolab.com/?user=dannysequeira-dev&hide_border=true&background=0D1117&ring=D9B86A&fire=D9B86A&currStreakNum=E6EDF3&currStreakLabel=D9B86A&sideNums=E6EDF3&sideLabels=CDD9E5&dates=8B949E&stroke=30363D&timezone=America%2FCosta_Rica" alt="GitHub contribution streak" />

<br />

<sub>These are GitHub API snapshots, not a measure of engineering experience. Most proprietary work is not represented here.</sub>

</div>


---

<div align="center">

### Let's build something worth maintaining.

**[Portfolio & writing](https://dannysequeira.dev) · [LinkedIn](https://www.linkedin.com/in/dannysequeira-dev/) · [Email](mailto:danny@dannysequeira.dev)**

<sub>OPERATE · DESIGN · BUILD</sub>

</div>
