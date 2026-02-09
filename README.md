# OpenClaw Server Health Monitoring Skill

[![ClawHub](https://img.shields.io/badge/ClawHub-%40muslimalfatih%2Fserver--health-blue)](https://clawhub.com/@muslimalfatih/server-health)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![OpenClaw](https://img.shields.io/badge/OpenClaw-0.8.0+-green.svg)](https://openclaw.ai)

A production-ready server health monitoring skill for OpenClaw agents. Provides real-time system metrics, process monitoring, and service status checks with clean, mobile-optimized output.

## Overview

This skill enables OpenClaw agents to monitor server health across CPU, memory, disk usage, and running services. Designed for reliability and minimal overhead, it integrates seamlessly with OpenClaw's agent framework and delivers actionable insights through Telegram, CLI, or API.

**Key capabilities:**
- System resource monitoring (CPU, RAM, Disk) with visual progress indicators
- Top process identification by CPU and memory consumption
- OpenClaw Gateway status and configuration reporting
- Docker and PostgreSQL service detection
- Multiple output formats (human-readable, JSON, alerts-only)

## Installation

### Via ClawHub (Recommended)

```bash
clawhub install server-health
```

### Manual Installation

```bash
# Clone the repository
git clone https://github.com/muslimalfatih/openclaw-server-health-skill.git

# Install to OpenClaw skills directory
cp -r openclaw-server-health-skill ~/.openclaw/skills/server-health

# Verify installation
chmod +x ~/.openclaw/skills/server-health/server-health.sh
```

## Usage

### Command Line

```bash
# Standard health check
server-health

# JSON output for programmatic access
server-health --json

# Alert-only mode (shows only critical issues)
server-health --alerts-only

# Verbose output (includes temperature, network stats, disk I/O)
server-health --verbose
```

### OpenClaw Integration

From Telegram or any OpenClaw interface:

```
/server-health
```

The agent will execute the health check and return formatted results.

## Output Example

```
=== Server Health Check ===
Timestamp: 2026-02-09 14:35:42 UTC

--- System Stats ---
CPU:  [====------] 33% (4 cores)
RAM:  [==============------] 66% (2.0GB / 3.0GB)
Disk: [=======-------------] 33% (26GB / 77GB)
Uptime: 16 weeks 4 days

--- Top Processes (CPU) ---
1. postgres      12.5%  256MB
2. node          8.3%   180MB
3. dockerd       5.1%   95MB

--- Top Processes (RAM) ---
1. openclaw-gateway  382MB  0.6%
2. postgres          256MB  12.5%
3. node              180MB  8.3%

--- OpenClaw Gateway ---
Status: Running (PID: 1639125)
Version: 0.8.0
Model: anthropic/claude-sonnet-4-5
Fallbacks: zai/glm-4.7, github-copilot/claude-sonnet-4.5
Active Sessions: 3

--- Services ---
✓ Docker: Running (8 containers)
✗ PostgreSQL: Not running
```

## Technical Details

### Architecture

- **Language:** Bash 4.0+
- **Dependencies:** Standard Unix utilities (`ps`, `df`, `free`, `uptime`)
- **Execution Time:** <500ms average
- **Memory Footprint:** <5MB
- **Platform:** Linux (Ubuntu 20.04+, Debian 10+)

### Design Principles

1. **Zero External Dependencies:** Uses only standard Unix tools available on all Linux distributions
2. **Performance First:** Optimized for sub-second execution with minimal system impact
3. **Mobile-Friendly:** Clean emoji-based formatting optimized for Telegram and mobile interfaces
4. **Fail-Safe:** Graceful degradation when optional tools (Docker, systemctl) are unavailable
5. **Extensible:** Modular design allows easy addition of new metrics

### Project Structure

```
server-health/
├── SKILL.md           # OpenClaw skill manifest and documentation
├── README.md          # This file
├── server-health.sh   # Main monitoring script (290 lines)
├── LICENSE            # MIT License
└── .gitignore         # Git ignore rules
```

## Configuration

No configuration required. The skill auto-detects available services and adapts output accordingly.

For custom alert thresholds, edit `server-health.sh`:

```bash
# Alert thresholds (default values)
CPU_THRESHOLD=80
RAM_THRESHOLD=85
DISK_THRESHOLD=90
```

## Requirements

**Minimum:**
- Bash 4.0 or higher
- OpenClaw 0.8.0+
- Linux kernel 3.10+

**Optional (for enhanced features):**
- Docker (for container monitoring)
- systemctl (for service status)
- lm-sensors (for temperature monitoring in verbose mode)

## Published on ClawHub

This skill is available on [ClawHub](https://clawhub.com/@muslimalfatih/server-health) for one-command installation.

- **Package:** `@muslimalfatih/server-health`
- **Package ID:** `k978x8cex7apnry3nj974m69n180tgcg`
- **Version:** 1.0.0
- **Published:** February 9, 2026
- **ClawHub URL:** https://clawhub.com/@muslimalfatih/server-health

## Development

### Build Statistics

- **Lines of Code:** 290 (Bash)
- **Development Time:** 54 minutes
- **Design Iterations:** 5
- **Test Coverage:** Manual testing on Ubuntu 22.04 LTS
- **Dependencies:** 0 external packages

### Design Evolution

1. **v0.1:** Basic CPU/RAM monitoring
2. **v0.2:** Added disk usage and uptime
3. **v0.3:** Integrated OpenClaw Gateway status
4. **v0.4:** Added progress bars and emoji formatting
5. **v1.0:** Production release with JSON output and service detection

### Contributing

Contributions welcome! Areas for enhancement:

- Network bandwidth monitoring
- Historical trend tracking
- Custom alert webhook integration
- Windows/macOS support via WSL/Homebrew
- Prometheus metrics export

## Use Cases

- **DevOps Monitoring:** Quick health checks for remote servers via Telegram
- **Automated Alerts:** Schedule periodic checks via OpenClaw cron jobs
- **Troubleshooting:** Rapid diagnosis during incident response
- **Capacity Planning:** Regular snapshots of resource utilization
- **Multi-Server Management:** Deploy across fleets for centralized monitoring

## Portfolio Context

This skill represents a practical solution to a common problem: lightweight server monitoring without enterprise tooling overhead. Built as the first published contribution to the OpenClaw ecosystem.

**Problem Statement:** Traditional monitoring solutions (Nagios, Prometheus, Grafana) require complex setup and resource overhead. For small-scale deployments or rapid diagnostics, a lightweight, agent-integrated solution is more practical.

**Solution Approach:** Leverage OpenClaw's agent framework to deliver monitoring capabilities through conversational interfaces (Telegram, CLI) with zero additional infrastructure.

**Impact:** Enables OpenClaw users to perform server health checks without leaving their chat interface, reducing context switching and accelerating incident response.

## License

MIT License - see [LICENSE](LICENSE) for full terms.

Copyright (c) 2026 Dominic (@muslimalfatih)

## Author

**Dominic** ([@muslimalfatih](https://github.com/muslimalfatih))

Senior Software Engineer with 10+ years experience building production systems.

**Technical Profile:**
- **Frontend:** React, Next.js, TypeScript, TailwindCSS
- **Backend:** Node.js, Python, PHP (Laravel), Go
- **Databases:** PostgreSQL, MongoDB, Redis
- **DevOps:** Docker, AWS, GCP, Terraform
- **AI/ML:** OpenAI API, LangChain, Agent frameworks

**Current Status:** Seeking remote opportunities (Freelance, Contract, Part-time) in APAC region

**Location:** Bali, Indonesia (UTC+8)

## Links

- **ClawHub Package:** https://clawhub.com/@muslimalfatih/server-health
- **OpenClaw Documentation:** https://docs.openclaw.ai
- **Author's GitHub:** https://github.com/muslimalfatih
- **OpenClaw Community:** https://discord.com/invite/clawd

---

**Built with OpenClaw** • *Empowering AI agents with practical skills*
