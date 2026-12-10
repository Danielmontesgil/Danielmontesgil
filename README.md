# Hi, I'm Daniel Montes Gil 👋

**Software Engineer (C# / .NET)** based in Emmendingen, Germany.

I have **7+ years of experience** building C#/.NET applications, modular architectures, internal developer tools (including core SDK distribution tooling used by 23+ studios at Zynga), and CI/CD pipelines. I am focused on **backend engineering with .NET, relational databases, containerization, cloud infrastructure, and practical applied-AI systems**.

➡️ [Portfolio Website](https://danielmontesgil.github.io) • [LinkedIn](https://www.linkedin.com/in/danielmontesgil/) • [dmontesgil@gmail.com](mailto:dmontesgil@gmail.com)

---

## Featured Project

### [JobPulse-AI](https://github.com/Danielmontesgil/JobPulse-AI) — .NET 9 Backend & Applied-AI Job Radar
A self-hosted (Raspberry Pi 5 ARM64) and AWS-ready backend service that ingests tech job postings from multiple public APIs, ranks them with a two-stage AI pipeline, and sends Discord Webhook alerts.

- **Stack:** C#, ASP.NET Core 9 Minimal API, Entity Framework Core, PostgreSQL 16, Docker & Docker Compose, GitHub Actions CI, AWS (ECS Fargate, RDS, ECR).
- **Architecture:** Pluggable multi-source ingestion (`IJobSource`: Arbeitnow, Remotive, Himalayas), SQL-filtered deduplication, PostgreSQL unique/partial/composite indexes, and a configurable `BackgroundService` worker.
- **Applied AI & Efficiency:** Zero-token regex pre-filter (`Keywords` + `ExcludeKeywords`, filtering ~90% of noise) + Google Gemini structured-JSON classification with `system_instruction` prompt-injection isolation and persistent retry limits.
- **Security & Testing:** Fail-closed `X-Api-Key` Endpoint Filter (`FixedTimeEquals`), non-root multi-stage `Dockerfile`, strict Discord webhook validation, and **25 offline xUnit tests**.

---

## Core Tech Stack

- **Languages:** C# / .NET, SQL, C++, Python, Go (foundational)
- **Backend & Data:** ASP.NET Core (.NET 9), Entity Framework Core, PostgreSQL, REST APIs
- **DevOps & Cloud:** Docker, Docker Compose, Linux (Raspberry Pi 5), AWS (ECS Fargate, RDS, ECR), GitHub Actions, Jenkins, Git
- **Practices & Tooling:** xUnit, Dependency Injection, SOLID, Security (least privilege, fail-closed auth), Internal Developer Tooling, Unity / C# SDKs

---

## Other Repositories

- **[UnrealCommonUI](https://github.com/Danielmontesgil/UnrealCommonUI)** — C++ and Unreal Engine UI architecture exploration (UMG / Common UI).
- **[Architecture-Projects](https://github.com/Danielmontesgil/Architecture-Projects)** — Modular C# architecture and design pattern explorations.

---

## Get in Touch

📧 [dmontesgil@gmail.com](mailto:dmontesgil@gmail.com) • 🔗 [LinkedIn](https://www.linkedin.com/in/danielmontesgil/) • 🌐 [Portfolio](https://danielmontesgil.github.io)
