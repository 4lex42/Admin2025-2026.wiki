# Labo2 – Clustering
Le but de ce labo était d’apprendre à **lier deux serveurs Proxmox** ensemble pour former un **cluster**, et de les connecter à un stockage commun.
Grâce à ça, les deux serveurs peuvent **partager les mêmes disques et déplacer des machines virtuelles** facilement entre eux.
À la fin du labo, on devait avoir :
- Deux serveurs Proxmox connectés entre eux (hyps 2601 et hyps2602 dna snotre cas)
- Un réseau dédié **au stockage SAN**
- Un espace de **stockage partagé**
- Une VM capable de **communiquer et d’être migrée** d’un serveur à l’autre

## Étapes principales du labo "Clustering"
### Sommaire

Voici les grandes étapes que nous allons suivre pour réaliser ce laboratoire.  
Chaque point renvoie à la partie correspondante de la documentation détaillée.

1. [Avant de commencer](#1-Avant-de-commencer)
2. [Mise en place du réseau](#2-Mise-en-place-du-réseau)
3. [Création du cluster](#3-Création-du-cluster)
4. [Configuration du SAN](#4-Configuration-du-SAN)
5. [Validation](#5-Validation)

## 1. Avant de commencer

Avant de commencer ce labo, il faut d’abord avoir terminé le **Labo 1 – Discovery**, car ce deuxième labo se base sur tout ce qu’on y a déjà mis en place.

À ce stade, vous devez donc déjà avoir :
- **pfSense** installé et configuré (avec le réseau fonctionnel et le VLAN 260)  
- **Proxmox VE** installé sur les deux serveurs (`hyps2601` et `hyps2602` dans notre cas)  
- Le **bridge réseau** configuré pour la communication entre les VMs  
- Une **machine Debian test** fonctionnelle  

Ces éléments sont indispensables pour pouvoir créer le cluster et relier le stockage partagé.

Si ce n’est pas encore fait, vous pouvez suivre toutes les étapes du premier labo ici :  
[Labo 1 – Discovery](https://github.com/4lex42/Admin2025-2026/wiki/Labo1%E2%80%90discovery)

## 2. Mise en place du réseau

Avant de pouvoir créer le cluster, il faut d’abord bien préparer le réseau sur nos deux serveurs **Proxmox**.  
L’objectif ici est de créer **trois bridges réseau** sur chaque hyperviseur :
- Un pour le **SAN** 
- Un pour la **migration** 
- Un pour le **réseau des VMs**

### 2.1 Tableau récapitulatif des interfaces

Avant toute chose, on a noté pour chaque serveur :
- Le **nom des interfaces**
- Leur **adresse MAC**
- Et à quel **bridge** elles sont reliées dans Proxmox

C’est important pour éviter les erreurs quand on crée les bridges.  
On peut retrouver ces infos dans l’onglet **Network** de chaque serveur sur Proxmox.

### 2.2 Création des bridges
#### Configuration des bridges réseau

On doit créer trois **Linux Bridges** sur chaque hyperviseur.  
Le tableau ci-dessous résume leur configuration :

| **Nom du bridge** | **Rôle** | **Adresse IP hyps2601** | **Adresse IP hyps2602** | **Interface reliée** |
|--------------------|----------|--------------------------|--------------------------|----------------------|
| `san`              | Réseau de stockage partagé (SAN) | 10.250.0.26/24 | 10.250.0.126/24 | ens21 (réseau `stuSan`) |
| `migration`        | Réseau de migration entre serveurs | 10.250.1.26/24 | 10.250.1.126/24 | ens20 (réseau `stuMig`) |
| `vmnet`            | Réseau des machines virtuelles | *aucune (laisser vide)* | *aucune (laisser vide)* | ens19 (réseau `stuVmNet`) |

Voici un aperçu de la configuration finale dans Proxmox (vue depuis `hyps2601`) :

<img width="1364" height="450" alt="image" src="https://github.com/user-attachments/assets/33efbeb3-d6b0-48cd-a20d-2640644a72a2" />
<img width="1267" height="400" alt="image" src="https://github.com/user-attachments/assets/db210d8d-1ad5-4d91-a89b-6b28083b0885" />

### 2.3 Vérification

Pour finir, on teste que les deux serveurs peuvent bien se ping via les interfaces de **migration** et de **SAN**.

Exemple :  
- Depuis `hyps2601`, un ping vers `10.250.1.126` et `10.250.0.126` doit répondre.
- Depuis `hyps2602`, un ping vers `10.250.1.26` et `10.250.0.26` doit répondre.

Si tout fonctionne, la préparation réseau est terminée et on peut passer à la création du cluster !
<img width="582" height="227" alt="image" src="https://github.com/user-attachments/assets/30c40068-1ce5-4461-9704-8fdec8d7be59" />

## 3. Création du cluster

Maintenant que notre réseau est prêt, on va pouvoir **lier nos deux serveurs Proxmox** pour former un **cluster**.  
L’objectif, c’est que les deux hyperviseurs puissent **travailler ensemble** et qu’on puisse ensuite **migrer les VMs** d’un serveur à l’autre sans devoir tout reconfigurer.

### 3.1 Création du cluster sur le premier hyperviseur

On commence par créer le cluster sur le **premier Proxmox** (`hyps2601`).  
Pour ça, on va dans :

**Datacenter -> Cluster -> Create Cluster**

- **Nom du cluster :** `cluster-26`  
- **Link 0 :** on choisit le bridge `migration` (dans notre cas ce sera 10.250.1.26)

Une fois le cluster créé, il apparaîtra dans la section **Cluster Information**, comme ceci :
<img width="1126" height="404" alt="image" src="https://github.com/user-attachments/assets/83c6a17f-26de-4b2d-8cb2-10536bcb565b" />
