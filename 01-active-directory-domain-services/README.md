
# 01 — Active Directory Infrastructure

## Overview

Deployment and administration of a Windows Server domain environment using VMware Workstation.

This project documents an infrastructure environment I independently rebuilt while preparing for my Windows Server practical lab examination.

The lab integrates Active Directory Domain Services (AD DS), DNS, DHCP, Group Policy, user and computer management, file sharing, and IIS web services.

The objective was to configure a functional Windows domain environment, understand how its services interact, and develop practical administration and troubleshooting skills.

**Course:** CNET 202 — Windows Server  
**Institution:** Centennial College  
**Environment:** VMware Workstation, Windows Server 2019, Windows 10

---

## Lab Environment

| Component | Configuration |
|-----------|---------------|
| Domain controller | DC01 |
| Server OS | Windows Server 2019 |
| Domain | exam.local |
| NetBIOS name | EXAM |
| Server IPv4 | 192.168.50.10/24 |
| Client | CLIENT01 |
| Client OS | Windows 10 |
| Client IPv4 | 192.168.50.160/24 (DHCP) |
| DNS server | 192.168.50.10 |
| Virtual network | VMware VMnet1 — Host-only |
| Server roles | AD DS, DNS, DHCP, IIS |

VMware's built-in DHCP service was disabled on VMnet1 to prevent conflicts with the Windows Server DHCP role.

### Network Topology

```text
       VMware VMnet1 — Host-only
                 |
        +--------+--------+
        |                 |
       DC01            CLIENT01
  Windows Server       Windows 10
       2019
        |                 |
  192.168.50.10     192.168.50.160
    (Static)            (DHCP)
        |
    exam.local
    AD DS / DNS
    DHCP / IIS
```

Both virtual machines operate within the same isolated virtual network.

---

## Configuration

### 1. Active Directory Domain Services

Deployed Windows Server 2019 as a domain controller and created the `exam.local` Active Directory domain.

**Configuration tasks:**

- Assigned a static IPv4 address to DC01
- Installed Active Directory Domain Services and DNS Server
- Promoted DC01 to a domain controller
- Created the `exam.local` forest and domain
- Configured Active Directory administration tools

AD DS provides centralized management of users, computers, authentication, and domain resources.

### 2. DNS and DHCP

Configured DNS to support Active Directory name resolution and DHCP to automatically assign IPv4 settings to client devices.

**DHCP scope configuration:**

| Setting | Value |
|---------|-------|
| Scope name | EXAM-SCOPE |
| Start address | 192.168.50.160 |
| End address | 192.168.50.190 |
| Subnet mask | 255.255.255.0 |
| DNS server | 192.168.50.10 |

CLIENT01 successfully received the IPv4 address `192.168.50.160` through DHCP.

This configuration demonstrated how DHCP simplifies client addressing while DNS enables domain services and hostname resolution.

### 3. Active Directory Administration

Practiced managing domain resources through Active Directory Users and Computers (ADUC).

**Organizational units:**

- Management
- IT

**Users and groups:**

| Security Group | Members |
|----------------|---------|
| Group1 | User1, User2 |
| Group2 | User3, User4 |

The exercises also covered:

- Creating and organizing domain users
- Managing security group membership
- Organizing computer objects
- Delegating administrative responsibilities
- Managing domain resources through OUs

CLIENT01 was joined to the `exam.local` domain. Its final OU placement will be confirmed through additional verification.

### 4. Group Policy Management

Created a Group Policy Object named `Management_GP` and linked it to the Management OU.

**Configuration exercises included:**

- Creating and linking Group Policy Objects
- Configuring Control Panel access restrictions
- Managing Remote Desktop user rights
- Understanding policy scope and OU-based application

These exercises introduced centralized policy administration for domain users and computers.

**Verification note:** The GPO configuration was completed during exam preparation. Client-side policy application and Remote Desktop connectivity require additional verification before they can be reported as successful.

### 5. File Sharing and Permissions

Configured a shared folder for practicing Windows Server file administration and domain resource access.

| Resource | Configuration |
|----------|---------------|
| Local directory | `E:\CompanyData` |
| Network share | `\\DC01\Management` |

**Topics covered:**

- Creating shared network resources
- Configuring share permissions
- Understanding NTFS permissions
- Managing access to server-hosted resources

The shared resource was configured during the lab. Effective access permissions and client-side access will be documented through additional verification.

### 6. IIS Web Services

Installed Internet Information Services (IIS) to host a web service inside the virtual network.

The internal website was accessed from CLIENT01 using:

`http://www.exam.local`

This demonstrated client-to-server communication and DNS-based access to an internal web service.

---

## Verification

The environment was tested through practical configuration exercises and client-server communication.

| Test | Status |
|------|--------|
| AD DS and DNS installation | Completed |
| Domain controller deployment | Completed |
| DHCP scope configuration | Completed |
| CLIENT01 DHCP address assignment | Verified |
| CLIENT01 domain membership | Completed |
| Active Directory users, groups, and OUs | Completed |
| Group Policy configuration | Completed |
| Client-side Group Policy application | Additional verification required |
| Shared folder configuration | Completed |
| Effective shared-folder access permissions | Additional verification required |
| IIS access from CLIENT01 | Verified |
| End-to-end Remote Desktop connectivity | Not confirmed |

Verification screenshots will be added from the original lab environment.

---

## Troubleshooting & Lessons Learned

Rebuilding this environment helped reinforce several practical Windows Server administration concepts.

**Network configuration**

A consistent IP addressing scheme and correct DNS settings are necessary for communication between domain clients and controllers.

**DHCP conflicts**

Disabling VMware's DHCP service allowed the Windows Server DHCP role to manage addressing within the isolated virtual network.

**Active Directory administration**

Organizational units, security groups, and Group Policy provide different ways to organize resources and centrally manage users and computers.

**Group Policy troubleshooting**

Creating and linking a GPO does not automatically confirm successful application. Policy scope, OU placement, security filtering, and client-side results must be checked.

**File-sharing permissions**

Share permissions and NTFS permissions both influence access to network resources. Effective access must be tested using the appropriate user accounts.

**Service verification**

Testing the infrastructure from CLIENT01 provides stronger evidence than checking server-side configuration alone.

---

## Screenshots

Screenshots from the actual lab environment will be added as configuration and verification evidence.

Planned evidence includes:

- Server Manager and installed server roles
- DHCP scope and client lease
- Active Directory organizational structure
- Domain-joined client configuration
- Group Policy configuration and application
- Shared folder and permissions
- IIS website access from CLIENT01
- DNS records and name resolution

---

## Key Takeaways

This project provided hands-on experience deploying and administering a small Windows domain environment.

It strengthened my understanding of:

- Windows Server infrastructure deployment
- Active Directory administration
- DNS and DHCP integration
- Domain client management
- Group Policy configuration
- File sharing and access control
- Infrastructure verification and troubleshooting

The main focus was understanding how multiple Windows Server services work together to support a domain-based network.

---

[← Back to Windows Server Labs](../README.md)
