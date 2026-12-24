# 02. Microsoft Intune

## Objective

The goal of this part of the project was to centrally manage a Windows 11 workstation using Microsoft Intune.

I configured device compliance requirements, security settings and Windows updates, deployed applications and verified their installation on the workstation. I also delegated device management permissions to a dedicated helpdesk account and tested its administrative capabilities.

## 2.1 Device Enrollment

I used the Windows 11 virtual machine prepared in VMware Workstation and the organizational account created for Jan Nowak in the previous module.

| Property | Value |
|---|---|
| Device name | DONLAB-WIN11-01 |
| Operating system | Windows 11 |
| Primary user | Jan Nowak |
| Virtualization | VMware Workstation |
| Management platform | Microsoft Intune |

I initially enrolled the workstation using the Microsoft Company Portal application while signed in to Windows with a local administrator account.

Jan Nowak already had an active Microsoft Intune license assigned through the Microsoft 365 admin center.

![Company Portal device enrollment](../screenshots/02-microsoft-intune/01-intune-device-enrollment.png)

After completing the enrollment process, I checked whether the workstation was recognized by Company Portal and had access to company resources.

![Successful device enrollment in Company Portal](../screenshots/02-microsoft-intune/02-intune-device-enrollment01.png)

I then opened the Intune admin center to verify the device information, primary user and last check-in time.

![Enrolled Windows workstation in Microsoft Intune](../screenshots/02-microsoft-intune/03-intune-enrolled-device.png)

At this stage, the workstation was Microsoft Entra registered. Later in the project, I joined it to Microsoft Entra ID and completed the Intune enrollment again.

The changes to the device identity and enrollment process are documented in the [Microsoft Entra ID module](01-microsoft-entra-id.md).

## 2.2 Device Compliance Policies

I created a compliance policy to check whether the workstation met the basic security requirements established for DONLAB.

The policy was named **Endpoint Security Compliance**.

I focused on the security features that were available on the virtual machine.

| Setting | Requirement |
|---|---|
| Firewall | Require |
| Antivirus | Require |
| Microsoft Defender Antimalware | Require |
| Real-time protection | Require |

![Windows compliance policy configuration](../screenshots/02-microsoft-intune/03-windows-compliance-policy.png)

I assigned the policy to the SG-Intune security group, which contained Jan Nowak's account.

Devices that failed to meet the configured requirements were set to be marked as noncompliant immediately.

![Compliance policy assignment to SG-Intune](../screenshots/02-microsoft-intune/04-compliance-policy-assignment.png)

### Compliance Verification

After synchronizing the workstation, I checked the individual compliance settings in Intune.

All four requirements were reported as Compliant.

![Individual compliance settings verification](../screenshots/02-microsoft-intune/05-device-policy-verification.png)

During testing, I noticed that the device overview occasionally displayed an error even though all four individual settings were compliant.

I checked the detailed policy results and reviewed the device status again after subsequent synchronizations. The overview eventually reported both compliance policies as compliant.

This was one of the first situations where I encountered different results between the Intune summary dashboard and the detailed reports.

## 2.3 Device Configuration Profiles

### Automatic Screen Lock

I created a configuration profile to automatically lock the workstation after five minutes of inactivity.

The purpose was to reduce the risk of unauthorized access when an employee leaves their desk without manually locking the computer.

I used the Settings Catalog and configured the following setting under Local Policies Security Options.

| Property | Value |
|---|---|
| Profile name | Automatic Screen Lock |
| Platform | Windows |
| Profile type | Settings Catalog |
| Setting | Interactive Logon Machine Inactivity Limit |
| Value | 300 seconds |
| Assigned group | SG-Intune |

![Automatic screen lock configuration](../screenshots/02-microsoft-intune/06-automatic-screen-lock-configuration.png)

I assigned the profile to the same group used for the initial compliance policy.

![Automatic screen lock assignment](../screenshots/02-microsoft-intune/07-automatic-screen-lock-assignment.png)

### Deployment Verification

After the workstation synchronized with Intune, I checked the device configuration report.

The profile was reported as Succeeded.

![Automatic screen lock deployment status](../screenshots/02-microsoft-intune/08-screen-lock-deployment-status.png)

I also opened the Local Group Policy Editor on the workstation and checked the machine inactivity limit.

The configured value was 300 seconds as intended.

