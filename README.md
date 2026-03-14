<div align="center">

<img src="./static/image/MiroFish_logo_compressed.jpeg" alt="MiroFish Logo" width="75%"/>

<a href="https://trendshift.io/repositories/16144" target="_blank"><img src="https://trendshift.io/api/badge/repositories/16144" alt="666ghj%2FMiroFish | Trendshift" style="width: 250px; height: 55px;" width="250" height="55"/></a>

A Simple and Universal Swarm Intelligence Engine, Predicting Anything

[![GitHub Stars](https://img.shields.io/github/stars/666ghj/MiroFish?style=flat-square&color=DAA520)](https://github.com/666ghj/MiroFish/stargazers)
[![GitHub Watchers](https://img.shields.io/github/watchers/666ghj/MiroFish?style=flat-square)](https://github.com/666ghj/MiroFish/watchers)
[![GitHub Forks](https://img.shields.io/github/forks/666ghj/MiroFish?style=flat-square)](https://github.com/666ghj/MiroFish/network)
[![Docker](https://img.shields.io/badge/Docker-Build-2496ED?style=flat-square&logo=docker&logoColor=white)](https://hub.docker.com/)

[English](./README.md) | [中文文档](https://github.com/666ghj/MiroFish/blob/main/README.md)

</div>

## ⚡ Overview

MiroFish is a new-generation AI prediction engine based on multi-agent technology. By extracting real-world data (such as breaking news, policy drafts, financial signals), it automatically creates a detailed parallel digital world. In this space, thousands of agents with independent personalities, long-term memory, and behavior logic freely interact and evolve. Through a "god's perspective", variables can be dynamically injected to precisely anticipate future developments — Let the future play out in the digital sandbox, let decisions triumph after hundreds of simulations.

You only need to:
- Upload source material (data analysis reports or interesting stories)
- Describe simulation or prediction needs in natural language

MiroFish delivers:
- A detailed prediction report
- An interactive, reality-grounded digital world

## 🌟 Our Vision

> **Let the future rehearse in Agents, let decisions triumph after a hundred battles.**

We believe the real value of AI agents lies not only in task execution, but in **collective intelligence simulation**. By allowing thousands of independent agents to freely interact, compete, and evolve in a structured world, we can observe how complex phenomena emerge from simple rules — and use that to predict the future.

## 🔄 Workflow

```
Upload Documents → Generate Ontology → Build Knowledge Graph (GraphRAG)
       ↓
Create Agent Profiles → Configure Dual-Platform Simulation
       ↓
Run Parallel Simulation (Info Plaza + Topic Community)
       ↓
Analyze Results → Generate Prediction Report → Interactive Deep Dive
```

## 🚀 Quick Start

### Option 1: Source Code Deployment (Recommended)

#### Prerequisites

| Tool | Version | Description | Check Installation |
|------|---------|-------------|-------------------|
| **Node.js** | 18+ | Frontend runtime, includes npm | `node -v` |
| **Python** | ≥3.11, ≤3.12 | Backend runtime | `python --version` |
| **uv** | Latest | Python package manager | `uv --version` |

#### 1. Configure Environment Variables

```bash
# Copy the example configuration file
cp .env.example .env

# Edit the .env file and fill in the required API keys
```

**Required Environment Variables:**

```env
# LLM API Configuration (supports any LLM API with OpenAI SDK format)
# Recommended: Alibaba Qwen-plus model via Bailian Platform: https://bailian.console.aliyun.com/
# High consumption, try simulations with fewer than 40 rounds first
LLM_API_KEY=your_api_key
LLM_BASE_URL=https://dashscope.aliyuncs.com/compatible-mode/v1
LLM_MODEL_NAME=qwen-plus

# Zep Cloud Configuration
# Free monthly quota is sufficient for simple usage: https://app.getzep.com/
ZEP_API_KEY=your_zep_api_key
```

#### 2. Install Dependencies

```bash
# One-click installation of all dependencies (root + frontend + backend)
npm run setup:all
```

Or install step by step:

```bash
# Install Node dependencies (root + frontend)
npm run setup

# Install Python dependencies (backend, auto-creates virtual environment)
npm run setup:backend
```

#### 3. Start Services

```bash
# Start both frontend and backend (run from project root)
npm run dev
```

**Service URLs:**
- Frontend: `http://localhost:3000`
- Backend API: `http://localhost:5001`

**Start Individually:**

```bash
npm run backend   # Start backend only
npm run frontend  # Start frontend only
```

### Option 2: Docker Deployment

```bash
# 1. Configure environment variables (same as source deployment)
cp .env.example .env

# 2. Pull image and start
docker compose up -d
```

Reads `.env` from root directory by default, maps ports `3000 (frontend) / 5001 (backend)`

> Mirror address for faster pulling is provided as comments in `docker-compose.yml`, replace if needed.

## 📄 Acknowledgments

**MiroFish has received strategic support and incubation from Shanda Group!**

MiroFish's simulation engine is powered by **[OASIS (Open Agent Social Interaction Simulations)](https://github.com/camel-ai/oasis)**. We sincerely thank the CAMEL-AI team for their open-source contributions!

## 📝 Note About This Repository

This repository is an **English translation** of the original project [MiroFish by 666ghj](https://github.com/666ghj/MiroFish), aimed at making it accessible to English-speaking users. The original project is licensed under [AGPL-3.0](./LICENSE), which expressly permits modification and redistribution under the same license.

> **Original**: [https://github.com/666ghj/MiroFish](https://github.com/666ghj/MiroFish)
> **License**: AGPL-3.0 (identical to original project)

## 📈 Project Statistics

<a href="https://www.star-history.com/#666ghj/MiroFish&type=date&legend=top-left">
 <picture>
   <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=666ghj/MiroFish&type=date&theme=dark&legend=top-left" />
   <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/svg?repos=666ghj/MiroFish&type=date&legend=top-left" />
   <img alt="Star History Chart" src="https://api.star-history.com/svg?repos=666ghj/MiroFish&type=date&legend=top-left" />
 </picture>
</a>
