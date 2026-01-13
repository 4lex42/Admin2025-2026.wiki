# Documentation Labo 5 : Monitoring d'Infrastructure avec SNMP et LibreNMS

Alex Laroy

Aurélien Lannoye

Fabian Moné Canadell

## Table des matières

1. [Introduction](#1-introduction)
2. [Synthèse théorique : Comprendre SNMP](#2-synthèse-théorique--comprendre-snmp)
    - 2.1 [OID et MIB : Le langage de SNMP](#21-oid-et-mib--le-langage-de-snmp)
    - 2.2 [Authentification et Communauté](#22-authentification-et-communauté)
    - 2.3 [L'apport de SNMPv3](#23-lapport-de-snmpv3)
    - 2.4 [Les Traps SNMP](#24-les-traps-snmp)
3. [Mise en place de l'infrastructure](#3-mise-en-place-de-linfrastructure)
    - 3.1 [Prérequis](#31-prérequis)
    - 3.2 [Choix technologique et Installation de LibreNMS](#32-choix-technologique-et-installation-de-librenms)
        - [Option A : Installation via Docker](#option-a--installation-via-docker-recommandée-pour-la-rapidité)
        - [Option B : Installation sur Linux](#option-b--installation-sur-linux-ubuntudebian)
    - 3.3 [Configuration de l'interface Web](#33-configuration-de-linterface-web)
4. [Ajout des hôtes à superviser](#4-ajout-des-hôtes-à-superviser)
    - 4.1 [Configuration côté Proxmox](#41-configuration-côté-proxmox)
    - 4.2 [Ajout dans LibreNMS](#42-ajout-dans-librenms)

## 1. Introduction
Ce laboratoire a pour objectif de mettre en place une solution de supervision réseau robuste au sein de notre infrastructure. Nous avons choisi d'utiliser **LibreNMS**, un outil de monitoring puissant et open-source. L'objectif final est de surveiller l'état de santé et les performances de notre cluster Proxmox.

Ce document détaille les concepts théoriques liés au protocole SNMP, les choix technologiques effectués, ainsi que la procédure pas-à-pas pour déployer l'environnement. Il est conçu pour permettre à tout administrateur débutant de reproduire cette infrastructure.

---

## 2. Synthèse théorique : Comprendre SNMP
Avant de passer à la pratique, il est crucial de comprendre les mécanismes du protocole SNMP (Simple Network Management Protocol) qui est au cœur de notre solution de monitoring.

### 2.1 OID et MIB : Le langage de SNMP 
Pour qu'un serveur de monitoring comprenne ce qu'un équipement lui raconte, ils doivent partager un dictionnaire commun.
* **OID (Object Identifier)** : C'est une suite de chiffres (ex: `.1.3.6.1.2.1...`) qui identifie de manière unique une variable spécifique (comme l'utilisation CPU ou la température). C'est l'adresse exacte de l'information.
* **MIB (Management Information Base)** : C'est la structure hiérarchique, sorte de base de données ou de carte, qui permet de traduire les OID en noms lisibles par un humain. Sans MIB, LibreNMS ne recevrait que des suites de chiffres incompréhensibles.

### 2.2 Authentification et Communauté 
Dans les versions 1 et 2c de SNMP, la sécurité repose sur une "chaîne de communauté" (Community String). C'est une sorte de mot de passe partagé (souvent `public` par défaut) qui circule en clair sur le réseau.
* **Read-only (RO)** : Permet au serveur de lire les infos (monitoring classique).
* **Read-write (RW)** : Permet au serveur de modifier la configuration de l'équipement (plus risqué).

### 2.3 L'apport de SNMPv3 
SNMPv3 comble les lacunes de sécurité des versions précédentes. Contrairement à la simple communauté, la version 3 apporte :
* **Authentification forte** : Vérification de l'identité de l'émetteur (User-based).
* **Chiffrement (Privacy)** : Les données sont cryptées lors du transit, empêchant un attaquant d'intercepter des informations sensibles sur l'architecture réseau.

### 2.4 Les Traps SNMP 
Généralement, le monitoring fonctionne par "polling" (le serveur demande régulièrement "ça va ?" à l'équipement). Les **Traps** inversent cette logique : c'est l'équipement qui envoie spontanément une alerte au serveur lorsqu'un événement grave survient (ex: surchauffe, coupure d'interface), sans attendre la prochaine interrogation.

---

## 3. Mise en place de l'infrastructure

### 3.1 Prérequis 
Pour ce laboratoire, nous partons d'une infrastructure existante fonctionnelle composée de :
* Un cluster de deux hôtes Proxmox.
* Une connectivité Internet active pour le téléchargement des paquets.

### 3.2 Choix technologique et Installation de LibreNMS 
LibreNMS offre une grande flexibilité de déploiement (Paquets Linux, Docker, ou image OVA). 

*Note pour l'utilisateur : Sélectionnez ci-dessous la section qui correspond à la méthode que vous avez choisie lors du labo et supprimez l'autre.*

#### Option A : Installation via Docker (Recommandée pour la rapidité) 
Nous avons opté pour un déploiement conteneurisé pour sa simplicité de mise à jour et d'isolation.
1.  Déploiement d'une VM Linux (Ubuntu/Debian) sur le cluster Proxmox.
2.  Installation de Docker et Docker Compose.
3.  Création du fichier `docker-compose.yml` officiel de LibreNMS.
4.  Lancement de la stack avec la commande `docker-compose up -d`.

#### Option B : Installation sur Linux (Ubuntu/Debian) 
Nous avons procédé à une installation native pour maximiser le contrôle sur les services.
1.  Préparation d'une VM avec une distribution Linux (ex: Ubuntu).
2.  Installation des dépendances (Nginx, MariaDB, PHP, SNMP).
3.  Configuration de la base de données et de l'utilisateur système `librenms`.
4.  Clonage du dépôt Git de LibreNMS et configuration du serveur Web Nginx.

### 3.3 Configuration de l'interface Web
Une fois l'installation terminée, l'accès se fait via le navigateur sur l'adresse IP du serveur. L'assistant d'installation vérifie les prérequis (connexion base de données, permissions fichiers) et permet de créer le compte administrateur.

---

## 4. Ajout des hôtes à superviser 

L'étape finale consiste à intégrer nos deux serveurs Proxmox dans LibreNMS.

### 4.1 Configuration côté Proxmox
Sur chaque hôte Proxmox, nous devons activer le service SNMP :
1.  Installation du démon : `apt install snmpd`.
2.  Édition du fichier `/etc/snmp/snmpd.conf`.
3.  Définition de la communauté (ex: `labo_community`) et de l'adresse IP du serveur LibreNMS autorisé à interroger.
4.  Redémarrage du service : `systemctl restart snmpd`.

### 4.2 Ajout dans LibreNMS
Dans l'interface web de LibreNMS :
1.  Aller dans le menu **"Add Device"**.
2.  Renseigner l'adresse IP du premier hôte Proxmox.
3.  Indiquer la version SNMP (v2c ou v3 selon configuration) et la communauté définie précédemment.
4.  Répéter l'opération pour le second hôte.

Une fois ajoutés, LibreNMS lance une découverte automatique. Après quelques minutes, les graphiques de trafic réseau, d'utilisation CPU et de mémoire apparaissent, confirmant que la supervision est fonctionnelle.

### 4.3 Créé une nouvelle Vlan
interface assignment, vlan, créé nouvelle
interface assigner
créé rules
ajouté dans la vm le tag vlan