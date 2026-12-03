# Lab 5: Infrastructure Monitoring with LibreNMS and SNMPv3

## 1. Objective & Architecture Overview

The objective of this lab is to deploy a centralized network and infrastructure monitoring server (**LibreNMS**) using Docker Compose on Ubuntu Server (`SRV-NMS01`), and to configure secure **SNMPv3** (`authPriv`) monitoring across both Proxmox VE hypervisors (`hyps1201` and `hyps1202`) without altering the existing pfSense firewall routing rules used by previous labs.

### Network & Infrastructure Topology

| Host / VM | Role | Primary Interface (Lab LAN) | Management Interface (`vmbr0`) | Credentials / SNMPv3 Config |
| :--- | :--- | :--- | :--- | :--- |
| **`SRV-NMS01`** | LibreNMS Docker Host (Ubuntu Server) | `ens18`: `10.12.0.53/24` (GW `10.12.0.254`) | `ens19`: `172.31.80.232/24` (No GW) | Linux User: `stu12` / Web Admin: `admin` (`Admin2026`) |
| **`hyps1201`** | Proxmox VE Hypervisor 1 | — | `vmbr0`: `172.31.80.12/24` | SNMPv3 `authPriv` (`nmsuser` / SHA / AES / `Admin2026`) |
| **`hyps1202`** | Proxmox VE Hypervisor 2 | — | `vmbr0`: `172.31.80.112/24` | SNMPv3 `authPriv` (`nmsuser` / SHA / AES / `Admin2026`) |

---

## 2. LibreNMS Deployment via Docker Compose (`SRV-NMS01`)

### 2.1 Container Stack Initialization
On `SRV-NMS01` (`10.12.0.53`), Docker and the Docker Compose plugin were installed. The official LibreNMS Docker Compose example files were fetched into `~/nms/compose` and started in detached mode:

```bash
mkdir -p ~/nms && cd ~/nms
curl -L [https://github.com/librenms/docker/archive/master.tar.gz](https://github.com/librenms/docker/archive/master.tar.gz) | tar xz --strip=2 docker-master/examples/compose
cd compose
sudo docker compose up -d
```

All core microservices (`librenms`, `mariadb`, `redis`, `dispatcher`, `syslogng`, `snmptrapd`) initialized and reached a healthy running state (`Up`).

<img width="1238" height="432" alt="LibreNMS Docker Compose deployment" src="https://github.com/user-attachments/assets/f983b5a1-5c6a-4a3c-a5b0-9347c1a2c4c2" />

### 2.2 Web Setup & Administrator Account
Accessing `http://10.12.0.53:8000` launched the LibreNMS web installer. Database migrations completed, the `APP_KEY` was generated, and the initial administrator account (`admin` / `Admin2026`) was created.

<img width="1252" height="479" alt="LibreNMS Web Installer completion" src="https://github.com/user-attachments/assets/e667ae38-b22d-4905-9d45-f4a9264fb917" />

<img width="1443" height="851" alt="LibreNMS Dashboard after login" src="https://github.com/user-attachments/assets/d04e893d-cae8-4d5f-bf15-a2a3b1f7844a" />

---

## 3. Network Isolation & Dual-Homed Routing (`ens19`)

Because the Proxmox management network (`172.31.80.0/24`) is isolated on the WAN side of `pfSense` (`10.12.0.254`), direct ICMP/SNMP traffic from `10.12.0.53` was blocked by default. Rather than modifying `pfSense` WAN rules—which could impact previous Active Directory and routing labs—a secondary virtual NIC (`ens19`) attached to `vmbr0` was added exclusively to `SRV-NMS01` without a default gateway:

```yaml
# /etc/netplan/60-mgmt.yaml
network:
  version: 2
  ethernets:
    ens19:
      addresses:
        - 172.31.80.232/24
```

After applying Netplan (`sudo netplan apply`), `SRV-NMS01` retained its default route via `10.12.0.254` on `ens18` while gaining direct Layer 2 reachability to `172.31.80.12` (`hyps1201`) and `172.31.80.112` (`hyps1202`).

---

## 4. SNMPv3 (`authPriv`) Configuration on Proxmox Nodes

On both hypervisors (`hyps1201` and `hyps1202`), `snmpd` and `snmp` were installed. An authenticated and encrypted **SNMPv3** user (`nmsuser`) was created using **SHA** for authentication and **AES** for privacy encryption:

```bash
apt install -y snmpd snmp
systemctl stop snmpd
net-snmp-create-v3-user -ro -A Admin2026 -a SHA -X Admin2026 -x AES nmsuser

cat << 'EOF' > /etc/snmp/snmpd.conf
agent