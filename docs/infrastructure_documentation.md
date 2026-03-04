# Documentation Infrastructure SI - Superinfo

## 1. Vue d'ensemble

### 1.1 Contexte
Superinfo est une entreprise de 10 personnes offrant des services informatiques:
- Hebergement cloud (standard et haute disponibilite)
- Hebergement de sites web
- Design de sites web
- Soutien aux solutions e-commerce

### 1.2 Locaux
- Bureau administratif: 2 postes de travail
- Openspace creatif: jusqu'a 10 postes
- Openspace production: jusqu'a 10 postes
- Salle serveurs: sous-sol du batiment a Geneve

---

## 2. Architecture Reseau

### 2.1 Segmentation Reseau (VLANs)

| VLAN ID | Nom | Sous-reseau | Description |
|---------|-----|-------------|-------------|
| 10 | MGMT | 10.0.10.0/24 | Management des equipements reseau |
| 20 | SERVERS | 10.0.20.0/24 | Serveurs de production internes |
| 30 | DMZ | 10.0.30.0/24 | Serveurs exposes (Web, E-commerce) |
| 40 | CLOUD-STD | 10.0.40.0/24 | Hebergement cloud standard |
| 50 | CLOUD-HA | 10.0.50.0/24 | Hebergement cloud haute disponibilite |
| 60 | ADMIN | 10.0.60.0/24 | Bureau administratif |
| 70 | CREATIVE | 10.0.70.0/24 | Openspace creatif |
| 80 | PRODUCTION | 10.0.80.0/24 | Openspace production |
| 90 | GUEST | 10.0.90.0/24 | WiFi invite (isole) |
| 100 | BACKUP | 10.0.100.0/24 | Reseau de sauvegarde isole |

### 2.2 Connexion Internet
- **FAI Principal**: Swisscom Business 1 Gbps symetrique
- **FAI Secondaire**: Init7 500 Mbps (failover automatique)
- **Backup 4G**: Sunrise pour continuite minimale

---

## 3. Equipements Reseau

### 3.1 Pare-feu / UTM

| Equipement | Modele | Quantite | Prix unitaire | Role |
|------------|--------|----------|---------------|------|
| Firewall Principal | FortiGate 60F | 1 | 1'500 CHF | Perimetre principal, VPN, IPS |
| Firewall Secondaire | FortiGate 60F | 1 | 1'500 CHF | Haute disponibilite (HA) |

**Fonctionnalites activees:**
- Firewall Stateful
- IPS/IDS (Intrusion Prevention/Detection)
- Antivirus flux
- Web Filtering
- VPN SSL pour teletravail
- Anti-DDoS (integration Cloudflare)

### 3.2 Commutateurs (Switches)

| Equipement | Modele | Quantite | Prix unitaire | Localisation |
|------------|--------|----------|---------------|--------------|
| Switch Core | Cisco Catalyst 1000-24T | 1 | 1'200 CHF | Salle serveurs |
| Switch Serveurs | Cisco Catalyst 1000-24P PoE | 1 | 1'500 CHF | Salle serveurs |
| Switch Bureaux | Cisco Catalyst 1000-24T | 2 | 800 CHF | Etages bureaux |

### 3.3 Points d'Acces WiFi

| Equipement | Modele | Quantite | Prix unitaire | Couverture |
|------------|--------|----------|---------------|------------|
| AP WiFi 6 | UniFi U6-Pro | 6 | 300 CHF | Bureaux + salle reunion |

**Configuration WiFi:**
- SSID "Superinfo-Corp": WPA3 Enterprise (802.1X)
- SSID "Superinfo-Guest": WPA3 Personal, portail captif, bande passante limitee

### 3.4 Routeurs

| Equipement | Modele | Quantite | Prix unitaire | Role |
|------------|--------|----------|---------------|------|
| Routeur Edge | Cisco ISR 1100 | 2 | 2'000 CHF | Routage inter-VLAN, BGP |

---

## 4. Infrastructure Serveurs

### 4.1 Serveurs Physiques

