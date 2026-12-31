
# IT Homelab | Infrastructure & Systems Administration

## Overview

I am an Information Technology student at Arizona State University, building a hands-on homelab to strengthen my practical experience in networking, virtualization, systems administration, and IT security.

This repository serves as a centralized portfolio of my homelab projects, documenting technical implementations, troubleshooting, and skills developed through independent learning.

## Lab Infrastructure

| Component | Technology |
|---|---|
| Hypervisor | Proxmox VE |
| Router | GL.iNet Beryl |
| Network Switch | Cisco Catalyst |
| Virtual Machines | Windows Server, Windows Client, Ubuntu Server |
| Containers | Uptime Kuma, Vaultwarden, Tailscale Gateway |
| Domain | bkirsch.local |

## Network Topology

Network topology diagram coming soon.

## Project Directory

| # | Project | Status | Documentation |
|---|---|---|---|
| 01 | Active Directory Enterprise Environment | Completed | [View Project](01-Active-Directory/README.md) |
| 02 | Vulnerability Assessment | In progress | [View Project](02-Vulnerability-Assessment/README.md). |
| 03 | Help Desk Tickets | Paused | [View Project](03-Help-Desk-Tickets/README.md). |
| 04 | OPNsense Firewall & Network Segmentation | Planned | Coming Soon |
| 05 | Linux Server Administration | Planned | Coming Soon |
| 06 | Infrastructure Monitoring & Security | Planned | Coming Soon |


## Project Highlights

### 01. [Active Directory Enterprise Environment](01-Active-Directory/README.md)

Built a Windows domain for a fictional company, applied Group Policy to a workstation, and gave a help desk account permission to reset passwords.

<table>
  <tr>
    <th width="50%">Group Policy applied</th>
    <th width="50%">Delegated password reset</th>
  </tr>
  <tr>
    <td><a href="01-Active-Directory/images/04-domain-validation.png"><img src="01-Active-Directory/images/04-domain-validation.png" width="100%" alt="Command Prompt lists the Group Policy Objects applied to the workstation."></a></td>
    <td><a href="01-Active-Directory/images/05-deligation-validation.png"><img src="01-Active-Directory/images/05-deligation-validation.png" width="100%" alt="Active Directory confirms a user's password was changed."></a></td>
  </tr>
</table>

### 02. [Vulnerability Assessment](02-Vulnerability-Assessment/README.md) (in progress)

Scanned the domain controller with Nmap, found an unneeded web server, and fixed a clock error that made domain time one hour fast.

<table>
  <tr>
    <th width="50%">Before the time fix</th>
    <th width="50%">After the time fix</th>
  </tr>
  <tr>
    <td><a href="02-Vulnerability-Assessment/images/05-dc01-time-before.png"><img src="02-Vulnerability-Assessment/images/05-dc01-time-before.png" width="100%" alt="DC01 set to Pacific time and using its local clock."></a></td>
    <td><a href="02-Vulnerability-Assessment/images/06-dc01-time-after.png"><img src="02-Vulnerability-Assessment/images/06-dc01-time-after.png" width="100%" alt="DC01 using time.windows.com with the correct time."></a></td>
  </tr>
</table>

## Technical Skills
- Networking and TCP/IP
- Virtualization and Proxmox VE
- Windows Server and Active Directory
- DNS and DHCP
- Group Policy and Access Management
- Systems Administration
- IT Troubleshooting and Documentation

---

*This repository is continually updated as new homelab projects are completed and documented.*
Projects will be documented as they progress, with supporting evidence and lessons learned.

---

*This repository represents a personal educational lab environment developed for hands-on learning and professional skill development.*
