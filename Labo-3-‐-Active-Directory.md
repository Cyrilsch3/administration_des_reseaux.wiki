# Labo 3 - Active Directory

## 1. Network Topology and Infrastructure

The base infrastructure was deployed on a **Proxmox** hypervisor, with routing handled by **pfSense**.

* **Virtualization:** Virtual machines deployed using `SAN-LVM` storage, VirtIO SCSI controller, and driver integration via `virtio-win.iso`.

* **Network (vmnets VLAN-aware):**

  * **VLAN 120 (Servers):** `10.12.0.0/24` network. pfSense gateway at `10.12.0.254`. Domain Controller IP: `10.12.0.51`.

  * **VLAN 121 (Clients):** `10.12.1.0/24` network. pfSense gateway at `10.12.1.254`.

* **Network Services:** DHCP relay configured on pfSense for VLAN 121, pointing to the Active Directory server (`10.12.0.51`).

<img width="243" height="44" alt="image" src="https://github.com/user-attachments/assets/8b1ec4fa-4d6d-452a-a015-3d3c7a5521ab" />
<img width="995" height="84" alt="image" src="https://github.com/user-attachments/assets/a8cf8b81-400c-4fc1-ba2a-fb537d476743" />


## 2. Domain Controller Deployment

A Windows Server 2025 machine was promoted as the primary domain controller.

* **Domain created:** `infra.lab`

* **Installed and configured roles:**

  * **AD DS** (Active Directory Domain Services)

<img width="1166" height="816" alt="image" src="https://github.com/user-attachments/assets/f2c87728-f30e-4f4d-bc2b-2257fcb2ef18" />

  * **DNS** (Local domain name resolution)

<img width="838" height="233" alt="image" src="https://github.com/user-attachments/assets/895db261-2bf4-4a3e-8ae2-8199c1b78779" />

  * **DHCP** (Lease distribution for the Client VLAN, authorized in AD)

<img width="398" height="256" alt="image" src="https://github.com/user-attachments/assets/87aff522-21dc-4222-b131-936d97ffbaf3" />


## 3. Active Directory Structure and Objects

To follow best practices and enable the application of Group Policy Objects (GPOs), a hierarchical structure of Organizational Units (OUs) was implemented to replace the default containers.

* **OUs creation:** `OU_users`, `OU_Groups`, and `OU_Computers`.

* **Objects creation:**

  * Created a global security group named `students` in `OU_Groups`.

  * Created a standard user account (e.g., `HE134050`) in `OU_users`.

  * Membership: The user was successfully added to the `students` security group.

<img width="541" height="267" alt="image" src="https://github.com/user-attachments/assets/19c65e5f-b014-4254-b4fb-b35f68f813eb" />

<img width="644" height="146" alt="image" src="https://github.com/user-attachments/assets/d5279e58-873c-4988-b7b1-6de49d74c2fb" />


## 4. Client Workstation Integration

The Windows client machine was configured to join the corporate environment.

1. Obtained a dynamic IP address via the server's DHCP (`10.12.1.100`) with the AD server set as the primary DNS.

2. Successfully joined the `infra.lab` domain.

3. Moved the computer object from the default container to the `OU_Computers` organizational unit.

4. Validated logon with the previously created standard user account.

<img width="850" height="703" alt="image" src="https://github.com/user-attachments/assets/25a01444-7bfe-4afc-b590-d3ccda6ae67c" />


## 5. Group Policy Objects (GPO)

To ensure centralized management of the IT environment, a unified GPO named `GPO_Globale_Infra` was created and linked to the root of the `infra.lab` domain. It deploys three major settings:

* **Password Policy:** Enabled the *Password must meet complexity requirements* setting.

* **Time Synchronization (NTP):** Configured the Windows NTP client in `NT5DS` mode (domain hierarchy), so domain members synchronize their clock with the domain controller (`10.12.0.51`). Note: the `NtpServer` value (`10.12.0.51,0x9`) is only used when the type is `NTP`; with `NT5DS`, the client follows the domain hierarchy.

* **Remote Access (RDP):**

  * Enabled the RDP service via Administrative Templates.

  * Granted the *Allow log on through Remote Desktop Services* user right specifically to the `students` group.

These policies were validated on the client side using the `gpupdate /force` command, successfully allowing the user to connect via RDP with their complex password.

## 6. Theoretical Concepts

**1. FSMO (Flexible Single Master Operations) Roles**
Active Directory operates on a multi-master replication model. However, to prevent conflicts during critical operations (e.g., domain creation, database schema modification), AD uses FSMO roles. These 5 roles designate the specific server (Single Master) that has the exclusive right to perform these operations.

**2. GPO (Group Policy Object)**
A set of rules used to centrally manage system configurations, security, and software deployment. It is used to massively and silently automate the configuration of hundreds of computers and users on the network, without requiring manual intervention on each workstation.

**3. Active Directory Groups**

* **Type:** A **Security Group** has a Security Identifier (SID) and is used to assign access rights to network resources. A **Distribution Group** has no SID and is strictly used as an email distribution list for messaging servers.

* **Scopes of a Security Group:**

  * **Domain Local:** Used to assign permissions to resources within its own domain (can include members from anywhere in the forest).

  * **Global:** Used to organize users or computers within the same domain that share a similar role or function.

  * **Universal:** Used in large, multi-domain infrastructures to group members and access resources across the entire forest (requires the Global Catalog).



