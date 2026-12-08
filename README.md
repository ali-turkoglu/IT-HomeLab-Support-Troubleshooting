# IT Support & Troubleshooting Lab

> **Part 5 of the IT-HomeLab Series**  
> **Investigate · Resolve · Verify · Document**
>
> **Status:** 📘 Three support cases published

## About This Project

In this project, I use my own HomeLab to work on common IT support and system administration problems. I use the Windows, Microsoft 365, Linux, and Docker environment that I set up in the previous parts of my IT-HomeLab Series.

For each case, I create a ticket in GLPI. I investigate the problem, look for the cause, apply a solution, and test the result. I record my work in GLPI and share the main steps and useful screenshots here on GitHub.

I simulate all cases in my own HomeLab. I choose problems that IT support staff and system administrators often deal with at work.

## My Goals

I want to keep my IT skills up to date, gain more hands-on experience, and prepare for daily work in an IT team in Germany.

I focus on understanding problems, checking possible causes, and explaining my decisions. I also practise writing clear ticket notes and communicating with users in German.

I use requirements from IT support and system administrator job advertisements to help me choose useful topics. Here, I show how I work through each problem and what I find along the way.

## My Lab & Tools

I use the systems I already set up in my HomeLab. I choose the tools I need for each case.

| Area | Systems and Tools |
|:---|:---|
| Tickets | GLPI, Docker Compose, MySQL |
| Virtualization | Proxmox VE |
| Windows | Windows Server, Windows 11, Active Directory, Group Policy |
| Network | DNS, DHCP, TCP/IP, WireGuard VPN |
| Files and printers | Windows file shares, NTFS permissions, network printing |
| Microsoft cloud | Microsoft 365, Entra ID, Intune |
| Linux and containers | Ubuntu Server, systemd, Docker, Portainer |
| Backup | Veeam, Windows Server Backup, application backups |
| Troubleshooting | PowerShell, Event Viewer, Linux logs, network tools |

For Microsoft cloud cases, I check which services and licenses I have available. On each case page, I explain which systems and tools I use.

## IT-HomeLab Series

I built the environment for this project in the previous four parts:

| Part | Focus |
|:---|:---|
| Part 1 | [Windows Infrastructure](https://github.com/ali-turkoglu/IT-HomeLab-Windows-Infrastructure) |
| Part 2 | [Cloud Identity & Microsoft 365](https://github.com/ali-turkoglu/IT-HomeLab-Cloud-Identity) |
| Part 3 | [Linux Administration](https://github.com/ali-turkoglu/IT-HomeLab-Linux-Administration) |
| Part 4 | [Docker & Containers](https://github.com/ali-turkoglu/IT-HomeLab-Docker-Containers) |
| **Part 5** | ***IT Support & Troubleshooting Lab — this repository*** |
| Part 6 | Linux Operations — planned |

[← Back to IT HomeLab Journey](https://github.com/ali-turkoglu/IT-HomeLab-Journey)

## Language

I write this overview and the short case summaries in **English**.

I write the detailed case pages, GLPI ticket notes, and user messages in **German**. This helps me prepare for technical work and everyday communication in an IT team in Germany.

## How I Work on Each Case

1. I create a GLPI ticket with the user's problem or request.
2. I check who and what the problem affects, choose a category, and set the priority.
3. I ask questions, check settings and logs, and test possible causes.
4. I apply a solution and record what I change.
5. I test the result with the affected user account and check whether the original problem is gone.
6. I write a short message to the user and close the ticket after checking the result from the user's side.

In these simulations, I take both the user and technician roles. If I cannot fully solve a problem, I explain what I tried and what I would check next or pass on to another team.

On each case page, I describe the problem, my checks, the cause, the solution, and the final test. I add useful commands, screenshots, and a short note about what I learned. I keep passwords, tokens, and personal data out of the screenshots and notes I share.

## Support Cases

I will add each completed case below with a link and a short English description. On the linked page, I will explain my work in German and include the relevant screenshots.

| Case | Topic | Summary |
|:---|:---|:---|
| [001](cases/001-domain-logon.md) | Windows domain logon | A support simulation with AD account checks, domain and user-specific password policies, and GLPI documentation and closure. No actual account unlock or logon test was performed. |
| [002](cases/002-dns-name-resolution.md) | DNS name resolution | A DNS and DHCP support simulation with connectivity checks, a proposed solution for incorrect DHCP settings, and GLPI ticket closure. No network configuration was changed. |
| [003](cases/003-bitlocker-intune.md) | BitLocker with Microsoft Intune | I deployed BitLocker to a Windows 11 VM, removed two installation ISOs that blocked silent encryption, and verified the encrypted drive and recovery key backup to Microsoft Entra ID. |

## License

I share the documentation in this repository under the MIT License.

