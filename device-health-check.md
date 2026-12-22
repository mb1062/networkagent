# Device health check

Use this procedure with `.github/agents/network-readonly.agent.md`. The slash command is `/device-health`. Every device command stays display-only. Do not install software, apply a patch, or change the device.

## Inputs

The engineer gives the management IP address. A hostname, platform, or username may also be given.

Do not accept a password in the chat command, a file, or a script. Ask for the username if it was not given. Ask the engineer to type the password at the SSH prompt in the terminal.

Example:

```
/device-health 10.0.0.12
/device-health 10.0.0.12 username admin platform ios-xe
```

If the IP address is missing, ask for it and wait.

## What to collect

1. Confirm the management address is reachable.
2. Ask for a fresh username and password. Do not reuse a login from an earlier query.
3. Log in, confirm the host key on first contact, detect the platform, and read the device clock.
4. Collect software version and uptime.
5. Collect logs or alarms and keep only entries from the last 6 hours.
6. From the observed product and exact version, check public pages for a required or recommended software upgrade, and for vulnerabilities that have a published patch or fixed release.
7. Log out. Do not save the credentials.

Read the device clock before judging the 6-hour window:

- Cisco, Ruckus controllers, and Brocade Network OS: `show clock`
- Ruckus FastIron: `show clock`
- Ruckus access point: use timestamps in `get syslog log`. If the log has no usable time, say the 6-hour filter could not be applied.
- Brocade Fabric OS: `date` with no arguments. Never pass a new date string.
- Versa: after SSH, run `date` with no arguments at the shell prompt, then enter `cli`. Do not run any other shell command.

## Log commands

Use the command the live device accepts. Confirm syntax with help when needed.

- Cisco IOS: `show logging`, then keep emergency, alert, critical, and error messages from the last 6 hours.
- Cisco IOS XE: `show logging` may show only a short recent window. If `show logging ?` lists a time window, use `show logging start last 6 hours`. Also use `show logging process ios start last 6 hours` only when help lists that syntax. Do not use `monitor logging` or `to-file`.
- Cisco NX-OS: `show logging logfile start-time <yyyy mmm dd hh:mm:ss>` using the device clock minus 6 hours. If that command is absent, use `show logging last 200` and filter by timestamp.
- Cisco IOS XR: `show logging` and filter by timestamp and severity.
- Ruckus FastIron: `show logging`. Treat levels M, A, C, and E as critical.
- Ruckus access point: `get syslog log`.
- Ruckus SmartZone: `show alarm` and `show event`.
- Ruckus ZoneDirector or Unleashed: `show alarm` and `show events-activities`.
- Brocade Fabric OS: `errshow -t <YYYY/MM/DD-HH:MM:SS>` from 6 hours before the `date` output. Treat ERROR and CRITICAL as critical.
- Brocade Network OS: `show logging raslog` and filter by timestamp and severity.
- Versa: `show alarms last-n 100`, then keep alarms from the last 6 hours. If the oldest returned alarm is still inside the 6-hour window, run `show alarms last-n 200` or say the window is incomplete. Treat down, failure, and critical alarms as critical. Informational up or clear alarms are not critical.

If the log buffer does not reach back 6 hours, say how far it reaches. Do not call the device healthy when the 6-hour log check is incomplete.

## Upgrade and patch check

Use only public pages. Do not log in to a vendor portal. Read the current page. Do not rely on a version number remembered from an earlier check.

An upgrade is required when a public advisory, field notice, or vendor notice says the running version must move to a fixed or replacement release.

An upgrade is recommended when a public recommended-release page lists a newer release for that exact product and the running version is not one of the listed recommended releases.

A patch is required when a public advisory matches the product and running version and publishes a fixed release, SMU, or other patch.

Start with these pages, then search the vendor's public support site for the observed product:

- Catalyst 9000 recommended releases: https://www.cisco.com/c/en/us/support/docs/switches/catalyst-9300-series-switches/214814-recommended-releases-for-catalyst-9200-9.html
- Enterprise routing recommended releases: https://www.cisco.com/c/en/us/support/docs/ios-nx-os-software/ios-xe-16/215567-recommended-releases-for-asr1000-isr400.html
- Nexus 9000 recommended releases: https://www.cisco.com/c/en/us/td/docs/switches/datacenter/nexus9000/sw/recommended_release/b_Minimum_and_Recommended_Cisco_NX-OS_Releases_for_Cisco_Nexus_9000_Series_Switches.html
- Cisco Security Advisories: https://sec.cloudapps.cisco.com/security/center/home.x
- Cisco Software Checker: https://sec.cloudapps.cisco.com/security/center/softwarechecker.x
- Cisco field notices: https://www.cisco.com/c/en/us/support/web/tsd-products-field-notice-summary.html
- Ruckus security bulletins: https://support.ruckuswireless.com/security_bulletins
- Broadcom Fabric OS advisories: https://support.broadcom.com/web/ecx/support-content-notification/-/external/content/SecurityAdvisories/0/25000
- Versa Security Portal: https://security-portal.versa-networks.com/

If a page cannot be opened, say so and name the URL. Do not claim that no upgrade or patch is required when that page was not checked.

## Reply

Use this shape:

1. **Health** — one of the verdicts below.
2. **Device** — management IP, hostname, platform, and collection time.
3. **Uptime** — uptime and last reload reason when the device shows it.
4. **Version** — exact software version and image or package name.
5. **Upgrades** — required or recommended upgrade, or `No upgrade required` with the public page used.
6. **Vulnerabilities** — each matched advisory with CVE, severity, fixed version or patch, and URL. If none match, say `No vulnerabilities requiring a patch were found for this version`.
7. **Critical logs, last 6 hours** — timestamp, severity, and message. If none, say `No critical logs in the last 6 hours`.
8. **Gaps** — anything that could not be checked.

Use this healthy verdict only when login succeeded, version and uptime were collected, the 6-hour critical-log check was complete and empty, public upgrade and advisory pages were checked, and no upgrade or patch was required:

```
There are no upgrades, updates, or patches required. The device is healthy.
```

If any of those checks failed or could not be completed, do not use the healthy verdict. Say the health verdict is incomplete, and list what is missing.

If an upgrade, patch, or critical log was found, say the device needs attention. Do not call it healthy.

End with the credential close-out from the agent instructions.
