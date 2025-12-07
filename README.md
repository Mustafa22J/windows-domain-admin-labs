\# Windows Domain Administration – Lab Portfolio



This repository contains my lab work from \*\*CST8200 – Windows Domain Administration\*\* (Fall 2025).  

The labs build a full \*\*Active Directory domain\*\* in VMware Workstation and cover DNS, Group Policy,

DFS, DHCP, IIS, Firewall, WDS and AD CS.



> All labs were also completed and demonstrated \*\*in person\*\* following the official course

> instructions. Only my own documentation and notes are included here.



---



\## Tech Stack



\- VMware Workstation 17 Pro – multiple virtual networks (NAT + Host-only)

\- Windows Server 2019 / 2022 (Desktop Experience \& Core)

\- Windows 10 Education

\- Active Directory Domain Services (AD DS)

\- DNS, DHCP, DFS, File Server Resource Manager

\- Group Policy \& Group Policy Preferences

\- IIS Web Server

\- Windows Deployment Services (WDS)

\- Active Directory Certificate Services (AD CS)

\- PowerShell for automation and administration



---



\## Repository Layout



```text

lab01-preparing-lab-environment/        # VMware networking + base VMs

lab02-ad-dcs-domain-join/              # AD DS, DNS, domain controllers, domain joins

lab03-dns-and-organizational-units/    # DNS zones, nslookup, OUs and AD structure

lab04-rdp-rsat-file-services-dfs/      # Remote admin, shares, DFS namespaces and FSRM

lab05-gpo-rsop-logging/                # Group Policy, RSOP, quotas, DFS replication logs

lab06-dhcp-iis-firewall/               # DHCP scopes, failover, IIS, firewall rules, Wireshark

lab07-wds-adcs/                        # WDS PXE deployment and Enterprise Root CA

Each folder contains my lab documentation (.docx) and, where applicable, supporting scripts

or notes.



Lab Highlights

Lab 01 – Preparing the Lab Environment

Set up the entire virtual lab stack in VMware Workstation:



Verified the default VM storage path and NAT network configuration (VMnet8). 

jawi0004\_Lab1





Created an additional Host-only network (VMnet2) for isolated domain traffic. 

jawi0004\_Lab1





Built ServerDC1, ServerDC2, ServerDM1, ServerDM2, and Win10 VMs with static IPs and snapshots. 

jawi0004\_Lab1





Documented backup strategy, connectivity tests and Server Manager observations. 

jawi0004\_Lab1





Lab 02 – AD DS, Domain Controllers, Domain Join

Installed AD DS + DNS on ServerDC1 and promoted it as the first domain controller (jawi0004.lab). 

jawi0004\_Lab2





Added a second domain controller (ServerDC2) to the existing forest and verified replication. 

jawi0004\_Lab2





Created domain admin (a-jawi0004) and standard user (jawi0004) accounts and tested logon behaviour. 

jawi0004\_Lab2





Joined member servers and Win10 to the domain, including a PowerShell script to create computer accounts Win10-1 through Win10-100. 

jawi0004\_Lab2





Example automation snippet used:



powershell

Copy code

$root = (Get-ADDomain).DistinguishedName

$path = "CN=Computers,$root"

1..100 | ForEach-Object {

&nbsp; $name = "Win10-$\_"

&nbsp; if (-not (Get-ADComputer -LDAPFilter "(name=$name)" -ErrorAction SilentlyContinue)) {

&nbsp;   New-ADComputer -Name $name -Path $path -SamAccountName $name

&nbsp; }

}

Lab 03 – DNS and Organizational Units

Created a reverse lookup zone and PTR records for all domain servers; tested forward and reverse resolution using nslookup and PowerShell. 

jawi0004\_Lab3





Built an additional zone test.lab on ServerDC2 entirely via PowerShell, including A and CNAME records. 

jawi0004\_Lab3





Examined DNS zone files and statistics and verified replication across DC1 and DC2. 

jawi0004\_Lab4





Designed OU structure (Domain Servers, Domain Desktops) and moved computer accounts with both GUI and PowerShell. 

jawi0004\_Lab3





Lab 04 – RDP, RSAT, File Shares, DFS \& FSRM

Enabled Remote Desktop and used RSAT tools (ADUC, DNS, DFS) from a member server instead of logging onto the DCs directly. 

jawi0004\_Lab4





Created file shares, DFS namespaces and tested referrals between DM1 and DM2. 

jawi0004\_Lab4





Configured File Server Resource Manager (FSRM) quotas and file screens; captured ambiguous error messages and correlated them with Event Viewer. 

jawi0004\_Lab4





Lab 05 – Group Policy, RSOP and Logging

Reviewed default password policy and created custom GPOs targeting user OUs. 

jawi0004\_Lab5





Used GPO to block Control Panel/Settings for specific users and confirmed via RSoP. 

jawi0004\_Lab5





Deployed disk quotas and mapped DFS shares with Group Policy Preferences. 

jawi0004\_Lab5





Analysed Security, DFS Replication and FSRM events for logon attempts and quota/file screen violations. 

jawi0004\_Lab5





Lab 06 – DHCP, IIS and Firewall

Migrated lab network to an isolated Host-only segment (192.168.86.0/24) and installed DHCP on member servers. 

jawi0004\_Lab6



&nbsp;

Lab6





Configured a DHCP scope with exclusions, reservations and 50/50 failover between DM1 and DM2. 

jawi0004\_Lab6





Deployed IIS on ServerDM1, created a basic two-page site, and mapped www CNAME for web access. 

Lab6





Adjusted Windows Firewall rules (HTTP, RDP, WinRM, ICMP) and captured DHCP/DNS traffic with Wireshark to analyse DORA and name resolution behaviour. 

jawi0004\_Lab6



&nbsp;

Lab6





Lab 07 – WDS and AD CS

Deployed Windows Deployment Services (WDS) on DM1, integrated with AD and configured PXE responses. 

jawi0004\_Lab7





Added boot and install images to WDS and used it to network-boot and deploy Server 2022 Core and Win10 Education. 

jawi0004\_Lab7





Installed an Enterprise Root CA via AD CS on DC1, enrolled EFS and Code Signing certificates and signed PowerShell scripts. 

jawi0004\_Lab7





Configured Group Policy so the domain trusts the code-signing publisher and enforces execution under AllSigned. 

jawi0004\_Lab7





Academic Integrity \& Copyright Notice

All original course instructions, PDFs and Brightspace material are the property of Algonquin College

and are not included in this repository. Only my own work (documentation, notes, scripts and

screenshots) is published here for portfolio purposes.

