# Cloud Administration Lab

## Overview

This project documents the configuration and administration of a cloud-based IT environment using Microsoft Entra ID and Microsoft Intune.

I created a fictional organization called DONLAB to practice everyday administrative tasks, including managing employee accounts, assigning permissions, securing workstations and deploying software.

## Objectives

- Manage user accounts, security groups and licenses
- Delegate administrative permissions following the principle of least privilege
- Configure multi-factor authentication
- Manage employee access and investigate sign-in events
- Join Windows devices to Microsoft Entra ID
- Enroll and manage Windows workstations using Microsoft Intune
- Configure compliance and security policies
- Manage Windows updates and application deployment

## Lab Environment

| Component | Technology |
|---|---|
| Identity Management | Microsoft Entra ID Free |
| Endpoint Management | Microsoft Intune (Trial) |
| Operating System | Windows 11 |
| Virtualization | VMware Workstation |
| Organization | DONLAB |

## Project Documentation

### [01 - Microsoft Entra ID Administration](docs/01-microsoft-entra-id.md)

- Tenant configuration
- User and security group management
- License assignment
- Administrative roles and permissions
- Multi-factor authentication
- Account suspension and access restoration
- Audit and sign-in log analysis
- Microsoft Entra Join
- Local administrator restrictions

### [02 - Microsoft Intune and Endpoint Management](docs/02-microsoft-intune.md)

- Device enrollment
- Compliance policies
- Configuration profiles
- Windows Update management
- Microsoft Defender Antivirus configuration
- Application deployment
