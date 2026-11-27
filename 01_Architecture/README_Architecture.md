# Enterprise Foods GmbH — Enterprise IT Operations Lab Architecture

**Document:** Logical architecture and implementation baseline  
**Version:** 1.0  
**Date:** 19 November 2026  
**Status:** Draft baseline — validate during implementation

## 1. Purpose

Build one integrated, realistic enterprise IT environment for practical learning, incident simulation, technical interview evidence, and a future managed IT support service offering. The lab should be operated and documented as a small enterprise rather than as disconnected product tutorials.

## 2. Business context

Enterprise Foods GmbH is a fictional company with Berlin and Frankfurt offices plus remote employees. Its IT team supports users, endpoints, identity, collaboration, connectivity, workplace hardware, security, service management and asset lifecycle.

## 3. Logical architecture layers

1. **People, locations and endpoints:** employees, IT support and administrators; Windows, macOS, Linux and mobile devices; laptops, monitors, docks, printers and meeting-room equipment.
2. **Identity, directory and productivity:** Microsoft Entra ID; on-premises Active Directory Domain Services (AD DS), DNS, DHCP and Group Policy; Microsoft 365, Teams, Exchange Online; Google Workspace and Slack.
3. **Endpoint and mobile management:** Microsoft Intune (MDM/MAM, compliance, apps and configuration); Microsoft Configuration Manager (SCCM); Jamf for Apple; SureMDM; Windows Autopilot.
4. **Provisioning, deployment and security:** Autopilot; Configuration Manager imaging, task sequences and PXE; WIM, DISM, WinPE and Windows ADK; BitLocker, Microsoft Defender, MFA, access controls and FortiGate security policies.
5. **Network and connectivity:** Cisco switching, VLANs, routing and wireless; IP addressing; DNS/DHCP; FortiGate firewall, VPN, segmentation and secure remote access.
6. **IT operations and workplace support:** ServiceNow and/or Jira Service Management for incidents, requests, changes and SLAs; Snipe-IT for assets; Confluence for SOPs, runbooks and knowledge articles; printers, scanners, docks, monitors and meeting-room support.
7. **Automation and cloud extensions:** PowerShell, Python, APIs and AWS (later phase).
8. **Lab platform:** MacBook M1 with Parallels and existing Windows 11 ARM64 VMs enrolled in Intune; separate Dell/VirtualBox host with the existing Windows Server 2016 VM and Linux VM.

## 4. Current assets and known constraints

| Asset | Current role | Plan |
|---|---|---|
| MacBook M1 | Main workstation | Use Parallels for Windows 11 ARM64 endpoint and Intune exercises |
| Parallels Windows 11 ARM64 VMs | Existing Intune-enrolled clients | Start here; verify enrollment, compliance, policies and device inventory |
| Dell / VirtualBox host | Separate x86 virtualisation host | Keep the existing Server 2016 and Linux VMs available while troubleshooting is isolated |
| Windows Server 2016 VM | Existing AD DS/DNS/DHCP lab candidate | Do not make it a project blocker; repair later or replace with a compatible x86 server environment |
| Linux VM | Linux practice environment | Use for Linux administration and possible infrastructure support exercises |
| Existing Intune tenant | Cloud endpoint management | Use for endpoint management exercises; avoid destructive changes to enrolled devices |

### Important platform constraint

The MacBook M1 is Apple Silicon. The existing Parallels Windows 11 ARM64 guest is not a Windows Server installation and cannot simply be converted into Windows Server 2016. Do not assume that an x86 Windows Server ISO can be run as a normal, supported Parallels VM on Apple Silicon. For Microsoft AD DS, validate the existing x86 Server 2016 VM on the Dell host, use another compatible x86 hypervisor/host, or choose a separately evaluated lab alternative. A Linux/Samba AD-compatible lab is an alternative only if we deliberately choose it; it is not identical to administering Windows Server AD DS.

## 5. Implementation sequence

### Phase 0 — Baseline and safety
- Inventory the Parallels VMs, guest OS, CPU/RAM/disk allocation, power state and network mode.
- Record the Intune tenant, enrolled devices, ownership and current compliance state.
- Take snapshots/backups before infrastructure changes.
- Keep the VirtualBox AD networking investigation separate from the main delivery plan.

### Phase 1 — Endpoint operations first
- Verify the existing Windows 11 VMs are online and enrolled in Intune.
- Inspect device records, primary user, last check-in, compliance, configuration and app deployment.
- Practise Windows support: local accounts, event logs, updates, drivers, network diagnostics and remote support workflow.
- Create sample tickets and asset records; document each exercise.

