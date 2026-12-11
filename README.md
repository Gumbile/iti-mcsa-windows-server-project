<div align="center">

<img src="images/iti-logo-text.png" alt="Information Technology Institute (ITI) Logo" width="260" />

<br/><br/>

# MCSA Windows Server Infrastructure Project
### Technical Implementation & Configuration Report

**Active Directory Forest (`iti.local` / `alex.iti.local`) | Standalone Web & DNS Services | RODC (Al-Arish) | Fault Tolerance, Storage, RRAS/NAT, VPN, WEC, WinRM, WDS & WSUS**

---

| Role | Name |
| :--- | :--- |
| **Supervising Instructor** | **Mohamed Abosehly** |
| **Team Members** | Peter Magdy Fouad |
| | Mohamed Hany |
| | Ahmed Mohamed Abdelmonem |
| | Rana Ashraf |
| | Abdelrahman Mohamed Ramdan |

**Information Technology Institute (ITI)**  
*System Administration / MCSA Track*

</div>

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Network and Infrastructure Architecture](#2-network-and-infrastructure-architecture)
   - [2.1 Overall Network Topology](#21-overall-network-topology)
   - [2.2 IP Addressing Plan](#22-ip-addressing-plan)
   - [2.3 Active Directory Forest and Domain Hierarchy](#23-active-directory-forest-and-domain-hierarchy)
   - [2.4 External Web and DNS Infrastructure](#24-external-web-and-dns-infrastructure)
   - [2.5 RODC (Al-Arish) and Extended Edge Topology](#25-rodc-al-arish-and-extended-edge-topology)
3. [Original Requirements: Implementation and Configuration](#3-original-requirements-implementation-and-configuration)
   - [3.1 Standalone Web Server and FTP Service](#31-standalone-web-server-and-ftp-service)
   - [3.2 Standalone DNS Server](#32-standalone-dns-server)
   - [3.3 Main Domain Controller — DC-ITI (`iti.local`)](#33-main-domain-controller--dc-iti-itilocal)
   - [3.4 Online and Offline Domain Join](#34-online-and-offline-domain-join)
   - [3.5 Child Domain — DC-ALEX (`alex.iti.local`) & Secondary DNS Zone](#35-child-domain--dc-alex-alexitiocal--secondary-dns-zone)
   - [3.6 Read-Only Domain Controller (RODC) — Al-Arish, Egypt](#36-read-only-domain-controller-rodc--al-arish-egypt)
   - [3.7 User Accounts, Group Policies, and Access Control](#37-user-accounts-group-policies-and-access-control)
4. [Additional Enhancements and Challenges](#4-additional-enhancements-and-challenges)
   - [4.1 Fault-Tolerant Domain Controller (`DC-ITI-FAULT`)](#41-fault-tolerant-domain-controller-dc-iti-fault)
   - [4.2 Additional Hard Drives and Storage Redundancy](#42-additional-hard-drives-and-storage-redundancy)
   - [4.3 Routing (Windows Server RRAS and NAT)](#43-routing-windows-server-rras-and-nat)
   - [4.4 Multiple Network Interfaces (NICs)](#44-multiple-network-interfaces-nics)
   - [4.5 VPN Connectivity (`vpnu` / `itivpn` and `RODC-Remote`)](#45-vpn-connectivity-vpnu--itivpn-and-rodc-remote)
   - [4.6 Windows Event Collector (`WEC-ITI`)](#46-windows-event-collector-wec-iti)
   - [4.7 WinRM Configuration](#47-winrm-configuration)
   - [4.8 Windows Deployment Services (WDS)](#48-windows-deployment-services-wds)
   - [4.9 Windows Server Update Services (WSUS)](#49-windows-server-update-services-wsus)
5. [Testing and Verification](#5-testing-and-verification)
6. [Conclusion](#6-conclusion)

---

## 1. Project Overview

This report documents the design, implementation, and verification of a multi-site Windows Server infrastructure built on **Windows Server 2022 Standard Evaluation** and **Windows 10 Pro** virtual machines.

The project is organized into two clearly separated phases:

1. **Core Assignment Requirements:**
   - **Outside the Forest:** A standalone IIS web and FTP server (`webserver-local`), a standalone DNS server (`dns-local`), and a workgroup client (`PC4`).
   - **Inside the Forest (`iti.local`):** A root domain controller (`DC-ITI` in Cairo), a child domain controller (`DC-ALEX` in Alexandria for `alex.iti.local`) with a secondary DNS zone for `web2.com`, a Read-Only Domain Controller (`RODC-ITI` in Al-Arish, Egypt), online and offline domain-joined clients, and Group Policy / user access controls.
2. **Additional Enhancements and Challenges:**
   - Self-initiated infrastructure challenges added after the core requirements were completed: a fault-tolerant domain controller (`DC-ITI-FAULT`), additional hard drives with Mirrored (`C:`) and RAID-5 (`E:`) volumes, Windows Server RRAS routing and NAT with dual NICs, VPN connectivity for a remote RODC (`RODC-Remote`), centralized logging via Windows Event Collector (`WEC-ITI`) and WinRM, plus WDS and WSUS.

---

## 2. Network and Infrastructure Architecture

### 2.1 Overall Network Topology

The internal Active Directory forest (`10.250.79.0/24`) is separated from the external workgroup environment (`webserver-local`, `dns-local`, `PC4`) and external WAN/remote subnets (`12.0.0.0/24`, `192.168.1.0/24`). Controlled cross-boundary integration is provided through a secondary DNS zone on `DC-ALEX` and RRAS NAT/VPN routing on `Router`.

```mermaid
flowchart LR
    subgraph External["Outside the Forest (Workgroup)"]
        DNS_EXT["dns-local<br/>10.250.79.73<br/>Primary Zones: web1.com, web2.com"]
        WEB["webserver-local<br/>10.250.79.172<br/>IIS (HTTP/HTTPS) + FTP"]
        PC4["PC4<br/>10.250.79.68<br/>user7-local"]
    end

    subgraph Forest["Active Directory Forest: iti.local"]
        subgraph Cairo["Main Site (Cairo)"]
            DC_ITI["DC-ITI<br/>10.250.79.83<br/>Root DC + DNS + WSUS"]
            DC_FAULT["DC-ITI-FAULT<br/>10.250.79.80<br/>Backup / Fault-Tolerant DC"]
            PC_OFF["PC1 / PC-OFFLINEJOIN<br/>10.250.79.90<br/>Offline Join (djoin)"]
            PC_JAD["pc-jad<br/>10.250.79.137<br/>Online Join"]
            WEC["WEC-ITI<br/>10.250.79.109<br/>Windows Event Collector"]
            DC2["dc2<br/>WDS Server"]
        end

        subgraph Alex["Child Domain: alex.iti.local (Alexandria)"]
            DC_ALEX["DC-ALEX<br/>10.250.79.245<br/>Child DC + Secondary DNS (web2.com)"]
            PC_ALEX["PC-ALEX<br/>10.250.79.166"]
        end

        subgraph AlArish["Branch Site (Al-Arish, Egypt)"]
            RODC_ITI["RODC-ITI<br/>10.250.79.35<br/>Read-Only DC"]
            PC_RODC["PC-RODC<br/>10.250.79.44"]
        end
    end

    subgraph ExtendedEdge["Additional Challenge: Routing, NAT & VPN"]
        ROUTER["Router (Windows Server RRAS)<br/>LAN: 10.250.79.50 | WAN: 12.0.0.2"]
        PC_WAN["PC-WAN<br/>12.0.0.10"]
        RODC_REM["RODC-Remote<br/>LAN: 192.168.1.27 | Public: 12.0.0.20<br/>VPN (itivpn): 172.16.1.2"]
    end

    PC4 -->|DNS Lookup| DNS_EXT
    PC4 -->|HTTP / HTTPS / FTP / RDP| WEB
    DC_ALEX -.->|Zone Transfer: web2.com| DNS_EXT
    PC_ALEX -->|DNS & Auth| DC_ALEX
    DC_ALEX <-->|Parent-Child Trust| DC_ITI
    DC_FAULT <-->|AD Replication| DC_ITI
    PC_OFF --> DC_ITI
    PC_JAD --> DC_ITI
    RODC_ITI --> DC_ITI
    PC_RODC --> RODC_ITI
    PC_WAN -->|RDP via NAT| ROUTER
    RODC_REM -->|VPN Tunnel| ROUTER
    ROUTER -->|Routing & NAT| DC_ITI
```

*Diagram 1: Overall network topology covering out-of-forest services, the `iti.local` / `alex.iti.local` forest, Al-Arish RODC, and extended routing/VPN components.*

---

### 2.2 IP Addressing Plan

All hostnames, roles, and IP addresses below correspond directly to the project network configuration (`ips.txt`).

| Machine / Interface | Role / Environment | IP Address |
| :--- | :--- | :--- |
| `DC-ITI` | Root Domain Controller (`iti.local`), Cairo | `10.250.79.83` |
| `DC-ITI-FAULT` | Additional Fault-Tolerant DC (`iti.local`) *(Enhancement)* | `10.250.79.80` |
| `pc-offlinejoin` (`PC1`) | Windows 10 Client (Offline Domain Join to `iti.local`) | `10.250.79.90` |
| `pc-jad` | Windows 10 Client (Online Domain Join to `DC-ITI`) | `10.250.79.137` |
| `DC-ALEX` | Child Domain Controller (`alex.iti.local`), Alexandria | `10.250.79.245` |
| `PC-ALEX` | Windows 10 Client (`alex.iti.local`) | `10.250.79.166` |
| `RODC-ITI` | Read-Only Domain Controller (`iti.local`), Al-Arish, Egypt | `10.250.79.35` |
| `PC-RODC` | Windows 10 Client associated with `RODC-ITI` | `10.250.79.44` |
| `dns-local` | Standalone DNS Server (Outside Forest) | `10.250.79.73` |
| `webserver-local` | Standalone IIS Web & FTP Server (Outside Forest) | `10.250.79.172` |
| `pc4` | Standalone Workgroup Client (Outside Forest) | `10.250.79.68` |
| `WEC-ITI` | Windows Event Collector Server *(Enhancement)* | `10.250.79.109` |
| `Router` (LAN NIC) | Windows Server RRAS Gateway — Internal LAN *(Enhancement)* | `10.250.79.50` |
| `Router` (WAN NIC) | Windows Server RRAS Gateway — External WAN *(Enhancement)* | `12.0.0.2` |
| `PC-WAN` | External Client accessing `DC-ITI` via NAT *(Enhancement)* | `12.0.0.10` |
| `RODC-Remote` (LAN) | Remote RODC Private Branch Interface *(Enhancement)* | `192.168.1.27` |
| `RODC-Remote` (Public) | Remote RODC External Interface *(Enhancement)* | `12.0.0.20` |
| `RODC-Remote` (`itivpn`) | Remote RODC PPP VPN Interface *(Enhancement)* | `172.16.1.2` |

---

### 2.3 Active Directory Forest and Domain Hierarchy

The Active Directory forest is rooted at `iti.local` and includes the child domain `alex.iti.local`. In `DC-ITI`, Organizational Units (OUs) separate users by policy scope (`Standard Users`, `Restricted Users`, `Roaming`, `RODC users`), while `DC-ALEX` contains the `RoamingUsers` OU.

```mermaid
flowchart TD
    FOREST["Forest: iti.local"] --> ROOT["Root Domain: iti.local<br/>DC-ITI (10.250.79.83) | DC-ITI-FAULT (10.250.79.80)<br/>RODC-ITI (Al-Arish, 10.250.79.35)"]
    FOREST --> CHILD["Child Domain: alex.iti.local<br/>DC-ALEX (10.250.79.245)"]

    ROOT --> OU_STD["OU: Standard Users<br/>(u1, u2, test, testu)"]
    ROOT --> OU_RES["OU: Restricted Users<br/>(u3, u4)"]
    ROOT --> OU_ROAM["OU: Roaming"]
    ROOT --> OU_RODC["OU: RODC users<br/>(u8, u9)"]
    ROOT --> COMP1["Clients:<br/>PC-OFFLINEJOIN, pc-jad, PC-RODC"]

    CHILD --> OU_ALEX_ROAM["OU: RoamingUsers<br/>(user-5)"]
    CHILD --> USER6["user6@alex.iti.local"]
    CHILD --> COMP2["Client:<br/>PC-ALEX (10.250.79.166)"]
```

*Diagram 2: Active Directory forest, child domain, OU structure, and domain controller hierarchy.*

---

### 2.4 External Web and DNS Infrastructure

Outside the Active Directory forest, `PC4` (`10.250.79.68`) queries `dns-local` (`10.250.79.73`) for `www.web1.com` and `www.web2.com`, then communicates directly with `webserver-local` (`10.250.79.172`) over HTTP, HTTPS, FTP, and RDP.

```mermaid
flowchart LR
    PC4["PC4 (Workgroup)<br/>10.250.79.68<br/>Account: user7-local<br/>DNS: 10.250.79.73"]
    DNS["dns-local<br/>10.250.79.73<br/>Primary Zones: web1.com, web2.com"]
    WEB["webserver-local<br/>10.250.79.172<br/>HTTP: www.web1.com<br/>HTTPS: www.web2.com<br/>FTP: W3SVC1, W3SVC2, FTPSVC3"]

    PC4 -->|"1. nslookup www.web1.com / www.web2.com"| DNS
    DNS -->|"2. Resolves hostnames to webserver-local"| PC4
    PC4 -->|"3. HTTP / HTTPS / FTP / RDP"| WEB
```

*Diagram 3: Out-of-forest DNS resolution and web/FTP/RDP service flow.*

---

### 2.5 RODC (Al-Arish) and Extended Edge Topology

In the core topology, `RODC-ITI` (`10.250.79.35`) serves the branch site in **Al-Arish, Egypt**, paired with `PC-RODC` (`10.250.79.44`). In the extended challenge phase, `Router` (`10.250.79.50` LAN / `12.0.0.2` WAN) provides RRAS NAT and VPN routing between `PC-WAN` (`12.0.0.10`), `RODC-Remote` (`192.168.1.27` LAN / `12.0.0.20` public / `172.16.1.2` `itivpn`), and `DC-ITI` (`10.250.79.83`).

```mermaid
flowchart LR
    subgraph AlArishSite["Core Requirement: Al-Arish Branch"]
        PC_RODC["PC-RODC<br/>10.250.79.44"] -->|"Domain Auth"| RODC_ITI["RODC-ITI<br/>10.250.79.35<br/>Admin: u8@iti.local"]
    end

    subgraph EdgeChallenge["Additional Challenge: RRAS NAT & VPN"]
        PC_WAN["PC-WAN<br/>12.0.0.10"] -->|"RDP via NAT"| ROUTER["Router (RRAS + NAT)<br/>WAN: 12.0.0.2 | LAN: 10.250.79.50"]
        RODC_REM["RODC-Remote<br/>LAN: 192.168.1.27<br/>Public: 12.0.0.20<br/>itivpn: 172.16.1.2"] -->|"VPN Dial-in (vpnu)"| ROUTER
    end

    RODC_ITI -->|"RODC Replication"| DC_ITI["DC-ITI (Cairo)<br/>10.250.79.83"]
    ROUTER -->|"NAT & VPN Traffic"| DC_ITI
```

*Diagram 4: Al-Arish RODC architecture alongside the extended RRAS NAT and VPN-connected `RODC-Remote` topology.*

---

## 3. Original Requirements: Implementation and Configuration

### 3.1 Standalone Web Server and FTP Service

- **Server:** `webserver-local` (`10.250.79.172`), standalone Windows Server outside the Active Directory forest.
- **Websites Hosted on IIS:**
  - `http://www.web1.com` — HTTP website serving the ITI Programs and Tracks template.
  - `https://www.web2.com` — HTTPS website configured with a self-signed SSL certificate serving the About ITI template. Accessing `http://www.web2.com` returns `HTTP Error 404` because only HTTPS is served for that site.
- **FTP Service:** Hosted on `webserver-local` to expose the IIS log directories (`FTPSVC3`, `W3SVC1`, `W3SVC2`), allowing `PC4` (`10.250.79.68`) to retrieve and back up log files to a local `backup logs` directory.

![PC4 accessing HTTP www.web1.com](<images/pc4 searching http web1 .png>)
*Figure 1: `PC4` browsing `http://www.web1.com` hosted on `webserver-local`.*

![PC4 accessing HTTPS www.web2.com](<images/pc4 searching https web2 .png>)
*Figure 2: `PC4` browsing `https://www.web2.com` over HTTPS using the self-signed certificate.*

![PC4 HTTP www.web2.com failure](<images/pc4 tried to serach for http web2 but it didnt work because its on https.png>)
*Figure 3: `http://www.web2.com` returning HTTP 404, confirming HTTPS-only access for `www.web2.com`.*

---

### 3.2 Standalone DNS Server

- **Server:** `DNS-local` (`10.250.79.73`), Windows Server 2022 Standard Evaluation in `WORKGROUP`.
- **Zones Configured:** Two primary forward lookup zones (`web1.com` and `web2.com`) containing `www` Host (`A`) records pointing to `webserver-local`.

![DNS-local Server Manager](<images/local server tab from the server named DNS-local.png>)
*Figure 4: `DNS-local` Server Manager Local Server properties.*

![DNS-local Forward Lookup Zones](<images/DNS-local with two forward lookup zones that point to webserver hosting web1.com and web2.com highlighting web1 zone with record for www.web1.com.png>)
*Figure 5: `DNS-local` DNS Manager displaying primary forward lookup zones `web1.com` and `web2.com`.*

![PC4 nslookup verification](<images/pc4 (out of the forest) doing nslookup on web1 and web2 his dns is the ip of the dns-local.png>)
*Figure 6: `PC4` resolving `www.web1.com` and `www.web2.com` via `DNS-local`.*

---

### 3.3 Main Domain Controller — DC-ITI (`iti.local`)

- **Server:** `DC-ITI` (`10.250.79.83`), Windows Server 2022 Standard Evaluation, Global Catalog (GC) for the root domain `iti.local` in Cairo.
- **Directory Structure:** Active Directory Users and Computers (ADUC) contains `DC-ITI` and `RODC-ITI` under `Domain Controllers`, with user and policy OUs: `Standard Users`, `Restricted Users`, `Roaming`, and `RODC users`.

![DC-ITI Domain Controllers](<images/DC-ITI showing his AD users and computers in DC tab shown the DC-ITI and RODC-ITI.png>)
*Figure 7: `DC-ITI` ADUC showing `DC-ITI` and `RODC-ITI` in `ITI.LOCAL`.*

---

### 3.4 Online and Offline Domain Join

Two domain-join methods were configured for clients in `iti.local`:
- **Offline Domain Join (`PC1` / `PC-OFFLINEJOIN` — `10.250.79.90`):** Joined using a pre-generated provisioning file (`C:\PC1.txt`) without contacting `DC-ITI` during the join operation:
  ```cmd
  djoin /requestODJ /loadfile C:\PC1.txt /windowspath C:\Windows /localos
  ```
- **Online Domain Join (`pc-jad` — `10.250.79.137` and `PC-RODC` — `10.250.79.44`):** Joined directly over the network with client DNS configured to point to the domain controller.

![PC1 Offline Domain Join](<images/PC1 joining offline to iti.local and sucess msg after doing djoin.png>)
*Figure 8: Successful offline domain join on `PC1` (`PC-OFFLINEJOIN`) using `djoin /requestODJ`.*

![PC-RODC Online Domain Join](<images/RODC-ITI joing the domain iti.local and have msh welcome to the iti.local popup.png>)
*Figure 9: Online domain join of `PC-RODC` to `iti.local`.*

---

### 3.5 Child Domain — DC-ALEX (`alex.iti.local`) & Secondary DNS Zone

- **Child Domain Controller:** `DC-ALEX` (`10.250.79.245`), Windows Server 2022 Standard Evaluation hosting the `alex.iti.local` child domain.
- **Child Client:** `PC-ALEX` (`10.250.79.166`), joined to `ALEX.ITI.LOCAL`.
- **Secondary DNS Zone:** `DC-ALEX` hosts a secondary forward lookup zone for `web2.com` transferred from `DNS-local`. This allows Alexandria clients (`user6@alex.iti.local` on `PC-ALEX`) to resolve `www.web2.com` and access `https://www.web2.com` using their local DNS infrastructure.

![DC-ALEX Server Manager](<images/DC-ALEX local server tab showing that its domain is alex.iti.local.png>)
*Figure 10: `DC-ALEX` Local Server properties confirming membership in `ALEX.ITI.LOCAL`.*

![DC-ALEX AD Computers](<images/DC-ALEX AD computers tab showing that its only have one pc PC-ALEX joined to the domain.png>)
*Figure 11: `DC-ALEX` ADUC Computers container showing `PC-ALEX`.*

![DC-ALEX Secondary DNS Zone](<images/DC-ALEX Dns service showig its forward zone web2.com which is secondary and having only www host.png>)
*Figure 12: `DC-ALEX` DNS Manager showing the secondary `web2.com` zone and `www` record.*

![PC-ALEX user6 browsing https://www.web2.com](<images/PC-ALEX using user user6 browsing https www.web2.com using DC-ALEX secondary zone.png>)
*Figure 13: `alex\user6` on `PC-ALEX` browsing `https://www.web2.com` using the `DC-ALEX` secondary DNS zone.*

---

### 3.6 Read-Only Domain Controller (RODC) — Al-Arish, Egypt

- **Branch Site & Purpose:** `RODC-ITI` (`10.250.79.35`) is deployed in **Al-Arish, Egypt** as a Read-Only Domain Controller for `iti.local`, paired with branch workstation `PC-RODC` (`10.250.79.44`). Deploying an RODC in Al-Arish allows local authentication without storing a writable Active Directory database or full domain credential cache at the remote branch.
- **Delegated RODC Administration (`u8@iti.local`):**
  - `u8@iti.local` is configured as the **local administrator of `RODC-ITI`**, enabling `u8` to log on to `RODC-ITI` and perform server maintenance tasks such as shutting down the RODC without holding Domain Administrator privileges in `iti.local` or permission to create new domain users.
  - To enforce workstation separation, `u8` is restricted from logging on to client machines such as `PC-RODC`.
- **Password Replication (`u9@iti.local`):** `u9@iti.local` is a standard domain user in the `RODC users` OU authorized to log on to the branch client and have their credentials cached on `RODC-ITI` via the Password Replication Policy.

![u8 denied logon on PC-RODC](<images/user u8 tried to login PC-RODC but couldnt because he is only allowed to logon to RODC-ITI only.png>)
*Figure 14: `u8` prevented from logging on to `PC-RODC` due to workstation logon restrictions.*

---

### 3.7 User Accounts, Group Policies, and Access Control

#### Main Domain (`iti.local`)

| User | Requirement | Implementation & Verification |
| :--- | :--- | :--- |
| **`u1@iti.local`** | Cannot log in to `PC1` on Saturday | Located in `Standard Users` OU; **Logon Hours** modified in ADUC to deny all hours on Saturday. |
| **`u2@iti.local`** | Can log in to `PC1` and RDP to `DC-ITI` without Domain Admin rights | Added to **Allow log on through Remote Desktop Services** under `User Rights Assignment` in Local Security Policy on `DC-ITI`. |
| **`u3@iti.local`** | Notepad++ installed on `PC1` by Domain Admin | Deployed as an MSI software package via Group Policy; verified installed on `PC-OFFLINEJOIN`. |
| **`u3@iti.local` & `u4@iti.local`** | Block USB drives, block Control Panel, set ITI logo wallpaper | Configured via Group Policy; verified on `u4` (`E:\ Access is denied`, Control Panel restriction message, and ITI logo desktop wallpaper). |

![u1 Logon Hours configuration](<images/DC-ITI makign user 1 in the standerd users OU and editing his logon hours to remove the satruday from its logon to hours.png>)
*Figure 15: `u1` Logon Hours configured in ADUC to deny Saturday logons.*

![u1 Saturday logon denied](<images/user u1 is restricted to logon to his computer on Saturdays after applying restrictions to his user profile in the active directory.png>)
*Figure 16: `u1` logon rejected on Saturday due to account time restrictions.*

![u2 Allow log on through Remote Desktop Services](<images/DC-ITI local security policy in local police  user right assignment allw log in through rpd service and  added user u2 to it.png>)
*Figure 17: `u2` added to *Allow log on through Remote Desktop Services* on `DC-ITI`.*

![u2 RDP to DC-ITI](<images/user u2 successfully RDP to DC-ITI from PC1 after allowing the user to RDP from the GPO.png>)
*Figure 18: `iti\u2` connected via RDP from `PC1` to `DC-ITI`.*

![u3 Notepad++ MSI deployed](<images/user u3 having his msi file installed (notepad++) on a machine PC-OFFLINEJOIN.png>)
*Figure 19: `iti\u3` running Notepad++ deployed via MSI on `PC-OFFLINEJOIN`.*

![u4 ITI wallpaper GPO](<images/user u4 have an intnended wallpaper because of a GPO.png>)
*Figure 20: `u4` desktop displaying the ITI logo wallpaper enforced by GPO.*

![u4 USB flash drive blocked](<images/user u4 tried to open a flash drive he inserted but couldnt because its been disabled by a GPO.png>)
*Figure 21: `u4` blocked from opening removable drive `E:\`.*

![u4 Control Panel blocked](<images/user u4 tried to open control panel but couldnt cuz its been dnied by a GPO.png>)
*Figure 22: `u4` blocked from opening Control Panel.*

#### Child Domain (`alex.iti.local`)

- **`user-5@alex.iti.local` (Roaming User Profile):** Placed in the `RoamingUsers` OU on `DC-ALEX` (`10.250.79.245`) with profile path `\\DC-ALEX\Profiles$\user-5.V6`. Files created on the desktop on `PC-ALEX` (`10.250.79.166`) remained available when `alex\user-5` logged on to `PC-OFFLINEJOIN` (`10.250.79.90`) in Cairo.
- **`user6@alex.iti.local`:** Verified browsing `https://www.web2.com` from `PC-ALEX` using the `DC-ALEX` secondary DNS zone (Figure 13).

![DC-ALEX RoamingUsers OU](<images/DC-ALEX creating an OU called Romaing users and have one user named user-5.png>)
*Figure 23: `user-5` inside the `RoamingUsers` OU on `DC-ALEX`.*

![user-5 roaming profile on PC-ALEX](<images/PC-ALEX user user-5 testing the romaing user from alex domain perspictive.png>)
*Figure 24: `alex\user-5` on `PC-ALEX` with roaming profile files stored at `\\DC-ALEX\Profiles$\user-5.V6`.*

![user-5 roaming profile in Cairo](<images/user user-5 roaming user which is from alex domain opening on the machine PC-OFFLINEJOIN whick in cairo and still having his desktop files located there.png>)
*Figure 25: `alex\user-5` logged in to `PC-OFFLINEJOIN` in Cairo with desktop files retained.*

#### Standalone Client (`PC4` — `10.250.79.68`)

- **`user7-local`:** Local account created under Computer Management -> Local Users and Groups on `PC4` (`10.250.79.68`).
- **Remote Administration & FTP Log Backup:** `PC4` establishes an RDP session to `webserver-local` (`10.250.79.172`) and retrieves the `W3SVC1` and `W3SVC2` IIS log directories over FTP into a local `backup logs` folder.

![user7-local on PC4](<images/pc4 computer managment  local users and gorup tabs creating a user user-7 local locally.png>)
*Figure 26: `user7-local` created in Local Users and Groups on `PC4`.*

![PC4 RDP to webserver-local](<new-images/pc4 using rdp to the webserver and in cmd using hostname which ouputs webserver-local and whoami which outputs the hostname slash administrator.jpg>)
*Figure 27: RDP session from `PC4` to `webserver-local` (`10.250.79.172`).*

![PC4 FTP via Internet Explorer](<images/pc4 usign ftp to the webserver using anothe rmehtod (internet exploerer).png>)
*Figure 28: `PC4` browsing the FTP root on `webserver-local` showing `FTPSVC3`, `W3SVC1`, and `W3SVC2`.*

![PC4 FTP log backup in File Explorer](<images/pc4 using ftp on the webserver to backup the logs using file exploerer method.png>)
*Figure 29: `W3SVC1` and `W3SVC2` log folders backed up from `webserver-local` to `PC4` (`backup logs`).*

---

## 4. Additional Enhancements and Challenges

After completing the core assignment requirements, the team designed and implemented additional infrastructure challenges to improve availability, storage resilience, remote routing/VPN access, centralized logging, OS deployment, and update management.

### 4.1 Fault-Tolerant Domain Controller (`DC-ITI-FAULT`)

- **Problem & Design Rationale:** Relying on a single writable domain controller (`DC-ITI` at `10.250.79.83`) creates a single point of failure for Active Directory authentication, DNS resolution, and Group Policy processing.
- **Implementation:** We deployed an additional writable domain controller named `DC-ITI-FAULT` (`10.250.79.80`) replicating Active Directory objects from `DC-ITI`.
- **Benefits & Scope:**
  - Provides **domain controller redundancy** and continuous **Active Directory availability** during planned maintenance or unexpected failure of `DC-ITI`.
  - Maintains synchronized user accounts, OUs, and directory changes via Active Directory multi-master replication.
  - To verify failover, `DC-ITI` was shut down while a newly created user (`iti\testu` in `Standard Users`) successfully authenticated on `PC1` using `DC-ITI-FAULT` alone.
  - *Note:* Adding a second domain controller improves authentication availability, but it does not by itself provide complete disaster recovery—separate system-state backups, off-site recovery procedures, and FSMO role management are still required in production.

![DC-ITI-FAULT replicating Active Directory](<new-images/Dc-iti-fault running and replicating the main dc (dc-iti) active directory.jpg>)
*Figure 30: `DC-ITI-FAULT` (`DC2`) running ADUC with replicated `Standard Users` accounts (`u1`, `u2`, `test`, `testu`).*

![DC-ITI-FAULT failover authentication test](<new-images/Proof testing the fault tolerance of dc-iti, shutting down the dc-iti and trying to login with a new user with dc-iti-fault only is working.jpg>)
*Figure 31: `iti\testu` successfully logging in on `PC1` while `DC-ITI` is powered off and only `DC-ITI-FAULT` is running.*

---

### 4.2 Additional Hard Drives and Storage Redundancy

- **Problem & Design Rationale:** Storing both the operating system and server data on a single disk limits capacity, complicates backup and recovery, and exposes all data to a single drive failure.
- **Implementation:** Additional virtual hard drives were added to **`DC-ITI`**, **`DC-ALEX`**, and **`webserver-local`** and configured using Windows Dynamic Disks:
  - **Mirrored (RAID-1) OS Volume (`C:`):** Disk 0 and Disk 1 (~`59.37 GB`) mirrored for OS boot/system resilience.
  - **RAID-5 Data Volume (`E:`):** Three disks (Disk 2, Disk 3, Disk 4, ~`199.96 GB` usable capacity) configured for data storage (`Finance`, `Marketing`, and server data).
- **Benefits & Verification:**
  - Separates the operating system from application/user data, expands storage capacity, simplifies volume organization and backup targeting, and tolerates single-disk failures.
  - Failure testing on `DC-ALEX` confirmed that taking one RAID-5 disk (`Disk 4`) offline places `DATA (E:)` into *Failed Redundancy* while read and write operations continue normally; taking a second disk (`Disk 3`) offline causes the RAID-5 volume to transition to *Failed*.
  - *Note:* Simply adding extra disks does not automatically provide redundancy or fault tolerance (basic/simple volumes offer no protection), and even RAID-1 or RAID-5 only protect against physical/virtual disk failure up to their parity/mirror limits—they do not replace regular backups against accidental deletion, corruption, or multi-disk loss.

![DC-ITI Mirrored and RAID-5 storage](<new-images/DC-ITI adding hard drive and making mirror partition and raid-5 for fault tolrance.jpg>)
*Figure 32: `DC-ITI` Disk Management showing mirrored `OS (C:)` and `RAID-5` `Data (E:)` volumes.*

![webserver-local Mirrored C volume](<new-images/webserver machine adding another hard drive and making a new mirror partiotion of the c partion for falult torlant.jpg>)
*Figure 33: `webserver-local` Disk Management showing mirrored `(C:)` across Disk 0 and Disk 1.*

![webserver-local RAID-5 Data volume](<new-images/webserver machine raid-5 partition.jpg>)
*Figure 34: `webserver-local` Disk Management showing `Data (E:)` configured as RAID-5 across Disk 2, Disk 3, and Disk 4.*

![DC-ALEX Mirrored C drive](<new-images/1) DC-ALEX Mirrored C drive redundancy.png>)
*Figure 35: `DC-ALEX` Disk Management showing mirrored `OS (C:)` across Disk 0 and Disk 1.*

![DC-ALEX RAID-5 Data volume](<new-images/2)DC-ALEx RAID-5 Data volume.png>)
*Figure 36: `DC-ALEX` Disk Management showing healthy `DATA (E:)` RAID-5 volume across Disk 2, Disk 3, and Disk 4.*

![DC-ALEX RAID-5 dummy data](<new-images/3)DC-ALEx  RAID 5 dummy data.png>)
*Figure 37: Sample data (`Finance\Financial Statement 2026`) created on `DC-ALEX` `DATA (E:)`.*

![DC-ALEX RAID-5 single disk offline](<new-images/4) DC-ALEx  failed redundancy after raid5 disk went offline.png>)
*Figure 38: `DATA (E:)` showing `Failed Redundancy` after `Disk 4` went offline.*

![DC-ALEX RAID-5 chkdsk recommendation](<new-images/5)DC-ALEx  failed redundancy 2.png>)
*Figure 39: Disk Management prompt recommending `chkdsk` on the degraded RAID-5 volume.*

![DC-ALEX RAID-5 read/write test](<new-images/6)DC-ALEx  Reading & writing test for raid-5 volume after 1 failed disk.png>)
*Figure 40: Successful reading and writing on `DATA (E:)\Marketing` while `Disk 4` is offline.*

![DC-ALEX RAID-5 two disks offline](<new-images/7) DC-ALEx  raid-5 volume failed after 2 drives went offline.png>)
*Figure 41: `DATA (E:)` transitioning to `Failed` after two disks (`Disk 3` and `Disk 4`) went offline.*

---

### 4.3 Routing (Windows Server RRAS and NAT)

- **Problem & Design Rationale:** We needed administrators on an external network (`PC-WAN` at `12.0.0.10`) to reach `DC-ITI` (`10.250.79.83`) via RDP for remote troubleshooting and administration, without having a dedicated physical router in the lab.
- **Implementation:** A Windows Server (`Router`) was configured with the **Routing and Remote Access Service (RRAS)** and **NAT** to act as a software router and gateway between the external WAN subnet (`12.0.0.0/24`) and the internal `iti.local` LAN (`10.250.79.0/24`).
- **Verification:** `PC-WAN` (`12.0.0.10`) successfully established an RDP session to `DC-ITI`, with RRAS NAT confirming inbound and outbound packet translation on the `WAN` interface. This approach provides realistic inter-subnet routing and gateway services entirely inside a virtualized lab.

![PC-WAN RDP to DC-ITI](<new-images/pc-wan on a differnt netwrok rpd-ing the dc-iti local network.png>)
*Figure 42: `PC-WAN` (`12.0.0.10`) connected via RDP through the RRAS NAT gateway to `DC-ITI` (`10.250.79.83`).*

![Router RRAS NAT statistics](<new-images/router machine routing and remote access service the nat tab after doing rdp.png>)
*Figure 43: RRAS NAT console on `Router` showing translated inbound and outbound packets on `WAN`.*

---

### 4.4 Multiple Network Interfaces (NICs)

Multiple NICs were configured on boundary machines to separate internal and external traffic and support routing/VPN connectivity:

- **`Router` (Two NICs):** Configured with a `LAN` NIC (`10.250.79.50`, connected to `ITI.LOCAL`) and a `WAN` NIC (`12.0.0.2`, connected to the external `12.0.0.0/24` network). Dual interfaces allow the server to isolate internal domain traffic from external WAN traffic while acting as the NAT gateway between both networks.
- **`RODC-Remote` (Multi-Homed + Virtual VPN Interface):** Configured with a private branch `LAN` NIC (`192.168.1.27`), a public interface (`12.0.0.20`), and a virtual PPP interface (`itivpn` at `172.16.1.2`), separating its local branch network from the encrypted VPN link back to Cairo.

![Router dual NICs](<new-images/Router having 2 nics one for the lan private and the other is wan public.png>)
*Figure 44: `Router` Network Connections showing dedicated `LAN` (`ITI.LOCAL`) and `WAN` interfaces.*

---

### 4.5 VPN Connectivity (`vpnu` / `itivpn` and `RODC-Remote`)

- **Problem & Design Rationale:** Joining and replicating a remote domain controller over an external/untrusted network without direct LAN connectivity or dedicated ISP leased lines requires an encrypted tunnel. Introducing VPN complements the RRAS router and supports geographically separated branches (such as remote sites relative to Cairo and Al-Arish).
- **Implementation:**
  - Created domain user `vpnu` on `DC-ITI` with **Network Access Permission** set to **Allow access** on the *Dial-in* tab.
  - `RODC-Remote` (`192.168.1.27` LAN / `12.0.0.20` public) established a PPP VPN connection (`itivpn`, assigned `172.16.1.2`, DNS `10.250.79.83`), joined `iti.local`, and replicated directly from `DC-ITI.ITI.LOCAL`.

![vpnu Dial-in Allow Access](<new-images/DC-ITI creating a vpn user named vpnu to connect to when using vpn and modfiying the dial in options to allow netwrok access.png>)
*Figure 45: `vpnu` Dial-in properties set to *Allow access* on `DC-ITI`.*

![RODC-Remote joining via VPN](<new-images/RODC-Remote joining the iti.local domain online by using vpn when he still have a private netwrok.png>)
*Figure 46: `RODC-Remote` connected over `itivpn` (`172.16.1.2`) and joining `iti.local`.*

![RODC-Remote replicating from DC-ITI](<new-images/RODC-Remote repliactiong from DC-ITI.ITI.LOCAL via vpn.png>)
*Figure 47: `RODC-Remote` replicating from `DC-ITI.ITI.LOCAL` over the VPN tunnel.*

---

### 4.6 Windows Event Collector (`WEC-ITI`)

- **Problem & Design Rationale:** Checking Event Viewer manually on every domain controller and workstation is time-consuming and makes it difficult to spot suspicious activity or cross-machine errors quickly. Centralizing event logs on a dedicated collector (`WEC-ITI` at `10.250.79.109`) provides unified monitoring and faster troubleshooting across the forest.
- **Why Source-Computer Initiated Subscription:** We chose a **Source computer initiated** subscription (`DC-eventlogs`) rather than Collector initiated because it is significantly more scalable for future growth—domain machines automatically contact the collector via Group Policy without requiring manual per-host polling setup on `WEC-ITI`.
- **Implementation:**
  1. Enabled WinRM (`winrm qc`) and configured the Windows Event Collector service (`wecutil qc`, Delay-Start) on `WEC-ITI`.
  2. Created subscription `DC-eventlogs` targeting **Forwarded Events**, filtering for **Critical**, **Warning**, and **Error** events across `Application`, `Setup`, `System`, and `Forwarded Events`, and scoped to `ITI\DC-ITI`, `ITI\DESKTOP-V8PA3LF`, `ITI\PC-RODC`, and `ALEX\DC-ALEX`.
  3. Published a GPO from `DC-ITI` enabling **Configure target Subscription Manager** with:
     ```text
     Server=http://WEC-iti.iti.local:5985/wsman/SubscriptionManager/WEC,Refresh=60
     ```
  4. Verified forwarded logs arriving in *Forwarded Events* on `WEC-ITI` from `DESKTOP-V8PA3LF.ITI.LOCAL`, `PC-RODC.ITI.LOCAL`, `DC-ITI.ITI.LOCAL`, and `DC-ALEX.ALEX.ITI.LOCAL`.

![WEC-ITI winrm qc and wecutil qc](<new-images/1- WES-ITI configuring the WinRm srevice and windows event collector wiht quick config command to enable event forwarding.jpg>)
*Figure 48: Configuring `winrm qc` and `wecutil qc` on `WEC-ITI`.*

![WEC-ITI subscription query filter](<new-images/2- WEC-ITI creating a source computer initiated  subscription on WEC and choosing the events to be forwaded from the domian computers  .jpg>)
*Figure 49: Creating the source-computer-initiated `DC-eventlogs` subscription and query filter.*

![WEC-ITI subscription computer groups](<new-images/3- WEC-ITI adding domain computers to the subscription in WEC.jpg>)
*Figure 50: Adding domain computers from `ITI` and `ALEX` to the `DC-eventlogs` subscription.*

![DC-ITI target Subscription Manager GPO](<new-images/4- DC-ITI GPO for creating the target subsription manger published on the domain computers.jpg>)
*Figure 51: `DC-ITI` GPO configuring the target Subscription Manager (`http://WEC-iti.iti.local:5985/wsman/SubscriptionManager/WEC`).*

![WEC-ITI Forwarded Events proof](<new-images/6- WEC-ITI proof that events been forwarded form the domain computers.jpg>)
*Figure 52: Events received in *Forwarded Events* on `WEC-ITI` from `iti.local` and `alex.iti.local` hosts.*

---

### 4.7 WinRM Configuration

- **Purpose & Role:** Windows Remote Management (WinRM) implements WS-Management for remote PowerShell/server administration and serves as the underlying transport protocol used by Windows Event Forwarding (`port 5985`) to deliver logs from source machines to `WEC-ITI`.
- **Implementation:** WinRM was enabled on `WEC-ITI` via `winrm qc` (Figure 48), and on source workstations (`PC1-RODC`) by running `gpupdate` followed by `net start winrm` so the Event Forwarding GPO took effect and event transmission began.

![Starting WinRM on source computer](<new-images/5- strating winrm service on source computer to start forwarding events.png>)
*Figure 53: Running `gpupdate` and `net start winrm` on `PC1-RODC` to enable remote management and event forwarding.*

---

### 4.8 Windows Deployment Services (WDS)

- **Server:** `dc2` configured with the **Windows Deployment Services** role for network-based OS deployment.
- **Image Setup:** Added a Windows 10 Pro (`en-US`, `x64`) `.wim` install image under `ImageGroup1` in *Install Images* (with `0` Prestaged Devices).
- **Verification:** A network-booted client loaded the WDS Windows Setup wizard, selected `Windows 10 Pro`, and proceeded through the installation stages (*Copying Windows files* / *Getting files ready for installation*).

![WDS console on dc2](<images/WDS in windows deplyoemnt service on servers dc2 prestaged devices tab also showing that in install imags tab there is an object named ImageGroup1.jpg>)
*Figure 54: WDS console on `dc2` showing `ImageGroup1` under Install Images.*

![WDS Windows Setup locale screen](<new-images/1. PC trying to install winodws iso from WDS.jpg>)
*Figure 55: Client booting into WDS Windows Setup (Locale and Keyboard selection).*

![WDS Windows 10 Pro selection](<new-images/2. PC choosing the iso version WDS.PNG>)
*Figure 56: Selecting `Windows 10 Pro` (`en-US`, `x64`) from the WDS image list.*

![WDS Installing Windows](<new-images/3. PC setting up the windows from theWDS.PNG>)
*Figure 57: Client installing Windows 10 via WDS.*

---

### 4.9 Windows Server Update Services (WSUS)

- **Server:** `DC1` configured with **Update Services (WSUS)** to centralize Windows update management across domain machines.
- **Verification:** The WSUS console (*All Computers* -> *Unassigned Computers*) lists `pc1.iti.local` (`Windows 10 Pro`, `en-US`) reporting to `DC1`.

![WSUS console on DC1](<images/WSUS in the update service in DC1 updates computers all computers showing pc1.iti.local opreatinf winodws 10 and being installed an update.jpg>)
*Figure 58: WSUS console on `DC1` displaying `pc1.iti.local` under *All Computers*.*

---

## 5. Testing and Verification

| Component / Requirement | Verification Method | Result | Evidence |
| :--- | :--- | :--- | :--- |
| `www.web1.com` (HTTP) & `www.web2.com` (HTTPS) | `nslookup` & Edge browser on `PC4` | Resolved via `DNS-local`; HTTP `web1` & HTTPS `web2` loaded (`http://www.web2.com` returned 404) | Figures 1–3, 6 |
| FTP IIS log backup & RDP (`PC4` -> `webserver-local`) | IE/File Explorer FTP & RDP session | `W3SVC1`/`W3SVC2` copied to `backup logs`; RDP connected to `10.250.79.172` | Figures 27–29 |
| Offline & Online Domain Join (`iti.local`) | `djoin /requestODJ` on `PC1`; domain join on `PC-RODC` | Both joined `iti.local` successfully | Figures 8–9 |
| `DC-ALEX` Secondary DNS (`web2.com`) | `alex\user6` browsing `https://www.web2.com` on `PC-ALEX` | Resolved via `DC-ALEX` & loaded site | Figures 12–13 |
| `RODC-ITI` (Al-Arish) & `u8` restrictions | `u8` logon attempt on `PC-RODC` | Denied workstation logon; `u8` reserved for `RODC-ITI` administration | Figure 14 |
| `u1` Saturday restriction & `u2` RDP to `DC-ITI` | Interactive logon (`u1`); RDP (`u2`) | `u1` blocked on Saturday; `u2` connected via RDP to `DC-ITI` | Figures 15–18 |
| `u3` Notepad++ & `u4` GPOs | App launch (`u3`); desktop, USB `E:\`, Control Panel (`u4`) | Notepad++ installed; wallpaper set; USB & Control Panel blocked | Figures 19–22 |
| `user-5` Roaming Profile | Login on `PC-ALEX` & `PC-OFFLINEJOIN` (Cairo) | Desktop files persisted across domains/sites | Figures 23–25 |
| `DC-ITI-FAULT` redundancy *(Enhancement)* | Shutdown `DC-ITI` & login as `iti\testu` on `PC1` | Authenticated successfully via `DC-ITI-FAULT` | Figures 30–31 |
| Mirrored (`C:`) & RAID-5 (`E:`) storage *(Enhancement)* | 1-disk & 2-disk offline tests on `DC-ALEX` | 1 disk offline: read/write worked (*Failed Redundancy*); 2 disks offline: *Failed* | Figures 32–41 |
| RRAS NAT & VPN `RODC-Remote` *(Enhancement)* | `PC-WAN` RDP; `RODC-Remote` join & replication | NAT packets translated; `RODC-Remote` replicated via `itivpn` | Figures 42–47 |
| WEC & WinRM *(Enhancement)* | `winrm qc`, `wecutil qc`, GPO, `net start winrm` | Forwarded events received on `WEC-ITI` from `iti.local` & `alex.iti.local` | Figures 48–53 |
| WDS & WSUS *(Enhancement)* | PXE Windows 10 setup; WSUS *All Computers* | Windows 10 Pro deployed via WDS; `pc1.iti.local` registered in WSUS | Figures 54–58 |

---

## 6. Conclusion

The project delivered a complete Windows Server 2022 environment covering both the core assignment requirements—external web/FTP/DNS services, the `iti.local` root domain, the `alex.iti.local` child domain with secondary DNS resolution, the Al-Arish RODC, and GPO/user access controls—and a suite of self-initiated infrastructure enhancements including `DC-ITI-FAULT` domain controller redundancy, mirrored and RAID-5 storage volumes, RRAS NAT routing with dual NICs, VPN-connected `RODC-Remote`, centralized event forwarding with WEC and WinRM, WDS network deployment, and WSUS update management.