![Local verification of the machine inactivity limit](../screenshots/02-microsoft-intune/09-screen-lock-verification.png)

## 2.4 Windows Update Management

I created a Windows Update ring to control how updates were installed and when the workstation could restart.

For this scenario, I assumed that DONLAB operated across two shifts. I wanted to reduce interruptions during working hours while keeping a relatively short installation deadline for security updates.

### Update Ring Configuration

The update ring was named **Computers - Windows Update Ring**.

| Setting | Configuration |
|---|---|
| Microsoft product updates | Allow |
| Windows drivers | Allow |
| Quality update deferral | 0 days |
| Feature update deferral | 30 days |
| Feature update uninstall period | 10 days |
| Automatic update behavior | Auto install at maintenance time |
| Active hours | 08:00–23:00 |
| Pause Windows updates | Disabled |
| Check for Windows updates | Enabled |
| Quality update deadline | 3 days |
| Feature update deadline | 14 days |
| Grace period | 2 days |
| Auto reboot before deadline | Yes |

![Windows Update ring settings](../screenshots/02-microsoft-intune/10-windows-update-ring-settings.png)

I configured quality updates without a deferral period so that security fixes could be offered as soon as they became available.

Feature updates were deferred for 30 days to allow time for compatibility testing before introducing a new Windows version into the environment.

### Device Group

I created a separate security group for managed Windows workstations called SG-Windows-Computers.

This allowed me to assign applications and configuration settings directly to computers, independently of the users signing in to them.

![Windows workstation security group](../screenshots/02-microsoft-intune/11-windows-workstations-group.png)

### Deployment Verification

I checked the configuration report for DONLAB-WIN11-01 to confirm that the update ring had been applied successfully.

![Windows Update ring deployment status](../screenshots/02-microsoft-intune/12-windows-update-ring-deployment.png)

On the workstation, I opened Windows Update settings and verified that the option to pause updates was restricted.

Windows also displayed information about restart scheduling being managed by the organization.

![Windows Update settings on the managed workstation](../screenshots/02-microsoft-intune/13-windows-update-client-verification.png)

## 2.5 Microsoft Defender Antivirus

The compliance policy created earlier allowed me to check whether antivirus protection was active on the workstation.

I also wanted to manage the antivirus configuration centrally, so I created a dedicated Microsoft Defender Antivirus policy under Endpoint security.

The policy was named **Computers - Microsoft Defender Antivirus**.

The configuration covered the following areas.

- Real-time protection
- Behavior monitoring
- Archive scanning
- Script scanning
- Potentially unwanted application protection

I configured potentially unwanted applications to be blocked to reduce the likelihood of unwanted software being installed on company workstations.

![Microsoft Defender Antivirus policy configuration](../screenshots/02-microsoft-intune/14-defender-antivirus-policy.png)

### Deployment Verification

I reviewed the deployment status in Intune after assigning the policy to the managed environment.

![Microsoft Defender Antivirus deployment status](../screenshots/02-microsoft-intune/15-defender-antivirus-deployment.png)

I then checked the Defender configuration on the Windows workstation to verify the protection settings locally.

![Microsoft Defender Antivirus verification](../screenshots/02-microsoft-intune/16-defender-antivirus-vertification.png)

![Additional Microsoft Defender protection settings](../screenshots/02-microsoft-intune/16-defender-antivirus-vertification01.png)

## 2.6 MSI Application Deployment

The first application I deployed through Intune was 7-Zip.

I used the 64-bit MSI installer to test the deployment of a Windows line-of-business application.

### Application Configuration

| Property | Value |
|---|---|
| Application | 7-Zip 26.06 (x64 edition) |
| Installer | 7z2606-x64.msi |
| Publisher | Igor Pavlov |
| Install context | Device |

![7-Zip MSI application configuration](../screenshots/02-microsoft-intune/17-7zip-appliaction-configuration.png)

### Application Assignment

I assigned the application to SG-Windows-Computers using the Required assignment type.

The intention was to automatically install 7-Zip on company workstations without requiring employees to download or install the application themselves.

![7-Zip required application assignment](../screenshots/02-microsoft-intune/18-7zip-application-assignment.png)

### Installation Verification

I checked the Device install status report in Intune.

The application was reported as Installed on DONLAB-WIN11-01.

