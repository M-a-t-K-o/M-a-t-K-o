# Hi, I'm Matej Ponik

**Full-stack & Platform Developer | Software Architecture, Automation & Infrastructure**

I design, build, and operate software — from web applications and APIs to data pipelines, databases, and self-hosted infrastructure.

I'm studying Information Technology at Brno University of Technology (FIT VUT) and working on commercial and independent software projects. My workflow combines AI-assisted implementation with architecture decisions, code review, testing, and operational verification.

[Portfolio](https://mat-ko.com/) · [Contact](mailto:matko.work@proton.me)

## Selected projects

| Project | Description |
| --- | --- |
| **MicrocapsEngine** | Financial data platform for market data collection, processing, analysis, and strategy research. |
| **OrionHex Control Plane** | Custom operations platform for infrastructure management, telemetry, topology, and recovery workflows. |
| **Proxiron** | Commercial website developed for a Belgian company. |
| **JoyBind** | Application for managing joystick and cockpit bindings. |
| **Buzzer** | Multiplayer web-based quiz application. |
| **Personal portfolio** | [mat-ko.com](https://mat-ko.com/) |

Most of my commercial and infrastructure code is maintained in private repositories across GitHub and my self-hosted Gitea instance.

## OrionHex — Self-hosted infrastructure

I build and operate a personal infrastructure environment spanning Linux servers, a development workstation, shared storage, and a cloud VM.

My custom OrionHex Control Plane combines device identity, workload inventory, live telemetry, network topology, historical data, and controlled operational workflows. It uses C#/.NET, React/TypeScript, Python agents, PostgreSQL, Parquet, and DuckDB, alongside existing observability tools.

| Infrastructure snapshot — 12 December 2026 | Value |
| --- | ---: |
| Infrastructure nodes | 6 (5 physical devices + 1 cloud VM) |
| Nominal physical CPU capacity | 26 cores / 46 hardware threads |
| Nominal RAM, including VM allocation | 110 GiB |
| Internal SSD raw capacity | 5.76 TB |
| NAS filesystem capacity | 5.75 TB |
| Running containers | 96 |
| Active non-development Compose deployments | 20+ |
| Identified application/platform groups | 23+ |
| Linux telemetry agents | 5 |
| Health checks / Prometheus targets | 26 / 8 |

**Reliability & recovery**

- Signed agent packages, buffered telemetry, retry, replay, and deduplication.
- Repeatable deployment and rollback tooling.
- Automated Control Plane backups and isolated restore validation.
- Latest recorded restore validation: **167 database tables and 100 Parquet parts checked in 24m 28s**.

Selected monitoring checks:

| Check | 30-day success ratio | 90-day success ratio |
| --- | ---: | ---: |
| Personal website | 99.98% | 99.61% |
| Git hosting | 99.96% | 99.60% |

<sub>Figures are a dated operational snapshot. Container totals include supporting and development workloads; they are not counts of applications I authored. Monitoring ratios represent successful completed checks, not wall-clock availability or an infrastructure-wide SLA. Restore validation covers the Control Plane backup, not full-estate disaster recovery.</sub>

<!-- Optional: uncomment after the public metrics graphic is deployed and verified.
![OrionHex infrastructure metrics](https://mat-ko.com/assets/orionhex-infrastructure.svg)
-->

## Technology stack

- **Backend & data:** C#, .NET, Python, SQL, PostgreSQL, DuckDB, Parquet
- **Frontend:** TypeScript, JavaScript, React, Angular, Vite, Pixi.js
- **Infrastructure:** Linux, Docker, Docker Compose, systemd, Git, Gitea
- **Observability:** Prometheus, Loki, Alertmanager, Uptime Kuma

## Development activity

I maintain projects across GitHub and my independently hosted Gitea instance, without repository mirroring between them.

![Self-hosted Gitea contribution activity](https://mat-ko.com/assets/gitea-activity.svg)

## Freelance availability

Open to freelance projects and flexible collaborations, including custom websites, web applications, internal tools, API integrations, and business automation.

**Portfolio:** [mat-ko.com](https://mat-ko.com/)

**Contact:** [matko.work@proton.me](mailto:matko.work@proton.me)
