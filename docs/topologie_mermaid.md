# Diagrammes Topologie Reseau - Superinfo

## Diagramme 1: Architecture Globale

```mermaid
flowchart TB
    subgraph Internet
        ISP1[Swisscom 1Gbps]
        ISP2[Init7 500Mbps]
        CF[Cloudflare WAF/Anti-DDoS]
    end

    subgraph Perimetre
        R1[Routeur Cisco ISR 1100 #1]
        R2[Routeur Cisco ISR 1100 #2]
        FW1[FortiGate 60F Primary]
        FW2[FortiGate 60F Secondary]
    end

    subgraph Core[Reseau Core]
        SW_CORE[Switch Core Catalyst 1000]
        SW_SRV[Switch Serveurs PoE]
        SW_B1[Switch Bureau 1]
        SW_B2[Switch Bureau 2]
    end

    subgraph DMZ[VLAN 30 - DMZ]
        WEB1[SRV-WEB-01]
        WEB2[SRV-WEB-02]
    end

    subgraph Servers[VLAN 20 - Serveurs Internes]
        PROD1[SRV-PROD-01 VMware]
        PROD2[SRV-PROD-02 VMware]
        direction TB
        VM1[VM: DC01/DC02]
        VM2[VM: SQL01]
        VM3[VM: APP01]
        VM4[VM: MON01]
    end

    subgraph CloudStd[VLAN 40 - Cloud Standard]
        CS1[SRV-CLOUD-STD-01]
        CS2[SRV-CLOUD-STD-02]
        CS3[SRV-CLOUD-STD-03]
    end

    subgraph CloudHA[VLAN 50 - Cloud HA]
        CH1[SRV-CLOUD-HA-01]
        CH2[SRV-CLOUD-HA-02]
        LB[HAProxy Load Balancer]
    end

    subgraph Storage[Stockage]
        NAS1[NAS Synology Principal]
        NAS2[NAS Synology Backup]
        SAN[SAN PowerVault]
    end

    subgraph Backup[VLAN 100 - Backup]
        BKPSRV[SRV-BACKUP Acronis]
        CLOUD_BKP[Cloud Backup Exoscale]
    end

    ISP1 --> R1
    ISP2 --> R2
    CF --> ISP1
    R1 <--> R2
    R1 --> FW1
    R2 --> FW2
    FW1 <-.HA.-> FW2
    FW1 --> SW_CORE

    SW_CORE --> SW_SRV
    SW_CORE --> SW_B1
    SW_CORE --> SW_B2

    SW_SRV --> DMZ
    SW_SRV --> Servers
    SW_SRV --> CloudStd
    SW_SRV --> CloudHA
    SW_SRV --> Storage
    SW_SRV --> Backup

    PROD1 --> VM1
    PROD1 --> VM2
    PROD2 --> VM3
    PROD2 --> VM4

    CH1 <--> LB
    CH2 <--> LB

    BKPSRV --> CLOUD_BKP
    NAS1 --> BKPSRV
```

## Diagramme 2: Segmentation VLANs

```mermaid
flowchart LR
    subgraph Firewall[FortiGate - Routage Inter-VLAN]
        FW[Firewall]
    end

    subgraph VLANs
        V10[VLAN 10\nMGMT\n10.0.10.0/24]
        V20[VLAN 20\nSERVERS\n10.0.20.0/24]
        V30[VLAN 30\nDMZ\n10.0.30.0/24]
        V40[VLAN 40\nCLOUD-STD\n10.0.40.0/24]
        V50[VLAN 50\nCLOUD-HA\n10.0.50.0/24]
        V60[VLAN 60\nADMIN\n10.0.60.0/24]
        V70[VLAN 70\nCREATIVE\n10.0.70.0/24]
        V80[VLAN 80\nPRODUCTION\n10.0.80.0/24]
        V90[VLAN 90\nGUEST\n10.0.90.0/24]
        V100[VLAN 100\nBACKUP\n10.0.100.0/24]
    end

    FW --> V10
    FW --> V20
    FW --> V30
    FW --> V40
    FW --> V50
    FW --> V60
    FW --> V70
    FW --> V80
    FW --> V90
    FW --> V100

    style V30 fill:#ff6b6b
    style V90 fill:#ffd93d
    style V100 fill:#6bcb77
```

