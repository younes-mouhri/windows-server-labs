# 01 — Active Directory Infrastructure

## Overview

This project documents the deployment and administration of a Windows Server domain environment using VMware Workstation.

The infrastructure was independently rebuilt while preparing for my Windows Server practical lab examination at Centennial College.

The objective was to configure a functional domain environment integrating Active Directory Domain Services (AD DS), DNS, DHCP, Group Policy, file sharing, IIS web services, Remote Desktop, and Windows Server Update Services (WSUS).

Unlike isolated configuration exercises, this lab focuses on how these services work together to provide centralized administration, authentication, network services, and resource access.

**Status:** Completed — Core domain services, client connectivity, Group Policy, file sharing, and remote administration verified.

**Environment:** VMware Workstation, Windows Server 2019, Windows 10  
**Course:** CNET 202 — Windows Server  
**Institution:** Centennial College

---

## Technologies

- Windows Server 2019 and Windows 10
- VMware Workstation — Host-only networking
- Active Directory Domain Services (AD DS)
- DNS and DHCP Server
- Group Policy Management (GPO)
- Active Directory Users and Computers (ADUC)
- Windows file sharing — SMB and NTFS permissions
- Internet Information Services (IIS)
- Remote Desktop Protocol (RDP)
- Windows Server Update Services (WSUS)
- Windows PowerShell

---

## Network Topology

The virtual infrastructure consists of one Windows Server domain controller and one Windows 10 client connected through an isolated VMware host-only network.

![Windows Server Infrastructure Topology](topology/network-topology.png)

**Network design:**

- DC01 provides Active Directory, DNS, DHCP, and IIS services.
- CLIENT01 is joined to the `exam.local` domain.
- VMware VMnet1 provides connectivity between both virtual machines.
- DC01 uses a static IPv4 address.
- CLIENT01 receives its IPv4 configuration through DHCP.
- Group Policy provides centralized configuration management.
- Shared folders provide network-accessible resources.
- RDP enables authorized remote administration.
- WSUS provides an internal Windows update management service.

### Lab Environment

| Component | Configuration |
|---|---|
| Domain controller | DC01 |
| Server operating system | Windows Server 2019 |
| Client | CLIENT01 |
| Client operating system | Windows 10 |
| Active Directory domain | exam.local |
| NetBIOS name | EXAM |
| Domain functional level | Windows Server 2016 |
| Virtualization | VMware Workstation |
| Virtual network | VMnet1 — Host-only |
| Network | 192.168.50.0/24 |
| Domain controller IPv4 | 192.168.50.10/24 |
| Client IPv4 | 192.168.50.160/24 (DHCP) |
| DNS server | 192.168.50.10 |

VMware's built-in DHCP service was disabled on VMnet1 to allow the Windows Server DHCP role to manage client addressing.

---

## Windows Server Roles

DC01 was configured with multiple server roles to support the domain infrastructure.

### Installed Roles

| Role | Purpose |
|---|---|
| Active Directory Domain Services | Centralized identity and domain management |
| DNS Server | Domain and hostname resolution |
| DHCP Server | Automatic IPv4 address assignment |
| File and Storage Services | Server storage and file services |
| Web Server (IIS) | Internal HTTP web services |
| Windows Server Update Services | Centralized Windows update management |

### Role Verification

Installed roles were verified using PowerShell:

```powershell
Get-WindowsFeature |
    Where-Object { $_.Installed -and $_.FeatureType -eq 'Role' } |
    Select-Object DisplayName, Name, InstallState |
    Format-Table -AutoSize
```

All six roles appeared with the `Installed` status.

![Windows Server Roles](screenshots/04-server-roles.png)

---

## Active Directory Domain Services

### Domain Configuration

DC01 was promoted to a domain controller for the `exam.local` forest.

The deployment involved:

- Configuring static IPv4 addressing
- Installing Active Directory Domain Services
- Installing DNS Server
- Promoting DC01 to a domain controller
- Creating the `exam.local` domain
- Joining CLIENT01 to the domain
- Configuring users, groups, and organizational units

### Domain Verification

The Active Directory domain was inspected using:

```powershell
Get-ADDomain
```

The output confirmed:

