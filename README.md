# ActiveDirectLab
This project simulates a basic Active Directory environment using local virtualization and PowerShell. It demonstrates user provisioning, OU design, and Group Policy simulation — all without relying on remote desktop access.

*Tools Used*
- Hyper-V or VirtualBox(local VM Access)
- Windows Server 2022
- Windows 10 client VM
- PowerShell
- LGPO tool
-----
*Lab Objectives*
 - Install and configure Active Directory Domain Services(AD DS )
 - Create and manage users, groups, and organizational units
 - Apply and simulate Group policies
- Test login scenarios and document permission outcomes
- ---- 
## Setup Instructions
  
  ### Step 1: VM Configuration
  - Create a Windows Server VM
  - Enable AD DS and DNS roles
  - Promote to Domain Controller / Server Manager
  - Create a Windows 10 client VM and join it to the domain

### Step 2 OU and User Creation 
- Create OUs: 'IT', 'HR', 'Sales'
- Use PowerShell to Bulk-create users and assign them to OUs

### Step 3
