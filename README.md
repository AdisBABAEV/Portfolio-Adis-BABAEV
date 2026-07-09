<div align="center">

# Adis BABAEV

### ☁️ Ingénieur Cloud / DevOps — Azure · Terraform · CI/CD

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://fr.linkedin.com/in/adis-babaev)
[![Email](https://img.shields.io/badge/Email-adis.babaev28100%40gmail.com-EA4335?style=flat&logo=gmail&logoColor=white)](mailto:adis.babaev28100@gmail.com)

</div>

> Conception, déploiement et sécurisation d'infrastructures **Azure** pilotées par le code (**IaC**), avec une approche **CI/CD**, **security by design** et **observabilité**.

---

## 📜 Certifications

| Certification | Statut |
|---|---|
| **Titre RNCP Niveau 7** — Expert en développement et déploiement de solutions numériques sécurisées | Obtention prévue en septembre 2026 |
| **Titre RNCP Niveau 6** — Administrateur des systèmes d'information | Obtenu en septembre 2024 |
| **Microsoft Certified: Azure Administrator Associate (AZ-104)** | En préparation |

---

## 🛠️ Stack technique

![Azure](https://img.shields.io/badge/Azure-0078D4?style=flat&logo=microsoftazure&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=flat&logo=terraform&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat&logo=githubactions&logoColor=white)
![Azure DevOps](https://img.shields.io/badge/Azure%20DevOps-0078D7?style=flat&logo=azuredevops&logoColor=white)
![AKS](https://img.shields.io/badge/AKS-326CE5?style=flat&logo=kubernetes&logoColor=white)
![Helm](https://img.shields.io/badge/Helm-0F1689?style=flat&logo=helm&logoColor=white)
![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?style=flat&logo=powershell&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat&logo=gnubash&logoColor=white)

| Domaine | Technologies |
|---|---|
| **Cloud** | `Azure` |
| **Infrastructure as Code** | `Terraform` · `AzAPI` |
| **CI/CD** | `GitHub Actions` · `Azure DevOps` |
| **Conteneurs & orchestration** | `AKS` · `Helm` |
| **Scripting** | `PowerShell` · `Azure CLI` · `Bash` |
| **Sécurité & gouvernance** | `Azure Policy` · `Key Vault` · `WAF v2` |
| **Observabilité** | `Azure Monitor` · `Log Analytics` · `Application Insights` |
| **Bases de données** | `PostgreSQL` |
| **IA & Agents** | `Google Vertex AI` |

---

## 🚀 Missions & réalisations — Bouygues Construction

> Les missions ci-dessous sont décrites de manière **anonymisée** : aucun nom de client, de ressource ou de configuration interne n'est mentionné.

### 🏗️ Infrastructure as Code

|  | Conception modulaire de déploiements d'infrastructures Azure |
|:---|:---|
| **Contexte** | Livraison d'infrastructures applicatives complètes, *from scratch*, pour plusieurs environnements applicatifs multi-tiers. |
| **Actions** | Conception d'une architecture Terraform **modulaire** (séparation entre modules réutilisables et orchestrateur de déploiement) et industrialisation du déploiement via des pipelines **GitHub Actions**, en conformité avec les Azure Policies en vigueur. |
| **Résultat** | Déploiements reproductibles, versionnés et auditables ; réduction du risque d'erreur manuelle et gouvernance renforcée. |
| **Stack** | `Terraform` · `GitHub Actions` · `Azure` · `Azure Policy` |

|  | Terraform inverse — Reprise d'infrastructures existantes |
|:---|:---|
| **Contexte** | Plusieurs applications disposaient d'infrastructures Azure déployées manuellement, hors de toute gestion Terraform. |
| **Actions** | Rédaction des configurations Terraform équivalentes aux ressources existantes, puis import de ces ressources dans le state (`tfstate`). |
| **Résultat** | Infrastructures existantes intégrées au cycle de vie IaC : traçabilité, versionnement et évolutions maîtrisées. |
| **Stack** | `Terraform` · `Azure` |

|  | Mise en place d'un cluster AKS |
|:---|:---|
| **Contexte** | Anticipation de l'arrivée de nouvelles applications nécessitant une plateforme d'orchestration de conteneurs. |
| **Actions** | Configuration Terraform du cluster et des ressources associées, déploiements applicatifs via des charts **Helm**, le tout intégré aux workflows CI/CD. |
| **Résultat** | Cluster AKS provisionné et géré en IaC, prêt à accueillir les futures applications. |
| **Stack** | `Terraform` · `AKS` · `Helm` · `GitHub Actions` |

### ⚙️ CI/CD & Automatisation

|  | Automatisation des livraisons de services via le catalogue de services |
|:---|:---|
| **Contexte** | Besoin de créer et de livrer automatiquement des souscriptions, ressources et infrastructures Azure à partir des demandes issues du catalogue de services. |
| **Actions** | Conception de la chaîne CI/CD / IaC et mise en place de workflows GitHub Actions déclenchés par appels **API REST** (`workflow_dispatch`) depuis un orchestrateur, avec transmission des valeurs des formulaires en entrée des workflows. |
| **Résultat** | Workflows de déploiement déclenchés automatiquement dès la soumission d'une demande de service : livraisons versionnées et auditables. |
| **Stack** | `Terraform` · `GitHub Actions` · `Azure` · `Orchestrateur` · `API REST` |

|  | Workflows de build applicatif & déploiement d'artefacts (WAR) |
|:---|:---|
| **Contexte** | Les Ops Leaders devaient disposer d'un moyen standardisé de builder et de déployer leurs applications. |
| **Actions** | Création de workflows complets consommant les releases GitHub (embarquant la configuration applicative) afin de builder puis déployer les artefacts (WAR). |
| **Résultat** | Déploiements applicatifs standardisés, déclenchés à la demande via `workflow_dispatch`. |
| **Stack** | `GitHub Actions` · `GitHub Releases` |

|  | Scripting PowerShell / Azure CLI / AzAPI |
|:---|:---|
| **Contexte** | Certaines opérations d'exploitation cloud et de gestion avancée des ressources déployées nécessitaient une automatisation, au-delà des capacités natives des configurations Terraform. |
| **Actions** | Développement de scripts d'exploitation cloud (PowerShell, Azure CLI) à des fins d'automatisation, et utilisation d'**AzAPI** au sein de certaines configurations Terraform pour la gestion avancée des ressources. |
| **Résultat** | Tâches d'exploitation automatisées et gestion avancée des ressources d'infrastructure déployées, y compris directement depuis Terraform. |
| **Stack** | `PowerShell` · `Azure CLI` · `AzAPI` · `Terraform` |

### 🛡️ Gouvernance & Conformité

|  | Gestion des Azure Policies via Terraform |
|:---|:---|
| **Contexte** | Les policies Azure (définitions, initiatives, assignations) étaient gérées manuellement, sans versionnement ni traçabilité. |
| **Actions** | Conception d'une configuration Terraform dédiée, alimentée par fichiers CSV, et industrialisation du déploiement via des workflows **GitHub Actions** et des pipelines **Azure DevOps**. |
| **Résultat** | Policies Azure gérées *as code* ; réduction du risque d'erreur manuelle et gouvernance renforcée. |
| **Stack** | `Terraform` · `Azure Policy` · `GitHub Actions` · `Azure DevOps` |

### 🚦 Run & Mises en production

|  | Accompagnement des mises en production & montées de socle |
|:---|:---|
| **Contexte** | En tant que concepteur de la majorité des workflows, accompagnement des Ops Leaders dans leurs démarches de mise en production et de montée de socle. |
| **Actions** | Pilotage des montées de socle via les workflows de gestion d'infrastructure, et des mises en production via les workflows de build. |
| **Résultat** | Mises en production et montées de socle outillées, reproductibles et sécurisées. |
| **Stack** | `GitHub Actions` · `Terraform` |

---

## 🎓 Projet académique — Étude de marché assistée par IA

> Application web connectée à un **agent IA hébergé sur Google Vertex AI**, générant des études de marché à partir de trois critères — **nom du client**, **zone géographique** et **secteur d'activité** — avec **historisation des études** dans une base **PostgreSQL**.

**Stack globale** — `Azure` · `Terraform` · `GitHub Actions` · `Google Vertex AI` · `PostgreSQL`

### 🤖 Agent IA — Google Vertex AI

Création d'un **agent IA sur Google Vertex AI** via un **compte d'administration**, avec attribution des **rôles IAM adéquats** selon le principe du moindre privilège. L'application interroge l'agent, qui génère l'étude de marché à partir des trois critères saisis par l'utilisateur ; chaque étude réalisée est ensuite historisée dans la base **PostgreSQL**.

### 🧱 Architecture de déploiement — IaC en briques

L'infrastructure est déployée **en briques** : un **repository orchestrateur**, contenant le **workflow de déploiement d'infrastructure**, pilote des **repositories de modules** Terraform (*un repo par ressource*). La **convention de nommage dynamique** des ressources est gérée directement dans les **inputs** de ce workflow.

Modules Terraform déployés via l'orchestrateur :

| Module | Rôle | Points clés |
|:---|:---|:---|
| **Application Gateway** | Exposition sécurisée de l'application | **WAF v2** appliquant les règles **OWASP** |
| **VPN Gateway** | Connectivité hybride | Tunnels **P2S / S2S** |
| **Resource Groups** | Organisation des ressources | Convention de **nommage dynamique** pilotée par les inputs du workflow |
| **Key Vault** | Centralisation des secrets | Contrôle d'accès **RBAC** |
| **PostgreSQL** | Persistance des données | **Historique des études de marché** réalisées |

> **Toutes les ressources sont privatisées.** Les **Private Endpoints** ne constituent pas un module à part : ils sont **nativement intégrés** à chacun des modules de ressources.

### 🛡️ Sécurité & Conformité

| Exigence | Mise en œuvre |
|:---|:---|
| **Privatisation** | Ressources accessibles uniquement en réseau privé, via **Private Endpoints** |
| **Protection applicative** | **WAF v2** de l'Application Gateway, appliquant les règles **OWASP** |
| **Gestion des secrets** | Centralisation dans **Azure Key Vault** (modèle **RBAC**) |
| **RGPD** | Infrastructure et traitement des données **conformes au RGPD** |
| **Authentification & Accès** | **Restriction stricte aux utilisateurs internes du client** via l'exigence d'un **certificat de poste de travail**, généré par notre autorité de certification locale et géré de bout en bout par le workflow CI/CD de déploiement. |
| **Chiffrement du trafic (HTTPS)** | Le site applicatif est entièrement chiffré en **HTTPS** à l'aide d'un **certificat web serveur** généré localement par notre autorité de certification. Le workflow de déploiement automatise l'injection sécurisée du fichier `.pfx` et de son mot de passe au sein de l'Application Gateway. |

### 🌐 Connectivité réseau hybride & multi-site

Mise en place de tunnels **VPN Point-to-Site (P2S)** et **Site-to-Site (S2S)** pour l'interconnexion sécurisée entre les sites et le cloud, complétée par la **réplication d'annuaire Active Directory multi-site**. Résultat : accès distant sécurisé et connectivité inter-sites fiabilisée.

### 📊 Observabilité

Déploiement de **Log Analytics Workspace** et **Application Insights**, définition des métriques et journaux clés, et rédaction de la **documentation d'architecture de monitoring**. Résultat : détection plus rapide des incidents et pilotage par la donnée.

### 🖥️ Aperçu de l'application

<div align="center">
  <img width="850" alt="Interface de l'application d'étude de marché assistée par IA" src="https://github.com/user-attachments/assets/bcce4cb3-c4ac-4a59-b198-105c4865a34a" />
  <img width="2422" height="1320" alt="IMG_6409" src="https://github.com/user-attachments/assets/1d7f7a9e-df84-4b9c-84d9-3f7659b6f7a3" />
  <br>
  <em>Interface de l'application du projet</em>
</div>

---

<div align="center">
<em>Ce portfolio présente des missions réalisées en environnement professionnel et académique.<br>
Tout contenu confidentiel (clients, configurations, secrets) a été volontairement anonymisé.</em>
</div>
