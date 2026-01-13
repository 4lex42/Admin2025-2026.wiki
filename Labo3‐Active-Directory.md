# Labo 3: Active Directory
Aurélien Lannoye  
Fabian Moné Canadell  
Alex Laroy  
### Description du labo
Dans cette documentation, nous allons expliquer toutes les étapes que nous avons suivies pour installer un **contrôleur de domaine Active Directory**, ajouter un **poste client Windows** au domaine, et configurer les fonctionnalités essentielles comme DNS, DHCP, les utilisateurs, les groupes et les GPO.

## Sommaire

1. [Avant de commencer](#1-avant-de-commencer)
2. [Préparation du stockage](#2-préparation-du-stockage)
3. [Installation de Windows](#3-installation-de-windows)
4. [Configuration du domaine](#4-configuration-du-domaine)
5. [Gestion de l’AD avec la console ADUC](#5-gestion-de-lad-avec-la-console-aduc)
6. [Gestion du domaine](#6-gestion-du-domaine)

## 1. Avant de commencer

Avant de commencer ce troisième labo, nous devons avoir terminé les deux premiers, car toute la configuration de ce TP repose dessus.  
En particulier, il faut déjà avoir :

- Un **pare-feu pfSense** complètement fonctionnel (Labo 1)  
- Un ou plusieurs **serveurs Proxmox** installés et configurés  
- Un **cluster Proxmox** opérationnel (Labo 2)  
- Un **stockage partagé** accessible depuis le cluster  
- Une **VM Debian ou Windows** qui fonctionne correctement (pour les tests réseau)

Si ce n’est pas encore fait, vous pouvez retrouver la documentation complète des deux premiers labos ici :

- **Labo 1 – Discovery**  
  https://github.com/4lex42/Admin2025-2026/wiki/Labo1%E2%80%90discovery

- **Labo 2 – Clustering**  
  https://github.com/4lex42/Admin2025-2026/wiki/Labo2%E2%80%90clustering

Ces prérequis sont indispensables pour pouvoir installer Windows Server, configurer Active Directory et utiliser correctement le stockage partagé dans ce labo.

## 2. Préparation du stockage

Avant de pouvoir installer Windows Server, on doit d’abord préparer un espace de stockage que notre cluster pourra utiliser.  
L’idée, c’est d’avoir un endroit **partagé entre nos deux hyperviseurs**, où on pourra mettre le disque de Windows Server et, plus tard, d’autres machines liées à Active Directory.

### 2.1 Vérification du stockage partagé

Comme on l’a déjà configuré dans le Labo 2, on dispose d’un **SAN iSCSI + LVM partagé**.  
Du coup, on commence par vérifier que tout est bien visible dans :

**Datacenter → Storage**

Normalement, on doit voir :

- un stockage **iSCSI** (qui pointe vers le SAN)
- un **LVM partagé** (par exemple `VMsLVM`)

Il faut ensuite créer un nouveau directory dans l'hyperviseur où seront les VMs afin de contenir l'iso des machine windows server et client. Il faut ensuite créer un storage dans le Datacenter à partir du Directory. Il faut également supprimer le ZFS.
<img width="1328" height="141" alt="image" src="https://github.com/user-attachments/assets/1f642ecd-4ada-46ec-82e3-d78e27495023" />
<img width="782" height="301" alt="image" src="https://github.com/user-attachments/assets/bb41cc56-9f53-4db7-8804-38f45cb1acc1" />

### 2.2 Choisir le stockage pour Windows Server

Pour notre VM Windows Server 2025, on va utiliser le **stockage qu'on vient de créer**, parce que c'est le seul stockage qui contient assez de place pour les ISOs des VMs.

Donc, quand on créera la VM, on choisira :

- **Target Storage :** le nouveau storage (ex : `Large-iso`)
- Le format peut rester par défaut (raw ou qcow2)

### 2.3 Importer l’ISO de Windows Server

Maintenant, on doit envoyer l’ISO Windows Server 2025 dans Proxmox :

1. Aller dans **Datacenter → Storage → local → ISO Images**
2. Cliquer sur **Upload**
3. Sélectionner l’ISO fournie dans le labo
4. Attendre que l’upload se termine

Une fois que l’ISO apparaît dans la liste, tout est prêt pour la création de la VM Windows.

## 3. Installation de Windows Server

Maintenant que notre stockage est prêt, on peut créer et installer notre machine Windows Server.  
Cette VM servira plus tard pour installer **Active Directory**, donc on doit bien préparer sa configuration dès le début.

### 3.1 Création de la VM Windows Server

On commence par créer une nouvelle VM depuis l’interface Proxmox :
<img width="1128" height="293" alt="image" src="https://github.com/user-attachments/assets/283e5c9b-56c1-4d83-a718-08302fbf25c8" />

1. Clic droit sur votre hyperviseur → **Create VM**
2. Donner un nom clair, par exemple :  
   **Windows-Server**
3. Dans l’onglet **OS**, sélectionner l’ISO de Windows Server qu’on a uploadé juste avant.
4. Dans **System**, laisser les options par défaut.
5. Dans **Disks**, choisir :
   - **Bus/Device :** SCSI (ou VirtIO SCSI)
   - **Storage :** le stockage qui contient les iso(ex : `Large-iso`)
   - **Disque :** 40 Go suffit pour l’AD
6. Dans **CPU**, mettre :
   - **2 cores**
7. Dans **Memory**, mettre :
   - **4 Go (4096 Mo)** minimum
8. Dans **Network** :
   - Adapter : **VirtIO**
   - **VLAN Tag : 260** (le même VLAN que dans pfSense)
9. Display : mettre SPICE
<img width="346" height="254" alt="image" src="https://github.com/user-attachments/assets/00cc9517-f38e-44ba-830b-102cce8aea01" />

10. Dans les options, Boot Order : d’abord l’ISO Windows (ide2), ensuite l’ISO virtio-win (ide0), puis le disque.
<img width="636" height="268" alt="image" src="https://github.com/user-attachments/assets/f1255369-ea35-42ff-b7a7-6dd9997bbee8" />

11. Dans les options, Use tablet for pointer = Yes, il faut le désactiver et le réactiver pour éviter que le curseur soit décentré.
<img width="371" height="28" alt="image" src="https://github.com/user-attachments/assets/ec5136df-afc6-46e4-ba2e-eadc947276bd" />

12. Vérifier le résumé, puis cliquer sur **Finish**.

La VM Windows Server est créée.


### 3.2 Installation de Windows Server 2025

On démarre la VM, puis on va dans **Console**.  
L’installation de Windows apparaît :

1. Choisir la langue -> **Next**
2. Cliquer sur **Install Now**
3. Sélectionner l’édition :
   - **Windows Server 2025 Standard (Desktop Experience)**
4. Accepter la licence
5. Choisir "Custom Install"
6. Cliquer Browse
<img width="646" height="408" alt="image" src="https://github.com/user-attachments/assets/8da34cc5-fe00-4454-aad8-1a781c85a4b8" />

On sélectionne le dossier correspondant à Windows Server 2025 :  
- amd64
- puis 2k25
<img width="996" height="670" alt="image" src="https://github.com/user-attachments/assets/7df492a8-d9e6-4cdf-a00c-2660d797fa83" />
Cliquer Next pour charger le pilote.  
Maintenant, on sélectionne le disque principal (celui de ±40 Go) puis Next.  
<img width="734" height="470" alt="image" src="https://github.com/user-attachments/assets/34869c15-030c-4bc7-a33c-39a945f8a553" />

7. On peut démarrer l'installation

Après le redémarrage, Windows demande de définir le mot de passe administrateur :

- **Utilisateur :** Administrator  
- **Mot de passe :** un mot de passe fort (celui demandé dans le labo).

Une fois connecté, on arrive sur le bureau Windows Server 2025.

### 3.3 Configuration réseau dans Windows

Pour que Windows puisse communiquer avec pfSense et le reste du réseau :

1. Ouvrir **Network Settings**
2. Modifier l’adresse IPv4 :
   - **Adresse IP :** 10.26.0.X (par exemple: 10.26.0.10)
   - **Masque :** 255.255.255.0
   - **Passerelle :** 10.26.0.254 (pfSense VLAN 260)  
<img width="360" height="244" alt="image" src="https://github.com/user-attachments/assets/1a14a44b-bf94-4fcc-b5eb-b0c821170513" />

3. DNS :
   - **DNS temporaire :** 1.1.1.1  
   (on le changera plus tard quand le domaine sera créé)

Ensuite, on vérifie que tout fonctionne :

- `ping 10.26.0.254` → OK  
- `ping www.google.com` → OK  

Si tout répond, Windows Server est correctement connecté au réseau.

### 3.4 Mise à jour des pilotes VirtIO (important)

Pour de meilleures performances, il faut installer les drivers VirtIO :

1. Attacher l’ISO **virtio-win** depuis Proxmox (Hardware → CD/DVD → Use ISO)
2. Ouvrir le disque dans Windows
3. Lancer le programme : virtio-win-driver-installer.exe
4. Laisser les options par défaut et installer tous les pilotes proposés.
<img width="1149" height="704" alt="image" src="https://github.com/user-attachments/assets/d38a7a02-c694-43f2-a40c-034cac2404ed" />


## 4. Configuration du domaine

Maintenant que notre Windows Server 2025 est installé et configuré correctement sur le réseau, on peut enfin passer à la partie la plus importante de ce labo : la création de notre **domaine Active Directory**.

Le but ici est de transformer notre machine Windows en **contrôleur de domaine (DC)**, ce qui va nous permettre de gérer les utilisateurs, les groupes et les permissions dans tout le réseau.


### 4.1 Installation du rôle Active Directory
Avant d’installer Active Directory, on renomme notre serveur avec un nom clair.
<img width="674" height="434" alt="image" src="https://github.com/user-attachments/assets/9ecee11f-21c4-42ac-bbe5-c6abea10ea20" />


On commence par installer le rôle AD directement depuis Windows :

1. Ouvrir **Server Manager**
2. Aller dans **Add roles and features**
3. Passer les pages “Before you begin”, “Installation type”, etc.
4. Dans **Server Roles**, cocher :
   - **Active Directory Domain Services**
   - (Windows ajoute automatiquement DNS Server, c'est normal)
5. Confirmer et lancer l’installation

Une fois le rôle installé, une alerte apparaît en haut à droite dans Server Manager :

**“Promote this server to a domain controller”**  
C’est sur ce bouton qu’on clique pour démarrer la configuration.


### 4.2 Création du domaine Active Directory

On va maintenant créer **notre propre domaine**.

Dans la fenêtre de promotion :

1. Choisir **Add a new forest**
<img width="492" height="186" alt="image" src="https://github.com/user-attachments/assets/2b4f2823-e710-4f6e-b81f-8007adafbdc9" />

2. Pour le **nom du domaine**, utiliser celui demandé dans les consignes :
   - `g26.lab`  


3. Laisser la **Domain Functional Level** sur la valeur par défaut (Windows Server 2016+)
4. Définir le mot de passe DSRM (un mot de passe admin à garder au cas où)
5. Laisser les options DNS par défaut
6. Valider le NetBIOS name proposé (ex : `G26` pour nous)  
<img width="484" height="68" alt="image" src="https://github.com/user-attachments/assets/1ca21ba9-718c-441d-9790-678185221ff5" />

7. Laisser les paths par défaut
8. Cliquer sur **Install**

Le serveur va redémarrer automatiquement.


### 4.3 Premier login dans le domaine

Après le reboot, vous verrez que l’écran de connexion a changé.

Le login doit maintenant être :

- **Utilisateur :** `G26\Administrator`  
- **Mot de passe :** celui que vous avez défini lors de l’installation de Windows

Si vous arrivez sur le bureau, c’est que **votre domaine est créé et actif**.


### 4.4 Configuration du DNS

Comme AD installe son propre serveur DNS, il faut maintenant mettre à jour la configuration réseau de Windows pour utiliser **son propre DNS** :

1. Aller dans les paramètres de la carte réseau
2. Modifier IPv4
3. Mettre :
   - **DNS principal :** l’IP du serveur lui-même  
     (ex : `10.26.0.10`)
   - **DNS secondaire :** vide (ou 1.1.1.1 en secours)

Ensuite, tester avec PowerShell :

```
nslookup g26.lab
nslookup google.com
```

Si les deux fonctionnent, le DNS est bien configuré.


### 4.5 Test et première utilisation de l’Active Directory
Maintenant que notre domaine est installé et que le serveur a redémarré, on peut commencer à utiliser Active Directory pour créer les premières unités d'organisation, utilisateurs et groupes.  

Voici les premières actions réalisées dans Active Directory :  
- Accès au menu Tools -> Active Directory Users and Computers
<img width="391" height="180" alt="image" src="https://github.com/user-attachments/assets/381bac74-3344-46c7-a2ef-0caa6ae10295" />

- Cliquez droit -> New -> Organizational Unit
<img width="841" height="597" alt="image" src="https://github.com/user-attachments/assets/e88ce075-19f0-4de1-95a0-30826a4a8771" />

- Création d’utilisateur
<img width="486" height="362" alt="image" src="https://github.com/user-attachments/assets/9fbb9fc6-288f-4835-8b07-ca7dfa448550" />

- Création de groupe
<img width="480" height="408" alt="image" src="https://github.com/user-attachments/assets/289394af-51a7-41c5-b118-2ed2a2bf5249" />

- Résultat dans l’arborescence  
<img width="204" height="254" alt="image" src="https://github.com/user-attachments/assets/7155d929-ee2a-4df5-b64d-a7269999dba1" />
<img width="850" height="377" alt="image" src="https://github.com/user-attachments/assets/e2c4c749-f6d2-4730-8a49-551b444881dc" />
<img width="838" height="385" alt="image" src="https://github.com/user-attachments/assets/2a0b97eb-b19e-49c4-99b8-1fb0aa5c8928" />

Après avoir créé un utilisateur et un groupe, on peut vérifier que notre Active Directory fonctionne bien en ajoutant l’utilisateur dans un groupe.

On fait clic droit sur le groupe → **Properties** → onglet **Members** → **Add** → on sélectionne l’utilisateur.
<img width="816" height="500" alt="image" src="https://github.com/user-attachments/assets/e68bb3ba-7c32-4bbd-a045-017c5492fcba" />  
Notre contrôleur de domaine est maintenant pleinement fonctionnel :  
- Domaine créé  
- DNS configuré  
- OU, utilisateurs et groupes opérationnels  
- Structure prête pour intégrer les machines clientes

### 4.6 Création de la zone DNS inversée (Reverse Lookup Zone)
Pour permettre la résolution inverse (IP -> Nom de machine), on doit créer une zone de recherche inversée.
1. Ouvrir DNS Manager depuis Server **Manager → Tools → DNS**

2. Clic droit sur Reverse **Lookup Zones -> New Zone**
<img width="636" height="123" alt="image" src="https://github.com/user-attachments/assets/c119afd2-443c-4eae-bd98-20be9743a240" />

3. Laisser **Primary Zone** (par défaut)
<img width="412" height="307" alt="image" src="https://github.com/user-attachments/assets/6b5d9ec6-0310-4f3d-aadf-e2f050e1cd01" />

4. Choisir To all **DNS servers** running on domain controllers in this domain
<img width="404" height="303" alt="image" src="https://github.com/user-attachments/assets/99f6e532-9240-48a5-9dcc-4153c6dfa87f" />

5. Sélectionner **IPv4 Reverse Lookup Zone**
<img width="411" height="300" alt="image" src="https://github.com/user-attachments/assets/ee52e8b0-1100-40a9-8400-234d52726048" />

6. Entrer le **Network ID** (selon votre IP, ici 10.26.0)
<img width="408" height="304" alt="image" src="https://github.com/user-attachments/assets/d0544ec0-b9c1-4f4f-be0a-7bcac79d1d0b" />

7. Laisser **Allow only secure dynamic updates**
<img width="410" height="315" alt="image" src="https://github.com/user-attachments/assets/f5bc16f0-25fc-4b88-9a54-33ae0efd47f6" />

8. Terminer en cliquant sur **Finish**
<img width="270" height="311" alt="image" src="https://github.com/user-attachments/assets/21c8abc6-14fd-49b2-b610-a3db06297209" />

9. Résultat dans la console **DNS après création**
<img width="170" height="127" alt="image" src="https://github.com/user-attachments/assets/f9601b28-000f-4af7-b2fa-18580e8b6c52" />

### Ajout d’un enregistrement PTR (reverse DNS)
Pour associer une **IP** au nom du serveur :  
1. Clic droit sur la zone créée -> New Pointer (PTR)
<img width="286" height="225" alt="image" src="https://github.com/user-attachments/assets/deef4992-2786-4407-a757-a702c92eba03" />

2. Remplir les champs avec :
- Host IP : ```10.26.0.10```

- Host name : ```DC-SRV01.g26.lab```
<img width="339" height="379" alt="image" src="https://github.com/user-attachments/assets/83ac2bbb-32b2-4931-b8bc-305026365b07" />

## 5. Gestion de l’AD avec la console ADUC

Maintenant que notre domaine est créé et que notre serveur est devenu un contrôleur de domaine, on peut commencer à le **gérer correctement avec la console ADUC**  
(Active Directory Users and Computers).

Cette console nous permet de :
- créer des **OU (Organizational Units)**,
- ajouter des **utilisateurs**,
- créer des **groupes**,
- organiser l’arborescence du domaine.

C’est l’outil principal pour administrer l’Active Directory.


### 5.1 Ouverture de la console ADUC

Pour ouvrir la console :

1. Aller dans **Start**
2. Chercher **Active Directory Users and Computers**
3. Lancer l’outil

On voit alors apparaître toute l’arborescence de notre domaine, par exemple :

- ad.gid26.be  
  - Builtin  
  - Computers  
  - Domain Controllers  
  - Users  
  - etc.

On va maintenant organiser tout ça proprement.


### 5.2 Création de la structure des OU

La première étape est de créer une vraie structure pour ranger les futurs comptes.  
On évite de laisser les utilisateurs dans le dossier “Users”, car ce n’est pas propre.

On crée les OU suivantes :

- **GID26**
  - **Users**
  - **Groups**
  - **Computers**

Pour les créer :

1. Clic droit sur le nom du domaine  
2. **New → Organizational Unit**
3. Donner un nom (ex : `GID26`)
4. Refaire la même chose pour `Users`, `Groups`, `Computers` à l'intérieur

Une fois terminé, notre arborescence est beaucoup plus propre.


### 5.3 Création de comptes utilisateurs

On peut maintenant ajouter des utilisateurs dans notre domaine.

Exemple (mais à adapter avec les vrais prénoms/membres du groupe) :

- alex.laroy
- aurelien.lannoye
- fabian.mone

Pour ajouter un utilisateur :

1. Aller dans `GID26 → Users`
2. Clic droit → **New → User**
3. Remplir :
   - First name  
   - Last name  
   - User logon name (ex : `alex.laroy`)
4. Définir un mot de passe  
5. Choisir les options :
   - *User must change password at next logon* (souvent demandé)
   - Ou le décocher si ce n’est pas nécessaire

L’utilisateur apparaît alors dans la liste.


### 5.4 Création des groupes

Pour gérer proprement les permissions, on crée toujours des groupes.

Dans `GID26 → Groups`, créer :

1. **GID26-Admins**
2. **GID26-Users**

Méthode :

1. Clic droit → **New → Group**
2. Group name : `GID26-Admins`
3. Scope : **Global**
4. Type : **Security**
5. Créer

Refaire pour `GID26-Users`.


### 5.5 Ajouter les utilisateurs dans les groupes

Dernière étape : ranger les utilisateurs dans les groupes.

Exemple :
- Vos trois comptes → GID26-Admins
- Des utilisateurs “normaux” → GID26-Users

Pour ajouter quelqu’un dans un groupe :

1. Double-cliquer sur le groupe
2. Onglet **Members**
3. **Add**
4. Tapez le nom de l’utilisateur
5. Valider

C’est fait !


### 5.6 Vérification générale

Pour vérifier que tout est bien en place :

- Les OU existent et sont correctement structurées  
- Les comptes utilisateurs apparaissent dans `GID26 → Users`  
- Les groupes sont présents dans `GID26 → Groups`  
- Les utilisateurs sont bien membres des bons groupes  
- La console ADUC ne montre aucune erreur

À partir de maintenant, notre AD est totalement prêt pour gérer des permissions, des stratégies GPO, et accueillir des machines clientes.

## 6. Gestion du domaine

Maintenant que notre Active Directory est configuré et que nos utilisateurs/groupes sont en place, on peut commencer à **gérer vraiment le domaine**.  
L’idée ici est de vérifier que tout fonctionne correctement, et de préparer l’environnement pour accueillir des machines clientes.

Cette partie nous permet aussi de confirmer que :
- le DNS fonctionne,
- le contrôleur de domaine répond bien,
- notre structure AD est prête pour la suite.


### 6.1 Vérification du DNS

Comme on l’a vu dans la configuration du domaine, Windows a automatiquement installé :
- un serveur **DNS**
- avec les zones directes et inverses nécessaires

On vérifie tout ça dans :

**Tools → DNS**

Dans la zone directe, on doit retrouver :
- notre domaine : `ad.gid26.be`
- les enregistrements importants :  
  - `DC`  
  - le `NS` du domaine  
  - les machines ajoutées au domaine

Dans la zone inverse (10.80.31.172 par exemple), on doit voir :
- le PTR correspondant à notre contrôleur de domaine

Si tout s’affiche correctement, le DNS est opérationnel.


### 6.2 Vérification du contrôleur de domaine

Pour s’assurer que le domaine tourne correctement, on utilise l'outil :

**Tools → Active Directory Sites and Services**

On vérifie que :
- le site **Default-First-Site-Name** contient bien notre serveur  
- les connexions NTDS sont présentes  
- aucune erreur ne remonte

Si tout est vert, c’est que notre DC fonctionne comme prévu.


### 6.3 Préparation pour l'ajout de machines clientes

Le but final d’un domaine AD, c’est de permettre à des **machines clientes Windows** de se joindre au domaine, puis d'appliquer des règles (GPO, permissions, etc.).

Pour vérifier que le domaine accepte la jonction :

1. Ouvrir une machine Windows (VM test ou autre)
2. Dans **System → Rename this PC / Domain**
3. Entrer le domaine :  
   `ad.gid26.be`
4. Donner un utilisateur du domaine ayant les droits (un des admins qu’on a créés)
5. Redémarrer la machine

Si tout se passe bien, la machine apparaît automatiquement dans :

**ADUC → Computers**  
(ou dans votre OU `GID26 → Computers` si vous la déplacez).


### 6.4 Gestion des objets du domaine

Dans AD, on peut aussi gérer :

- les **ordinateurs**
- les **groupes**
- les **services**
- les **droits d’administration**
- les **politiques de sécurité**

Quelques exemples de gestion classique :

- Renommer ou déplacer une machine dans la bonne OU  
- Ajouter un utilisateur à un nouveau groupe  
- Modifier les droits d’un groupe (Administrators, Remote Desktop Users, etc.)  
- Désactiver un compte utilisateur  
- Verrouiller ou réactiver un mot de passe  

Ce sont des manipulations qu’on utilise tout le temps en entreprise.


### 6.5 Vérification générale du domaine

Pour terminer cette partie, on fait un petit contrôle :

- Le contrôleur de domaine répond en ping  
- On peut ping le domaine :  
  `ping ad.gid26.be`  
- Une machine cliente peut rejoindre le domaine  
- Les utilisateurs peuvent se connecter avec leurs identifiants AD  
- Les groupes sont fonctionnels  
- Le DNS résout bien les noms du domaine

Une fois tout ça validé, votre domaine AD est prêt à être utilisé et à recevoir des politiques (GPO), des partages, des permissions, etc.

### password policy
Une password policy définit les règles de sécurité des mots de passe pour les comptes d’un domaine.

Elle impose par exemple :

longueur minimale

complexité

durée de validité

historique

verrouillage après X échecs

##Changer Étapes :

Group Policy Management

Domaine → Default Domain Policy

Edit

Computer Configuration
→ Policies
→ Windows Settings
→ Security Settings
→ Account Policies

Tu modifies :

Password Policy

Account Lockout Policy