| Property | Result |
|---|---|
| Domain | exam.local |
| Forest | exam.local |
| NetBIOS name | EXAM |
| Domain controller | DC01.exam.local |
| Domain functional level | Windows2016Domain |
| Infrastructure Master | DC01.exam.local |
| PDC Emulator | DC01.exam.local |
| RID Master | DC01.exam.local |

The Windows Server 2016 functional level represents the domain's compatibility level, not the installed server operating system.

---

## Active Directory Administration

Domain resources were managed using Active Directory Users and Computers (ADUC).

### Organizational Unit Structure

Four custom organizational units were created:

| OU | Purpose |
|---|---|
| Management | Management department resources |
| IT | IT department resources |
| Finance | Finance department users and computers |
| Support | Support department resources |

The organizational units were verified using:

```powershell
Get-ADOrganizationalUnit -Filter * |
    Select-Object Name, DistinguishedName
```

### Computer Management

Domain computer objects were inspected using:

```powershell
Get-ADComputer -Filter * |
    Select-Object Name, DistinguishedName
```

The results confirmed:

| Computer | Organizational Unit |
|---|---|
| DC01 | Domain Controllers |
| CLIENT01 | Finance |

### Finance OU

The Finance OU contains:

- `CLIENT01` — Domain computer
- `Finance01` — Domain user
- `Finance02` — Domain user
- `Finance_SG` — Security group

These objects demonstrate how Active Directory can organize users, groups, and computers within a department.

**Active Directory Structure**

![Active Directory OU Structure](screenshots/03-active-directory-structure.png)

Additional administration exercises included creating users and security groups, managing group membership, and practicing administrative delegation.

---

## DNS Configuration

DNS was configured to support Active Directory services and internal hostname resolution.

DC01 provides DNS services for the `exam.local` domain.

### DNS Verification

Name resolution was tested from CLIENT01 using:

```powershell
Resolve-DnsName DC01.exam.local
Resolve-DnsName www.exam.local
```

### Results

| DNS Query | Record Type | Result |
|---|---|---|
| DC01.exam.local | A | 192.168.50.10 |
| DC01.exam.local | AAAA | Link-local IPv6 address |
| www.exam.local | CNAME | web.exam.local |
| web.exam.local | A | 192.168.50.10 |

The internal web service uses a DNS alias:

```text
www.exam.local
       |
     CNAME
       |
       v
web.exam.local
       |
       A
       |
       v
192.168.50.10
```

This configuration allows clients to access the internal web service through `www.exam.local` without using the server's IPv4 address directly.

### DNS Verification Screenshot

![DNS Resolution Verification](screenshots/06-dns-verification.png)

Both hostname queries resolved successfully from CLIENT01.

---

## DHCP Configuration

DC01 was configured as a DHCPv4 server to automatically provide network settings to client computers.

### DHCP Scope

| Parameter | Configuration |
|---|---|
| Scope name | EXAM-SCOPE |
| Network | 192.168.50.0/24 |
| Start address | 192.168.50.160 |
| End address | 192.168.50.190 |
| Subnet mask | 255.255.255.0 |
| DNS server | 192.168.50.10 |
| Scope state | Active |

### DHCP Verification

The scope configuration was verified using:

```powershell
Get-DhcpServerv4Scope |
    Select-Object ScopeId, Name, StartRange, EndRange, SubnetMask, State
```

Active DHCP leases were inspected using:

```powershell
Get-DhcpServerv4Lease -ScopeId 192.168.50.0 |
    Select-Object IPAddress, HostName, AddressState
```

### Results

| Client | Assigned IPv4 | Lease State |
|---|---|---|
| CLIENT01.exam.local | 192.168.50.160 | Active |

The output confirmed that:

- The DHCP scope was active.
- The configured range was `192.168.50.160–192.168.50.190`.
- CLIENT01 had an active lease.
- The assigned IPv4 address matched the lab's addressing plan.

### DHCP Scope and Lease Verification

![DHCP Configuration and Active Lease](screenshots/05-dhcp-configuration.png)

This demonstrated successful DHCP address allocation to a domain-joined client.

---

## Group Policy Management

Group Policy was used to centrally manage configurations for domain users and computers.

The environment includes department-specific Group Policy Objects and a policy for WSUS configuration.

### GPO Configuration

