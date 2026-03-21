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
- [Standalone Agent](#-standalone-agent)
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

### `flows/flow.yml` — 3-Agent Orchestration

```
pipeline_fetcher  →  carbon_calculator  →  report_publisher  →  end
```

The flow uses `v1` definition format with `ambient` environment and three `AgentComponent` steps connected via routers.

**Agent 1 — `pipeline_fetcher`**
- Unit Primitives: `duo_chat`
- Inputs: `context:goal` (the user's original request)
- Job: Retrieve all pipeline job data (name, stage, duration, status, retries, manual flag) and detect docs-only commits by inspecting changed files
- Output: Structured list of jobs passed to `carbon_calculator` via `from/as` binding
- Timeout: 120s

**Agent 2 — `carbon_calculator`**
- Unit Primitives: None (pure AI reasoning)
- Inputs: `pipeline_data` from `pipeline_fetcher`
- Job: Apply the energy model to each job, detect waste patterns (retries, unnecessary builds, parallelization opportunities), and generate the complete markdown report
- Output: Full carbon report passed to `report_publisher` via `from/as` binding
- Timeout: 120s

**Agent 3 — `report_publisher`**
- Unit Primitives: `duo_chat`
- Inputs: `carbon_report` from `carbon_calculator` + `context:goal`
- Job: Post the report as a comment on the MR or Issue using `create_merge_request_note` or `create_issue_note`
- Output: Confirmation of posting
- Timeout: 60s

---

## 🤖 Standalone Agent

### `agents/agent.yml`

A standalone agent for simpler use cases — can be invoked directly from GitLab Duo Chat to analyze any pipeline on demand. It combines all three flow steps into a single agent with the full carbon model embedded in its system prompt.

**Available Tools:**

| Tool | Purpose |
|------|---------|
| `create_merge_request_note` | Post carbon reports as MR comments |
| `create_issue_note` | Post carbon reports as Issue comments |
| `list_merge_request_diffs` | Detect docs-only commits by inspecting changed files |
| `read_file` / `read_files` | Read repository files for context |
| `list_issues` | Browse project issues |
| `list_repository_tree` | Explore project file structure |
| `list_work_items` | Access work items for context |
| `create_issue` | Create follow-up issues for optimization recommendations |

The standalone agent follows a 7-step workflow:
1. Fetch MR and pipeline data using tools
2. Extract job names, durations, statuses, and retry counts
3. Apply the carbon model to each job
4. Detect waste patterns
5. Generate the full markdown report
6. Post the report as a comment on the MR or Issue
7. If no specific pipeline is mentioned, analyze the most recent pipeline on the current MR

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
│   └── agent.yml              ← Standalone Carbon Tracker agent (9 tools, full carbon model)
├── flows/
│   └── flow.yml               ← 3-step multi-agent flow (fetcher → calculator → publisher)
├── .ai-catalog-mapping.json   ← GitLab AI Catalog sync metadata (v1.0.0)
├── README.md                  ← This file
└── LICENSE                    ← MIT License
```

### `agents/agent.yml`
Defines the standalone Carbon Tracker agent with:
- System prompt containing the full carbon model (150W runner, 475 gCO2/kWh), waste detection rules, and report template
- 9 tools: `create_merge_request_note`, `create_issue_note`, `list_merge_request_diffs`, `read_file`, `read_files`, `list_issues`, `list_repository_tree`, `list_work_items`, `create_issue`
- Public visibility for catalog listing

### `flows/flow.yml`
Defines the 3-agent orchestrated flow with:
- `v1` definition format with `ambient` environment
- 3 specialized `AgentComponent` steps with dedicated prompt templates
- `from/as` input passing between steps (`pipeline_data`, `carbon_report`)
- `context:goal` injection for fetcher and publisher steps
- Router configuration: `pipeline_fetcher → carbon_calculator → report_publisher → end`
- Entry point: `pipeline_fetcher`
- `ui_log_events: on_agent_final_answer` on all components for visibility

### `.ai-catalog-mapping.json`
Tracks catalog sync state for both the agent and flow:
- Agent catalog ID: `gid://gitlab/Ai::Catalog::Item/1006016`
- Flow catalog ID: `gid://gitlab/Ai::Catalog::Item/1006017`
- Both synced at version `1.0.0` via git tag `v1.0.0`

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
1. **Fetcher** retrieves pipeline job data (names, durations, statuses, retries, changed files)
2. **Calculator** applies the carbon model and detects waste patterns
3. **Publisher** posts the full carbon report as a comment — automatically

---

## 🛠️ Tech Stack

| Technology | Role |
|------------|------|
| **GitLab Duo Agent Platform** | Flow orchestration, agent execution, tool access |
| **Claude (Anthropic)** | Carbon analysis, waste detection, report generation |
| **GitLab Duo Flows (v1)** | Multi-agent step orchestration with `AgentComponent` |
| **GitLab REST API** | Pipeline data retrieval, MR/Issue comment posting |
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
