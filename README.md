# Adis BABAEV — Ingénieur Cloud / DevOps

> Conception, déploiement et sécurisation d'infrastructures **Azure** pilotées par le code (**IaC**), avec une approche **CI/CD**, **sécurité by design** et **observabilité**.

🔗 [LinkedIn](https://fr.linkedin.com/in/adis-babaev) · ✉️ [Contact](adis.babaev28100@gmail.com) 

---

## 🛠️ Stack technique

![Azure](https://img.shields.io/badge/Azure-0078D4?style=flat&logo=microsoftazure&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=flat&logo=terraform&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat&logo=githubactions&logoColor=white)
![Kubernetes](https://img.shields.io/badge/AKS-326CE5?style=flat&logo=kubernetes&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat&logo=gnubash&logoColor=white)

| Domaine | Technologies |
|---|---|
| **Cloud** | Microsoft Azure (IaaS / PaaS), Azure Policies, Entra ID |
| **Infrastructure as Code** | Terraform (architecture modulaire), ARM |
| **CI/CD** | GitHub Actions, pipelines de déploiement automatisés |
| **Réseau & Sécurité** | Application Gateway / WAF v2, VPN Point-to-Site & Site-to-Site, Key Vault, Entra ID |
| **Observabilité** | Log Analytics Workspace, Application Insights |
| **Messaging** | Azure Service Bus (topics, queues, subscriptions) |

---

## 🚀 Missions & réalisations

> Les missions ci-dessous sont décrites de manière **anonymisée** (aucun nom de client, ressource ou configuration interne).

### Déploiement d'une infrastructure Azure en Infrastructure as Code
**Contexte** — Mise en place d'une infrastructure cloud complète à partir de zéro pour un environnement applicatif multi-tiers.
**Actions** — Conception d'une architecture Terraform **modulaire** (séparation modules réutilisables / orchestrateur), industrialisation du déploiement via des pipelines **GitHub Actions**, application de garde-fous de conformité via **Azure Policies**.
**Stack** — Terraform · GitHub Actions · Azure · Azure Policies
**Résultat** — Déploiements reproductibles, versionnés et auditables ; réduction du risque d'erreur manuelle et gouvernance renforcée.

### Sécurisation des accès applicatifs (WAF & authentification)
**Contexte** — Exposition sécurisée d'applications web et gestion des identités.
**Actions** — Configuration d'une **Application Gateway avec WAF v2**, mise en place de l'authentification via **Entra ID** (résolution de problématiques d'autorisation multi-tenant), centralisation des secrets dans **Azure Key Vault**.
**Stack** — Application Gateway · WAF v2 · Entra ID · Key Vault
**Résultat** — Surface d'attaque réduite, gestion des secrets centralisée et conforme aux bonnes pratiques.

### Connectivité réseau hybride & multi-site
**Contexte** — Besoin d'interconnexion sécurisée entre plusieurs sites et le cloud.
**Actions** — Mise en place de tunnels **VPN Point-to-Site et Site-to-Site**, configuration de la réplication d'annuaire multi-site.
**Stack** — Azure VPN Gateway · P2S / S2S · Active Directory
**Résultat** — Accès distant sécurisé et connectivité inter-sites fiabilisée.

### Migration & sécurisation d'un bus de messages (Azure Service Bus)
**Contexte** — Reprise d'une infrastructure de messaging ne respectant pas les standards de sécurité (droits positionnés au niveau du namespace).
**Actions** — Définition d'une **nomenclature normalisée** des topics, queues et subscriptions ; refonte du modèle de droits (**un sender par application émettrice, un receiver par application consommatrice**, droits positionnés au niveau des ressources et non du namespace) ; audit des paramètres (TTL, dead-lettering, lock duration…).
**Stack** — Azure Service Bus · Entra ID · Terraform
**Résultat** — Principe du moindre privilège appliqué, traçabilité et lisibilité de l'infrastructure améliorées.

### Mise en place de l'observabilité
**Contexte** — Manque de visibilité sur le comportement des applications et de l'infrastructure.
**Actions** — Déploiement de **Log Analytics Workspace** et **Application Insights**, définition des métriques et journaux clés, rédaction de la documentation d'architecture de monitoring.
**Stack** — Log Analytics · Application Insights · Azure Monitor
**Résultat** — Détection plus rapide des incidents et pilotage par la donnée.

### Application de transcription vocale (projet hackathon)
**Contexte** — Développement d'une application de génération automatique de comptes rendus à partir de la voix, pour un usage terrain.
**Actions** — Conception d'un pipeline de transcription voix → texte structuré basé sur des services **Azure AI**.
**Stack** — Azure · services de transcription / IA
**Résultat** — Prototype fonctionnel livré dans le cadre d'un hackathon.

---

## 📜 Certifications

- **Microsoft Certified: Azure Administrator Associate (AZ-104)** — *en préparation*
- **Titre RNCP Niveau 6** — *Obtenu en septembre 2024*


---



*Ce portfolio présente des missions réalisées en environnement professionnel et académique. Tout contenu confidentiel (clients, configurations, secrets) a été volontairement anonymisé.*
