# OpenClaw Server Health Monitoring

[![ClawHub](https://img.shields.io/badge/ClawHub-%40muslimalfatih%2Fserver--health-blue)](https://clawhub.com/@muslimalfatih/server-health)

A lightweight server monitoring skill for OpenClaw agents. Displays system metrics, process information, and service status through a clean command-line interface optimized for Telegram and terminal use.

## What It Does

This skill monitors your server's health and reports back through OpenClaw. It checks CPU usage, memory consumption, disk space, and identifies resource-heavy processes. The output is designed to be readable on mobile devices while providing enough detail for quick diagnostics.

The skill integrates with OpenClaw's gateway to show agent status, active sessions, and configured models. It can detect common services like Docker and PostgreSQL without requiring additional dependencies.

## Installation

Install via ClawHub:

```bash
clawhub install server-health
```

Or clone and install manually:

```bash
git clone https://github.com/muslimalfatih/openclaw-server-health.git
cp -r openclaw-server-health ~/.openclaw/skills/server-health
chmod +x ~/.openclaw/skills/server-health/server-health.sh
```

## Usage

Run from the command line:

```bash
server-health              # Standard output
server-health --json       # JSON format
server-health --alerts-only # Only show warnings
```

Or through OpenClaw (e.g., in Telegram):

```
/server-health
```

## Example Output

```
=== Server Health Check ===
Timestamp: 2026-02-09 14:46:00 UTC

--- System Stats ---
CPU:  [====------] 33% (4 cores)
RAM:  [==============------] 66% (2.0GB / 3.0GB)
Disk: [=======-------------] 33% (26GB / 77GB)
Uptime: 16 weeks 4 days

--- Top Processes (CPU) ---
1. postgres      12.5%  256MB
2. node          8.3%   180MB
3. dockerd       5.1%   95MB

--- OpenClaw Gateway ---
Status: Running (PID: 1639125)
Version: 0.8.0
Model: anthropic/claude-sonnet-4-5
Fallbacks: zai/glm-4.7, github-copilot/claude-sonnet-4.5
Active Sessions: 3

--- Services ---
Docker: Running (8 containers)
PostgreSQL: Not running
```

## How It Works

The script uses standard Unix utilities (`ps`, `free`, `df`, `uptime`) to gather system information. It parses OpenClaw's status output to extract gateway details and checks for running services by querying systemd or Docker directly.

Performance impact is minimal—the script typically completes in under 500ms and uses less than 5MB of memory. All processing happens locally with no external API calls.

## Technical Details

The script is structured as a single executable with functions for each monitoring section. It includes basic error handling and will skip sections if required tools are missing (e.g., if Docker isn't installed, it won't show container stats).

## Configuration

No configuration is required by default. The script auto-detects available services and adapts its output.


## Published on ClawHub

This skill is available on ClawHub for easy installation across OpenClaw deployments.

**Package:** @muslimalfatih/server-health  
**Version:** 1.0.0  
**Published:** February 9, 2026  
**URL:** https://clawhub.com/@muslimalfatih/server-health

## Why I Built This

Most server monitoring tools are either too heavy (Prometheus, Grafana) or require significant setup. I wanted something that could run through OpenClaw and report back to Telegram without installing a separate monitoring stack.

The goal was to make server health checks as simple as sending a message. No dashboards, no configuration files, just instant visibility into what's happening on the machine.

## Use Cases

This skill works well for:
- Quick health checks on remote servers
- Automated monitoring via OpenClaw cron jobs
- Incident response and troubleshooting
- Capacity planning snapshots
- Multi-server fleet management through a single OpenClaw instance

## Development Notes

Built in about an hour across five iterations. Early versions just showed CPU and RAM. Later iterations added progress bars, OpenClaw integration, and service detection.

The hardest part was making the output readable on mobile while keeping it information-dense. Progress bars help visualize usage at a glance, which matters when you're checking server status from your phone.

## Contributing

If you want to extend this skill:
- Network bandwidth monitoring would be useful
- Historical trend tracking (requires state management)
- Alert webhook integration
- Support for Windows/macOS via WSL or compatibility layers

Pull requests welcome.

## Project Structure

```
server-health/
├── server-health.sh   # Main script
├── SKILL.md          # OpenClaw skill manifest
├── README.md         # This file
└── LICENSE           # MIT License
```