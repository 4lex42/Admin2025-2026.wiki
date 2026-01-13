# Labo2 – Clustering

Aurélien Lannoye

Fabian Moné Canadell

Alex Laroy

## Objectif du labo "Clustering"

Le but de ce labo était d’apprendre à **lier deux serveurs Proxmox** ensemble pour former un **cluster**, et de les connecter à un stockage commun.
Grâce à ça, les deux serveurs peuvent **partager les mêmes disques et déplacer des machines virtuelles** facilement entre eux.
À la fin du labo, on devait avoir :
- Deux serveurs Proxmox connectés entre eux (hyps2601 et hyps2602 dans notre cas)
- Un réseau dédié **au stockage SAN**
- Un espace de **stockage partagé**
- Une VM capable de **communiquer et d’être migrée** d’un serveur à l’autre

## Étapes principales du labo "Clustering"
### Sommaire

Voici les grandes étapes que nous allons suivre pour réaliser ce laboratoire.  
Chaque point renvoie à la partie correspondante de la documentation détaillée.

1. [Avant de commencer](#1-avant-de-commencer)  
2. [Mise en place du réseau](#2-mise-en-place-du-réseau)  
   - [2.1 Tableau récapitulatif des interfaces](#21-tableau-récapitulatif-des-interfaces)  
   - [2.2 Création des bridges](#22-création-des-bridges)  
   - [2.3 Vérification](#23-vérification)  
3. [Création du cluster](#3-création-du-cluster)  
   - [3.1 Création du cluster sur le premier hyperviseur](#31-création-du-cluster-sur-le-premier-hyperviseur)  
   - [3.2 Récupération des informations pour rejoindre le cluster](#32-récupération-des-informations-pour-rejoindre-le-cluster)  
   - [3.3 Rejoindre le cluster depuis le deuxième hyperviseur](#33-rejoindre-le-cluster-depuis-le-deuxième-hyperviseur)  
   - [3.4 Configuration de la migration des VMs](#34-configuration-de-la-migration-des-vms)  
   - [3.5 Résultat final](#35-résultat-final)  
4. [Configuration du SAN](#4-configuration-du-san)  
   - [4.1 Création du stockage iSCSI](#41-création-du-stockage-iscsi)  
   - [4.2 Création du LVM sur le stockage iSCSI](#42-création-du-lvm-sur-le-stockage-iscsi)  
   - [4.3 Résultat final](#43-résultat-final)  
5. [Validation](#5-validation)  
   - [5.1 Test de communication](#51-test-de-communication)  
   - [5.2 Test de migration d’une-vm](#52-test-de-migration-dune-vm)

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

De plus, il faut configurer le 2ème hyperviseur comme lors du premier labo et créer une deuxième VM Debian pour finir ce labo.

<img width="538" height="163" alt="image" src="https://github.com/user-attachments/assets/0628bf52-9042-4ee2-b833-709945fb317e" />

Le deuxième hyperviseur doit avoir l'ip 10.80.31.1**GID** (donc 10.80.31.126 pour nous).

Il faut également configurer la seconde VM comme dans le labo 1.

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
<img width="1820" height="420" alt="image" src="https://github.com/user-attachments/assets/3678bfb2-98c9-47e0-b1dc-e9ba151e2048" />

### 2.3 Vérification

Pour finir, on teste que les deux serveurs peuvent bien se ping via les interfaces de **migration** et de **SAN**.

Exemple :  
- Depuis `hyps2601`, un ping vers `10.250.1.126` et `10.250.0.126` doit répondre.

<img width="731" height="435" alt="image" src="https://github.com/user-attachments/assets/2f5c1ec4-921b-418e-961a-0f8985ebc92a" />

- Depuis `hyps2602`, un ping vers `10.250.1.26` et `10.250.0.26` doit répondre.

<img width="739" height="431" alt="image" src="https://github.com/user-attachments/assets/e3521cbe-f4dd-441c-ba54-dfc069dbefb5" />

Si tout fonctionne, la préparation réseau est terminée et on peut passer à la création du cluster !

## 3. Création du cluster

Maintenant que notre réseau est prêt, on va pouvoir **lier nos deux serveurs Proxmox** pour former un **cluster**.  
L’objectif, c’est que les deux hyperviseurs puissent **travailler ensemble** et qu’on puisse ensuite **migrer les VMs** d’un serveur à l’autre sans devoir tout reconfigurer.

### 3.1 Création du cluster sur le premier hyperviseur

On commence par créer le cluster sur le **premier Proxmox** (`hyps2601`) à son adresse ip dans la jump.  
Pour ça, on va dans :

**Datacenter -> Cluster -> Create Cluster**

- **Nom du cluster :** `cluster-26`  
- **Network cluster :** on choisit le bridge `migration` (dans notre cas ce sera 10.250.1.26)

Une fois le cluster créé, il apparaîtra dans la section **Cluster Information**, comme ceci :
<img width="1126" height="404" alt="image" src="https://github.com/user-attachments/assets/83c6a17f-26de-4b2d-8cb2-10536bcb565b" />

### 3.2 Récupération des informations pour rejoindre le cluster

Toujours depuis `hyps2601`, on clique sur **Join Information** dans le même menu.  
Cela nous donne les infos nécessaires pour que le deuxième serveur puisse rejoindre le cluster.

Les infos importantes sont :
- L’adresse IP du premier hyperviseur (`172.31.80.26`)
- La **clé d’authentification (Information)** générée automatiquement
- La **fingerprint**

Nous allons copier ces informations grâce au bouton **Copy Information**.

<img width="1001" height="310" alt="image" src="https://github.com/user-attachments/assets/6aad36f7-e2c3-4e89-b558-19141be260de" />

### 3.3 Rejoindre le cluster depuis le deuxième hyperviseur

Sur `hyps2602`, on va à l’endroit suivant :  
**Datacenter → Cluster → Join Cluster**

On colle les informations récupérées juste avant, et on met le mot de passe `root` de `hyps2601`.  
On choisit bien le **Cluster Network** correspondant à notre réseau de migration (`10.250.1.126`).
<img width="794" height="295" alt="image" src="https://github.com/user-attachments/assets/4625a0b3-5f75-4885-a8d7-04bff68a2b0c" />

Une fois validé, le nœud `hyps2602` rejoindra le cluster automatiquement.  
Dans l’interface de `hyps2601`, on voit maintenant les deux serveurs connectés.

<img width="1908" height="400" alt="image" src="https://github.com/user-attachments/assets/941843bf-cbb2-4919-b55b-bd8ddd413a71" />

### 3.4 Configuration de la migration des VMs

Maintenant qu’on a notre cluster fonctionnel, il faut configurer la **migration réseau** pour que les transferts de VM passent bien par le bridge `migration`.

Pour ça, on va dans :
**Datacenter → Options → Migration Settings**

Et on choisit :
- **Migration Network :** `10.250.1.26/24`
- **Type :** Secure (chiffré)

<img width="433" height="186" alt="image" src="https://github.com/user-attachments/assets/76803c20-77dd-42a2-af31-06e19ecd7739" />

### 3.5 Résultat final

Notre cluster est maintenant opérationnel :
- `hyps2601` et `hyps2602` sont bien reliés
- Le réseau de migration fonctionne
- Les VMs pourront bientôt être transférées d’un hyperviseur à l’autre sans coupure

## 4. Configuration du SAN

Maintenant que notre cluster est en place, on peut configurer le **stockage partagé (SAN)**.  
Ce stockage permettra aux deux serveurs Proxmox d’accéder **aux mêmes disques** pour pouvoir **déplacer ou lancer des VMs depuis n’importe quel hyperviseur**.

### 4.1 Création du stockage iSCSI

On commence par créer un **nouvel espace de stockage iSCSI**, qui va pointer vers notre NAS.

Pour ça, on va dans :
**Datacenter → Storage → Add → iSCSI**

Puis on remplit les champs comme suit :

<img width="745" height="303" alt="image" src="https://github.com/user-attachments/assets/9b3efaeb-b37d-4b3b-9f42-5f68c18c8528" />

Cela permet à nos deux hyperviseurs d’accéder au même volume iSCSI à travers le réseau SAN (`10.250.0.x`).

### 4.2 Création du LVM sur le stockage iSCSI

Ensuite, on crée un **LVM** (Logical Volume Manager) qui va utiliser ce disque iSCSI comme support.

Toujours dans **Datacenter → Storage → Add → LVM**, on renseigne :

<img width="658" height="388" alt="image" src="https://github.com/user-attachments/assets/e701365f-2bc1-4f10-a322-528787b8a890" />  

Grâce à ça, les deux hyperviseurs verront le même espace de stockage pour héberger les VMs.

### 4.3 Résultat final

Notre SAN est maintenant configuré et partagé entre les deux nœuds du cluster.  
On peut le vérifier dans l’interface Proxmox, dans la section **Datacenter → Storage**, où notre volume iSCSI et LVM apparaissent comme **“Shared”**.

<img width="1919" height="400" alt="image" src="https://github.com/user-attachments/assets/93102ffe-8173-4ab4-9a82-beeb6b5aaa83" />

Ce stockage commun sera utilisé pour **héberger les disques des machines virtuelles**, ce qui rend possible leur **migration d’un serveur à l’autre sans interruption**.

## 5. Validation

Pour finir, on va vérifier que tout fonctionne correctement sur notre cluster.  
Le but ici est de s’assurer que :
- Les VMs peuvent **communiquer entre elles** même après la migration.
- La **migration de machine virtuelle** fonctionne sans problème grâce au stockage partagé.

### 5.1 Test de communication

On commence par lancer un **ping** entre nos deux machines virtuelles avant la migration des machines.  

<img width="582" height="227" alt="Capture d&#39;écran 2025-11-01 141000" src="https://github.com/user-attachments/assets/3dfb7373-3eb0-4f56-ba22-91c033882c74" />

Ce qui confirme que les deux VMs communiquent entre elles.

### 5.2 Test de migration d’une VM

Ensuite, on teste la **migration d’une VM** d’un hyperviseur à l’autre.  
Pour ça, on fait un clic droit sur la machine → **Migrate**.

- **Target Node :** choisir l’autre serveur (`hyps2601` ou `hyps2602`)  
- **Target Storage :** sélectionner le **LVM partagé (VMsLVM)**

<img width="744" height="197" alt="image" src="https://github.com/user-attachments/assets/fa2158d8-3a35-4292-81d1-19070983c496" />

**Attention** : Il faut retirer le **local CD/DVD** avant de pouvoir migrer la VM.

<img width="1057" height="511" alt="image" src="https://github.com/user-attachments/assets/c28d250c-22bc-48a7-bcb6-5754265cfb74" />

Une fois la migration terminée, la VM doit apparaître sur le nouvel hyperviseur dans la liste des VMs, tout en restant **accessible et connectée au réseau**.

<img width="362" height="446" alt="image" src="https://github.com/user-attachments/assets/4c1ca48e-d83e-4e42-9dcc-bc3aed1d6bfb" />

De plus, le ping entre les 2 machines doit toujours être possible.

<img width="1169" height="434" alt="Capture d&#39;écran 2025-11-03 090751" src="https://github.com/user-attachments/assets/a6a9292a-41e8-4e81-8a67-0a65b211139e" />

Au terme de ce labo, notre infrastructure Proxmox ressemble à ça:

<img width="976" height="649" alt="Capture d&#39;écran 2025-11-03 081836" src="https://github.com/user-attachments/assets/888ed471-1e30-45fd-94c4-4dd894ace778" />

Les 2 hyperviseurs sont en communication avec le pfSense configuré au labo précédent, permettant ainsi de communiquer avec internet. De plus, les 2 hyperviseurs sont reliés au SAN, permettant une bonne communication entre eux.

🟥 1 — Firewall n°1 = le firewall “WAN”

Dans ton schéma c’est celui-là :

Fwnv0ds1  (ou ça ressemble à un nom WAN / externe)


➡ Son rôle :

✔ se connecter à Internet
✔ protéger votre infra interne
✔ faire du NAT (très important ici)
✔ séparer le réseau local du monde extérieur
✔ gérer WAN ↔ LAN

C’est le firewall exposé au public.

🟦 2 — Firewall n°2 = le firewall “interne / datacenter / cluster”

Ce 2ᵉ firewall :

FWns0501


➡ Son rôle est totalement différent :

✔ gérer le réseau interne du cluster (management + storage)
✔ filtrer qui parle au SAN
✔ segmenter les réseaux hyperviseurs
✔ isoler les VLAN internes (ex: 260/261)
✔ faire passer le stockage + migration + heartbeat

En vrai, dans le monde réel c’est typiquement appelé :

DC Firewall / Datacenter Core Firewall / East-West Firewall

(on dit East-West car c’est le trafic latéral entre serveurs, pas vers Internet)

### SAN
Créé un SAN, créé un Iscii, créé un LVM

et si ip en plus prendre ip mettre dans le iscii

## Join Cluster
Il faut San

le migration en linux bridge