# KalahariTech | Active Directory & Group Policy Home Lab

A hands-on Windows Server 2022 home lab demonstrating the deployment and administration of an Active Directory domain, DNS, organisational units, users, security groups, Group Policy Objects, and a Windows 11 domain client.

> **Portfolio project:** This repository documents the actual build, configuration decisions, tests, limitations, and troubleshooting. It distinguishes verified outcomes from work that remains incomplete.

## Project overview

KalahariTech is a fictional Namibian organisation with branches in Windhoek, Swakopmund, and Keetmanshoop, and departments including IT, Accounting, HR, Sales, and Management. The lab simulates centralised identity and policy management for this organisation.

| Item | Configuration |
|---|---|
| Domain | `KalahariTech.local` |
| NetBIOS name | `KALAHARITECH` |
| Domain controller | Windows Server 2022 |
| Client | Windows 11 Enterprise |
| Virtualisation | VMware Workstation Pro |
| Network | VMware NAT, `192.168.17.0/24` |
| Domain controller IP | `192.168.17.129` (static) |
| Core services | Active Directory Domain Services (AD DS), DNS, Group Policy |

## Lab architecture

```mermaid
flowchart LR
  HOST["Windows 11 host"] --> VMNAT["VMware NAT network<br/>192.168.17.0/24"]
  VMNAT --> DC["KalahariTechDC01<br/>Windows Server 2022<br/>AD DS + DNS<br/>192.168.17.129"]
  VMNAT --> CLIENT["Windows 11 Enterprise<br/>DHCP client<br/>DNS points to DC"]
  CLIENT -. "domain join, DNS and sign-in" .-> DC
```

## What I implemented

### 1. Windows Server and domain services
- Installed and configured a Windows Server 2022 virtual machine.
- Installed the AD DS and DNS roles and the Group Policy Management feature.
- Promoted the server to a domain controller for `KalahariTech.local`.
- Configured a static IPv4 address for the domain controller.

### 2. Active Directory structure
Created a branch-based OU structure for Windhoek, Swakopmund, and Keetmanshoop, with separate containers for users, computers, and servers. Created departmental user accounts, security groups, distribution groups, computer accounts, and computer groups. Branch-specific naming prefixes helped avoid duplicate group names across the domain.

### 3. Group Policy configuration
Created and linked six custom GPOs:

| GPO | Configuration / purpose | Verification status |
|---|---|---|
| Password Policy | Minimum length 12; complexity enabled; maximum age 90 days; minimum age 30 days | Configured; password rejection observed |
| Account Lockout Policy | 3 failed attempts; 30-minute lockout; 30-minute reset interval | Configured |
| Desktop Wallpaper | Enables a centrally configured desktop wallpaper | Wallpaper observed on domain-user desktop |
| Restrict Control Panel | Prohibits access to Control Panel and PC settings | Block was observed for a domain user |
| Disable USB Devices | Denies access to removable storage | Configured |
| Drive Mapping | Maps drive E: using Group Policy Preferences | Created, but pending: target share was not created |

### 4. Windows 11 domain client
- Configured the client to use the domain controller for DNS.
- Tested connectivity and name resolution with `ping` and `nslookup`.
- Joined the Windows 11 client to `kalaharitech.local`.
- Moved the client computer object into the intended branch OU.
- Successfully signed in using two domain user accounts.
- Observed the wallpaper and Control Panel restriction applying to domain users.

## Evidence and screenshots

The project evidence is intended to show the work, not just describe it. The screenshot collection is indexed by figure number and covers the virtual machines, server roles, AD structure, user and group administration, GPO configuration, DNS, domain joining, domain sign-in, policy behaviour, and troubleshooting.

- [Browse the screenshot index](docs/screenshot-index.md)
- [Read the troubleshooting log](docs/troubleshooting.md)
- [Read the detailed project report (PDF)](docs/KalahariTech_AD_GPO_Lab_Report.pdf)
- [Download the editable project report (DOCX)](docs/KalahariTech_AD_GPO_Lab_Report.docx)

> Screenshots and reports are supporting evidence. The implementation summary and architecture on this page are the starting point for reviewing the project.

## Troubleshooting and lessons learned

Ten troubleshooting cases are recorded in [the troubleshooting log](docs/troubleshooting.md). Examples include:
- Client DNS and connectivity failures when the domain controller VM was powered off.
- Duplicate group-name errors across branches.
- Windows 11 installation storage requirements.
- Virtual disk and OneDrive storage complications.
- Password complexity rejection during first domain sign-in.
- `gpupdate /force` failure when the domain controller was unavailable.

Key lessons: keep the domain controller running during domain operations, point domain clients to the DC for DNS, plan host storage before creating multiple VMs and snapshots, and capture both successful outcomes and errors as evidence.

## Results and honest limitations

| Area | Outcome |
|---|---|
| AD DS and DNS | Installed and functioning in the lab |
| OU, user, group and computer administration | Implemented |
| Six custom GPOs | Created and linked |
| DNS resolution and network connectivity | Successfully tested while the DC was running |
| Domain join | Successful |
| Domain-user sign-in | Two users signed in successfully |
| Wallpaper and Control Panel restriction | Observed on domain-user sessions |
| Drive mapping | Not fully tested; network share was not created |
| `gpresult` evidence | Not captured |
| Further file services and service-account work | Planned, not completed |

The two virtual machines were deleted after the host ran critically low on disk space. The repository preserves the documentation and evidence from the completed lab. This was a learning environment, not a production-ready domain deployment.

## Skills demonstrated

**Windows Server 2022 · Active Directory · DNS · Group Policy · OU design · User and group administration · Windows 11 domain join · IPv4 configuration · VMware Workstation · Network troubleshooting · Technical documentation**

## Repository contents

- `assets/` — project banner and visual assets.
- `docs/screenshots/` — numbered implementation evidence.
- `docs/screenshot-index.md` — figure-by-figure screenshot guide.
- `docs/troubleshooting.md` — issue, cause, resolution, and evidence notes.
- `docs/` — full PDF and editable DOCX reports.

## Disclaimer

KalahariTech, its users, credentials, and organisational details are fictional and were created for this lab. Do not reuse lab credentials in a real environment.
