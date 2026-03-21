# 🌱 Carbon Tracker

> **An AI-powered GitLab Duo Flow that automatically calculates CO2 emissions from every CI/CD pipeline run and delivers Claude-powered sustainability reports — directly on your Merge Request.**

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Built with GitLab Duo](https://img.shields.io/badge/Built%20with-GitLab%20Duo-FC6D26)](https://docs.gitlab.com/user/duo_agent_platform/)
[![Powered by Claude](https://img.shields.io/badge/Powered%20by-Claude%20(Anthropic)-7C3AED)](https://anthropic.com)
[![Hackathon](https://img.shields.io/badge/GitLab%20AI%20Hackathon-2026-orange)](https://gitlab.devpost.com)

---

## 📋 Table of Contents

- [Overview](#-overview)
- [The Problem](#-the-problem)
- [How It Works](#-how-it-works)
- [Flow Architecture](#-flow-architecture)
- [Carbon Model](#-carbon-model)
- [Sample Report](#-sample-report)
- [Project Structure](#-project-structure)
- [How to Use](#-how-to-use)
- [How to Trigger](#-how-to-trigger)
- [Tech Stack](#-tech-stack)
- [Roadmap](#-roadmap)
- [License](#-license)

---

## 🌍 Overview

**Carbon Tracker** is an AI agent and flow built on the **GitLab Duo Agent Platform** that brings carbon footprint visibility to software development.

Every CI/CD pipeline run consumes compute resources and emits CO2. Developers have no visibility into this — there are no native tools in GitLab (or any major CI/CD platform) that track pipeline energy consumption. Carbon Tracker fills this gap by running automatically after every pipeline, calculating emissions per job, and delivering actionable sustainability insights powered by **Claude (Anthropic)**.

---

## 🔥 The Problem

| Pain Point | Impact |
|------------|--------|
| Failed test retries | Each retry doubles the CO2 of that job |
| Docker builds on doc-only commits | Wastes energy on unnecessary builds |
| Long sequential jobs | Could be parallelized to cut energy 50-60% |
| Zero visibility | No tools exist to even measure this today |

The software industry contributes **2-3% of global carbon emissions**. CI/CD pipelines are a measurable, fixable part of that — but only if developers can see the data.

---

## ⚙️ How It Works

Carbon Tracker is implemented as a **3-step GitLab Duo Flow** — a multi-agent orchestration where each step is handled by a specialized AI agent powered by Claude.

```
Developer mentions @ai-carbon-tracker-flow in an Issue or MR
                          ↓
             ┌────────────────────────┐
             │   Step 1: Fetcher      │
             │  Retrieves pipeline    │
             │  job data via tools    │
             └────────────┬───────────┘
                          ↓
             ┌────────────────────────┐
             │  Step 2: Calculator    │
             │  Calculates CO2 per    │
             │  job + waste patterns  │
             └────────────┬───────────┘
                          ↓
             ┌────────────────────────┐
             │  Step 3: Publisher     │
             │  Posts markdown report │
             │  to MR/Issue comment   │
             └────────────────────────┘
```

Each step is a separate **AgentComponent** in the flow, passing its output to the next step as context. This is a real multi-agent orchestration — not a single prompt chatbot.

---

## 🏗️ Flow Architecture

### `flow.yml` — 3-Agent Orchestration

```
pipeline_fetcher  →  carbon_calculator  →  report_publisher  →  end
```

**Agent 1 — `pipeline_fetcher`**
- Tools: `get_merge_request`, `list_merge_requests`
- Job: Retrieve all pipeline job data (name, duration, status, stage)
- Output: Structured list of jobs passed to next agent

**Agent 2 — `carbon_calculator`**
- No tools needed — pure AI reasoning
- Job: Apply energy model to each job, identify waste patterns, generate full markdown report
- Output: Complete carbon report passed to publisher

**Agent 3 — `report_publisher`**
- Tools: `create_merge_request_note`, `create_issue_note`
- Job: Post the report as a comment on the MR or Issue
- Output: Confirmation of posting

### `agent.yml` — Standalone Agent

A single standalone agent for simpler use cases — can be invoked directly from GitLab Duo Chat to analyze any pipeline on demand.

---

## 🔬 Carbon Model

Emissions are estimated per job using a physics-based energy model:

**Energy consumed per job:**

```
E_kWh = (t_seconds / 3600) × (P_runner / 1000)
```

**CO2 emitted per job:**

```
CO2 (g) = E_kWh × I_carbon
```

**Waste multiplier for retried jobs:**

```
CO2_total = CO2_job × (1 + N_retries)
```

**Constants:**

| Parameter | Value | Basis |
|-----------|-------|-------|
| `P_runner` | 150W | Typical shared GitLab runner power draw |
| `I_carbon` | 475 gCO2/kWh | Global average carbon intensity (IEA 2024) |
| Km equivalent | CO2g / 150 | Average car: 150gCO2/km |

**Regional carbon intensity reference:**

| Region | gCO2/kWh |
|--------|----------|
| Global Average | 475 |
| USA | 386 |
| Europe | 328 |
| India | 708 |
| France | 56 |

---

## 📊 Sample Report

This is what gets automatically posted to your Merge Request or Issue:

```
🌱 Carbon Tracker Report — Pipeline #4821

| ⚡ Energy  | 💨 CO₂ | 🚗 Equivalent   |
|-----------|--------|----------------|
| 0.43 kWh  | 204g   | ~1.36 km driven|

📋 Job Breakdown
| Job           | Duration | CO₂ | Status |
|---------------|----------|-----|--------|
| test:unit     | 45m      | 89g | ✅     |
| build:docker  | 38m      | 75g | ✅     |
| test:e2e      | 22m      | 44g | ❌     |

🔥 Waste Patterns Detected:
  • test:e2e retried 3x → wasted 132g CO₂
  • build:docker ran on a docs-only commit → wasted 75g

💡 Optimization Tips:
  1. Add path rules to skip build:docker on .md changes → saves ~75g/run
  2. Fix flaky e2e tests → eliminates ~132g waste per pipeline
  3. Parallelize test:unit into 3 shards → cuts runtime by ~60%

📈 Project Total This Month: 1.24 kg CO₂

---
🤖 Carbon Tracker · GitLab Duo + Claude (Anthropic)
```

---

## 📁 Project Structure

```
carbon-tracker/
├── agents/
│   └── agent.yml      ← Standalone Carbon Tracker agent definition
├── flows/
│   └── flow.yml       ← 3-step multi-agent flow orchestration
├── .ai-catalog-mapping.json  ← GitLab AI Catalog sync metadata
├── README.md          ← This file
└── LICENSE            ← MIT License
```

### `agents/agent.yml`
Defines the standalone Carbon Tracker agent with:
- System prompt containing the full carbon model and report instructions
- Claude as the underlying AI model (via GitLab Duo default)
- Tools for reading MR data and posting comments

### `flows/flow.yml`
Defines the 3-agent orchestrated flow with:
- 3 specialized `AgentComponent` steps
- `from/as` input passing between steps
- Dedicated prompts per step
- Router configuration: `fetcher → calculator → publisher → end`

---

## 🚀 How to Use

### Option A — Use the Flow (Recommended)

The flow is available in the **GitLab AI public catalog**.

1. Go to your GitLab project
2. Navigate to **Automate → GitLab Duo → Flows**
3. Find **Carbon Tracker Flow** in the catalog
4. Click **Enable** for your project

### Option B — Use the Standalone Agent

1. Go to **Automate → GitLab Duo → Agents**
2. Find **Carbon Tracker Agent** in the catalog
3. Click **Enable** for your project
4. Access it via GitLab Duo Chat sidebar

---

## 💬 How to Trigger

Once enabled, trigger the flow inside any **Issue or Merge Request**:

```
@ai-carbon-tracker-flow-gitlab-ai-hackathon analyze this pipeline's carbon footprint
```

Or with a specific pipeline:

```
@ai-carbon-tracker-flow-gitlab-ai-hackathon calculate CO2 for pipeline #1234
```

The flow will:
1. Fetch the pipeline job data
2. Calculate emissions per job
3. Post the full carbon report as a comment — automatically

---

## 🛠️ Tech Stack

| Technology | Role |
|------------|------|
| **GitLab Duo Agent Platform** | Flow orchestration, agent execution, tool access |
| **Claude (Anthropic)** | Carbon analysis, waste detection, report generation |
| **GitLab Flows** | Multi-agent step orchestration |
| **GitLab REST API** | Pipeline data retrieval, MR comment posting |
| **YAML** | Agent and flow configuration |
| **Markdown** | Structured report formatting |

---

## 🔮 Roadmap

- [ ] Region-aware carbon intensity using runner location metadata
- [ ] Project carbon dashboard — cumulative emissions Wiki page with trend graphs
- [ ] Carbon budget alerts — notify when monthly pipeline emissions exceed threshold
- [ ] MR carbon diff — predict emissions impact of a code change before merging
- [ ] Real runner wattage detection via GitLab runner metadata API
- [ ] Weekly carbon digest via Slack or email

---

## 🏆 Hackathon

Built for the **[GitLab Duo Agent Platform Hackathon 2026](https://gitlab.devpost.com)**

Prize categories targeted:
- 🥇 Grand Prize
- 🤖 Most Impactful on GitLab & Anthropic
- 🌱 Green Agent Prize

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

Original work by **Altamish Mohammad**, submitted under the GitLab Developer Certificate of Origin v1.1.

---

## 🙏 Acknowledgements

- [GitLab Duo Agent Platform](https://docs.gitlab.com/user/duo_agent_platform/) — for making multi-agent automation accessible
- [Anthropic Claude](https://anthropic.com) — powering the AI analysis and optimization tips
- [IEA Global Energy Data](https://iea.org) — carbon intensity reference values

---

<div align="center">

**Built for the [GitLab Duo Agent Platform Hackathon 2026](https://gitlab.devpost.com)**

🌱 _Making every pipeline a little greener._

</div>
