# Enterprise IT Operations Lab

## About this project

I've been building this lab to improve my practical experience across different areas of enterprise IT support and infrastructure.

The idea is to create a small enterprise environment where I can work through situations that IT teams deal with every day, rather than just learning individual tools without understanding how they fit together.

I'm using a fictional company called **Enterprise Foods GmbH**, with employees working across Berlin, Frankfurt, and remote locations.

I want this project to cover different parts of IT operations, including user account management, endpoint management, networking, asset tracking, security, service desk operations, and automation.

This is an ongoing project. I'm building it one area at a time, documenting what I actually do, and keeping track of what still needs work.

## What I'm building

The lab is planned around these areas:

- **Infrastructure and Active Directory:** Windows Server, Active Directory, DNS, DHCP, Group Policy, and user administration.
- **Microsoft workplace:** Microsoft 365, Microsoft Entra ID, and identity management.
- **Endpoint management:** Microsoft Intune, MDM, MAM, Windows Autopilot, and Configuration Manager (SCCM).
- **Networking and security:** Cisco networking, VLANs, routing, firewalls, VPNs, and endpoint security.
- **IT service management:** Incident management, service requests, change management, and SLA handling.
- **Asset management:** Snipe-IT, hardware inventory, device assignment, and employee offboarding.
- **Workplace support:** Printers, laptops, docking stations, monitors, and other end-user equipment.
- **Automation:** PowerShell, Python, and practical IT administration workflows.

These are the areas I want to develop within the project. Not every technology listed here has been implemented yet.

## Work completed so far

### 1. Active Directory Joiner-Mover-Leaver exercise

I worked through an employee lifecycle exercise using Windows Server 2016, Active Directory, and PowerShell.

I created a `JMLLab` organizational structure with department OUs and security groups. I then simulated employees joining the company, changing roles, and leaving.

The exercise covered eight fictional employee records:

- Four new accounts created.
- Two existing accounts updated.
- Two accounts disabled and moved into the Disabled Users OU.

I checked the final account status in Active Directory using PowerShell. Six accounts were enabled and two were disabled.

### 2. Snipe-IT asset management

I deployed Snipe-IT on an Ubuntu VPS using Docker and MariaDB.

For the exercise, I created a fictional employee record and registered a Dell laptop with the asset tag `EFG-LAP-001`.

I checked the laptop out to the employee and later processed its return as part of an offboarding scenario. After the check-in, the asset was no longer assigned to the employee and its status showed as Ready to Deploy.

This helped me look at the asset management side of offboarding, which is separate from disabling an employee's Active Directory account.

The Snipe-IT exercise is currently independent of my Active Directory lab. I haven't configured LDAP or LDAPS integration yet.

### 3. Enterprise architecture

I've also documented the wider architecture for Enterprise Foods GmbH. This gives me a reference point as I add more systems and practical exercises.

The architecture includes the planned infrastructure, endpoint management, networking, security, service management, and workplace support components.

## Project structure

The repository is organized by technical area so I can keep the documentation and evidence together as the project grows.

```text
Enterprise-IT-Operations-Lab/
│
├── 00_Project_Master_Record/
├── 01_Architecture/
├── 02_Infrastructure/
├── 03_Microsoft_365_Entra_Intune/
├── 04_SCCM_Autopilot_Imaging/
├── 05_Networking/
├── 06_Service_Management/
├── 07_Hardware_Printer_Smart_Hands/
├── 08_Automation_AI/
├── 09_Incident_Simulations/
└── 10_Portfolio_GitHub/
```

Some folders are still waiting for their first practical exercise. I'll add documentation and evidence as I work through them.

## What I want to work on next

My next steps include:

- Continue developing the Active Directory and PowerShell exercises.
- Rebuild the JML workflow as a reusable PowerShell script with proper logging and error handling.
- Explore secure connectivity between my local Active Directory lab and the VPS hosting Snipe-IT.
- Look into LDAP/LDAPS integration once the network setup is ready.
- Continue with Microsoft Intune and Windows Autopilot exercises.
- Build practical networking scenarios around Cisco, VLANs, and firewall configuration.
- Introduce a ticket management workflow and document realistic support incidents.
- Expand the asset management process to cover more of the employee lifecycle.

## A note about the environment

Enterprise Foods GmbH is a fictional company created for this project. The exercises use lab accounts and test data, not real company employee records.

Some activities have been completed and verified, while others are still part of the plan. I will document the actual implementation as I go rather than presenting planned work as completed work.

I'm using this project to keep improving my technical skills, build practical experience, and have something concrete to discuss when working with enterprise IT environments.