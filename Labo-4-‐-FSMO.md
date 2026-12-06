# Lab 4: Active Directory Administration — FSMO Roles (`infra.lab`)

## 1. Infrastructure Architecture

The laboratory runs on a virtualized **Proxmox VE** environment hosting the **`infra.lab`** Active Directory domain (VLAN 120 — `10.12.0.0/24`, pfSense gateway `10.12.0.254`):

| Role / Machine | VM ID | Hostname | IP Address | Roles / Functions |
| :--- | :---: | :--- | :--- | :--- |
| **Primary Domain Controller** | `120` | `SRV-AD01` | `10.12.0.51` | AD DS, DNS, Global Catalog (GC), initial holder of all 5 FSMO roles |
| **Secondary Domain Controller** | `122` | `SRV-AD02` | `10.12.0.52` | AD DS, DNS, Global Catalog (GC) |
| **Client Workstation** | `121` | `CLIENT-AD01` | `10.12.1.100` | Windows client joined to the `infra.lab` domain |

---

## 2. Deployment of the Second Domain Controller (`SRV-AD02`)

### 2.1 Topology Verification and Domain Integration

After configuring static networking (`10.12.0.52/24`, DNS pointing to `10.12.0.51`) and synchronizing the time zone to `UTC+01:00` (essential to prevent Kerberos authentication failures beyond a 5-minute clock skew), `SRV-AD02` was promoted as a secondary domain controller with **DNS** and **Global Catalog (GC)** enabled.

* **Proxmox Topology (`SRV-AD01` and `SRV-AD02` running simultaneously):**

<img width="328" height="362" alt="Proxmox Topology" src="https://github.com/user-attachments/assets/28492450-b6e2-4e95-a112-4c4dc82f6081" />

* **Active Directory Users and Computers (`Domain Controllers`):**

<img width="748" height="220" alt="Domain Controllers ADUC" src="https://github.com/user-attachments/assets/e1c87e41-909f-43d6-b635-77d9c5ef1a3e" />

### 2.2 Initial FSMO Roles State

Running `netdom query fsmo` confirms that upon promotion, all 5 Operations Master roles (2 forest-wide and 3 domain-wide) are held by **`SRV-AD01.infra.lab`**:

* **Forest-wide:** *Schema Master*, *Domain Naming Master*
* **Domain-wide:** *PDC Emulator*, *RID Pool Manager*, *Infrastructure Master*

<img width="569" height="406" alt="Initial FSMO State" src="https://github.com/user-attachments/assets/14681072-1444-430c-a405-c56fe0501cb2" />

---

## 3. FSMO Roles Failover Procedure

### 3.1 Planned Graceful Transfer

When both domain controllers are online and reachable, roles can be transferred cleanly without data loss using PowerShell:

```powershell
# Transfer all 5 FSMO roles (0=PDCEmulator, 1=RIDMaster, 2=InfrastructureMaster, 3=SchemaMaster, 4=DomainNamingMaster)
Move-ADDirectoryServerOperationMasterRole -Identity "SRV-AD02" -OperationMasterRole 0,1,2,3,4
```

* **Post-transfer verification (`netdom query fsmo`):**

<img width="549" height="155" alt="FSMO Transferred to SRV-AD02" src="https://github.com/user-attachments/assets/3e0bb8a7-2b88-4f53-9e6f-e6aaa7140a2c" />

*(Note: via GUI, the transfer requires three separate MMC consoles: **Active Directory Users and Computers** for RID/PDC/Infrastructure, **Active Directory Domains and Trusts** for the Domain Naming Master, and the **Active Directory Schema** snap-in via `mmc.exe` after registering `regsvr32 schmmgmt.dll` for the Schema Master.)*

### 3.2 Forced Seizure During a Critical Outage (`Seize`)

In the event of an abrupt hardware failure of the FSMO role holder (`SRV-AD02` powered off abruptly via **Stop** in Proxmox), the surviving domain controller (`SRV-AD01`) must forcibly seize the roles using the `-Force` parameter or `ntdsutil`:

* **Abrupt failure simulation of `SRV-AD02` (VM `122` stopped):**

<img width="295" height="422" alt="SRV-AD02 Outage Simulation" src="https://github.com/user-attachments/assets/2123aaf7-74ec-448b-a42e-72a80a603645" />

```powershell
# Seize FSMO roles in PowerShell
Move-ADDirectoryServerOperationMasterRole -Identity "SRV-AD01" -OperationMasterRole 0,1,2,3,4 -Force

# Interactive alternative via ntdsutil (e.g., for Domain Naming Master)
ntdsutil
roles
connections
connect to server SRV-AD01
quit
seize naming master
```

* **Post-seizure verification (`netdom query fsmo`):**

<img width="525" height="198" alt="FSMO Seized on SRV-AD01" src="https://github.com/user-attachments/assets/bc1c8c9e-fcd5-4b49-9b0c-692c6b4188eb" />

> **Warning (Active Directory Safety Rule):** In a production environment, a domain controller whose FSMO roles have been forcibly seized (`Seize`) must never be brought back online on the same network as-is, as doing so will trigger replication conflicts (*Split-Brain* / *USN Rollback*). It must be demoted offline and have its metadata cleaned up from ADUC, Sites and Services, and DNS before any reintegration.

---

## 4. FSMO Unavailability Scenarios *(To be completed with test screenshots)*

### 4.1 Schema Master
* **Action:** Shut down the DC holding the *Schema Master* role (`SRV-AD01`), then attempt to add a new attribute (`attributeSchema`) via `adsiedit.msc` (*Schema* naming context).
* **Observation:** *(Insert error screenshot)* — Write access to the schema is blocked and attribute creation fails (*cannot contact the Schema Master*).
* **Analysis:** The schema is shared across the entire forest. Only one domain controller (*Schema Master*) holds write permissions to the `Schema` partition to prevent conflicting or incompatible structural changes to Active Directory classes and attributes.

### 4.2 Domain Naming Master
* **Action:** Shut down the DC holding the *Domain Naming Master* role (`SRV-AD01`), then attempt to add a new domain to the forest (by promoting a new server with *Add a new domain to an existing forest*); *Active Directory Domains and Trusts* (`domain.msc`) is only used to check which DC holds the role.
* **Observation:** *(Insert screenshot)* — Domain creation fails because the master responsible for domain namespace registration is unreachable.
* **Analysis:** This role ensures the uniqueness of DNS and NetBIOS names for every domain and application partition within the forest. Without it, no domain can be added or removed.

### 4.3 RID Master
* **Action:** Shut down the DC holding the *RID Master* role (`SRV-AD01`), then attempt to create ten new users in *Active Directory Users and Computers*.
* **Observation:** *(Insert screenshot)* — Creating the 10 users succeeds as long as `SRV-AD02`'s local pool of 500 RIDs is not depleted, but fails once the pool reaches zero.
* **Analysis:** Each domain controller is allocated a sequential block of 500 Relative Identifiers (**RIDs**) by the *RID Master* to generate unique Security Identifiers (**SIDs**) for newly created security principals. Without the *RID Master*, a DC cannot replenish its RID pool once it is exhausted, and therefore can no longer create new users, groups or computer accounts.