| GPO | Scope |
|---|---|
| Management_GP | Management OU |
| Finance_Policy | Finance OU |
| WSUS_Policy | Domain-level and Finance OU links |
| Default Domain Policy | Domain level |

### GPO Inheritance

Policy inheritance was inspected using:

```powershell
Get-GPInheritance -Target "OU=Finance,DC=exam,DC=local"

Get-GPInheritance -Target "OU=Management,DC=exam,DC=local"
```

The results confirmed that:

- `Finance_Policy` was directly linked to the Finance OU.
- `Management_GP` was directly linked to the Management OU.
- `WSUS_Policy` was linked directly to Finance and inherited from a parent container.
- Both OUs inherited the Default Domain Policy.
- Group Policy inheritance was not blocked.

### Client-Side Verification

To verify actual policy processing, the following commands were executed on CLIENT01:

```powershell
gpupdate /force
gpresult /r
```

Both computer and user policy updates completed successfully.

CLIENT01 was located in the Finance OU and reported these applied computer GPOs:

- `Finance_Policy`
- `WSUS_Policy`
- `Default Domain Policy`

### Group Policy Verification Screenshot

![CLIENT01 Group Policy Verification](screenshots/01-gpo-client-verification.png)

The output confirmed successful client-side Group Policy processing.

**Note:** A GPO appearing in `gpresult` confirms that Windows processed the policy. It does not independently confirm that every configured setting achieved its intended result.

---

## File Sharing and Permissions

A shared network folder was configured on DC01 to practice Windows Server file administration and domain-based resource access.

### Shared Resource

| Resource | Configuration |
|---|---|
| Local directory | `E:\Management` |
| Network share | `\\DC01\Management` |
| Client | CLIENT01 |
| Access tested with | Domain Administrator and User1 |

The exercises covered:

- Creating shared folders
- Configuring SMB share permissions
- Configuring NTFS permissions
- Accessing network resources using UNC paths
- Verifying access using domain accounts

### SMB Share and NTFS Permissions

The Management share was configured with separate SMB and NTFS permissions.

| Security Principal | Share Permission | NTFS Permission |
|---|---|---|
| EXAM\Group1 | Change | Full Control |
| EXAM\Enterprise Admins | Full | Not explicitly assigned |
| BUILTIN\Administrators | Not explicitly assigned | Full Control |
| NT AUTHORITY\SYSTEM | — | Full Control |
| CREATOR OWNER | — | Full Control |

Permissions were inspected using:

```powershell
Get-SmbShareAccess -Name Management

Get-Acl "E:\Management" |
    Select-Object -ExpandProperty Access |
    Format-Table IdentityReference, FileSystemRights, AccessControlType, IsInherited -AutoSize
```

**Share and NTFS Permission Verification**

![Share and NTFS Permissions](screenshots/08-share-ntfs-permissions.png)

When accessing a network share, both SMB and NTFS permissions influence the effective access granted to a user.

For Group1, the SMB Change permission limits network access even though the group has NTFS Full Control.

### Shared Folder Access Verification

Shared-folder access was tested from CLIENT01 using:

```powershell
Test-Path "\\DC01\Management"

Get-ChildItem "\\DC01\Management"
```

The initial test was performed using the domain Administrator account.

A second test was completed using `EXAM\User1`, a regular domain user.

**Results:**

| Test | Result |
|---|---|
| Network share reachable | Successful |
| `Test-Path` | True |
| Directory listing | Successful |
| Folder `boss` visible | Confirmed |
| Standard domain user read/list access | Verified |

**CLIENT01 — Shared Folder Access as User1**

![Shared Folder Access as User1](screenshots/02-shared-folder-user-access.png)

### Read/Write Verification

File operations were tested from CLIENT01 using the standard domain account User1.

The following PowerShell commands were executed:

```powershell
$testFile = "\\DC01\Management\permission-test.txt"

"Permission test" | Set-Content -Path $testFile
Get-Content -Path $testFile
Remove-Item -Path $testFile
```

The test successfully created, read, and deleted the temporary file.

**Shared Folder Write Verification**

![Shared Folder Write Verification](screenshots/09-share-write-verification.png)

This confirmed that User1 could perform basic file operations through the network share.

Access restrictions for unauthorized users were not tested.

---

## IIS Web Services