| Serveur | Modele | Specs | Quantite | Prix | Role |
|---------|--------|-------|----------|------|------|
| SRV-PROD-01/02 | Dell PowerEdge R450 | Xeon 4314, 64GB, 4x1TB SSD RAID10 | 2 | 5'000 CHF | Virtualisation VMware (cluster) |
| SRV-WEB-01/02 | Dell PowerEdge R450 | Xeon 4310, 32GB, 2x1TB SSD RAID1 | 2 | 5'000 CHF | Web/E-commerce |
| SRV-CLOUD-STD | Dell PowerEdge R450 | Xeon 4314, 128GB, 8x2TB SSD | 3 | 4'000 CHF | Cloud hosting standard |
| SRV-CLOUD-HA | Dell PowerEdge R650 | Xeon 4316, 256GB, 8x2TB NVMe | 2 | 8'000 CHF | Cloud haute dispo |
| SRV-BACKUP | Dell PowerEdge T350 | Xeon E-2324, 32GB, 4x4TB HDD | 1 | 3'500 CHF | Serveur de sauvegarde |

### 4.2 Stockage

| Equipement | Modele | Capacite | Quantite | Prix | Role |
|------------|--------|----------|----------|------|------|
| NAS Principal | Synology DS1522+ | 5 baies, 40TB raw | 1 | 2'500 CHF | Stockage partage |
| NAS Backup | Synology DS1522+ | 5 baies, 40TB raw | 1 | 2'500 CHF | Replique backup |
| SAN | Dell PowerVault ME5 | 24 baies, 50TB | 1 | 15'000 CHF | Stockage VMs |

### 4.3 Virtualisation
- **Hyperviseur**: VMware vSphere 8 Essentials Plus
- **Cluster**: 2 hotes minimum pour vMotion/HA
- **VMs principales**:
  - DC01/DC02: Active Directory, DNS, DHCP
  - SQL01: Base de donnees (PostgreSQL/MySQL)
  - APP01: Applications metier (ERP, CRM, RH)
  - MON01: Monitoring (Zabbix/Nagios)
  - LOG01: Centralisation logs (Graylog)

---

## 5. Services Internes

### 5.1 Gestion Financiere
- **Logiciel**: Sage 50 Extra
- **Cout annuel**: 5'000 CHF
- **Hebergement**: VM locale (APP01)
- **Backup**: Quotidien vers NAS + cloud

### 5.2 Gestion RH
- **Logiciel**: BambooHR ou Sage HR
- **Cout annuel**: 2'000 CHF
- **Donnees**: Chiffrees (donnees sensibles)

### 5.3 Gestion Clients (CRM)
- **Logiciel**: Odoo CRM (self-hosted)
- **Cout annuel**: 3'000 CHF (licences + maintenance)

### 5.4 Site Web E-commerce
- **Plateforme**: WooCommerce sur WordPress ou PrestaShop
- **Paiement**: Integration Stripe (PCI-DSS compliant)
- **WAF**: Cloudflare Pro
- **SSL**: Let's Encrypt (automatise)

---

## 6. Securite

### 6.1 Protection Perimetre
- Firewall FortiGate en HA
- IPS/IDS actif
- Geo-blocking pays a risque
- Rate limiting

### 6.2 Protection Endpoints
- **EDR**: CrowdStrike Falcon Go ou SentinelOne
- **Cout**: 50 CHF/endpoint/an x 22 endpoints = 1'100 CHF/an
- **Couverture**: Tous PC, laptops, serveurs

### 6.3 Authentification
- **MFA**: Microsoft Authenticator / Duo
- **SSO**: Azure AD (Microsoft 365)
- **Politique mot de passe**: 14 caracteres minimum, complexite, expiration 90j

### 6.4 Chiffrement
- **Donnees au repos**: BitLocker (postes), LUKS (serveurs Linux)
- **Donnees en transit**: TLS 1.3 obligatoire
- **Backups**: Chiffrement AES-256

### 6.5 Monitoring & Logs
- **SIEM**: Graylog Community Edition
- **Monitoring**: Zabbix
- **Alertes**: Email + SMS pour incidents critiques

