# Active Directory Home Lab

## Overview

This project documents the creation of an Active Directory home lab using Windows Server 2016 and Windows 10 in Oracle VirtualBox. The goal of the lab was to gain hands-on experience deploying Active Directory Domain Services (AD DS), configuring a Domain Controller, managing DNS, joining a Windows client to a domain, creating users and security groups, and verifying domain authentication.

The environment was configured on an isolated VirtualBox internal network to simulate a small organizational Active Directory environment without requiring internet access.

## Technologies Used

* Oracle VirtualBox
* Windows Server 2016
* Windows 10
* Active Directory Domain Services (AD DS)
* Active Directory Users and Computers (ADUC)
* DNS
* PowerShell
* Windows Command Prompt
* TCP/IP Networking

## Lab Environment

| System              | Role                           | IPv4 Address    |
| ------------------- | ------------------------------ | --------------- |
| Windows Server 2016 | Domain Controller / DNS Server | `192.168.10.10` |
| Windows 10          | Domain-Joined Client           | `192.168.10.20` |

**Active Directory Domain:** `jesseit.com`

**Network:** Isolated VirtualBox Internal Network

---

## 1. Windows Server Deployment

I created a Windows Server 2016 virtual machine in Oracle VirtualBox to serve as the Domain Controller for the environment.

The VM was configured with:

* 4 GB RAM
* 1 virtual CPU
* 50 GB dynamically allocated storage
* Windows Server 2016 Desktop Experience
* Hard Disk configured before Optical in the boot order

A VirtualBox snapshot was taken after completing the operating system installation to provide a clean recovery point.

![Windows Server Installed](Screenshots/01-windows-server-installed.png)

---

## 2. Active Directory Domain Services Installation

Active Directory Domain Services (AD DS) was installed using PowerShell. After installing AD DS, the Windows Server machine was promoted to a Domain Controller and a new Active Directory domain was created.

After promotion, the server automatically restarted and domain administrator authentication became available.

![Domain Administrator Login](Screenshots/02-domain-login.png)

Server Manager was used to verify that both the **AD DS** and **DNS** roles were running on the server.

![AD DS Verified](Screenshots/03-ad-ds-verified.png)

Active Directory Users and Computers was then opened to verify that the `jesseit.com` domain had been successfully created.

![Active Directory Domain](Screenshots/04-aduc-domain.png)

---

## 3. Domain Controller Network Configuration

The Domain Controller was assigned a static IPv4 configuration:

* **IPv4 Address:** `192.168.10.10`
* **Subnet Mask:** `255.255.255.0`

Using a static address ensures that domain clients can consistently locate the Domain Controller and DNS server.

The configuration was verified using `ipconfig`.

![Domain Controller IP Configuration](Screenshots/05-dc-ip-configuration.png)

---

## 4. Windows 10 Client Network and DNS Configuration

A Windows 10 virtual machine was created to act as a client workstation.

The Windows 10 client and Domain Controller were connected to the same isolated VirtualBox internal network.

The Windows 10 client was manually configured with:

* **IPv4 Address:** `192.168.10.20`
* **Subnet Mask:** `255.255.255.0`
* **Preferred DNS Server:** `192.168.10.10`

The Domain Controller was configured as the client's preferred DNS server because Active Directory relies heavily on DNS to allow domain members to locate Domain Controllers and Active Directory services.

![Windows 10 Client IP Configuration](Screenshots/06-client-ip-configuration.png)

---

## 5. Network and DNS Verification

Before attempting to join the Windows 10 workstation to the domain, connectivity between the client and Domain Controller was tested.

The client successfully pinged the Domain Controller at:

```text
192.168.10.10
```

The `nslookup` command was also used to verify that the client could resolve the `jesseit.com` domain through the Domain Controller.

```powershell
ping 192.168.10.10
nslookup jesseit.com
```

These tests confirmed that the Windows 10 client could communicate with the Domain Controller and resolve the Active Directory domain through DNS.

![Network and DNS Verification](Screenshots/07-network-dns-verification.png)

---

## 6. Joining Windows 10 to the Domain

After verifying network connectivity and DNS resolution, the Windows 10 client was joined to the `jesseit.com` Active Directory domain.

Domain Administrator credentials were used to authorize the domain join.

Windows successfully confirmed:

> Welcome to the jesseit.com domain.

![Successful Domain Join](Screenshots/08-domain-join.png)

After restarting the client, Active Directory Users and Computers was used on the Domain Controller to verify that the Windows 10 computer object had been successfully added to Active Directory.

![Windows 10 Client in Active Directory](Screenshots/09-client-in-active-directory.png)

---

## 7. Organizational Units and User Administration

I created an Organizational Unit (OU) named:

```text
JESSEIT-Users
```

The OU was used to organize test domain user accounts separately from the default Active Directory containers.

Multiple test domain users were created to simulate user accounts within an organization.

![Active Directory Users](Screenshots/10-active-directory-users.png)

Using an OU provides a logical structure for organizing and administering Active Directory objects. OUs can also be used to target specific Group Policy configurations, which will be explored in a separate Group Policy lab.

---

## 8. Security Group Administration

A second Organizational Unit was created:

```text
JESSEIT-Groups
```

Within this OU, Global Security Groups were created to represent organizational departments:

* `IT-Department`
* `HR-Department`
* `Sales-Department`

![Active Directory Security Groups](Screenshots/11-security-groups.png)

Security groups allow administrators to manage permissions based on group membership rather than assigning permissions separately to every individual user.

---

## 9. Assigning Users to Security Groups

Domain users were assigned to their appropriate departmental security groups.

For example, multiple domain users were added as members of the `IT-Department` security group.

![IT Department Group Membership](Screenshots/12-group-membership.png)

This demonstrated how Active Directory security groups can be used to organize users and provide the foundation for assigning access to organizational resources based on job roles or responsibilities.

---

## 10. Domain User Authentication Test

To verify that the Active Directory environment was functioning correctly, I signed into the Windows 10 client using a domain user account that had been created in Active Directory.

After successfully logging into the workstation, I opened Command Prompt and ran:

```cmd
whoami
```

The command returned:

```text
jesseit\jsmith
```

This confirmed that the Windows 10 workstation was successfully joined to the domain and that the user was authenticated using the Active Directory domain rather than a local Windows account.

![Domain User Authentication](Screenshots/13-domain-user-authentication.png)

---

## What I Learned

This lab provided hands-on experience with several fundamental Active Directory and Windows administration concepts, including:

* Installing Active Directory Domain Services
* Promoting a Windows Server to a Domain Controller
* Understanding the relationship between Active Directory and DNS
* Configuring static IPv4 addresses for servers and clients
* Testing network connectivity and DNS resolution
* Joining Windows workstations to an Active Directory domain
* Creating and organizing Active Directory users
* Creating Organizational Units
* Creating and managing Global Security Groups
* Assigning users to security groups
* Authenticating domain users from a domain-joined workstation
* Verifying Active Directory configuration and functionality

## Conclusion

The completed lab created a functional Active Directory environment consisting of a Windows Server 2016 Domain Controller and a Windows 10 domain-joined workstation.

The environment successfully provided DNS resolution, centralized user and group management, domain membership, and domain-based authentication.

This environment will serve as the foundation for additional Active Directory labs involving Group Policy, security configuration, centralized administration, and other Windows enterprise management concepts.
