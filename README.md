# Active Directory Lab — Systems Administration

**Tools:** Windows Server, Active Directory Domain Services (AD DS),
Active Directory Users and Computers (ADUC)

---

## Overview
Configured and managed a Windows Server Active Directory environment
from scratch, including domain setup, organizational unit structure,
user/group management, and permission delegation.

---

## Lab 1 — AD Domain Services & Domain Connectivity

### What I did:
- Deployed Active Directory Domain Services on Windows Server
- Created and configured a custom domain: `end.edu`
- Joined a client machine (END-CLIENT) to the domain
- Verified domain connectivity and logged in as domain user (END\Michael)
- Reviewed AD event logs confirming successful service control 
  events (Event ID 1000)

---

## Lab 2 — Organizational Units and Groups

### What I did:
- Built a full enterprise-style OU structure for a simulated organization
- Created OUs for: Clients, Servers, Users, and Groups
- Nested OUs by device type: Faculty/Staff/Students → Desktops/Laptops
- Created server-role OUs: DNS, DHCP, Domain Controllers, File Servers, VPN Servers
- Created security groups: IT Level 1, Honors Students, HR Managers
- Configured advanced permissions and delegation
- Reviewed inherited vs explicit permissions
- Assigned managers to user objects via Managed By tab

---

## Environment
- Windows Server 2019
- VMware Workstation (local virtual lab)
- Active Directory Domain Services

---

## Skills Demonstrated
`Active Directory` `Windows Server` `Domain Administration`
`OU Design` `RBAC` `Security Groups` `Permission Delegation`
`Event Log Analysis` `DNS` `DHCP`