---

## 7. Sauvegarde & PRA

### 7.1 Strategie Backup 3-2-1
1. **3 copies** des donnees
2. **2 supports differents** (NAS + Cloud)
3. **1 copie hors site** (Exoscale/Infomaniak)

### 7.2 Solution de Backup
- **Logiciel**: Acronis Cyber Protect
- **Cout**: 2'000 CHF/an
- **RPO**: 1 heure (donnees critiques), 24h (autres)
- **RTO**: 4 heures (serveurs critiques)

### 7.3 Planning Sauvegardes

| Type | Frequence | Retention | Destination |
|------|-----------|-----------|-------------|
| Incremental | Toutes les heures | 7 jours | NAS local |
| Differentiel | Quotidien 2h00 | 30 jours | NAS + Cloud |
| Complet | Hebdomadaire (dimanche) | 12 mois | Cloud + LTO |

### 7.4 Tests de Restauration
- **Frequence**: Mensuelle
- **Documentation**: Procedure documentee
- **Rapport**: Validation par responsable IT

---

## 8. Haute Disponibilite

### 8.1 Services Cloud HA
- **SLA**: 99.95% (max 4.38h downtime/an)
- **Architecture**:
  - 2 serveurs en cluster actif-actif
  - Load balancer HAProxy
  - Replication synchrone base de donnees

### 8.2 Site de Repli (DR)
- **Localisation**: Datacenter Infomaniak ou Exoscale (Suisse)
- **Type**: Replique asynchrone
- **Activation**: Manuelle (2-4h)

---

## 9. Teletravail

### 9.1 VPN
- **Solution**: VPN SSL FortiClient
- **Authentification**: MFA obligatoire
- **Split tunneling**: Desactive (tout le trafic via VPN)

### 9.2 Postes Distants
- Laptops Dell Latitude avec chiffrement
- EDR installe
- Politique GPO appliquee

---

## 10. Conformite

### 10.1 RGPD / LPD (Loi suisse)
- Registre des traitements
- DPO designe (externe)
- Politique de confidentialite
- Procedures droits des personnes

### 10.2 PCI-DSS (pour e-commerce)
- Pas de stockage cartes bancaires
- Passerelle externe (Stripe)
- Scan de vulnerabilite trimestriel

---

## 11. Couts Infrastructure

### 11.1 CAPEX (Investissement Initial)

| Categorie | Cout |
|-----------|------|
| Serveurs (10 unites) | 52'500 CHF |
| Stockage (NAS + SAN) | 20'000 CHF |
| Reseau (firewalls, switches, AP) | 12'200 CHF |
| UPS + Climatisation | 10'000 CHF |
| Securite physique | 5'000 CHF |
| Postes de travail | 29'400 CHF |
| **Total CAPEX** | **129'100 CHF** |

### 11.2 OPEX (Couts Annuels)

| Categorie | Cout/an |
|-----------|---------|
| Licences logiciels (ERP, CRM, RH, M365) | 15'000 CHF |
| Securite (EDR, certificats) | 2'300 CHF |
| Backup cloud | 3'000 CHF |
| Connexion Internet (2 FAI) | 4'800 CHF |
| Maintenance materiel | 8'000 CHF |
| Assurance cyber | 5'000 CHF |
| Formation securite | 2'000 CHF |
| **Total OPEX** | **40'100 CHF** |

### 11.3 Budget IT Total
- **CAPEX amorti sur 5 ans**: 25'820 CHF/an
- **OPEX annuel**: 40'100 CHF/an
- **Total annuel**: ~66'000 CHF/an

**Note**: Le budget prevu de 200'000 CHF/an est largement suffisant et permet des investissements supplementaires si necessaire.

---

## 12. Contacts & Responsabilites

| Role | Responsabilite |
|------|----------------|
| Responsable IT | Gestion infrastructure, incidents |
| DPO (externe) | Conformite RGPD/LPD |
| Prestataire securite | Audits, pentest annuel |
| Support niveau 2 | Maintenance materiel |

---

*Document genere le 04.01.2026 - Version 1.0*
