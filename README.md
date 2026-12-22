# Network Read-Only Agent

VS Code custom agent for first-level and second-level checks on Cisco IOS, IOS XE, NX-OS, and IOS XR devices, including Catalyst and Nexus switches. It asks for a username and password on every device query, looks up the matching public Cisco show-command reference, and runs display-only checks.

The agent file is [`.github/agents/network-readonly.agent.md`](.github/agents/network-readonly.agent.md).

## What it answers

- `show version`, software version, and uptime
- CDP and LLDP neighbors
- Interface state, errors, and utilization
- "Network is down" checks: reachability, reload, down ports, missing neighbors, port-channel, vPC, and spanning tree
- "Network is slow" checks: rates, load, errors, duplex, CPU, memory, optics, and QoS drops
- A full read-only snapshot across every device in `devices.txt`
- Any additional display-only `show` command documented for that platform on Cisco's public command-reference pages
- Public Cisco and other vendor advisory pages for the versions it observed

It does not change configuration, clear counters, start tests, reload devices, or store credentials. It also skips `show` commands that print passwords, keys, or communities.

## Use it in VS Code

1. Open this folder in VS Code with GitHub Copilot Chat, or copy the agent file to a user folder if you want it in every workspace:
   - Workspace: `.github/agents/network-readonly.agent.md`
   - User: `~/.copilot/agents/network-readonly.agent.md`
2. Open Chat and select **Network Read-Only** from the agents dropdown.
3. Add your switches and routers to `devices.txt`. Keep usernames and passwords out of that file. Use `nx-os` for Nexus and `ios-xe` for Catalyst or IOS XE routers.
4. Ask a question, for example:
   - `Run all read-only show checks on all devices`
   - `Show version and uptime on core-sw1`
   - `Show CDP and LLDP neighbors on all Nexus switches`
   - `The network is down for VLAN 20. Check the access and core path`
   - `The network is slow on access-sw1. Check utilization and errors`
   - `Check software versions and public CVEs for all devices`
5. When the agent asks, enter the username, then type the password at the SSH prompt in the terminal. The agent is instructed to request a new login on the next query.

Run the check from a machine that can SSH to the device management addresses and open Cisco's public documentation pages.

## Credential handling

The agent holds no saved device login. It must prompt on every query and must not write credentials to files, git, or its replies.

Typing a password into chat can leave it in chat history. Prefer the terminal password prompt. Use a read-only device account that can run `show` commands.

## Files

| File | Purpose |
| --- | --- |
| `.github/agents/network-readonly.agent.md` | Custom agent prompt for VS Code |
| `devices.txt` | Hostname inventory with no secrets |
| `README.md` | How to use the agent |