### Phase 2 — Identity and directory
- Select a compatible Windows Server platform for AD DS.
- Design a dedicated lab subnet and DNS/DHCP plan before connecting clients.
- Build a fresh lab domain only after network topology is confirmed.
- Join a dedicated test client; practise users, groups, OUs, GPOs, DNS and DHCP.
- Later evaluate Entra ID integration and hybrid identity concepts without disrupting the existing Intune tenant.

### Phase 3 — Network and security
- Document the virtual network topology, subnets, gateways, DNS, DHCP and routes.
- Practise Cisco switching/VLAN concepts and FortiGate firewall/VPN concepts in isolated or simulated environments.
- Test DNS resolution, DHCP leases, routing and firewall rules with controlled incidents.

### Phase 4 — Deployment and endpoint expansion
- Practise Windows Autopilot as a cloud-driven provisioning method.
- Add Configuration Manager/SCCM only when the required Windows Server infrastructure and resources are available.
- Compare Autopilot with traditional imaging (WIM/DISM/WinPE/ADK/PXE/task sequences).
- Add Jamf and SureMDM through appropriate trial or sandbox environments.

### Phase 5 — Service management and workplace
- Configure a ticket lifecycle in Jira Service Management or a suitable ServiceNow learning environment.
- Build Snipe-IT asset inventory and lifecycle records.
- Create Confluence SOPs and knowledge articles.
- Practise printer, scanner, docking station, monitor and meeting-room incidents.

### Phase 6 — Automation and portfolio
- Automate safe repetitive tasks with PowerShell and Python.
- Add API exercises and AWS extensions where they support a clear scenario.
- Publish sanitized diagrams, runbooks, incident reports and lab evidence to the portfolio.

## 6. Operating model

Use a service desk workflow: **L1 intake and initial diagnosis → L2 specialist support → L3 infrastructure/vendor escalation**. Every incident record should capture:

- User and affected asset
- Symptoms and business impact
- Priority and urgency
- Diagnostic steps and evidence
- Root cause (when established)
- Resolution and validation
- Preventive action / knowledge article
- Escalation owner and hand-off notes

## 7. Architecture principles

- Build and test in isolated lab networks; do not disrupt home or production networks.
- Do not change Intune enrollment, security policies, or device ownership without checking impact first.
- Use snapshots and backups before significant VM or domain changes.
- Do not let one broken platform block progress in unrelated workstreams.
- Distinguish **currently available**, **planned**, and **not yet validated** components in all documentation.
- Never claim a tool has been implemented merely because it appears in the target architecture.

## 8. Immediate next actions

1. Confirm the two Parallels Windows 11 VMs are accessible and still enrolled in Intune.
2. Capture their OS edition/build, device name, IP configuration, network mode, RAM and disk allocation.
3. Start with Intune device health/compliance and a basic Windows endpoint support ticket.
4. Separately assess whether the Dell-hosted Server 2016 VM can be repaired safely; if not, select a compatible AD DS platform.
5. Update this architecture and the project master record as each component moves from planned to tested.

## 9. Scope inventory

| Domain | Tools / technologies |
|---|---|
| Windows infrastructure | Windows Server, AD DS, DNS, DHCP, Group Policy |
| Endpoint management | Intune, SCCM / Configuration Manager, Jamf, SureMDM |
| Microsoft workplace | Microsoft 365, Teams, Exchange Online, Entra ID |
| Deployment | Windows Autopilot, SCCM imaging, WIM, DISM, WinPE, Windows ADK, PXE, task sequences |
| Operating systems | Windows 10/11, Windows Server, macOS, Linux |
| Productivity | Google Workspace, Slack, Teams |
| ITSM | ServiceNow, Jira Service Management |
| Documentation | Confluence, SOPs, knowledge base |
| Assets | Snipe-IT, hardware inventory and lifecycle |
| Networking | Cisco switching, VLANs, routing, wireless, DNS, DHCP |
| Security | FortiGate, firewall rules, VPN, MFA, BitLocker, Defender |
| Workplace | Printers, scanners, docks, monitors, meeting rooms, Smart Hands |
| Automation/cloud | PowerShell, Python, APIs, AWS |

---

**Status note:** This is a target architecture and phased plan. Component availability and compatibility must be verified before implementation.
