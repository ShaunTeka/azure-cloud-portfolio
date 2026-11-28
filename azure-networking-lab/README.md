# Azure Network Security Lab

![Azure](https://img.shields.io/badge/Azure-0078D4?style=flat-square&logo=microsoftazure&logoColor=white) ![Windows Server](https://img.shields.io/badge/Windows_Server_2025-0078D6?style=flat-square&logo=windows&logoColor=white) ![Windows 11](https://img.shields.io/badge/Windows_11-0078D4?style=flat-square&logo=windows11&logoColor=white) ![Networking](https://img.shields.io/badge/Azure_Networking-0089D6?style=flat-square) ![Network Security](https://img.shields.io/badge/Network_Security-22A06B?style=flat-square) ![Bastion](https://img.shields.io/badge/Azure_Bastion-0078D4?style=flat-square) ![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?style=flat-square&logo=powershell&logoColor=white) ![Complete](https://img.shields.io/badge/Status-Complete-2EA44F?style=flat-square)

A hands-on Microsoft Azure networking and security lab demonstrating **VNet design, subnet segmentation, Network Security Groups, private VM deployment, Azure Bastion, PowerShell connectivity testing, and Azure Network Watcher troubleshooting**.


---

## Quick Navigation

- [Project Objective](#project-objective)
- [Architecture](#architecture)
- [Technologies Used](#technologies-used)
- [Network Design](#network-design)
- [Network Security Groups](#network-security-groups)
- [Private Virtual Machines](#private-virtual-machines)
- [Azure Bastion](#azure-bastion)
- [Connectivity Testing](#connectivity-testing)
- [Controlled Network Failure](#controlled-network-failure)
- [Connectivity Failure Verification](#connectivity-failure-verification)
- [Network Watcher Troubleshooting](#network-watcher-troubleshooting)
- [Root Cause](#root-cause)
- [Remediation](#remediation)
- [Final Verification](#final-verification)
- [Key Takeaways](#key-takeaways)
- [Project Outcome](#project-outcome)
- [Portfolio Summary](#portfolio-summary)

---

## Project Objective

The purpose of this project was to build and secure a segmented network environment in Microsoft Azure.

The lab demonstrates how to:

- Design an Azure Virtual Network.
- Separate workloads using dedicated subnets.
- Protect network segments using Network Security Groups.
- Deploy virtual machines without directly assigned public IP addresses.
- Access private workloads securely using Azure Bastion.
- Test private TCP connectivity using PowerShell.
- Intentionally introduce a network security failure.
- Diagnose the failure using Azure Network Watcher.
- Identify the responsible Network Security Group.
- Remediate the configuration.
- Verify that connectivity has been restored.

The project follows a practical workflow:

**Design > Segment > Secure > Deploy > Connect > Test > Break > Diagnose > Remediate > Verify**

---

## Architecture

```text
                     Azure Portal
                          |
                          v
                Azure Bastion Developer
                          |
                  Secure Private Access
                          |
                          v
             vnet-network-security-lab
                   10.10.0.0/16
                          |
               +----------+----------+
               |                     |
               v                     v
         snet-servers           snet-clients
         10.10.1.0/24           10.10.2.0/24
               |                     |
               v                     v
          nsg-servers            nsg-clients
               |                     |
               v                     v
           SERVER01                CLIENT01
     Windows Server 2025          Windows 11
          10.10.1.4              10.10.2.4
         No Public IP            No Public IP
```

The architecture separates server and client workloads while allowing network security controls to be applied independently.

---

## Technologies Used

- Microsoft Azure
- Azure Virtual Network
- Azure Subnets
- Network Security Groups
- Azure Bastion Developer
- Azure Network Watcher
- Windows Server 2025 Datacenter Azure Edition
- Windows 11 Pro
- Windows PowerShell
- TCP/IP
- Remote Desktop Protocol (RDP)
- Azure Portal

---

## Network Design

A dedicated Virtual Network was created for the lab.

| Component | Configuration |
|---|---|
| Virtual Network | `vnet-network-security-lab` |
| Address Space | `10.10.0.0/16` |
| Default Subnet | `10.10.0.0/24` |
| Server Subnet | `snet-servers` - `10.10.1.0/24` |
| Client Subnet | `snet-clients` - `10.10.2.0/24` |
| Bastion Subnet | `AzureBastionSubnet` - `10.10.10.0/26` |
| Region | South Africa North |

### Why Subnet Segmentation?

Instead of placing every resource inside one network segment, separate subnets were created for different workloads:

```text
VNet
|
+-- Server workloads
|
+-- Client workloads
|
+-- Secure administration
```

This provides a cleaner foundation for controlling communication between systems.

### Screenshot: Virtual Network Address Space

![VNet Address Space](screenshots/05-configure-vnet-address-space.png)

The lab VNet was configured with the `10.10.0.0/16` private address space, providing sufficient address capacity for separate server, client, and administrative network segments.

### Completed Subnet Segmentation

![Subnet Segmentation](screenshots/30-completed-subnet-segmentation-overview.png)

The final VNet design separated server, client, and Bastion workloads into dedicated subnets.

---

## Network Security Groups

Separate Network Security Groups were created for the server and client network segments.

| NSG | Associated Subnet | Purpose |
|---|---|---|
| `nsg-servers` | `snet-servers` | Controls server network traffic |
| `nsg-clients` | `snet-clients` | Controls client network traffic |

The resulting security design was:

```text
snet-servers
10.10.1.0/24
     |
     v
nsg-servers
```

and:

```text
snet-clients
10.10.2.0/24
     |
     v
nsg-clients
```

This allowed security rules to be applied independently to the two network zones.

### Screenshot: Server NSG Association

![Server NSG Association](screenshots/03-nsg/28-server-nsg-subnet-association-verified.png)

The `nsg-servers` Network Security Group was associated with `snet-servers`, allowing security rules to be enforced at the server-subnet level.

---

## Private Virtual Machines

Two virtual machines were deployed to provide workloads for network security testing.

### SERVER01

| Property | Configuration |
|---|---|
| Name | `SERVER01` |
| OS | Windows Server 2025 |
| Subnet | `snet-servers` |
| Private IP | `10.10.1.4` |
| Public IP | None |
| NSG Protection | `nsg-servers` |

### CLIENT01

| Property | Configuration |
|---|---|
| Name | `CLIENT01` |
| OS | Windows 11 Pro |
| Subnet | `snet-clients` |
| Private IP | `10.10.2.4` |
| Public IP | None |
| NSG Protection | `nsg-clients` |

The two VMs were located in the same VNet but in different network segments.

```text
CLIENT01
10.10.2.4
     |
     | Private Azure Network
     |
     v
SERVER01
10.10.1.4
```

Neither VM required a directly assigned public IP address for the final administrative workflow.

### Screenshot:

### SERVER01 Network Configuration

![SERVER01 Private Network](screenshots/40-server01-private-network-verification.png)

`SERVER01` was deployed to `snet-servers` and configured for private network access without a directly assigned public IP address.

### CLIENT01 Network Configuration

![CLIENT01 Private Network](screenshots/39-client01-private-network-verification.png)

`CLIENT01` was deployed to `snet-clients`, creating a separate client network zone for connectivity and security testing.

---

## Azure Bastion

Azure Bastion Developer was implemented to provide browser-based administrative access to the private VMs.

Instead of exposing the VM directly:

```text
Internet
   |
   v
Public VM IP
   |
   v
RDP 3389
```

the lab used:

```text
Administrator
     |
     v
Azure Portal
     |
     v
Azure Bastion Developer
     |
     v
Private Azure Network
     |
     +-- SERVER01
     |
     +-- CLIENT01
```

The Bastion Developer SKU was used for this development and testing environment.

The deployment allowed access to the VMs through the Azure Portal while the test VMs remained privately addressed.

### Screenshot: Bastion Developer Deployment

![Azure Bastion Developer](screenshots/43-bastion-developer-deployment-successful.png)

Azure Bastion Developer was successfully provisioned to provide private administrative access to the lab VMs.

### Private VM Access Through Bastion

![SERVER01 Bastion Session](screenshots/44-server01-bastion-session-successful.png)

A browser-based Bastion session confirmed that `SERVER01` could be securely administered without assigning a public IP directly to the VM.

---

## Connectivity Testing

Once both VMs were operational, private TCP connectivity was tested from `CLIENT01` to `SERVER01`.

PowerShell was used:

```powershell
Test-NetConnection 10.10.1.4 -Port 3389
```

The test checked whether the following path was reachable:

```text
CLIENT01
10.10.2.4
     |
     | TCP 3389
     v
SERVER01
10.10.1.4
```

The baseline test returned:

```text
TcpTestSucceeded : True
```

This confirmed successful private TCP connectivity between the client and server subnets.

### Screenshot: Baseline Connectivity Result

![Successful Private RDP Connectivity](screenshots/48-private-rdp-connectivity-successful.png)

The successful result established a working baseline before introducing any restrictive network security rules.

---

## Controlled Network Failure

To demonstrate NSG enforcement and troubleshooting, a deliberate security restriction was introduced.

A new inbound security rule was added to:

```text
nsg-servers
```

The rule was named:

```text
Deny-RDP-From-Client-Subnet
```

### Rule Configuration

| Setting | Value |
|---|---|
| Source | `10.10.2.0/24` |
| Source Port | `*` |
| Destination | Any |
| Service | RDP |
| Destination Port | `3389` |
| Protocol | TCP |
| Action | Deny |
| Priority | `100` |
| Name | `Deny-RDP-From-Client-Subnet` |

The network path now became:

```text
CLIENT01
10.10.2.4
     |
     | TCP 3389
     v
nsg-servers
     |
     | DENY
     X
SERVER01
10.10.1.4
```

### Screenshot: Intentional Deny Rule

![Deny RDP NSG Rule](screenshots/50-create-deny-rdp-from-client-subnet-rule.png)

The `Deny-RDP-From-Client-Subnet` rule intentionally blocked TCP port `3389` traffic originating from the `10.10.2.0/24` client subnet.

---

## Connectivity Failure Verification

The same PowerShell test was executed again:

```powershell
Test-NetConnection 10.10.1.4 -Port 3389
```

This time the result returned:

```text
PingSucceeded    : False
TcpTestSucceeded : False
```

The important result was:

```text
TcpTestSucceeded : False
```

This confirmed that the newly created NSG rule was successfully blocking TCP port `3389` traffic originating from the client subnet.

> Note: The failed ping was not used as the primary validation because ICMP and RDP/TCP traffic can be controlled independently. `TcpTestSucceeded` was the relevant result for testing TCP port `3389`.

### Screenshot: Connectivity Blocked

![Blocked RDP Connectivity](screenshots/52-private-rdp-connectivity-blocked.png)

The second connectivity test confirmed that the NSG rule was actively preventing TCP port `3389` communication from `CLIENT01` to `SERVER01`.

At this point, the problem was deliberately left in place so that Azure diagnostic tools could be used to identify the root cause.

---

## Network Watcher Troubleshooting

Azure Network Watcher was used to investigate the failed connection.

The following diagnostic path was used:

```text
Azure Portal
     |
     v
Network Watcher
     |
     v
Connection Troubleshoot
```

The diagnostic test was configured using:

| Setting | Value |
|---|---|
| Source | `CLIENT01` |
| Destination | `SERVER01` |
| Protocol | TCP |
| Destination Port | `3389` |
| Diagnostics | Connectivity, NSG diagnostic, Next hop, Port scanner |

### Screenshot: Connection Troubleshoot Configuration

![Network Watcher Diagnostic Configuration](screenshots/55-configure-client-to-server-diagnostic-test.png)

Azure Network Watcher Connection Troubleshoot was configured to test TCP connectivity from `CLIENT01` to `SERVER01` on port `3389`. 

---

### Diagnostic Results

Azure Network Watcher returned:

| Diagnostic | Result |
|---|---|
| Connectivity | Unreachable |
| Outbound NSG | Allow |
| Inbound NSG | Deny |
| Next Hop | Success |
| Destination Port | Reachable |

The most important result was:

```text
Inbound NSG diagnostic : Deny
```

Azure Network Watcher identified:

```text
nsg-servers
```

as the Network Security Group containing the security restriction.

The diagnostic results showed that:

- The route between the two machines existed.
- `CLIENT01` outbound communication was allowed.
- The next hop through the Virtual Network was valid.
- The server-side inbound NSG was denying the tested connection.

### Screenshot: Network Watcher Diagnostic Result

![Network Watcher NSG Diagnosis](screenshots/56-network-watcher-identifies-nsg-deny.png)

The diagnostic results isolated the failure to the inbound server-side Network Security Group. Outbound communication and routing succeeded, while the inbound NSG diagnostic returned `Deny` and identified `nsg-servers`.

---

## Root Cause

The issue was not caused by:

```text
Incorrect subnet
Broken VNet
Incorrect route
CLIENT01 outbound NSG
Missing SERVER01
```

The root cause was:

```text
nsg-servers
     |
     v
Deny-RDP-From-Client-Subnet
     |
     v
TCP 3389 blocked
```

Azure Network Watcher allowed the connectivity failure to be isolated to the server-side inbound NSG rather than changing unrelated network settings.

---

## Remediation

After identifying the root cause, the intentionally created rule:

```text
Deny-RDP-From-Client-Subnet
```

was removed from:

```text
nsg-servers
```

### Screenshot: NSG Rule Remediation

![Remove Deny RDP Rule](screenshots/57-remove-deny-rdp-nsg-rule.png)

After Network Watcher identified the inbound NSG as the source of the failure, the intentionally created deny rule was removed from `nsg-servers`.

The NSG restriction was removed while the rest of the network architecture remained unchanged.

---

## Final Verification

The original PowerShell command was executed again:

```powershell
Test-NetConnection 10.10.1.4 -Port 3389
```

The final result returned:

```text
TcpTestSucceeded : True
```

Communication between `CLIENT01` and `SERVER01` was successfully restored.

### Before Remediation

```text
TcpTestSucceeded : False
```

### After Remediation

```text
TcpTestSucceeded : True
```

### Screenshot: Connectivity Restored

![Connectivity Restored](screenshots/58-connectivity-restored-after-nsg-remediation.png)

The final PowerShell test confirmed that connectivity was restored after removing the restrictive NSG rule.

This completed the troubleshooting lifecycle:

```text
Working Connection
       |
       v
Introduce NSG Deny
       |
       v
Connection Fails
       |
       v
Network Watcher
       |
       v
Identify Inbound NSG
       |
       v
Identify Blocking Rule
       |
       v
Remove Rule
       |
       v
Retest Connectivity
       |
       v
Connection Restored
```

---

## Key Takeaways

### Azure Networking

- Created an Azure Virtual Network.
- Designed a private IPv4 address space.
- Created and managed multiple subnets.
- Separated server and client workloads.

### Network Security

- Created Network Security Groups.
- Associated NSGs with specific subnets.
- Created inbound security rules.
- Applied priority-based NSG processing.
- Controlled TCP traffic between network zones.

### Private Administration

- Deployed VMs without directly assigned public IP addresses.
- Used Azure Bastion Developer for administrative access.
- Connected to private Windows workloads through the Azure Portal.

### Testing

- Used PowerShell `Test-NetConnection`.
- Tested TCP port `3389`.
- Established a connectivity baseline.
- Validated the effect of an NSG on
- TCP/IP
- Remote Desktop Protocol
- PowerShell
- Windows Server 2025
- Windows 11
- Cloud Security
- Network Troubleshooting
- Root Cause Analysis
- Security Remediation

---

## Screenshot:

The project contains a detailed chronological record of the implementation.

Rather than displaying every configuration screen inside the README, screenshots are organised according to the project phase.

### VNet

```text
screenshots/01-vnet/
```

Contains evidence of VNet creation, address-space configuration, validation, and deployment.

### Subnets

```text
screenshots/02-subnets/
```

Contains server, client, and Bastion subnet configuration.

### Network Security Groups

```text
screenshots/03-nsg/
```

Contains NSG creation, subnet association, and security-rule configuration.

### Private Virtual Machines

```text
screenshots/04-private-vms/
```

Contains deployment and networking evidence for `SERVER01` and `CLIENT01`.

### Azure Bastion

```text
screenshots/05-bastion/
```

Contains Azure Bastion Developer deployment and private VM connectivity evidence.

### Troubleshooting

```text
screenshots/06-troubleshooting/
```

Contains:

- Baseline connectivity testing
- NSG deny-rule implementation
- Failed connectivity verification
- Azure Network Watcher configuration
- Diagnostic results
- Root-cause identification
- NSG remediation
- Successful final verification

---

## Project Outcome

The Azure Network Security Lab successfully demonstrated how a segmented Azure network can be:

**Designed > Segmented > Secured > Privately Administered > Tested > Diagnosed > Remediated > Verified**

The project demonstrates more than the creation of Azure networking resources.

It demonstrates an end-to-end network security and troubleshooting workflow:

```text
Problem
   |
   v
Evidence
   |
   v
Diagnosis
   |
   v
Root Cause
   |
   v
Remediation
   |
   v
Verification
```

This reflects practical Azure administration, private networking, network security, and troubleshooting skills.

---

## Portfolio Summary

Designed and deployed a segmented Microsoft Azure network using a dedicated VNet, separate client and server subnets, and subnet-level Network Security Groups.

Deployed Windows Server 2025 and Windows 11 workloads without directly assigned public IP addresses and used Azure Bastion Developer for private administrative access.

Validated cross-subnet TCP connectivity using PowerShell, deliberately introduced an NSG-based RDP connectivity failure, diagnosed the issue with Azure Network Watcher, identified the blocking inbound NSG rule, remediated the configuration, and verified successful connectivity restoration.