Internet Information Services (IIS) was installed on DC01 to provide an internal HTTP web service.

The internal website was made accessible using:

```text
http://www.exam.local
```

DNS was configured with a CNAME record pointing `www.exam.local` to `web.exam.local`, which resolves to `192.168.50.10`.

### Client Connectivity Verification

The website was accessed from CLIENT01 while logged in as the domain user `EXAM\User1`.

The browser successfully displayed the hosted **Hello World!** webpage.

### IIS Verification Screenshot

![IIS Website Access from CLIENT01](screenshots/07-iis-client-connectivity.png)

This demonstrated:

- Successful DNS-based access to the web server
- HTTP communication between CLIENT01 and DC01
- A functional internal IIS-hosted webpage
- Access from a domain-joined Windows client

The website uses HTTP for demonstration purposes. HTTPS was not configured for this internal lab.

---

## Remote Desktop Administration

Remote Desktop Protocol (RDP) was configured to support remote administration of DC01 from CLIENT01.

### RDP Configuration

Remote Desktop was initially disabled on DC01.

The configuration was inspected using:

```powershell
Get-ItemProperty `
    'HKLM:\SYSTEM\CurrentControlSet\Control\Terminal Server' |
    Select-Object fDenyTSConnections
```

The initial value of `fDenyTSConnections` was `1`, indicating that Remote Desktop connections were disabled.

RDP was subsequently enabled in the isolated lab environment, and the relevant Windows Firewall rules were configured.

### Connectivity and Authorization Verification

Remote Desktop Connection was launched from CLIENT01:

```powershell
mstsc
```

The target server was:

```text
DC01.exam.local
```

An initial connection attempt using the standard domain account `EXAM\User1` was denied because the account was not authorized for remote login.

A subsequent connection using an authorized domain administrator account succeeded.

### RDP Verification

![Remote Desktop Connectivity](screenshots/10-rdp-connectivity.png)

The successful session displayed DC01's Server Manager through Remote Desktop.

This demonstrated:

- Remote administration of Windows Server
- Successful client-to-server RDP connectivity
- The distinction between network connectivity and user authorization
- Restricted access for a standard domain user

Remote Desktop access to domain controllers should be restricted to authorized administrators.

---

## Windows Server Update Services

Windows Server Update Services (WSUS) was installed on DC01 to explore centralized Windows update management.

The environment includes a Group Policy Object named `WSUS_Policy` to configure Windows Update settings on domain clients.

### Server Verification

PowerShell was used to verify the WSUS and IIS services:

```powershell
Get-Service WsusService, W3SVC |
    Select-Object Name, Status, StartType
```

Both services were running with the `Automatic` startup type.

The WSUS administration interface was also checked using:

```powershell
Get-WsusServer
```

The command successfully connected to the local WSUS server, returning `DC01`.

**WSUS Server Verification**

![WSUS Server Verification](screenshots/11-wsus-server-verification.png)

### Group Policy Configuration

The `WSUS_Policy` GPO was configured using Group Policy Management.

The following settings were enabled:

- Configure Automatic Updates
- Specify intranet Microsoft update service location

Both the update detection server and statistics server were configured as:

```text
http://DC01.exam.local:8530
```

The GPO was successfully applied to CLIENT01.

### Client Configuration Verification

The effective Windows Update policy settings were inspected on CLIENT01 using:

```powershell
$path = "HKLM:\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate"

Get-ItemProperty -Path $path |
    Format-List WUServer, WUStatusServer