![7-Zip installation status in Intune](../screenshots/02-microsoft-intune/19-7zip-deployment-status.png)

I also opened Programs and Features on the workstation and launched 7-Zip to confirm that the application was available to the user.

![7-Zip installed and running on Windows 11](../screenshots/02-microsoft-intune/20-7zip-installation-verification.png)

## 2.7 Windows Firewall

I created a dedicated Windows Firewall policy to manage network protection and configure firewall logging across different network profiles.

The policy was named **Computers - Windows Firewall**.

I configured the Domain, Private and Public profiles so that the workstation would remain protected when connected to different networks.

### Firewall Configuration

| Setting | Domain | Private | Public |
|---|---|---|---|
| Firewall enabled | Yes | Yes | Yes |
| Default inbound action | Block | Block | Block |
| Default outbound action | Allow | Allow | Allow |
| Log dropped packets | Enabled | Enabled | Enabled |
| Log successful connections | Enabled | Enabled | Enabled |
| Maximum log size | 20 MB | 20 MB | 20 MB |

![Windows Firewall configuration and logging settings](../screenshots/02-microsoft-intune/21-firewall-policy-configuration.png)

### Firewall Logging

While configuring the policy, I reviewed Microsoft's recommendations for Windows Firewall logging.

Microsoft recommends allocating at least 20 MB to each log file and using separate files for individual network profiles.

I increased the maximum log size from 1,024 KB to 20,480 KB and configured three separate log files.

| Network profile | Log file |
|---|---|
| Domain | pfirewall_domain.log |
| Private | pfirewall_private.log |
| Public | pfirewall_public.log |

All three files were configured under the following directory.

```text
%systemroot%\system32\LogFiles\Firewall\
```

Keeping separate logs makes it easier to investigate network activity associated with a particular profile. Increasing the file size also reduces how frequently older entries are overwritten.

