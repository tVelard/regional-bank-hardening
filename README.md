# Groupe 1 – Projet 04 : Banque Locale du Centre

## Contexte

Ce dépôt contient les travaux du **Groupe 1** dans le cadre du **Projet 04 – Sécurisation du SI d'une banque régionale**.

La société fictive est la **Banque Locale du Centre** : une institution bancaire régionale de 35 agences et 230 collaborateurs, dont le SI présente plusieurs vulnérabilités critiques (VPN obsolète sans MFA, absence de SIEM, postes sans EDR, logs incomplets, risque de propagation de ransomware entre agences).

---

## Démarche

```mermaid
flowchart LR
    C["Cahier des charges<br/>Banque Locale du Centre"] --> A["Analyse de risque<br/>actifs, menaces, ANSSI"]
    A --> V1["Maquette v1 OpenStack<br/>architecture actuelle"]
    A --> V2["Maquette v2 OpenStack<br/>architecture corrigée"]
    V1 --> P["Présentation<br/>aux auditeurs"]
    V2 --> P
```

## Objectifs du projet

### 1. Analyse de risque
Réaliser une analyse de risque conforme à la méthodologie vue en cours, couvrant :
- Identification des actifs critiques
- Recensement des menaces et vulnérabilités
- Évaluation de la vraisemblance et de l'impact
- Cartographie des risques résiduels
- Préconisations de mesures correctives (en s'appuyant notamment sur les règles d'hygiène ANSSI pertinentes)

### 2. Maquette d'architecture (OpenStack)
- **Maquette v1** : architecture actuelle de l'entreprise, représentée dans le fichier [architecture_reseau_35agences_v3.svg](architecture_reseau_35agences_v3.svg), à déployer sur OpenStack.
- **Maquette v2** : architecture corrigée intégrant les contre-mesures identifiées lors de l'analyse de risque (segmentation renforcée, VPN avec MFA, SIEM, EDR, IDS/IPS, etc.).

### 3. Présentation aux auditeurs
Présenter l'ensemble des travaux de façon convaincante devant un jury d'auditeurs : démarche d'analyse, justification des choix techniques, démonstration des maquettes et bénéfices sécurité obtenus.

---

## Contenu du dépôt

| Fichier | Description |
|---|---|
| `architecture_reseau_35agences_v3.svg` | Maquette v1 – architecture actuelle (à déployer sur OpenStack) |
| `analyse_risque_banque.xlsx` | Analyse de risque (actifs, menaces, vraisemblance, impact) |
| `README.md` | Ce fichier |

> Les livrables de l'analyse de risque et la maquette v2 corrigée seront ajoutés au dépôt au fur et à mesure de l'avancement des travaux.

---

## Architecture actuelle (maquette v1)

![Architecture réseau actuelle – 35 agences](architecture_reseau_35agences_v3.svg)

```mermaid
flowchart LR
    subgraph AG["35 agences (structure identique)"]
        P1["Postes conseillers / clients<br/>antivirus classique, pas d'EDR"]
        S1["Serveur local<br/>logs incomplets"]
    end
    AG -->|"35 tunnels VPN SSL<br/>obsolètes, sans MFA"| VPN
    subgraph SIEGE["Siège — SI central (pas de SIEM)"]
        VPN["Concentrateur VPN"] --> APP["Serveurs applicatifs<br/>SEPA, transactions"]
        VPN --> DB[("Bases de données<br/>historique financier")]
        VPN --> INT["CRM, GED, scoring"]
    end
```

Le transit inter-agences passe uniquement par le siège, mais sans segmentation : un poste compromis en agence atteint le SI central.

## Principales vulnérabilités identifiées

- VPN SSL **obsolète**, sans MFA → risque de vol d'identifiants / credential stuffing
- Absence de **SIEM** centralisé → faible capacité de détection et de corrélation
- Pas d'**EDR** sur les postes → persistance silencieuse possible
- Logs locaux **incomplets** → investigation post-incident difficile
- Pas de segmentation réseau agences / siège → propagation latérale d'un ransomware

---
