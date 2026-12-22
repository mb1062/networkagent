---
name: device-health
description: Complete read-only health check for one network device
argument-hint: "<management-ip> [username] [platform]"
agent: Network Read-Only
---

Run a complete read-only health check on the device named in this request.

Follow `device-health-check.md` and `.github/agents/network-readonly.agent.md`.

The management IP is required. Ask for it if it is missing. Ask for a fresh username if it was not provided. Ask the engineer to type the password at the SSH prompt in the terminal. Do not save credentials. Do not change the device.

Report uptime, software version, upgrades required, vulnerabilities to be patched, and critical logs from the last 6 hours.

If login and every check succeeded, and there is no required upgrade, no patch, and no critical log in the last 6 hours, say exactly:

There are no upgrades, updates, or patches required. The device is healthy.

If a check could not be completed, say the health verdict is incomplete. Do not call the device healthy.