Reference: [Microsoft Learn – Configure Windows Firewall logging](https://learn.microsoft.com/en-us/windows/security/operating-system-security/network-security/windows-firewall/configure-logging)

### Policy Assignment

I assigned the firewall policy to SG-Windows-Computers.

![Windows Firewall policy assignment](../screenshots/02-microsoft-intune/22-firewall-policy-assignment.png)

### Deployment and Troubleshooting

After deploying the policy, I noticed that the individual firewall policy dashboard displayed zero devices across all deployment statuses.

The device configuration page also returned an error when I attempted to retrieve the configuration details.

To investigate this, I generated a separate report under **Reports → Device configuration**.

The report showed that all four configuration policies had been successfully deployed.

![Device configuration report showing successful policy deployments](../screenshots/02-microsoft-intune/23-firewall-policy-deployment.png)

### Local Verification with PowerShell

I wanted to confirm which firewall settings were actually in effect on the workstation.

I opened PowerShell with administrative privileges and ran the following command.

```powershell
Get-NetFirewallProfile -PolicyStore ActiveStore |
Format-List Name, Enabled, DefaultInboundAction, DefaultOutboundAction, LogAllowed, LogBlocked, LogMaxSizeKilobytes, LogFileName
```

The output confirmed that all three firewall profiles were enabled and used the expected inbound and outbound actions.

I also verified that logging was enabled, the maximum file size was set to 20,480 KB and each profile had its own log file.

![Effective Windows Firewall settings verified with PowerShell](../screenshots/02-microsoft-intune/24-firewall-policy-verification.png)

The results matched the configuration deployed through Intune, so I left the existing policy in place.

## 2.8 Win32 Application Deployment

After deploying 7-Zip using an MSI installer, I wanted to test an application that required additional packaging and installation configuration.

For this scenario, I used the 64-bit executable installer for Notepad++
### Preparing the Installation Package

I downloaded the [Microsoft Win32 Content Prep Tool](https://github.com/microsoft/Microsoft-Win32-Content-Prep-Tool) and prepared three directories on the computer used for administration.

| Directory | Purpose |
|---|---|
| Tools | Microsoft Win32 Content Prep Tool |
| Source | Notepad++ installation file |
| Output | Generated Intune package |

I ran the following command from the Tools directory.

```cmd
IntuneWinAppUtil.exe -c "..\Source" -s "npp.8.9.9.1.Installer.x64.exe" -o "..\Output"
```

The tool successfully generated the installation package.

```text
npp.8.9.9.1.Installer.x64.intunewin
```

![Successful creation of the Notepad++ Win32 package](../screenshots/02-microsoft-intune/25-win32-package-creation.png)

### Application Information

I added the generated package to Intune as a Windows app (Win32).

| Property | Value |
|---|---|
| Application name | Notepad++ 8.9.9.1 |
| Publisher | Don Ho |
| Architecture | x64 |
| Category | Productivity |
| Package format | .intunewin |

![Notepad++ application information](../screenshots/02-microsoft-intune/26-win32-application-information.png)

### Installation and Uninstallation Commands

I configured silent installation and uninstallation commands so that the application could be managed without requiring users to interact with the installer.

**Install command**

```cmd
npp.8.9.9.1.Installer.x64.exe /S
```

**Uninstall command**

```cmd
"C:\Program Files\Notepad++\uninstall.exe" /S
```

| Setting | Value |
|---|---|
| Install behavior | System |
| Installation time required | 60 minutes |
| Allow available uninstall | No |
| Device restart behavior | No specific action |

I selected the System installation context because Jan Nowak was using a standard Windows account. This allowed Intune to install the application without granting him local administrator privileges.

![Win32 application installation and uninstallation commands](../screenshots/02-microsoft-intune/27-win32-installation-commands.png)

### Application Requirements

I limited the deployment to 64-bit devices running Windows 11.

| Requirement | Value |
|---|---|
| Operating system architecture | x64 |
| Minimum operating system | Windows 11 21H2 |
| Additional hardware requirements | None |

### Detection Rules

I configured a file-based detection rule to check the installed version of Notepad++.

| Property | Value |
|---|---|
| Rule type | File |
| Path | `C:\Program Files\Notepad++` |
| File name | `notepad++.exe` |
| Detection method | String (version) |
| Operator | Greater than or equal to |
| Value | 8.9.9.1 |
| Associated with a 32-bit app on 64-bit clients | No |

Checking the file version allowed Intune to distinguish between an older installation and a version that already met the deployment requirement.

I used the Greater than or equal to operator so that a newer version would also satisfy the detection rule.

![Notepad++ file version detection rule](../screenshots/02-microsoft-intune/28-win32-detection-rules.png)

### Application Assignment

I assigned Notepad++ to SG-Windows-Computers as a required application.

| Setting | Value |
|---|---|
| Assignment type | Required |
| Assigned group | SG-Windows-Computers |
| Availability | As soon as possible |
| Installation deadline | As soon as possible |
| End user notifications | Show all toast notifications |
| Content download | Background |

![Notepad++ required assignment to Windows workstations](../screenshots/02-microsoft-intune/29-win32-application-assignment.png)

### Installation Verification

After the workstation received the application, the individual Device install status report was still empty.

I opened the device record in Intune and checked **All apps → Managed apps** instead.

Both applications were listed with the expected installation status.

| Application | Deployment method | Assignment | Status |
|---|---|---|---|
| 7-Zip 26.06 | MSI | Required | Installed |
| Notepad++ 8.9.9.1 | Win32 | Required | Installed |

![Managed applications installed on DONLAB-WIN11-01](../screenshots/02-microsoft-intune/30-win32-deployment-status.png)

I also checked Programs and Features on the workstation.

The installed version of Notepad++ was 8.9.9.1, which matched the version used in the detection rule. The Microsoft Intune Management Extension was also present on the workstation.

![Local verification of Notepad++ installation and version](../screenshots/02-microsoft-intune/31-win32-installation-verification.png)

## 2.9 Role-Based Access Control

In the Microsoft Entra ID module, I created a dedicated Helpdesk Admin account and delegated password reset permissions to it.

I wanted to extend the responsibilities of the same account to include basic workstation support in Microsoft Intune.

The scenario involved a helpdesk technician who needed to check the status of an employee's computer, review its configuration and initiate a device synchronization.

### Administrative Security Group

I created a new security group in Microsoft Entra ID called SG-Intune-Helpdesk and added the Helpdesk Admin account as its only member.

I used a dedicated administrative group because the existing SG-IT group also contained Jan Nowak, who did not require administrative access to Intune.

![Dedicated Intune helpdesk security group](../screenshots/02-microsoft-intune/32-intune-helpdesk-group.png)

### Reviewing the Help Desk Operator Role

Before assigning the role, I reviewed the permissions included in the built-in Help Desk Operator role.

Some of the permissions relevant to workstation support included the following.

| Permission | Purpose |
|---|---|
| Managed devices – Read | View managed device information |
| Device compliance policies – Read | Review compliance requirements |
| Device configurations – Read | Review existing configuration profiles |
| Sync devices | Initiate device synchronization |
| Collect diagnostics | Collect diagnostic information |
| Reboot now | Remotely restart a supported device |
| Audit data – Read | Review administrative activity |

I also noticed that the built-in role included more sensitive operations such as Retire and Wipe.

For a production environment, I would review whether first-line support staff actually need these permissions before assigning the role. A custom role could be used to restrict access further.

![Built-in Help Desk Operator permissions](../screenshots/02-microsoft-intune/33-intune-helpdesk-role-permissions.png)

### Role Assignment

I created a role assignment called **Helpdesk - Windows Workstations**.

| Property | Configuration |
|---|---|
| Role | Help Desk Operator |
| Assignment name | Helpdesk - Windows Workstations |
| Admin group | SG-Intune-Helpdesk |
| Scope group | SG-Windows-Computers |
| Scope tag | Default |

The administrative group determined which technicians received the role, while the scope group defined the workstations they were assigned to manage.

![Intune Help Desk Operator role assignment](../screenshots/02-microsoft-intune/34-intune-helpdesk-role-assignment.png)

### Testing Administrative Access

I opened a separate browser session and signed in to the Intune admin center using the Helpdesk Admin account.

Initially, some remote actions were unavailable. I reviewed the account's effective permissions and checked the role assignment again.

When I returned to the device overview, the Sync action was available.

I was able to open DONLAB-WIN11-01 and review its primary user, last check-in time, compliance status and configuration results.

| Property | Result |
|---|---|
| Device | DONLAB-WIN11-01 |
| Primary user | Jan Nowak |
| Management platform | Microsoft Intune |
| Compliance status | Compliant |
| Successful configuration policies | 4 |
| Compliant policies | 2 |

![Workstation accessed using the Helpdesk Admin account](../screenshots/02-microsoft-intune/35-intune-helpdesk-device-access.png)

### Device Synchronization

To test a typical helpdesk task, I initiated a remote synchronization of the workstation.

This is an action a technician might perform when an employee reports a missing application or a configuration change that has not yet appeared on their computer.

Intune accepted the synchronization request and displayed the Sync initiated notification.

![Device synchronization initiated by Helpdesk Admin](../screenshots/02-microsoft-intune/36-intune-helpdesk-device-sync.png)

The synchronization pane also displayed a partial success result for policy processing. I treated the submission of the remote action and the processing of individual policies as separate results.

### Audit Log Verification

I returned to the main administrator account and opened **Tenant administration → Audit logs**.

I located two device synchronization events initiated by the Helpdesk Admin account.

| Property | Value |
|---|---|
| Initiated by | Helpdesk Admin |
| Activity | syncDevice |
| Category | Device |
| Operation type | Action |
| Status | Success |

The audit logs confirmed that Intune had accepted the administrative actions performed by the delegated account.

![Device synchronization events in Intune audit logs](../screenshots/02-microsoft-intune/37-intune-helpdesk-audit-log.png)

### Testing Permission Restrictions

The final test was to check whether the Helpdesk Admin account could create a new device configuration policy.

I opened **Devices → Configuration** and expanded the Create menu.

The account could view the existing configuration profiles, but the New Policy option was disabled.

![Restricted configuration policy creation for Helpdesk Admin](../screenshots/02-microsoft-intune/38-intune-helpdesk-permission-restriction.png)

### RBAC Test Results

| Administrative task | Result |
|---|---|
| Access the assigned workstation | Allowed |
| Review device compliance status | Allowed |
| View existing configuration policies | Allowed |
| Initiate device synchronization | Allowed |
| Create a new configuration policy through the portal | Restricted |
| Verify delegated actions in audit logs | Successful |

## Summary

I used Microsoft Intune to manage a Windows 11 workstation, configure security and update policies, deploy MSI and Win32 applications and verify the results directly on the device. I also tested delegated helpdesk access, investigated differences between Intune reports and reviewed administrative activity through audit logs.
