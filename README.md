# Active-Directory-Home-Lab

This project demonstrates the deployment of a basic Active Directory home lab using:

- Windows Server 2022 Domain Controller
- Windows 11 Client VM
- Oracle VirtualBox
- Active Directory Domain Services (AD DS)
- DNS
- Organizational Units (OUs)
- Security Groups
- Domain User Management
- Domain Join Operations
- Static IP Configuration

The goal of this lab was to simulate a small enterprise Windows environment and practice foundational system administration tasks commonly performed in IT support, system administration, and cybersecurity roles.


# Technologies Used

- Windows Server 2022
- Windows 11 Enterprise Evaluation
- Oracle VirtualBox
- Active Directory Users and Computers
- DNS
- Command Prompt
- Windows Networking

# Network Configuration

| Device | IP Address | Role |
|---|---|---|
| DC01 | 192.168.1.10 | Domain Controller + DNS |
| CLIENT01 | 192.168.1.20 | Domain Client |

Subnet Mask:
```text
255.255.255.0
````

DNS Server:

```text
192.168.1.10
```

# Lab Objectives

* Install Windows Server 2022
* Configure a static IP on the domain controller
* Install Active Directory Domain Services
* Promote server to Domain Controller
* Create Active Directory domain
* Create Organizational Units (OUs)
* Create security groups
* Create standard users
* Create admin user
* Install Windows 11 client VM
* Configure client networking
* Join client to domain
* Authenticate with domain user accounts

# Phase 1 — Windows Server 2022 Installation

Installed Windows Server 2022 in Oracle VirtualBox.

Configured:

* VM resources
* Networking
* Hostname
* Static IP addressing

# Screenshots

Server Installation

<img width="640" height="477" alt="server selection screen " src="https://github.com/user-attachments/assets/6af1be1a-3995-4bed-80ed-0f7f2d5472b6" />
<img width="616" height="457" alt="Microsost server setup screen " src="https://github.com/user-attachments/assets/ebef62c7-6455-42b7-ba38-7c7082392f18" />


Static IP Configuration

<img width="399" height="389" alt="ipconfig" src="https://github.com/user-attachments/assets/4e00a5ef-e904-4c75-a06e-b5ecb53743dc" />

ipconfig Verification

<img width="1036" height="650" alt="server destination" src="https://github.com/user-attachments/assets/2cba179b-ef28-4d2e-b84b-14975c0c8b02" />


# Phase 2 — Active Directory Installation

Installed:

* Active Directory Domain Services
* DNS Server Role

Promoted the server to a domain controller.

Domain created:

```text
zaylab.local
```

## Screenshots

AD DS Installation

<img width="1034" height="648" alt="installation complete" src="https://github.com/user-attachments/assets/12769ae7-176c-4e47-9044-e8e5815523ce" />


Domain Promotion

<img width="759" height="552" alt="dcconfig" src="https://github.com/user-attachments/assets/553931c7-c075-4dfb-b2d5-99b8286c765c" />

<img width="759" height="547" alt="prerequisitescheck" src="https://github.com/user-attachments/assets/5df16046-4ab3-4a41-b702-36a975e715b5" />


Successful Deployment

<img width="1034" height="651" alt="successful deployment" src="https://github.com/user-attachments/assets/84b22484-a66e-4b12-a438-af94c8069b4f" />

# Phase 3 — Organizational Units and Groups

Created custom Organizational Units:

* Employees
* Admins
* Workstations
* Servers

Created security groups:

* Employees_Standard
* IT_Admins

## Screenshots

OU Creation

<img width="750" height="525" alt="added ous" src="https://github.com/user-attachments/assets/c9fd9e71-a2c3-4eb1-b923-fe4805465ad9" />


Groups Created

<img width="683" height="528" alt="created groups" src="https://github.com/user-attachments/assets/070ddfc0-c429-4610-9699-3dde50a15f71" />

# Phase 4 — User Creation and Group Assignment

Created:

* Standard users
* Administrative users

Assigned users to appropriate security groups.

## Users Created

| User          | Role             |
| ------------- | ---------------- |
| John Smith    | Standard User    |
| Mike Davis    | Standard User    |
| Sarah Johnson | Standard User    |
| Zay Admin     | IT Administrator |

## Screenshots

Employee Users

<img width="686" height="528" alt="employees created" src="https://github.com/user-attachments/assets/77a334b1-6287-4299-b023-4f024ba70bb0" />


Admin User

<img width="685" height="526" alt="admin user created" src="https://github.com/user-attachments/assets/b0379df0-ff25-4895-bf83-46322fe545ab" />


Group Membership

<img width="400" height="455" alt="hrgroup" src="https://github.com/user-attachments/assets/1455a58b-f050-4940-8f33-55be12e6a840" />

<img width="1062" height="626" alt="Screenshot 2026-05-08 121346" src="https://github.com/user-attachments/assets/df0c7d98-7c64-41d5-ae9c-d4077b05aa82" />

<img width="1064" height="628" alt="Screenshot 2026-05-08 121533" src="https://github.com/user-attachments/assets/9e8fc6fc-cd82-4114-a8f2-01f6797dba06" />


# Phase 5 — Windows 11 Client Deployment

Installed Windows 11 Enterprise Evaluation in VirtualBox.

Configured:

* VM resources
* Network adapter
* Static IP
* DNS settings

## Screenshots

Windows 11 Installation

<img width="859" height="677" alt="Screenshot 2026-05-08 130833" src="https://github.com/user-attachments/assets/431294e0-d17a-489d-87fb-6de73cd79c71" />

<img width="946" height="672" alt="Screenshot 2026-05-08 141625" src="https://github.com/user-attachments/assets/cf095002-c7f7-42f5-b771-340147dd96e5" />


### CLIENT01 Network Settings

<img width="1130" height="694" alt="Screenshot 2026-05-08 145612" src="https://github.com/user-attachments/assets/994c9f70-44f8-4159-8b83-5f92c65f5b02" />

# Phase 6 — Domain Join

Joined CLIENT01 to:

```text
zaylab.local
```

Verified:

* Domain authentication
* DNS communication
* Active Directory computer object creation

## Screenshots

Domain Join Success

<img width="1132" height="694" alt="Screenshot 2026-05-08 150139" src="https://github.com/user-attachments/assets/9c812d32-6cf9-4faa-8381-c9f7b8412a3b" />

Domain User Login

<img width="1130" height="689" alt="Screenshot 2026-05-08 151210" src="https://github.com/user-attachments/assets/f4a0aaaa-e8ca-426e-8081-24920ba92328" />


whoami Verification

<img width="1131" height="691" alt="Screenshot 2026-05-08 151403" src="https://github.com/user-attachments/assets/356da6bf-adbe-40af-a826-23950f5fb4d6" />


Computer Object in AD in DC01

<img width="683" height="525" alt="Screenshot 2026-05-08 151539" src="https://github.com/user-attachments/assets/19845e3a-a52c-4732-b7de-b25abfdba8ca" />


# Skills Demonstrated

* Windows Server administration
* Active Directory administration
* DNS configuration
* Static IP addressing
* Virtualization
* Domain management
* User and group management
* Windows networking
* Troubleshooting
* Documentation

# Troubleshooting Performed

## Issue: CLIENT01 Unable to Reach Domain

### Resolution

* Verified DNS settings
* Configured static IP
* Confirmed VirtualBox adapter settings
* Tested connectivity with:

```bash
ping 192.168.1.10
```

## Issue: Windows 11 Installation Delays

### Resolution

* Disabled update process during installation
* Reconfigured VM networking
* Restarted VirtualBox VM

# Lessons Learned

* DNS configuration is critical for Active Directory environments
* Static IP assignment is required for stable domain controller operations
* VirtualBox networking modes directly impact VM communication
* Domain authentication depends heavily on correct DNS configuration
* Documentation and screenshots are essential for reproducibility

# Final Result

Successfully built a functioning Active Directory home lab environment with:

* Centralized authentication
* Domain-joined Windows workstation
* Organizational Units
* Security groups
* Domain user login capability

This project simulates core enterprise Windows administration tasks and provides foundational experience relevant to:

* Help Desk
* System Administration
* SOC Operations
* Cybersecurity
* Blue Team environments

# Future Improvements

* Group Policy Objects (GPOs)
* Shared folders and permissions
* Additional domain clients
* DHCP server deployment
* SIEM integration
* PowerShell automation
* Windows event log monitoring
* Vulnerability scanning