## Diagramme 3: Flux de Securite

```mermaid
flowchart TB
    subgraph External[Zone Externe]
        USER[Utilisateurs Internet]
        ATTACKER[Menaces]
    end

    subgraph Protection[Couches de Protection]
        CF[Cloudflare\nWAF + Anti-DDoS]
        FW[FortiGate\nIPS/IDS + Firewall]
        WAF_INT[WAF Interne]
    end

    subgraph DMZ
        WEB[Serveurs Web\nE-commerce]
    end

    subgraph Internal[Zone Interne]
        APP[Applications]
        DB[Bases de donnees]
        BACKUP[Sauvegardes]
    end

    USER -->|HTTPS| CF
    ATTACKER -->|Attaque| CF
    CF -->|Filtre| FW
    CF -.->|Bloque| ATTACKER
    FW -->|Inspecte| DMZ
    FW -->|Autorise| Internal
    DMZ --> WAF_INT
    WAF_INT --> APP
    APP --> DB
    DB --> BACKUP

    style ATTACKER fill:#ff0000
    style CF fill:#f8961e
    style FW fill:#f8961e
```

## Diagramme 4: Architecture Haute Disponibilite

```mermaid
flowchart TB
    subgraph Site_Principal[Site Principal - Geneve]
        subgraph HA_Network[Reseau HA]
            FW1[FortiGate Primary]
            FW2[FortiGate Secondary]
            FW1 <-.->|Heartbeat| FW2
        end

        subgraph HA_Servers[Cluster Serveurs]
            ESX1[ESXi Host 1]
            ESX2[ESXi Host 2]
            VSAN[vSAN/SAN Partage]
            ESX1 <-->|vMotion| ESX2
            ESX1 --> VSAN
            ESX2 --> VSAN
        end

        subgraph HA_Cloud[Cloud HA]
            LB[Load Balancer]
            CL1[Cloud HA #1]
            CL2[Cloud HA #2]
            LB --> CL1
            LB --> CL2
        end
    end

    subgraph Site_DR[Site DR - Datacenter Suisse]
        DR_SRV[Serveurs Repliques]
        DR_STORAGE[Stockage Cloud]
    end

    HA_Servers -->|Replication Async| Site_DR

    style FW1 fill:#4ecdc4
    style ESX1 fill:#4ecdc4
    style CL1 fill:#4ecdc4
```

## Diagramme 5: Plan de Sauvegarde 3-2-1

```mermaid
flowchart LR
    subgraph Production[Donnees Production]
        DATA[Donnees\nOriginales]
    end

    subgraph Copie1[Copie 1 - Local]
        NAS1[NAS Synology\nPrincipal]
    end

    subgraph Copie2[Copie 2 - Local Different]
        NAS2[NAS Synology\nBackup]
        TAPE[LTO Tape\nHebdo]
    end

    subgraph Copie3[Copie 3 - Hors Site]
        CLOUD[Cloud Storage\nExoscale/Infomaniak]
    end

    DATA -->|Incremental\nHoraire| NAS1
    NAS1 -->|Replication| NAS2
    NAS1 -->|Hebdomadaire| TAPE
    NAS1 -->|Quotidien\nChiffre| CLOUD

    style DATA fill:#ff6b6b
    style NAS1 fill:#4ecdc4
    style NAS2 fill:#45b7d1
    style CLOUD fill:#96ceb4
```

---

## Instructions pour generer les diagrammes

### Option 1: Mermaid Live Editor
1. Aller sur https://mermaid.live
2. Copier le code Mermaid
3. Exporter en PNG/SVG

### Option 2: VS Code
1. Installer l'extension "Mermaid Preview"
2. Ouvrir ce fichier
3. Utiliser la preview

### Option 3: Dans LaTeX
Utiliser le package `mermaid` ou exporter en image et inclure avec `\includegraphics`

---

*Document genere le 04.01.2026 - Superinfo*
