# n8n Workflow Builder Agent

An AI agent specialized in **architecting and building n8n automation workflows** through MCP (Model Context Protocol) integration. This agent can directly connect to your n8n instance to discover, create, modify, and validate workflows autonomously.

## What It Does

Instead of manually dragging nodes in the n8n UI, this agent lets you describe your automation goals in natural language. It connects to your n8n instance via MCP and builds production-ready workflows through a structured 4-phase process.

## The 4-Phase Workflow

| Phase | Purpose | MCP Config |
|:------|:--------|:-----------|
| **1. Discovery** | Audit existing workflows, understand current state | `phase1_discovery.json` |
| **2. Building** | Create/modify workflows, connect nodes, configure logic | `phase2_building.json` |
| **3. Validation** | Test workflows, verify connections, check edge cases | `phase3_validation.json` |
| **4. Deployment** | Activate workflows, set up monitoring, document | `phase4_deployment.json` |

Each phase loads a tailored MCP configuration that gives the agent precisely the right set of tools for that stage.

## Project Structure

```
├── .agent/
│   ├── agents/
│   │   └── n8n-workflow-builder.md   # Core agent definition
│   ├── mcp_configs/                   # Phase-specific MCP configurations
│   │   ├── phase1_discovery.json
│   │   ├── phase2_building.json
│   │   ├── phase3_validation.json
│   │   └── phase4_deployment.json
│   └── workflows/                     # Phase transition instructions
│       ├── n8n-phase-1.md
│       ├── n8n-phase-2.md
│       ├── n8n-phase-3.md
│       └── n8n-phase-4.md
└── AGENTS.md                          # Top-level agent configuration
```

## Setup

1. Install the n8n MCP server: `npm install n8n-mcp`
2. Configure your n8n API key in the phase config files (`mcp_configs/*.json`)
3. Load `AGENTS.md` as context in your AI IDE (Antigravity, Claude Code, Cursor, etc.)
4. Start with Phase 1 — the agent will guide you through the rest

## Origin

Built to rapidly architect the backend engine for a multi-agent rental decision assistant during the Product Compass Buildathon. The agent successfully created 3 interconnected n8n workflows (Main Orchestrator, Search Feed, Tradeoff Analysis) in a fraction of the time traditional manual building would require.

## License

MIT
