# Project 02 — Help Desk Ticketing Simulation

**Project Status:** In progress  
**Documentation Status:** In progress  
**Platform:** Proxmox VE | Windows Server | Windows Client

> All tickets are **SIMULATIONS** for a fictional company, Desert Peak Solutions (DPS). No real users or credentials appear in this documentation.

## Table of Contents

1. [Overview](#1-overview)
2. [Environment](#2-environment)
3. [Ticket Workflow](#3-ticket-workflow)
4. [Ticket Log](#4-ticket-log)
5. [Troubleshooting](#5-troubleshooting)
6. [Validation & Results](#6-validation--results)
7. [Lessons Learned & Next Steps](#7-lessons-learned--next-steps)

---

## 1. Overview

Simulated Tier 1 help desk support for Desert Peak Solutions using the Active Directory environment built in [Project 01](../01-Active-Directory/README.md). Each ticket records the user report, business impact, priority, diagnosis, authorized action, user retest and closure.

### Project Objectives

- Take in and prioritize simulated employee issues.
- Diagnose problems with standard Windows and Active Directory tools.
- Resolve issues using the delegated help desk account (least privilege).
- Confirm every fix with a user retest before closing.
- Escalate when a request is outside help desk authority.

## 2. Environment

| Component | Role |
|---|---|
| Proxmox VE | Virtualization platform (snapshots taken before staging each fault) |
| DC01 | Windows Server domain controller (AD DS, DNS) |
| PC01-Client | Domain-joined Windows workstation |
| adm-tbrooks | Delegated help desk admin account |
| Test user | pending |

## 3. Ticket Workflow

Intake → Prioritize → Diagnose → Authorized action → User retest → Close or escalate

## 4. Ticket Log

| Ticket | Issue | Priority | Status | Record |
|---|---|---|---|---|
| DPS-001 | arivera (Finance) cannot sign in to PC01-Client | pending | In progress | [DPS-001](incident-log/DPS-001.md) |
| DPS-002 | Group access request with manager approval | pending | Planned | pending |
| DPS-003 | Workstation policy issue | pending | Planned | pending |

## 5. Troubleshooting

pending

## 6. Validation & Results

pending

## 7. Lessons Learned & Next Steps

pending
