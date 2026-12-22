# Ruckus, Brocade, and Versa read-only checks

Use this file with `.github/agents/network-readonly.agent.md`. Every command here is display-only. Confirm syntax on the live device and in the vendor's public command reference before you rely on a command.

## Platform names for devices.txt

- `ruckus-icx` — Ruckus ICX switches running FastIron, including former Brocade ICX
- `ruckus-ap` — Ruckus access points using the AP `rkscli`
- `ruckus-smartzone` — Ruckus SmartZone controllers
- `ruckus-zonedirector` — Ruckus ZoneDirector controllers
- `ruckus-unleashed` — Ruckus Unleashed
- `brocade-fos` — Brocade Fibre Channel switches running Fabric OS
- `brocade-nos` — Brocade VDX or other Network OS switches
- `versa-vos` — Versa SD-WAN branch, hub, or controller running VOS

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

## Ruckus access points

Connect with SSH to the AP management address. The prompt is `rkscli`. Use `get` commands only. Do not run `set`, `reboot`, or any command that changes radio, WLAN, or network settings.

First-look commands:

- `get version`
- `get uptime`
- `get boarddata`
- `get scg`
- `get power-mode`
- `get eth`
- `get eth eth0`
- `get eth eth1`
- `get ipaddr wan`
- `get ipmode wan`
- `get dns`
- `get wlanlist`
- `get channel wifi0`
- `get channel wifi1`
- `get cwmode wifi0`
- `get cwmode wifi1`
- `get txpower wifi0`
- `get txpower wifi1`
- `get radiostats wifi0`
- `get radiostats wifi1`
- `get client-info`
- `get mem-info`
- `get syslog status`
- `get syslog log`
- `get mesh list`
- `get scanresults wifi0`

`get version` is the software check. `get uptime` is the uptime check. `get eth` is the wired-port check. `get scg` shows controller connection state. `get radiostats` and `get client-info` are the wireless utilization and client checks. Confirm radio names with `get channel ?` when the AP has a third radio, then use `wifi2` as well.

If `get wlaninfo` or another display prints a PSK or password, redact it and say that you redacted it.

For many APs at once, prefer the controller checks `show ap`, `show ap all`, or `show ap-stats` when a SmartZone, ZoneDirector, or Unleashed controller is in `devices.txt`.

Public references:

- https://docs.ruckusnetworks.com/prod/ruckus-docs/sz-710-troubleshootingguide-sz300vsz/$/EnteringtheAPCLIGUID-685C56A8-D243-43AF-9CBD-7AA90F799F3E1en-US
- https://docs.ruckusnetworks.com/prod/ruckus-docs/sz-720-troubleshootingguide-vszhvsz/$/TroubleshootingOperationsfromtheAPCLIGUID-A095E041-CD3E-40A2-80A8-739DDE3E17291en-US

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

## Versa SD-WAN

SSH to the VOS management address. If the session lands in a Linux shell, enter the operational CLI with `cli`. Stay in operational mode. Do not enter `configure`. Do not run `commit`, `clear`, `request`, `monitor`, `tcpdump`, `shell`, or `vsh` commands, including `request clear statistics` and `vsh connect`.

Ask for the organization name when an SD-WAN command needs it. The provider organization is the usual starting point for branch checks. Do not guess the name.

Allowed display filters on Versa include `| tab`, `| nomore`, and `| match`.

First-look commands:

- `show system package-info`
- `show system uptime`
- `show system detail`
- `show system status`
- `show system storage`
- `show system load-stats`
- `show device cpuload`
- `show device clients`
- `show alarms last-n 20`
- `show coredumps`
- `show interfaces brief`
- `show interfaces detail`
- `show interfaces port statistics brief`
- `show interfaces dynamic-tunnels`
- `show route`
- `show bgp summary`
- `show class-of-services interfaces brief`
- `show orgs org <org> sd-wan wan-interfaces`
- `show orgs org <org> sd-wan statistics vni`
- `show orgs org <org> sd-wan sla-monitor status`
- `show orgs org <org> sd-wan sla-monitor path status`
- `show orgs org <org> sd-wan sla-monitor path metrics`
- `show orgs org <org> sd-wan summary`
- `show orgs org <org> sd-wan brief`

`show system package-info` is the software check. `show system uptime` is the uptime check. `show interfaces brief` and `show interfaces detail` are the interface, error, and utilization checks. SD-WAN WAN, SLA, and site commands answer branch-down and path-slow questions.

Versa documents LLDP monitoring in Director. On the CLI, run an LLDP `show` command only if `?` or the public docs list it for that release. Do not invent the syntax.

Public references:

- https://docs.versa-networks.com/Secure_SD-WAN/01_Configuration_from_Director/Common_Configuration/Access_the_Versa_CLI
- https://docs.versa-networks.com/Secure_SD-WAN/03_Troubleshooting/Handy_CLI_Commands_for_Troubleshooting_SD-WAN_Networks
- https://docs.versa-networks.com/Secure_SD-WAN/03_Troubleshooting/Troubleshoot_SD-WAN_Branches
- https://docs.versa-networks.com/Secure_SD-WAN/03_Troubleshooting/Troubleshoot_Routing_Protocols
- https://docs.versa-networks.com/Secure_SD-WAN/03_Troubleshooting/Troubleshoot_Bandwidth_and_Throughput_Issues
- https://docs.versa-networks.com/Secure_SD-WAN/01_Configuration_from_Director/SD-WAN_Configuration/Advanced_SD-WAN_Configuration/Configure_SLA_Monitoring_for_SD-WAN_Traffic_Steering
- https://docs.versa-networks.com/Secure_SD-WAN/01_Configuration_from_Director/Common_Configuration/Understand_SD-WAN_Interface_Numbering
- https://docs.versa-networks.com/

## Six-hour log checks

Use these display commands for `/device-health`. Read the device clock first. Keep only critical entries from the last 6 hours.

- Ruckus FastIron: `show clock`, then `show logging`. Critical levels are M, A, C, and E.
- Ruckus access point: `get syslog log`.
- Ruckus SmartZone: `show alarm` and `show event`.
- Ruckus ZoneDirector or Unleashed: `show alarm` and `show events-activities`.
- Brocade Fabric OS: `date` with no arguments, then `errshow -t <YYYY/MM/DD-HH:MM:SS>`. Treat ERROR and CRITICAL as critical. Never pass a new date to `date`.
- Brocade Network OS: `show clock`, then `show logging raslog`.
- Versa: `date` with no arguments at the shell prompt, then `cli`, then `show alarms last-n 100`. Keep down, failure, and critical alarms from the last 6 hours.

## Advisories

- Ruckus: https://support.ruckuswireless.com/security_bulletins
- Brocade Fabric OS: https://support.broadcom.com/web/ecx/support-content-notification/-/external/content/SecurityAdvisories/0/25000
- Versa: https://security-portal.versa-networks.com/
