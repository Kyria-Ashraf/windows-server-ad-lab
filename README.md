# Windows Server & Active Directory Home Lab

## Overview
Simulated enterprise domain environment built in VMware Workstation to practice Junior IT Help Desk and Systems Administration tasks.

## Lab Architecture
- **Domain Controller:** Windows Server (AD DS, DNS, DHCP, File Sharing)
- **Client Machine:** Domain-joined Windows 11 VM
- **Hypervisor:** VMware Workstation

## Key Tasks Completed
- Designed departmental OU structure ('IT', 'HR', 'Sales', 'Helpdesk', 'Workstations', 'Disabled_Users')
- Implemented RBAC security groups and delegated Help Desk password-reset/unlock permissions
- Created and tested Group Policy Objects (mapped drives, password/lockout policy, restricted settings) verified via 'gpupdate /force' and 'gpresult /h'
- Configured NTFS & Share permissions, DHCP scopes/reservations, and DNS forward/reverse lookups
- Automated bulk user provisioning using PowerShell and CSV input

## Screenshots
![AD OU Structure](screenshots/1- AD_OU_Structure.png)
![GPO Verification](screenshots/3- gpresult_win11 (1).png & 4- gpresult_win11 (2).png)

## Troubleshooting Log
See [docs/troubleshooting-notes.md](docs/troubleshooting-notes.md) for troubleshooting notes.