```

The client configuration confirmed:

| Setting | Value |
|---|---|
| WUServer | http://DC01.exam.local:8530 |
| WUStatusServer | http://DC01.exam.local:8530 |
| UseWUServer | 1 |

**WSUS Client Configuration**

![WSUS Client Configuration](screenshots/12-wsus-client-configuration.png)

### Network Connectivity Verification

Connectivity between CLIENT01 and DC01's WSUS service port was tested using:

```powershell
Test-NetConnection DC01.exam.local -Port 8530
```

The result confirmed:

```text
RemoteAddress    : 192.168.50.10
RemotePort       : 8530
SourceAddress    : 192.168.50.160
TcpTestSucceeded : True
```

This verified that CLIENT01 could establish a TCP connection to DC01 on port 8530.

### Verification Scope

The following WSUS components were verified:

- WSUS role installed
- WSUS and IIS services running
- WSUS administration interface accessible
- WSUS Group Policy configured and applied
- Client registry settings correctly populated
- TCP connectivity to the WSUS server

**Update synchronization, client reporting, and update deployment were not independently tested.**

---

## Verification Summary

| Task | Result |
|---|---|
| Windows Server role installation | Verified |
| Active Directory domain deployment | Verified |
| Domain controller configuration | Verified |
| Domain OU structure | Verified |
| Domain user and security group objects | Verified |
| CLIENT01 domain membership | Verified |
| CLIENT01 placement in Finance OU | Verified |
| DHCP scope configuration | Verified |
| DHCP address assignment | Verified |
| DNS hostname resolution | Verified |
| DNS CNAME resolution | Verified |
| Group Policy links and inheritance | Verified |
| Finance Group Policy application | Verified |
| WSUS Group Policy application | Verified |
| Shared-folder access as Administrator | Successful |
| Shared-folder access as User1 | Successful |
| Standard user file creation, reading, and deletion | Successful |
| SMB share permissions | Verified |
| NTFS permissions | Verified |
| IIS website access from CLIENT01 | Successful |
| RDP connection as authorized administrator | Successful |
| RDP access denied for standard user | Verified |
| WSUS services and administration interface | Verified |
| WSUS client configuration | Verified |
| WSUS TCP port 8530 connectivity | Successful |

---

## Troubleshooting & Lessons Learned

### Network Configuration

Configuring an isolated VMware network required consistent IPv4 addressing and DNS settings between the domain controller and client.

Correct DNS configuration was especially important for Active Directory communication.

### DHCP Conflicts

VMware's built-in DHCP service was disabled so Windows Server could manage IPv4 address allocation within the host-only network.

This prevented two DHCP services from competing to assign client addresses.

### Active Directory Organization

Organizational units provided a way to organize users, groups, and computers into departments.

The Finance OU demonstrated how a computer object can be placed within a department and targeted by corresponding Group Policies.

### Group Policy Verification

Creating and linking a GPO does not automatically prove that it is applied successfully.

Using `gpupdate /force` and `gpresult /r` provided evidence of actual policy processing on CLIENT01.

### Group Policy Inheritance

Policies linked at higher levels of the Active Directory hierarchy can be inherited by organizational units.

Examining the Finance OU demonstrated how department-level and domain-level policies interact.

### Shared Folder Permissions

Both SMB share permissions and NTFS permissions influence access to network resources.

Testing the Management share using User1 confirmed that a standard domain account could successfully create, read, and delete files.

### Remote Desktop Authorization

The initial RDP connection attempt using User1 was denied because the account lacked remote login permissions.

Connecting with an authorized administrator account demonstrated the difference between network connectivity and user authorization.

### WSUS Configuration and Verification

WSUS troubleshooting demonstrated the importance of checking more than the presence of a Group Policy Object.

The verification process included:

- Checking server services
- Confirming Group Policy configuration
- Inspecting client registry settings
- Testing connectivity to TCP port 8530

PowerShell output formatting initially made the `WUServer` registry value appear empty. Using `Format-List` confirmed that both WSUS server URLs were correctly configured.

### Infrastructure Verification

Testing services from CLIENT01 helped validate how different Windows Server roles interact.

DNS resolution, DHCP addressing, Group Policy processing, shared-folder access, HTTP connectivity, RDP, and WSUS network connectivity were verified through practical tests.

---

## Key Takeaways

This project provided practical experience deploying, administering, and verifying a small Windows domain environment.

It strengthened my understanding of:

- Active Directory deployment and administration
- Domain controllers and domain-joined clients
- DNS and DHCP integration
- Organizational units and security groups
- Group Policy configuration and inheritance
- PowerShell-based infrastructure verification
- SMB sharing and NTFS permissions
- Remote server administration
- IIS web services
- WSUS configuration and troubleshooting

The most valuable part was independently rebuilding the environment and verifying that multiple Windows Server services worked together to support centralized administration and client connectivity.

---

**Environment:** VMware Workstation — Windows Server 2019 / Windows 10  
**Course:** CNET 202 — Windows Server  
**Project:** Independent Practical Lab Preparation

[← Back to Windows Server Labs](../README.md)