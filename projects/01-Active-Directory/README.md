
# Project 01 — Active Directory Enterprise Environment

**Project Status:** Core Build Completed  
**Documentation Status:** Validation Evidence In Progress  
**Platform:** Proxmox VE | Windows Server | Windows Client


## Table of Contents

1. [Overview](#1-overview)
2. [Architecture & Technologies](#2-architecture--technologies)
3. [Implementation](#3-implementation)
4. [Security & Troubleshooting](#4-security--troubleshooting)
5. [Validation & Results](#5-validation--results)
6. [Skills & Future Improvements](#6-skills--future-improvements)

---


## 1. Overview

Designed and deployed a virtualized Windows Active Directory environment to simulate centralized IT administration for a fictional organization, Desert Peak Solutions (DPS).

The environment demonstrates how businesses manage employee accounts, departmental access, workstation security, and administrative permissions using Active Directory Domain Services (AD DS).

### Project Objectives

- Deploy a Windows Server domain controller.
- Create a centralized Active Directory domain.
- Organize employees and computers into departmental Organizational Units (OUs).
- Implement role-based access through security groups.
- Configure Group Policy Objects (GPOs).
- Delegate limited administrative responsibilities to help desk personnel.
- Join and manage a Windows domain workstation.
- Validate authentication, security policies, and permissions.

## 2. Architecture & Technologies

| Component | Role |
|---|---|
| Proxmox VE | Virtualization platform |
| DC01 | Windows Server domain controller |
| PC01-Client | Domain-joined Windows workstation |
| Active Directory | Centralized identity management |
| DNS | Domain name resolution |
| Group Policy | Centralized security configuration |
| RSAT | Remote administration from PC01 |
| Cisco Catalyst | Physical network switching |
| GL.iNet Beryl | Dedicated lab network gateway |

The environment operates within an isolated homelab network, with Windows Server and Windows Client virtual machines hosted on Proxmox.

### Network Architecture

![Active Directory Network Topology](images/01-network-topology.png)

*Figure 1 — Logical network architecture showing the physical infrastructure, Proxmox host, domain controller, and domain workstation.*

## 3. Implementation

### Active Directory Organization

Configured an organizational hierarchy to simulate a business with multiple departments.

Departments include:

- Information Technology
- Human Resources
- Finance
- Sales
- Management

Created user accounts, administrative accounts, organizational units, and departmental security groups.

### Identity & Access Management

Implemented global and domain local security groups to organize departmental membership and resource access permissions.

Configured group nesting to support structured, role-based access management.

Created dedicated administrative accounts to separate privileged activities from standard employee accounts.

### Group Policy

Configured domain and workstation policies to establish centralized security administration.

Configuration included password policy and workstation security settings.

Applied Group Policy to the domain workstation and troubleshot policy processing issues.

### Administrative Delegation

Installed Remote Server Administration Tools (RSAT) on PC01 to support delegated administration.

Configured restricted help desk permissions for password management while preventing unauthorized changes to security group membership.

### Domain Workstation Integration

Joined PC01 to the Active Directory domain and verified domain authentication.

Used the workstation to test Group Policy application and delegated administrative functions.

![Active Directory OU Structure](images/02-ad-structure.png)

*figure 2 - Organizational Unit hierarchy for Desert Peak Solutions, demonstrating departmental organization, administrative account separation, and structured management of computers and security groups.*

![Group Policy](images/03-group-policy.png)

*figure 3 - DPS-Workstation-Baseline GPO Linked to the Workstation Organizational unit, demonstrating centralized workstation policy targeting.*

## 4. Security & Troubleshooting

### Security Measures

| Control | Implementation |
|---|---|
| Centralized authentication | Active Directory |
| Role-based access | Global and domain local security groups |
| Account organization | Departmental OUs |
| Administrative separation | Dedicated admin accounts |
| Workstation security | Group Policy |
| Least privilege | Delegated help desk permissions |

### Troubleshooting Experience

**Issue 1 — Domain workstation configuration**

Encountered workstation naming and domain configuration issues that interfered with domain administration and Group Policy updates.

Reviewed domain membership, administrative permissions, and network configuration before correcting the workstation configuration.

**Outcome:** Domain connectivity was restored and Group Policy processing succeeded.

**Issue 2 — Delegated help desk administration**

A delegated administrator encountered sign-in and permissions restrictions when attempting administrative tasks.

Used RSAT on the domain-joined workstation and adjusted delegated permissions to allow authorized administrative actions.

**Outcome:** Help desk administration could be performed from PC01 while unauthorized group membership changes remained restricted.

### Lessons Learned

- DNS and domain membership are critical dependencies for Active Directory.
- Administrative permissions should be assigned according to job responsibilities.
- Group Policy configuration must be followed by verification.
- Troubleshooting requires identifying whether a problem originates from authentication, network configuration, or permissions.

## 5. Validation & Results

| Test | Recorded Outcome |
|---|---|
| Domain workstation authentication | Successful |
| Group Policy refresh | Successful |
| RSAT administration | Functional |
| Delegated password management | Tested successfully |
| Unauthorized group modification | Access denied as intended |
| Fresh policy and DNS verification screenshots | Pending |

![Group Policy Verification](images/04-domain-validation.png)

*figure 4 - Domain authentication and policy verification from PC01.*

![Delegated Administration](images/05-deligation-validation.png)

*figure 5 - Validation of delegated administrative permissions, demonstrating authorized password management.*

### Validation Evidence

<!-- Add sanitized screenshots here after capture:

![Active Directory OU Structure](images/02-ad-structure.png)

*Figure 2 — Departmental OUs and organized user and computer objects.*

![Group Policy Configuration](images/03-group-policy.png)

*Figure 3 — Group Policy objects configured for centralized security management.*

![Domain Verification](images/04-domain-validation.png)

*Figure 4 — Domain authentication and policy verification from PC01.*

![Delegated Administration](images/05-delegation-validation.png)

*Figure 5 — Delegated help desk administration and permission validation.*
-->

## 6. Skills & Future Improvements

### Skills Demonstrated

- Windows Server Administration
- Active Directory Domain Services
- Organizational Unit Administration
- User and Security Group Management
- Group Policy Configuration
- Identity and Access Management
- Administrative Delegation
- DNS and Domain Troubleshooting
- Windows Client Administration
- Proxmox Virtualization

### Future Improvements

- Simulate employee IT support tickets.
- Develop structured help desk troubleshooting scenarios.
- Implement file services and departmental share permissions.
- Expand security policy validation.
- Introduce additional domain-connected workstations.

---

*This project was developed as part of an educational IT homelab to simulate real-world enterprise systems administration.*

