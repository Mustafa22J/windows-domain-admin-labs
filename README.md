# Windows Enterprise Administration Labs & Exchange Infrastructure

## Overview
This repository documents hands-on Windows enterprise administration work completed in a VMware and Azure-based lab environment.

It includes:
- a dual-domain Windows Server and Exchange infrastructure project
- Azure administration labs
- IIS deployment work
- Azure Storage and cloud service tasks
- Key Vault, RBAC, and resource lock administration

---

## Featured Project — Dual Domain Exchange Infrastructure

The main project in this repository is a dual-domain Windows enterprise deployment built with two independent Windows Server 2022 environments.

Core components implemented:
- Active Directory Domain Services
- DNS forward and reverse lookup zones
- Microsoft Exchange Server 2019
- SMTP / POP / IMAP validation
- Outlook Web App (OWA) testing
- Thunderbird client testing
- Group Policy lockdown for a restricted user account

This project simulates two separate organizations with separate forests and independent mail environments.

### Project Highlights
- Two Windows Server 2022 virtual machines
- Two separate forests/domains
- Mail, MX, and autodiscover DNS records
- Telnet validation to SMTP port 25
- OWA send / receive testing
- Thunderbird POP / IMAP testing
- Kiosk-style GPO restrictions for a limited-access user

---

## Supporting Labs

### Lab 05 — Azure VM and IIS
Topics demonstrated:
- Azure virtual machine administration
- Windows Server hosting in Azure
- IIS deployment and validation

### Lab 06 — Azure Storage and IoT
Topics demonstrated:
- Azure Storage account administration
- Container management
- Cloud message activity / IoT workflow validation

### Lab 07 — Key Vault, RBAC, and Resource Locks
Topics demonstrated:
- Azure Key Vault usage
- Secret handling
- Role-based access control (RBAC)
- Delete locks and resource protection

---

## Skills Demonstrated
- Windows Server 2022 administration
- Active Directory and DNS administration
- Exchange Server 2019 deployment
- SMTP / POP / IMAP / OWA validation
- Group Policy configuration
- Azure VM management
- IIS administration
- Azure Storage and container management
- Key Vault, RBAC, and resource locking
- Enterprise lab documentation

---

## Repository Layout
docs/
- labs/
  - Lab-05-Azure-VM-and-IIS.pdf
  - Lab-06-Azure-Storage-and-IoT.pdf
  - Lab-07-Key-Vault-RBAC-and-Locks.pdf
- project/
  - CST8342-Dual-Domain-Exchange-Project-Overview.pdf

---

## Notes
This repository presents enterprise-style Windows administration work in a clean, portfolio-ready structure with both project documentation and supporting lab evidence.
