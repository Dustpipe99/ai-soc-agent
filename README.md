# AI SOC Agent

> Autonomous SOC triage agent built with LangGraph, MCP, and 
> pywinrm for automated alert investigation across Windows 
> environments. Mirrors the architecture used in production 
> enterprise AI SOC platforms.

## Overview

After identifying LangGraph as the core orchestration framework 
used in production AI SOC systems, I built my own implementation 
from scratch to understand every layer — not just consume vendor 
tooling. This agent performs

Alert Input

↓

LangGraph Agent (orchestration layer)

↓              ↓              ↓

MCP Tools      pywinrm        ELK Stack

(threat intel) (Windows       (log query)

  remote exec)

↓

Structured Triage Report

## Tech Stack

| Component | Purpose |
|---|---|
| LangGraph | Agent workflow orchestration |
| MCP (Model Context Protocol) | Tool integration layer |
| pywinrm | Remote Windows host investigation |
| ELK Stack | Log source and query target |
| Python 3.12 | Core language |
| Ollama | Local LLM (cost-free alternative to paid APIs) |

## How It Works

1. **Alert ingestion** — agent receives an alert with context
2. **Tool selection** — LangGraph decides which tools to invoke
3. **Windows investigation** — pywinrm queries the remote host
4. **Log correlation** — ELK stack queried for related events
5. **Threat intel enrichment** — MCP tools pull external context
6. **Report generation** — structured triage output produced

## Lab Environment

Built and tested against the home SOC lab:
- Ubuntu jump box (agent host)
- Windows Server DC (Active Directory)
- Windows 10 endpoint (investigation target)
- ELK Stack (log source)

See: [home-soc-lab](https://github.com/Dustpipe99/home-soc-lab)

## Project Phases

- [x] Phase 1 — Agent scaffolding + basic tool integration
- [x] Phase 2 — pywinrm Windows remote investigation
- [ ] Phase 3 — Red team/blue team attack scenario validation
- [ ] Phase 4 — Full alert-to-report automation
- [ ] Phase 5 — Ollama integration (local LLM)

## Setup

### Prerequisites
- Python 3.12
- Ubuntu jump box or Linux environment
- Access to Windows host with WinRM enabled
- ELK stack running and accessible

### Installation
```bash
# Clone the repo
git clone https://github.com/Dustpipe99/ai-soc-agent
cd ai-soc-agent

# Create virtual environment
python -m venv venv
source venv/bin/activate  # Linux/Mac
venv\Scripts\activate     # Windows

# Install dependencies
pip install -r requirements.txt
```

### Enable WinRM on Windows target
```powershell
# Run on the Windows host you want to investigate
Enable-PSRemoting -Force
winrm quickconfig
```

## Why This Matters

This is the architecture powering real AI-assisted SOC platforms 
at enterprise scale. Building it from scratch means understanding:
- How agents make tool-use decisions
- How to safely execute remote investigations
- How to structure multi-step triage workflows
- The limitations and failure modes of AI-assisted triage

## Roadmap

- [ ] Add MITRE ATT&CK technique classification per alert
- [ ] Integrate with n8n threat intel agent as enrichment source
- [ ] Add Slack/Teams notification on triage completion
- [ ] Build evaluation framework for triage accuracy
- [ ] Document red team attack scenarios and agent responses

## Related Projects

- [Home SOC Lab](https://github.com/Dustpipe99/home-soc-lab) — 
  lab environment this agent runs against
- [n8n Threat Intel Agent](https://github.com/Dustpipe99/n8n-threat-intel-agent) — 
  threat intel enrichment source

## License

MIT
