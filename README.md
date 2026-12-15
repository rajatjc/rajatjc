<!-- Animated header: edit scripts/make_terminal.py, then run it to regenerate both themes. -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/terminal-dark.svg">
  <img alt="Terminal: Rajat Sharma, software developer at IBM in Toronto. Projects include Utter, Loonie Ledger and lsm-kv." src="assets/terminal-light.svg" width="100%">
</picture>

<p align="center">
  <a href="https://rajatjc.github.io"><img src="https://img.shields.io/badge/Portfolio-rajatjc.github.io-FF5722?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Portfolio"></a>
  <a href="https://linkedin.com/in/rajatjc"><img src="https://img.shields.io/badge/LinkedIn-rajatjc-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:rajat.jc@gmail.com"><img src="https://img.shields.io/badge/Email-rajat.jc@gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
</p>

## Hey, I’m Rajat 👋

I’m a software developer in Toronto. I work on IBM Maximo, building tools that help engineers figure out why a deployment is stuck.

Outside work, I build things I want to use. I wanted to dictate straight into whichever app I had open on my Mac. That turned into **[Utter](https://github.com/rajatjc/utter)**. One tricky bit was getting the model to type a question without trying to answer it.

[One-page résumé](https://rajatjc.github.io/resume.pdf) · [Experience](#experience)

## Things I’ve been working on

| Project | What I wanted to figure out |
| --- | --- |
| [Utter](https://github.com/rajatjc/utter) | How quickly can I get from releasing a key to seeing the words at my cursor, with the audio staying on my Mac? |
| [Loonie Ledger](https://github.com/rajatjc/loonie-ledger) | What happens if a payment goes through but a worker crashes before acknowledging the event? |
| [lsm-kv](https://github.com/rajatjc/lsm-kv) | How do you recover the last good write when a process stops halfway through the next one? |
| [Kaleido TV](https://github.com/rajatjc/kaleido-tv) | Can I check whether a channel actually plays before I sit down to watch it? |

Try the [payment demo](https://rajatjc.github.io/#loonie-ledger) or [follow a key from memory to disk](https://rajatjc.github.io/#lsm-kv) in your browser.

<details>
<summary><b>🍁 How Loonie Ledger works</b></summary>
<br>

```mermaid
flowchart TB
  U([Customer]) --> G["Gateway · Node.js + React"]
  G --> P["Payments · Java + Spring Boot<br/>holds the funds"]
  P --> DB[("Postgres<br/>double-entry ledger")]
  P -- "TransferRequested (via outbox)" --> T[("Redis stream: transfers")]
  T --> F["Fraud · Python<br/>risk score + reasons"]
  T --> C["Compliance · Node.js<br/>$10K + 24h checks, audit log"]
  F -- "PASS / HOLD" --> D[("Redis streams: decisions")]
  C -- "CLEAR / REVIEW" --> D
  D -- "settles only if both pass" --> P
```

The payments service saves a transfer and its outgoing event in the same PostgreSQL transaction. Fraud and compliance checks run independently. If a worker retries an event, the handler can recognize that it has already processed it.

I named the project after the loonie, Canada’s one-dollar coin.

</details>

<details>
<summary><b>🗄️ How lsm-kv works</b></summary>
<br>

```mermaid
flowchart LR
  W([PUT / DELETE]) --> WAL["Write-ahead log<br/>CRC-checked"] --> M["Memtable<br/>sorted, in memory"]
  M -- "full: flush" --> S["SSTables<br/>sparse index + Bloom filter"]
  S -- "4 tables: compact" --> K["K-way merge<br/>drops tombstones"] --> S
  R([GET]) --> M
  M -. "not found" .-> S
```

Each write goes into a log with a checksum. On restart, replay stops at an incomplete record. Bloom filters let a read skip files that can’t contain the key.

The most useful result from my [JMH benchmarks](https://github.com/rajatjc/lsm-kv#benchmarks) was how much the write policy matters. On an M3 Pro, a buffered write took 3 µs. Waiting for a disk sync on every write took about 5.4 ms.

</details>

## Experience

**IBM Maximo · Software Developer · April 2026 – present**

I built a Next.js dashboard that shows the expected deployment state alongside live Kubernetes health. It helps engineers tell an intentional scale-down from a deployment that’s failing to start. I also extended a Go health API, worked on tenant migration and automated Db2 setup.

**IBM Envizi · Software Developer · October 2024 – March 2026**

I wrote Kafka health checks and used Redis to keep several instances of a service from sending the same alert. I also modelled parent and child organizations in Cassandra, built an API for configuring menus and wrote Python search APIs for financial reporting taxonomies.

**Before IBM**

I worked on network management software at Tejas Networks in New Delhi, where I led the move from ActiveMQ to Kafka. I moved to Montréal for my master’s in applied computer science at Concordia University.

## What I reach for

I use Java and Spring Boot for backend services, Go and Python for platform tooling, TypeScript for dashboards and Swift for Mac apps.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/rajatjc/rajatjc/output/github-snake-dark.svg">
  <img alt="A snake eating my contribution graph" src="https://raw.githubusercontent.com/rajatjc/rajatjc/output/github-snake.svg">
</picture>

<details>
<summary>Recent public GitHub activity</summary>

<!--START:recent-->
### 📁 Recent Repositories
- **[spark](https://github.com/rajatjc/spark)** — Trust-first dating platform MVP: curated daily matches, prom...
  - Last updated: 2026-11-14
- **[rajatjc](https://github.com/rajatjc/rajatjc)** — None
  - Last updated: 2026-11-12
- **[utter](https://github.com/rajatjc/utter)** — Free, open-source voice dictation for macOS that lives in th...
  - Last updated: 2026-11-12

### 🔥 Recent Activity
- 🚀 **Pushed** to [rajatjc/rajatjc.github.io](https://github.com/rajatjc/rajatjc.github.io) — 2026-12-14
- 🚀 **Pushed** to [rajatjc/rajatjc.github.io](https://github.com/rajatjc/rajatjc.github.io) — 2026-12-13
- 👀 **Starred** [Druthulu/ProjectArchitect](https://github.com/Druthulu/ProjectArchitect) — 2026-11-18

---
*Last updated: 2026-12-15 17:28 UTC*
<!--END:recent-->

</details>
