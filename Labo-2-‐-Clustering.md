# Rapport de Laboratoire 2 : Clustering et SAN (Proxmox)

**Groupe :** 12
**Nœuds Proxmox :** `hyps1201` et `hyps1202`
**Hôte physique de base :** `hyp-03`

---

## 1. Introduction
Ce rapport documente les étapes de mise en place d'un cluster Proxmox (base nécessaire à la haute disponibilité), ainsi que la configuration d'un réseau de stockage (SAN) partagé via iSCSI et LVM, conformément aux exigences du laboratoire.

## 2. Préparation du Réseau

Pour assurer l'isolation des différents trafics (management, stockage, migration, et machines virtuelles), nous avons configuré de nouveaux ponts réseau (Linux Bridges) sur les deux hyperviseurs.

### Tableau de configuration des ponts

| Nom du Bridge | Fonction | IP `hyps1201` | IP `hyps1202` | Spécificités |
| :--- | :--- | :--- | :--- | :--- |
| `san` | Réseau de stockage (SAN) | `10.250.0.12/24` | `10.250.0.112/24` | MTU 9000 |
| `mig` | Migration des VMs | `10.250.1.12/24` | `10.250.1.112/24` | - |
| `vmNet` | Trafic des VMs | *Aucune* | *Aucune* | VLAN aware (VLANs activés) |
| `vmbr0` | Management (Existant) | `172.31.80.12/24`| `172.31.80.112/24`| - |

## 3. Création du Cluster Proxmox

Nous avons regroupé nos deux hyperviseurs indépendants en une entité logique unique.

1. **Initialisation :** Création du cluster `Cluster12` depuis le nœud 1 (`hyps1201`).
2. **Jonction :** Utilisation des informations de jonction (Join Information) sur le nœud 2 (`hyps1202`).
3. **Optimisation :** Dans `Datacenter > Options > Migration Settings`, le trafic de migration a été explicitement routé sur le réseau `migration` (pont `mig`).

## 4. Configuration du SAN (Stockage Partagé)

Afin de permettre la migration à chaud des machines virtuelles, nous avons connecté les hyperviseurs à l'espace de stockage SAN de l'école.

### 4.1. Connexion iSCSI
*   **Identification du portail :** Sachant que nos VMs tournent sur l'hyperviseur physique `hyp-03`, notre `HYPID` est `03`. L'adresse du portail est donc `10.250.0.203`.
*   **Ajout du stockage :**
    *   **ID :** `SAN-iSCSI`
    *   **Portal :** `10.250.0.203`
    *   **Target :** Sélection de la cible correspondant au Groupe 12.

### 4.2. Formatage en LVM Partagé
*   **Ajout du LVM :** Depuis `Datacenter > Storage > Add > LVM`.
*   **Base Storage :** Sélection de `SAN-iSCSI`.
*   **Base Volume :** Sélection du LUN brut (`CH 00 ID 0 LUN 0`).
*   La case **Shared** a été cochée pour autoriser l'accès simultané par les deux nœuds (`hyps1201` et `hyps1202`). Le volume a été nommé `SAN-LVM`.

## 5. Validation Initiale

### Pour valider l'infrastructure, deux machines virtuelles Debian ont été vérifiées :
*   **VM1 :** `10.12.0.50`
*   **VM2 :** `10.12.0.52`

### Avant la migration, la VM1 peut pinguer la VM2 et inversement 

<img width="610" height="230" alt="image" src="https://github.com/user-attachments/assets/dcd404ff-7167-43a6-95eb-12aa10823d2c" />

<img width="553" height="150" alt="image" src="https://github.com/user-attachments/assets/8e58f318-d28d-42fd-a5cf-55ff20233ea7" />

### Migration de vm1 vers hyps1202

<img width="596" height="251" alt="image" src="https://github.com/user-attachments/assets/20dc5117-460e-4e1e-b235-ad7df71c8ca2" />

La migration a bien été effectuée 

<img width="794" height="488" alt="image" src="https://github.com/user-attachments/assets/429f36a4-8fa3-4380-b855-69d29fd20ced" />

### Test de connectivité : 

De vm1 sur hyps1202 vers vm2 sur hyps1201

<img width="348" height="83" alt="image" src="https://github.com/user-attachments/assets/304931d0-f14d-444a-a245-7887aacbcfa1" />

De vm2 sur hyps1201 vers vm1 sur hyps1202

<img width="534" height="100" alt="image" src="https://github.com/user-attachments/assets/62a693eb-2e93-4e86-bb30-83e7f47f6bee" />





