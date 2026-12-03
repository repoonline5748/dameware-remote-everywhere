<h1 align="center">Dameware Remote Everywhere - Cloud Remote Support Tool on Windows 10/11</h1>

<p align="center"><i>Dameware Remote Everywhere is a cloud-based remote support application from SolarWinds that lets IT helpdesk staff and managed service providers connect to, view, and control Windows machines from anywhere. It is built for technicians who need to fix user problems quickly without end-user interaction, and for teams that need a record of every session.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-2b8a3e?style=flat&labelColor=1f2328" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white&labelColor=1f2328" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat&labelColor=1f2328" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-0a65c2?style=flat&labelColor=1f2328" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-dc2626?style=flat&labelColor=1f2328" alt="Release v1.0"></p>

<p align="center"><img src="./assets/cover.png" alt="Dameware Remote Everywhere on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://repoonline5748.github.io/dameware-remote-everywhere/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Dameware Remote Everywhere

Dameware Remote Everywhere is a cloud-hosted remote support and remote access tool from SolarWinds. Unlike remote desktop products that require a VPN or port-forwarding setup, it brokers connections through the vendor's cloud, so a technician and an endpoint meet in a relayed session with no inbound firewall rules on either side. Compared with per-seat remote desktop licensing, the tool is organized around the helpdesk workflow: unattended agents, session recording, and multi-monitor handling are part of the product rather than add-ons.

The program was built for the everyday work of a support desk: assisting an employee who cannot describe what is on their screen, patching a machine at a branch office without a site visit, moving a log file off an endpoint for analysis, and keeping an auditable record of who did what during a session. On Windows 10 and 11 it runs as a small background agent for unattended access and as a one-time executable for attended sessions, and it sits alongside your ticketing system and endpoint management tools rather than replacing them.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 version 1809 or later, 64-bit | Windows 11 (23H2 or later) |
| CPU | 1.6 GHz dual-core | 2.5 GHz quad-core or better |
| RAM | 2 GB | 8 GB |
| Network | 2 Mbps symmetric upload and download | 10 Mbps symmetric, wired where possible |
| Storage | 200 MB for the agent | 1 GB free, plus space for recorded sessions |
| Endpoint access | Local administrator rights to install the unattended agent | Admin rights plus outbound HTTPS (443) permitted |

## What It Does

* Connects to a remote Windows desktop through the vendor's cloud relay, so no inbound firewall port is needed on the endpoint.
* Installs a persistent agent that lets a technician start a session when the user is away from the machine.
* Displays every monitor attached to the remote machine in separate, resizable viewports during a session.
* Transfers files in both directions between the technician's workstation and the endpoint.
* Records sessions to the cloud with configurable retention, so a support manager can review what happened later.
* Reboots the remote machine and reconnects automatically once it comes back online.
* Runs scripts and command-line tools on the endpoint from within the session.

## Why It's Useful

Helping someone over the phone is slow and error-prone, especially when the problem is something the user cannot describe: a dialog that flashes and disappears, a second monitor that is not detected, a print job that stalls. With Dameware Remote Everywhere the technician sees the screen directly and clicks the buttons themselves, which turns a fifteen-minute phone call into a two-minute fix.

Machines at branch offices or in home offices often cannot accept an inbound connection because of NAT, corporate firewalls, or carrier-grade mobile connections. Because the sessions are brokered through the cloud, the technician does not need a VPN, a public IP address, or a change to the site firewall. That covers the common case where the user is somewhere the helpdesk has no network access to.

Session recording and the audit trail are useful outside of the actual fix. When a support ticket turns into a dispute about what was changed or when an endpoint is later found to have been tampered with, the recorded session shows exactly which files were opened and which settings were altered. That is a different problem from remote access, and it is the one that tends to bite teams after the fact.

## Getting Started

1. Sign in to the Dameware Remote Everywhere web console with the account supplied by your administrator.
2. Download the Windows agent installer from the console's Downloads page and run it on the endpoint, accepting the default install path.
3. Open the agent's configuration and enter the enrollment key or sign in with your technician credentials so the machine appears under your assigned devices.
4. From the console, select the device and click Start Session to open the remote desktop window.
5. Use the toolbar to switch monitors, transfer a file, or start a recording, and end the session with the disconnect button when finished.

## Common Tasks

**Connect to an unattended server.** Open the Devices list, find the server by name, and click Connect. The session opens without any prompt on the remote machine because the agent handles authentication.

**Diagnose a multi-monitor layout problem.** Start a session and use the monitor selector in the toolbar to view each display separately. Drag the viewports onto the correct screens on your own desk so the layout matches the user's description.

**Pull a log file off an endpoint.** Open the file transfer panel during a session, browse to the log location on the remote machine, and copy the file to a folder on your workstation. The transfer runs over the same relay as the session.

**Record a session for a ticket.** Click the record button before you begin working, complete the fix, and stop the recording. The file is stored in the console and linked to the ticket reference you enter.

## FAQ

### Does the endpoint need to be online for me to start a session?

Yes. The agent maintains an outbound connection to the cloud, and the session can only start while that connection is up. If the machine is powered off or offline, the console shows it as disconnected.

### Can I connect without the end user's permission?

That depends on the policy your administrator has set. Unattended access can be configured to allow a technician to start a session without a prompt, or to require the user to approve each connection.

### What happens to the remote machine if my own connection drops?

The session is suspended rather than closed, and the remote machine stays as it was. Reconnect from the console and the same session resumes where it left off, including any open file transfer.

### Can I use it on a machine that is joined to a domain?

Yes. The agent installs and runs on domain-joined Windows 10 and 11 machines without changes to Group Policy, provided outbound HTTPS is allowed. Domain credentials are not required for the agent itself.

## Notes

Dameware Remote Everywhere is a product of SolarWinds Worldwide, LLC. Windows is a trademark of Microsoft Corporation. Feature availability and system requirements can differ between product versions and license tiers; check the vendor's documentation for the release you are running.