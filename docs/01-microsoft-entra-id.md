# 01. Microsoft Entra ID

## Objective

The goal of this part of the project was to set up a cloud-based identity management environment for a fictional company called DONLAB.

I created user accounts, organized them into security groups, assigned licenses and delegated administrative permissions to a dedicated helpdesk account. I also tested account suspension, reviewed authentication logs and joined a Windows 11 workstation to Microsoft Entra ID.

## 1.1 Tenant Configuration

I started by setting up a Microsoft Entra ID tenant for DONLAB and checking the available services and licensing options.

The environment uses Microsoft Entra ID Free and a Microsoft Intune trial subscription.

| Component | Configuration |
|---|---|
| Organization | DONLAB |
| Identity provider | Microsoft Entra ID |
| Entra ID license | Free |
| Device management | Microsoft Intune |
| Client operating system | Windows 11 |
| Virtualization | VMware Workstation |

The initial tenant overview shows five user accounts and four security groups.

![Microsoft Entra ID tenant overview](../screenshots/01-microsoft-entra-id/01-entra-tenant-overview.png)

I also checked the Intune tenant status to confirm that the subscription was active and Microsoft Intune was configured as the MDM authority.

![Microsoft Intune tenant status](../screenshots/01-microsoft-entra-id/02-intune-tenant-status.png)

## 1.2 User Management

I created a small organizational structure with three departments and a separate account for helpdesk operations.

| User | Department | Purpose |
|---|---|---|
| Kamil Jamroz | IT | Environment administration |
| Helpdesk Admin | IT | First-line support |
| Jan Nowak | IT | Workstation and application testing |
| Anna Kowalska | HR | Account lifecycle testing |
| Michał Wiśniewski | Finance | Password reset and access testing |

Using separate accounts allowed me to test administrative tasks from both the administrator's and the employee's perspective.

![Microsoft Entra ID user accounts](../screenshots/01-microsoft-entra-id/03-entra-user-management.png)

## 1.3 Security Groups

I created security groups for each department and an additional group for users whose devices would be managed through Intune.

All four groups use assigned membership.

| Group | Members | Purpose |
|---|---|---|
| SG-IT | Jan Nowak, Helpdesk Admin | IT department |
| SG-HR | Anna Kowalska | Human Resources |
| SG-Finance | Michał Wiśniewski | Finance department |
| SG-Intune | Jan Nowak | Intune policy assignments |

![Security groups in Microsoft Entra ID](../screenshots/01-microsoft-entra-id/04-entra-group-management.png)

I kept Intune assignments separate from departmental groups so that I could test new policies on selected users without affecting the entire department.

The screenshot below shows the direct members of the SG-IT group.

![SG-IT group membership](../screenshots/01-microsoft-entra-id/05-entra-group-membership.png)

## 1.4 License Assignment

I assigned a Microsoft Intune license to Jan Nowak through the Microsoft 365 admin center.

Jan's account was used to enroll the Windows 11 workstation and test device management policies.

After assigning the license, I checked the user's license details in Microsoft Entra ID.

| Property | Value |
|---|---|
| Product | Microsoft Intune |
| State | Active |
| Enabled services | 1/1 |
| Assignment path | Direct |

![Microsoft Intune license assigned to Jan Nowak](../screenshots/01-microsoft-entra-id/06-user-license-assignment.png)

## 1.5 Role-Based Access Control

I created a dedicated Helpdesk Admin account and assigned the built-in Helpdesk Administrator role.

The purpose was to give first-line support the permissions needed to handle common user password resets, while restricting other administrative functions.

![Helpdesk Administrator role assignment](../screenshots/01-microsoft-entra-id/07-helpdesk-role-assignment.png)

### Password Reset

To verify the assigned permissions, I signed in with the Helpdesk Admin account and reset the password for Michał Wiśniewski, a regular user from the Finance department.

The operation completed successfully and a temporary password was generated.

![Successful password reset by Helpdesk Administrator](../screenshots/01-microsoft-entra-id/08-helpdesk-password-reset-success.png)

### Permission Restrictions

While signed in as Helpdesk Admin, I also checked whether I could create a new internal user.

The Create new user option was unavailable, confirming that the account had limited administrative permissions.

![Restricted user creation permissions](../screenshots/01-microsoft-entra-id/09-helpdesk-permission-restriction.png)

| Administrative task | Test result |
|---|---|
| Reset a regular user's password | Allowed |
| Create a new internal user | Restricted |

## 1.6 Multi-Factor Authentication

I registered Microsoft Authenticator for both the main administrator account and the Helpdesk Admin account.

I used these accounts to test the additional verification step during sign-in.

The registration process and authentication details have been excluded from the screenshots for security reasons.

## 1.7 Audit Logs

After completing the password reset, I opened the Entra ID audit logs to verify that the operation had been recorded.

I located the event and checked which account performed the action, when it occurred and whether it was successful.

| Property | Value |
|---|---|
| Activity | Reset password (by admin) |
| Category | UserManagement |
| Initiated by | Helpdesk Admin |
| Status | Success |
| Status reason | Successfully completed reset |

![Password reset verification in Entra ID audit logs](../screenshots/01-microsoft-entra-id/10-entra-audit-log-verification.png)


## 1.8 Temporary Account Suspension

I used Anna Kowalska's account to simulate a situation where an employee's access had to be temporarily suspended.

I wanted to verify what the user would see during a sign-in attempt and how the event would appear in the administrative logs.

### Disabling the Account

I opened the user's properties in Microsoft Entra ID and disabled the account.

After saving the changes, I verified that the account status was set to Disabled.

![Disabled user account](../screenshots/01-microsoft-entra-id/01-user-account-disabled.png)

### Revoking Sign-In Sessions

I also used the Revoke sessions option to require reauthentication.

