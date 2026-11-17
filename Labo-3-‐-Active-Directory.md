# Labo 3 - Active Directory

## 1. Network Topology and Infrastructure

The base infrastructure was deployed on a **Proxmox** hypervisor, with routing handled by **pfSense**.

* **Virtualization:** Virtual machines deployed using `SAN-LVM` storage, VirtIO SCSI controller, and driver integration via `virtio-win.iso`.

* **Network (vmnets VLAN-aware):**

  * **VLAN 120 (Servers):** `10.12.0.0/24` network. pfSense gateway at `10.12.0.254`. Domain Controller IP: `10.12.0.51`.

  * **VLAN 121 (Clients):** `10.12.1.0/24` network. pfSense gateway at `10.12.1.254`.

* **Network Services:** DHCP relay configured on pfSense for VLAN 121, pointing to the Active Directory server (`10.12.0.51`).

## 2. Domain Controller Deployment

A Windows Server 2025 machine was promoted as the primary domain controller.

* **Domain created:** `infra.lab`

* **Installed and configured roles:**

  * **AD DS** (Active Directory Domain Services)

  * **DNS** (Local domain name resolution)

  * **DHCP** (Lease distribution for the Client VLAN, authorized in AD)

## 3. Active Directory Structure and Objects

To follow best practices and enable the application of Group Policy Objects (GPOs), a hierarchical structure of Organizational Units (OUs) was implemented to replace the default containers.

* **OUs creation:** `OU_users`, `OU_Groups`, and `OU_Computers`.

* **Objects creation:**

  * Created a global security group named `students` in `OU_Groups`.

  * Created a standard user account (e.g., `HE134050`) in `OU_users`.

  * Membership: The user was successfully added to the `students` security group.

## 4. Client Workstation Integration

The Windows client machine was configured to join the corporate environment.

1. Obtained a dynamic IP address via the server's DHCP (`10.12.1.100`) with the AD server set as the primary DNS.

2. Successfully joined the `infra.lab` domain.

3. Moved the computer object from the default container to the `OU_Computers` organizational unit.

4. Validated logon with the previously created standard user account.

## 5. Group Policy Objects (GPO)

To ensure centralized management of the IT environment, a unified GPO named `GPO_Globale_Infra` was created and linked to the root of the `infra.lab` domain. It deploys three major settings:

* **Password Policy:** Enabled the *Password must meet complexity requirements* setting.

* **Time Synchronization (NTP):** Configured the Windows NTP client to force synchronization with the domain controller (Server: `10.12.0.51,0x9`, Type: `NT5DS`).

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



