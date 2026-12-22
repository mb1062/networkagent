---
name: device-health
description: Run a complete read-only health check on one network device from its management IP. Use when the engineer asks for /device-health, a full device check, uptime, version, required upgrades, patches, or critical logs from the last 6 hours.
argument-hint: "<management-ip> [username] [platform]"
---

# Device health check

Follow [device-health-check.md](../../../device-health-check.md) and the read-only rules in `.github/agents/network-readonly.agent.md`.

Ask for a fresh username if it was not provided. Ask the engineer to type the password at the SSH prompt. Do not save credentials. Change nothing on the device.

Report uptime, version, upgrades, vulnerabilities to patch, and critical logs from the last 6 hours. If every check completed and none of those items need action, reply: There are no upgrades, updates, or patches required. The device is healthy.
