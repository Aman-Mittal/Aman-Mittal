# Hi, I'm Aman Mittal 👋

**Software Engineer | Apache Fineract PMC Member | Fineract 1.17.0 Release Manager | GSoC 2026 Mentor**

[![Open to Work](https://img.shields.io/badge/Open%20to-Work-2ea44f?style=flat-square)](https://www.linkedin.com/in/aman-mittal-522a7733)

I'm a software engineer focused on building maintainable production systems and contributing to open-source software. My work spans backend development, frontend architecture, API integrations, security, automated testing, and CI/CD.

I work at **CJ DARCL Logistics Ltd.** and contribute to projects in the Apache Fineract ecosystem, including the core banking platform, its consumer-facing application, and the Backoffice UI.

- **Open source:** Apache Fineract PMC member and committer
- **Releases:** Release manager for Apache Fineract 1.17.0
- **Mentoring:** Google Summer of Code 2026 mentor
- **Core technologies:** Java, Kotlin, TypeScript, JavaScript, Angular, Node.js
- **Engineering interests:** API design, application security, microservices, automated testing, CI/CD, and developer tooling

---

## 🌍 Open Source Contributions

### Apache Fineract

[![Apache Fineract](https://img.shields.io/badge/Apache-Fineract-D22128?style=flat-square&logo=apache&logoColor=white)](https://github.com/apache/fineract)

Apache Fineract is an open-source platform for core banking and financial services.

As a member of the **Apache Fineract PMC**, I review and merge contributions, help steer the project, and manage the **1.17.0 release**. My own contributions focus on security, code quality, maintainability, and reliable development practices.

**Areas of contribution**
- Release management: signed source and binary distributions, SBOMs, and ASF Trusted Releases
- Authentication and authorization: OAuth2, two-factor authentication, and Spring Security filter chains
- Security policy and documentation across the Fineract repositories
- Java modernization and deprecated API removal
- Static analysis, code quality, and maintainability
- Kafka, container, and build workflow improvements
- Code review for community pull requests

**Selected contributions**
- [`FINERACT-3306`](https://github.com/apache/fineract/pull/6961) — Fix the OAuth2 filter chain when two-factor authentication is enabled
- [`FINERACT-2968`](https://github.com/apache/fineract/pull/6935) — Share API request matcher rules across security filter chains
- [`FINERACT-3337`](https://github.com/apache/fineract/pull/7070) — Consolidate `orderBy` and `sortOrder` handling for paged read endpoints
- [`FINERACT-3338`](https://github.com/apache/fineract/pull/7071) — Refactor report output file naming and template rendering
- [`FINERACT-3339`](https://github.com/apache/fineract/pull/7072) — Load child entities through their parent in several services
- [`FINERACT-3340`](https://github.com/apache/fineract/pull/7073) — Refine role, user, tenant OIDC configuration and password reset handling
- [`FINERACT-3341`](https://github.com/apache/fineract/pull/7074) — Refine webhook client, external service properties, S3 keys and Kafka consumer configuration
- `FINERACT-2326` — Java 21 refactoring
- `FINERACT-2346` — SonarQube fixes and refactoring
- `FINERACT-2402` — Kafka Docker image improvements
- `FINERACT-2421` — Deprecated code removal

Explore [Apache Fineract](https://github.com/apache/fineract) and [my pull requests](https://github.com/apache/fineract/pulls?q=is%3Apr+author%3AAman-Mittal).

### Fineract Consumer-Facing

[![Apache Fineract Consumer-Facing](https://img.shields.io/badge/Apache-Fineract_Consumer--Facing-D22128?style=flat-square&logo=apache&logoColor=white)](https://github.com/apache/fineract-consumer-facing)

Contributing to the consumer-facing application and its backend-for-frontend (BFF), with an emphasis on reliable integrations, architectural boundaries, automated testing, and efficient builds.

**Selected contributions**
- **End-to-end testing:** Playwright journeys covering registration, multi-factor authentication, accounts, transfers, loans, and authorization against a real application stack.
- **Architecture enforcement:** ArchUnit rules for CQRS, layering, module boundaries, and naming conventions, with a shrink-only baseline for existing violations.
- **Adapter architecture:** Isolating generated API clients, UI overlays, internationalization, and browser storage behind maintainable interfaces.
- **Static analysis:** Integrating Error Prone, SpotBugs, Modernizer, and frontend linting rules.
- **CI and performance:** Improving native-image builds, reducing runtime memory requirements, and strengthening automated test workflows.

**Selected pull requests**
- [Full-stack Playwright journeys with MFA](https://github.com/apache/fineract-consumer-facing/pull/193)
- [Enforce BFF architecture conventions with ArchUnit](https://github.com/apache/fineract-consumer-facing/pull/189)
- [Extend adapter boundaries to i18n and Web Storage](https://github.com/apache/fineract-consumer-facing/pull/183)
- [Add static analysis and frontend lint rules](https://github.com/apache/fineract-consumer-facing/pull/171)
- [Reduce BFF memory requirements](https://github.com/apache/fineract-consumer-facing/pull/164)
- [Build the BFF as a GraalVM native image](https://github.com/apache/fineract-consumer-facing/pull/165)

Explore the [Fineract Consumer-Facing repository](https://github.com/apache/fineract-consumer-facing) and [all my pull requests](https://github.com/apache/fineract-consumer-facing/pulls?q=is%3Apr+author%3AAman-Mittal).

### Fineract Backoffice UI

[![Apache Fineract Backoffice UI](https://img.shields.io/badge/Apache-Fineract_Backoffice_UI-D22128?style=flat-square&logo=apache&logoColor=white)](https://github.com/apache/fineract-backoffice-ui)

Contributing to the Angular-based Backoffice UI, focusing on frontend architecture, API integration, testing, and long-term maintainability.

**Areas of contribution**
- Angular and Ionic application development
- Loan workflows, including schedule previews before submission
- OpenAPI-driven API integration and code generation
- Adapter boundaries that isolate third-party dependencies
- Playwright end-to-end testing, including role-based access scenarios
- CI improvements, accessibility, and maintainable frontend architecture

**Selected pull requests**
- [Payoff schedule preview, asset owner loan attributes, and a Fineract spec resync](https://github.com/apache/fineract-backoffice-ui/pull/953)
- [Show the schedule a loan application produces before it is submitted](https://github.com/apache/fineract-backoffice-ui/pull/898)
- [Carry the officer, purpose, fund, savings linkage and charges on a loan application](https://github.com/apache/fineract-backoffice-ui/pull/897)
- [Fix the real-Fineract end-to-end shards](https://github.com/apache/fineract-backoffice-ui/pull/895)

Explore the [Fineract Backoffice UI repository](https://github.com/apache/fineract-backoffice-ui) and [my pull requests](https://github.com/apache/fineract-backoffice-ui/pulls?q=is%3Apr+author%3AAman-Mittal).

---

## 🎓 Google Summer of Code

**Google Summer of Code 2026 — Mentor**

I participate in the Apache Fineract community as a GSoC mentor, helping contributors work on open-source projects and navigate project development.

My mentoring interests include:
- Breaking down project goals into manageable engineering tasks
- Encouraging small, reviewable pull requests
- Promoting testing, documentation, and maintainability
- Helping contributors understand established codebases and community workflows

Learn more about [Apache Fineract's GSoC 2026 program](https://cwiki.apache.org/confluence/display/FINERACT/GSOC+Summer+2026).

---

## 🧠 Tech Stack

### Languages

![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)

### Backend and APIs

![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![Spring Security](https://img.shields.io/badge/Spring_Security-6DB33F?style=flat-square&logo=springsecurity&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![REST APIs](https://img.shields.io/badge/REST_APIs-005571?style=flat-square)
![Apache Kafka](https://img.shields.io/badge/Apache_Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white)

### Frontend

![Angular](https://img.shields.io/badge/Angular-DD0031?style=flat-square&logo=angular&logoColor=white)
![Ionic](https://img.shields.io/badge/Ionic-3880FF?style=flat-square&logo=ionic&logoColor=white)
![RxJS](https://img.shields.io/badge/RxJS-B7178C?style=flat-square&logo=reactivex&logoColor=white)

### Databases and Search

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![Elasticsearch](https://img.shields.io/badge/Elasticsearch-005571?style=flat-square&logo=elasticsearch&logoColor=white)

### Infrastructure and DevOps

![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)
![Google Cloud](https://img.shields.io/badge/Google_Cloud-4285F4?style=flat-square&logo=googlecloud&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Gradle](https://img.shields.io/badge/Gradle-02303A?style=flat-square&logo=gradle&logoColor=white)
![SonarQube](https://img.shields.io/badge/SonarQube-4E9BCD?style=flat-square&logo=sonarqube&logoColor=white)

### Testing and Code Quality

![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white)
![JUnit](https://img.shields.io/badge/JUnit-25A162?style=flat-square&logo=junit5&logoColor=white)
![Cucumber](https://img.shields.io/badge/Cucumber-23D96C?style=flat-square&logo=cucumber&logoColor=white)
![ESLint](https://img.shields.io/badge/ESLint-4B32C3?style=flat-square&logo=eslint&logoColor=white)

---

## 💼 Professional Experience

### Software Developer — CJ DARCL Logistics Ltd.

Working on production software and enterprise logistics systems, including backend services, frontend applications, APIs, data stores, and distributed integrations.

**Engineering focus**
- Developing and maintaining full-stack applications
- Building and integrating REST APIs and microservices
- Working with Kafka, MongoDB, and Elasticsearch
- Troubleshooting production issues and improving reliability
- Supporting containerized deployments and CI/CD workflows
- Delivering features through code reviews and collaborative development

---

## 🛠 Engineering Principles

- **Maintainability over cleverness** — prefer clear abstractions and explicit boundaries.
- **Small, reviewable changes** — keep pull requests focused and easier to validate.
- **Testing as part of development** — protect behavior and make refactoring safer.
- **Secure by default** — keep security checks in the build so fixed problems stay fixed.
- **Resilience to change** — isolate third-party dependencies and minimize coupling.
- **Production-minded engineering** — consider observability, failure modes, and operational constraints.
- **Open collaboration** — value constructive reviews, transparent decisions, and community standards.

---

## 🎮 Side Project

### Walkin Dungeons

A browser-based RPG built with vanilla JavaScript, without requiring a frontend framework.

- Lightweight and framework-free
- Designed for modern browsers
- Built with HTML, CSS, and JavaScript

Explore: [Walkin Dungeons](https://aman-mittal.github.io/)

---

## 📊 GitHub Activity

![GitHub Stats](https://github-readme-stats.vercel.app/api?username=Aman-Mittal&show_icons=true&hide_rank=true&theme=default)

![GitHub Activity Graph](https://github-readme-activity-graph.vercel.app/graph?username=Aman-Mittal&theme=github-compact)

---

## 🎓 Education

- **Master of Computer Applications (MCA), Information Technology** — Bharati Vidyapeeth
- **Bachelor of Computer Applications (BCA)** — Vivekananda Institute of Professional Studies (VIPS), Delhi

---

## 📫 Connect

- **GitHub:** [Aman-Mittal](https://github.com/Aman-Mittal)
- **LinkedIn:** [Connect with me](https://www.linkedin.com/in/aman-mittal-522a7733/)
- **Apache Fineract:** [Repository](https://github.com/apache/fineract)
- **Fineract Consumer-Facing:** [Repository](https://github.com/apache/fineract-consumer-facing)
- **Fineract Backoffice UI:** [Repository](https://github.com/apache/fineract-backoffice-ui)

---

*Building software that is easier to understand, test, maintain, and improve — together.*
