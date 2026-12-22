# Network Read-Only Agent

VS Code custom agent for first-level and second-level checks on Cisco, Ruckus, Brocade, and Versa SD-WAN devices. It asks for a username and password on every device query, looks up the matching public command reference, and runs display-only checks.

Supported platforms:

- Cisco IOS, IOS XE, NX-OS, and IOS XR, including Catalyst and Nexus
- Ruckus ICX FastIron switches, including former Brocade ICX
- Ruckus access points
- Ruckus SmartZone, ZoneDirector, and Unleashed
- Brocade Fabric OS and Network OS
- Versa SD-WAN VOS branch, hub, and controller devices

The agent file is [`.github/agents/network-readonly.agent.md`](.github/agents/network-readonly.agent.md). Ruckus, Brocade, and Versa command sets are in [`vendor-readonly-checks.md`](vendor-readonly-checks.md).

## What it answers

- Software version and uptime
- CDP, LLDP, and FDP neighbors on Ethernet devices
- Ruckus AP firmware, uptime, Ethernet ports, radios, clients, and controller connection
- Versa interface, tunnel, SLA, and SD-WAN site state
- Fabric OS port, fabric, and name-server state on Brocade SAN switches
- Interface or FC port state, errors, and utilization
- "Network is down" checks: reachability, reload, down ports, missing neighbors, port-channel, vPC, spanning tree, AP state, SD-WAN path state, and fabric membership
- "Network is slow" checks: rates, load, errors, duplex, CPU, memory, optics, radio stats, SLA metrics, and QoS drops
- A full read-only snapshot across every device in `devices.txt`
- Any additional display-only command documented for that platform on the vendor's public command-reference pages
- A complete device health check from a management IP: uptime, version, upgrades, patches, and critical logs from the last 6 hours
- Public Cisco, Ruckus, Broadcom, Versa, and other vendor advisory pages for the versions it observed

It does not change configuration, clear counters, start tests, reload devices, or store credentials. It also skips displays that print passwords, keys, communities, or wireless PSKs.

## Use it in VS Code

1. Open this folder in VS Code with GitHub Copilot Chat, or copy the agent file to a user folder if you want it in every workspace:
   - Workspace: `.github/agents/network-readonly.agent.md`
   - User: `~/.copilot/agents/network-readonly.agent.md`
2. Open Chat and select **Network Read-Only** from the agents dropdown.
3. Add your devices to `devices.txt`. Keep usernames and passwords out of that file. Use the platform names in that file, such as `nx-os`, `ios-xe`, `ruckus-icx`, `ruckus-ap`, `ruckus-smartzone`, `brocade-fos`, and `versa-vos`.
4. Ask a question, or run the health-check command, for example:
   - `/device-health 10.0.0.12`
   - `/device-health 10.0.0.12 username admin platform ios-xe`
   - `Run all read-only checks on all devices`
   - `Show version and uptime on core-sw1`
   - `Show CDP, LLDP, and FDP neighbors on all Ruckus ICX switches`
   - `Check firmware, uptime, and controller state on all Ruckus access points`
   - `Check Versa WAN interfaces and SLA state on versa-br1`
   - `Check Brocade SAN ports and fabric membership on brocade-1`
   - `The network is down for VLAN 20. Check the access and core path`
   - `The network is slow on access-sw1. Check utilization and errors`
   - `Check software versions and public CVEs for all devices`
5. When the agent asks, enter the username, then type the password at the SSH prompt in the terminal. Do not put the password in the `/device-health` command. The agent is instructed to request a new login on the next query.

`/device-health` checks one management IP. It reports uptime, version, whether a public page says an upgrade or patch is required, and critical logs from the last 6 hours. If every check completes and none of those items need action, it says: There are no upgrades, updates, or patches required. The device is healthy.

Run the check from a machine that can SSH to the device management addresses and open the vendor documentation pages.

## Credential handling

The agent holds no saved device login. It must prompt on every query and must not write credentials to files, git, or its replies.

Typing a password into chat can leave it in chat history. Prefer the terminal password prompt. Use a read-only device account that can run display commands.

## Files

| File | Purpose |
| --- | --- |
| `.github/agents/network-readonly.agent.md` | Custom agent prompt for VS Code |
| `vendor-readonly-checks.md` | Ruckus, Brocade, and Versa display-only command sets |
| `device-health-check.md` | Complete health-check procedure for `/device-health` |
| `.github/skills/device-health/SKILL.md` | `/device-health` slash command |
| `.github/prompts/device-health.prompt.md` | `/device-health` prompt for VS Code Local chat |
| `devices.txt` | Hostname inventory with no secrets |
| `README.md` | How to use the agent |
