# Ruckus and Brocade read-only checks

Use this file with `.github/agents/network-readonly.agent.md`. Every command here is display-only. Confirm syntax on the live device and in the vendor's public command reference before you rely on a command.

## Platform names for devices.txt

- `ruckus-icx` — Ruckus ICX switches running FastIron, including former Brocade ICX
- `ruckus-smartzone` — Ruckus SmartZone controllers
- `ruckus-zonedirector` — Ruckus ZoneDirector controllers
- `ruckus-unleashed` — Ruckus Unleashed
- `brocade-fos` — Brocade Fibre Channel switches running Fabric OS
- `brocade-nos` — Brocade VDX or other Network OS switches

## Ruckus ICX FastIron

Session paging: `skip`

First-look commands:

- `show version`
- `show clock`
- `show chassis`
- `show stack`
- `show cpu-utilization`
- `show memory`
- `show logging`
- `show lldp`
- `show lldp neighbors`
- `show fdp neighbors`
- `show interfaces brief`
- `show interfaces ethernet`
- `show interfaces lag`
- `show interfaces management`
- `show interfaces stack-ports`
- `show lag`
- `show mac-address`
- `show vlan`
- `show span`
- `show errdisable`
- `show inline power`
- `show media`
- `show optic`
- `show ip route` when the switch routes

`show version` includes software version and system uptime.

Use `show lldp neighbors detail` when the image supports it. Use FDP when the neighbor is another Ruckus or Brocade device and LLDP is empty.

Do not run `show configuration` or `show running-config` unless a safer `show` command cannot answer the question. Those outputs can contain secrets.

Public references:

- https://docs.ruckusnetworks.com/prod/ruckus-docs/fastiron-10020-commandref?toc=true
- https://support.ruckuswireless.com/documents/4694-fastiron-10-0-20-ga-command-reference-guide
- https://support.ruckuswireless.com/documents/4460

## Ruckus SmartZone

First-look commands:

- `show version`
- `show clock`
- `show cluster`
- `show cluster-node`
- `show cluster-state`
- `show controller`
- `show control-plane`
- `show control-plane-stats`
- `show interface`
- `show cpuinfo`
- `show meminfo`
- `show diskinfo`
- `show alarm`
- `show event`
- `show ap`
- `show ap-stats`
- `show client`
- `show license`
- `show zone`

Use `show version` for software version. Use `show cluster-state` and `show alarm` when the complaint is that wireless is down. Use `show ap-stats`, `show client`, `show cpuinfo`, and `show interface` when the complaint is that wireless is slow.

Public reference:

- https://docs.ruckusnetworks.com/prod/ruckus-docs/sz-710-cliguide-sz300sz100vsz

## Ruckus ZoneDirector and Unleashed

First-look commands:

- `show sysinfo`
- `show ethinfo`
- `show performance`
- `show ap all`
- `show wlan`
- `show current-active-clients all`
- `show alarm`
- `show events-activities`
- `show license`
- `show mesh info`

`show sysinfo` is the version and system-state check. `show ethinfo` is the interface check.

Do not run `show config`, `show user all`, `show dynamic-psks`, or `show guest-passes`. Those outputs can contain secrets.

Public references:

- https://docs.ruckusnetworks.com/prod/ruckus-docs/zd-10.5.1-commandref?toc=true
- https://support.ruckuswireless.com/documents/4926-ruckus-unleashed-200-17-cli-reference-guide

## Brocade Fabric OS

Fabric OS display commands usually do not start with `show`. Use the Fabric OS names.

First-look commands:

- `version`
- `uptime`
- `switchshow`
- `chassisshow`
- `slotshow`
- `fabricshow`
- `fabricshow -version`
- `nsshow`
- `islshow`
- `trunkshow`
- `porterrshow`
- `portstatsshow`
- `sfpshow`
- `fanshow`
- `psshow`
- `tempshow`
- `sensorshow`
- `errshow`
- `ipaddrshow`
- `licenseshow`

`version` is the software check. `uptime` is the uptime check. `switchshow` is the port-state check. `fabricshow` and `nsshow` are the neighbor and logged-in device checks. `porterrshow`, `portstatsshow`, and `sfpshow` are the error, utilization, and optics checks.

Do not run `switchdisable`, `portdisable`, `portcfg`, `cfgclear`, `firmwaredownload`, `statsclear`, or `errclear`.

Public references:

- https://techdocs.broadcom.com/us/en/fibre-channel-networking/fabric-os/fabric-os-commands/10-0-x.html
- https://techdocs.broadcom.com/us/en/fibre-channel-networking/fabric-os/fabric-os-commands/9-2-x.html

## Brocade Network OS

First-look commands:

- `show version`
- `show chassis`
- `show clock`
- `show system`
- `show process cpu`
- `show process memory`
- `show logging raslog`
- `show interface`
- `show interface status`
- `show interface stats`
- `show lldp neighbors`
- `show lldp neighbors detail`
- `show media`
- `show vlan brief`
- `show mac-address-table`
- `show port-channel`
- `show fabric all`
- `show fabric isl`
- `show vcs`
- `show environment`

Public reference:

- https://documentation.extremenetworks.com/networkos/SW/60x/53-1003776-05_CmdRefNetworkOS_6.0.1a_CRG_Jan2016.pdf

## Advisories

- Ruckus: https://support.ruckuswireless.com/security_bulletins
- Brocade Fabric OS: https://support.broadcom.com/web/ecx/support-content-notification/-/external/content/SecurityAdvisories/0/25000