![Successful session revocation](../screenshots/01-microsoft-entra-id/02-user-session-revocation.png)

### Testing User Access

I attempted to sign in using Anna's account.

The sign-in was blocked and the user received a message advising her to contact the organization's support team.

![Blocked sign-in attempt](../screenshots/01-microsoft-entra-id/03-user-login-fail.png)

## 1.9 Sign-In Logs and Access Restoration

I opened the sign-in logs and located the failed authentication attempt.

The event contained the following information.

| Property | Value |
|---|---|
| User | Anna Kowalska |
| Status | Failure |
| Error code | 50057 |
| Failure reason | The user account is disabled |

![Failed sign-in event with error code 50057](../screenshots/01-microsoft-entra-id/04-blocked-user-sign-in-log.png)

The failure reason confirmed that the account had been disabled. This also showed how sign-in logs can help identify the cause of an access issue reported by a user.

### Restoring Access

I re-enabled Anna's account and repeated the sign-in test.

The authentication was successful, which I confirmed in the sign-in logs.

![Successful sign-in after restoring account access](../screenshots/01-microsoft-entra-id/05-user-access-restoration-sign-in.png)

| Test | Result |
|---|---|
| Disable user account | Successful |
| Revoke sign-in sessions | Successful |
| Sign in with a disabled account | Blocked |
| Identify the failure reason | Error 50057 |
| Re-enable user account | Successful |
| Sign in after restoring access | Successful |

## 1.10 Device Registration and Microsoft Entra Join

For device management testing, I prepared a Windows 11 Enterprise virtual machine in VMware Workstation.

| Property | Value |
|---|---|
| Device name | DONLAB-WIN11-01 |
| Operating system | Windows 11 Enterprise Evaluation |
| Assigned user | Jan Nowak |
| Management platform | Microsoft Intune |

### Initial Device Registration

The workstation was initially enrolled in Microsoft Intune through the Company Portal while Windows was using a local account.

When I checked the device in Microsoft Entra ID, its join type was Microsoft Entra registered.

![Microsoft Entra registered workstation](../screenshots/01-microsoft-entra-id/21-entra-registered-device.png)

At this stage, the workstation was managed through Intune, but the user was still signing in to Windows with a local account.

I wanted to configure a company workstation where employees could sign in directly with their organizational credentials.

### Local Administrator Settings

Before joining the workstation, I reviewed the local administrator settings in Microsoft Entra ID.

The intended configuration for DONLAB was to prevent employees from automatically receiving local administrator privileges when joining their devices.

I selected None for the following setting.

`Registering user is added as local administrator on the device during Microsoft Entra join`

![Local administrator restrictions in Microsoft Entra ID](../screenshots/01-microsoft-entra-id/22-entra-local-administrator-restrictions.png)

### Joining the Workstation

I disconnected the previous work account and device management enrollment.

While signed in with the local administrator account, I opened the following Windows settings.

**Settings → Accounts → Access work or school → Connect**

I selected **Join this device to Microsoft Entra ID** and authenticated using Jan Nowak's organizational account.

![Joining Windows 11 to Microsoft Entra ID](../screenshots/01-microsoft-entra-id/23-microsoft-entra-join.png)

After completing the process, I checked the connection details in Windows.

The workstation was connected to DONLAB's Entra ID.

![Microsoft Entra join confirmation in Windows settings](../screenshots/01-microsoft-entra-id/24-entra-join-confirmation.png)

## 1.11 Windows Sign-In and Local Permissions

I signed out of the local administrator account and selected Other user on the Windows sign-in screen.

I then signed in using Jan Nowak's organizational credentials and allowed Windows to create a new user profile.

### Verifying the Device Join

I opened Command Prompt and ran the following commands.

```cmd
hostname
whoami
dsregcmd /status
```

I checked the computer name, the current user and the device join status.

| Property | Result |
|---|---|
| Hostname | DONLAB-WIN11-01 |
| Current user | azuread\jannowak |
| AzureAdJoined | YES |
| EnterpriseJoined | NO |
| DomainJoined | NO |

![Microsoft Entra join verification using dsregcmd](../screenshots/01-microsoft-entra-id/25-entra-join-verification.png)

### Verifying Local Administrator Membership

I also checked the membership of the local Administrators group.

```cmd
net localgroup Administrators
```

The group contained two local accounts.

- Admin
- Administrator

Jan Nowak was not listed as a member of the local Administrators group.

![Local Administrators group membership verification](../screenshots/01-microsoft-entra-id/26-local-administrator-membership-verification.png)

## 1.12 Intune Enrollment and Final Device Verification

After joining the workstation to Microsoft Entra ID, I noticed that the MDM field in the device properties showed None.

The workstation was successfully joined to the organization, but it still needed to be enrolled in Intune again.

Since the lab was using Microsoft Entra ID Free, I completed the enrollment manually using the **Enroll only in device management** option in Windows settings.

I used Jan Nowak's account, which already had an active Intune license.

Once the enrollment was complete, I returned to Microsoft Entra ID and checked the device properties.

| Property | Final status |
|---|---|
| Device name | DONLAB-WIN11-01 |
| Enabled | Yes |
| Join type | Microsoft Entra joined |
| Owner | Jan Nowak |
| MDM | Microsoft Intune |
| Compliant | Yes |

![Microsoft Entra joined workstation managed by Intune](../screenshots/01-microsoft-entra-id/27-entra-joined-device.png)

The workstation was now joined to Microsoft Entra ID, managed through Intune and ready for further configuration.

## Summary

I configured a Microsoft Entra ID environment for DONLAB, tested delegated administrative permissions and verified account access changes through audit and sign-in logs. I also joined a Windows 11 workstation to the organization and enrolled it in Microsoft Intune for further device management.

