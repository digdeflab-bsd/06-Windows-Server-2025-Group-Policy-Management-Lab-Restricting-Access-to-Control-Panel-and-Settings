# link a Group Policy Object (GPO) to user Organizational Units (OUs)
<div>
    <img src="https://img.shields.io/badge/YouTube-FF0000?style=for-the-badge&logo=youtube&logoColor=white" />
</div>

https://youtu.be/5DLpLwLmHNQ

## Short Summary
<div>
    <img src="https://img.shields.io/badge/Active_Directory-5E5E5E?style=for-the-badge&logo=microsoft&logoColor=white" />
</div>

In this lab, I demonstrated how to create, enable, and link a Group Policy Object (GPO) to user Organizational Units (OUs) in an Active Directory environment. The policy was configured to prevent users from accessing the Windows Control Panel and Settings application, allowing centralized management of user configuration settings. This type of policy is commonly used to reduce unauthorized system changes and maintain a consistent user environment.

## Goal

To restrict users from accessing Windows Control Panel and Settings by applying a Group Policy Object to designated user OUs.

## What I Did

1. Opened Group Policy Management.
2. Created a new Group Policy Object.
3. Configured the policy to prohibit access to Control Panel and PC Settings.
4. Enabled the policy.
5. Linked the GPO to the appropriate user Organizational Units.
6. Demonstrated how the policy is applied to users within the targeted OUs.
7. Verified that users affected by the policy could no longer access Control Panel and Settings.

## Tools and Technologies

* Windows Server 2025 lab environment
* Active Directory
* Group Policy Management Console (GPMC)
* Organizational Units (OUs)
* Group Policy Objects (GPOs)

## Key Technical Decisions

* Applied the policy through Group Policy rather than configuring individual user accounts.
* Linked the GPO to specific user OUs to target only the intended users.
* Used centralized policy management to enforce configuration restrictions consistently across the environment.

## Outcome

This lab demonstrated how Active Directory Group Policy can be used to centrally manage user restrictions and prevent access to system configuration interfaces such as Control Panel and Settings.

## Skills Demonstrated

* Active Directory administration
* Group Policy creation and management
* Organizational Unit administration
* User access control
* Windows environment configuration
* Centralized policy enforcement
