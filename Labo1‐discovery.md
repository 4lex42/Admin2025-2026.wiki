# Labo1-Discovery
Aurélien Lannoye  
Fabian Moné Canadell  
Alex Laroy  

## Objectif du labo "Discovery"

Dans cette documentation, vous pourrez suivre les étapes que nous avons réalisées pour **découvrir, installer et configurer l’environnement de virtualisation Proxmox VE**, ainsi qu’un **pare-feu pfSense** servant de routeur dans notre infrastructure réseau.

L’objectif de ce labo était de mettre en place les premières briques de notre réseau virtuel, en reliant correctement le pare-feu, l’hyperviseur et les machines virtuelles.  
À la fin du labo, nous devions obtenir un environnement fonctionnel où :

- **pfSense** agit comme routeur entre les différents sous-réseaux ;  
- **Proxmox** héberge les différentes machines virtuelles ;  
- Une **machine Debian** peut accéder à Internet via la configuration réalisée.  

Ce travail marque le début de la construction de notre infrastructure réseau complète, que nous ferons évoluer au fil des prochains laboratoires.

## Étapes principales du labo "Discovery"

### Sommaire

Voici les grandes étapes que nous allons suivre pour réaliser ce laboratoire.  
Chaque point renvoie à la partie correspondante de la documentation détaillée.

1. [Accès à l’environnement de travail](#1-accès-à-lenvironnement-de-travail)
   - [Connexion à l’interface Proxmox](#connexion-à-linterface-proxmox)
   - [Tableau de bord Proxmox](#tableau-de-bord-proxmox)
   - [Modification du mot de passe](#modification-du-mot-de-passe)

2. [Installation et configuration de pfSense](#2-installation-et-configuration-de-pfsense)
   - [Installation de la VM pfSense](#21-installation-de-la-vm-pfsense)
   - [Installation de pfSense via la console](#22-installation-de-pfsense-via-la-console)
   - [Configuration via l’interface Web pfSense](#23-configuration-via-linterface-web-pfsense)

3. [Installation et configuration de Proxmox](#3-installation-et-configuration-de-proxmox)  
   - [Introduction à Proxmox](#31-introduction-à-proxmox)  
   - [Configuration réseau dans Proxmox](#32-configuration-réseau-dans-proxmox)  
   - [Installation de Proxmox VE](#33-installation-de-proxmox-ve)  
   - [Attribution des adresses IP](#34-attribution-des-adresses-ip)  
   - [Configuration initiale dans l’interface Web](#35-configuration-initiale-dans-linterface-web)  
   - [Création du stockage ZFS ](#36-Création-du-stockage-ZFS) 
   - [Téléchargement d’une image ISO Debian ](#37-Téléchargement-dune-image-ISO-Debian)  

4. [Validation du réseau](#4-validation-du-réseau)  
   - [Test de communication pfSense ↔ Proxmox](#41-test-de-communication-pfsense--proxmox)  
   - [Création de la VM](#42-Création-de-la-VM)  

5. [Conclusion](#5-conclusion)
   - [Résultats finaux](#51-résultats-finaux)  


## 1. Accès à l’environnement de travail

Avant de commencer la configuration de notre infrastructure, il est nécessaire de récupérer les **informations propres à notre groupe**.  
D’après le document “Admin-réseaux-3T-groups”, nous faisons partie du **groupe 26**, composé d’**Alex Laroy**, **Aurélien Lannoye** et **Fabian Moné Canadell**.

### Connexion à l’interface Proxmox

Une fois le numéro de groupe connu, nous pouvons accéder à notre environnement virtuel.  
Pour cela, nous devons nous connecter à l’interface **Proxmox VE** depuis un navigateur web.  

Le lien d’accès est celui indiqué dans la documentation du labo :  
[https://hyp-01.lab.ephec-ti.be](https://hyp-01.lab.ephec-ti.be)  

Dans notre cas (groupe 26) :
- **Nom d’utilisateur :** `stu26`  
- **Mot de passe :** `Test1234!` (à changer dès la première connexion pour des raisons de sécurité)  
- **Realm :** `Proxmox VE authentication server`  
- **Langue :** `English - English` (modifiable selon les préférences)
<img width="424" height="217" alt="image" src="https://github.com/user-attachments/assets/b5f0b062-4f64-4bd3-8625-356c1388fd85" />  

Une fois ces informations encodées, nous pouvons cliquer sur **Login** pour accéder à l’environnement.

### Tableau de bord Proxmox

Après connexion, nous arrivons sur le tableau de bord Proxmox.  
C’est depuis cette interface que nous réaliserons toutes les étapes du laboratoire : installation de pfSense, configuration de Proxmox, gestion des VLAN, etc.

<img width="1280" height="500" alt="image" src="https://github.com/user-attachments/assets/445b1d83-6ef3-4817-aa78-01b925943c13" />

### Modification du mot de passe

Une fois connecté à Proxmox, il est **fortement recommandé de modifier le mot de passe par défaut** pour des raisons de sécurité.

Pour ce faire :

1. Cliquez sur votre **nom d’utilisateur** en haut à droite (dans notre cas : `stu26`).
  
<img width="900" height="400" alt="3WBlLli1" src="https://github.com/user-attachments/assets/0c22d093-1727-45ed-8493-2b6b45848000" />

2. Sélectionnez **Password** dans le menu déroulant.  

3. Une fenêtre s’ouvre :  
   - **Your Current Password :** entrez le mot de passe actuel (`Test1234!`)  
   - **New Password :** choisissez un nouveau mot de passe sécurisé  
   - **Confirm New Password :** confirmez ce mot de passe 
 
<img width="398" height="205" alt="chrome_dnoHoZ2isJ" src="https://github.com/user-attachments/assets/586cf636-c43c-4e96-8227-e065a031d064" />

4. Cliquez sur **OK** pour enregistrer les changements.

## 2. Installation et configuration de pfSense  

### 2.1 Installation de la VM pfSense

Avant de commencer l’installation, nous devons tout d’abord repérer notre machine virtuelle **pfSense**, ainsi que les interfaces réseau qui lui sont associées.

### Identification des machines virtuelles
Depuis l’interface Proxmox, nous pouvons voir nos trois machines virtuelles attribuées à notre groupe :

- **fwns2601** → notre pare-feu pfSense  
- **hyps2601** et **hyps2602** → nos futurs hyperviseurs Proxmox  
<img width="1280" height="500" alt="chrome_VrG8gT7vnZ" src="https://github.com/user-attachments/assets/761576cc-f8c9-4601-8c10-ccfd510109e2" />  

La machine **fwns2601** est celle que nous allons utiliser pour installer pfSense.

### Démarrage de la VM pfSense

Pour lancer la machine, il suffit de :
1. Sélectionner **fwns2601** dans la colonne de gauche.  
2. Cliquer sur le bouton **Start** en haut à droite.
3. Aller dans la colonne Hardware et ensuite trouvez la mac adrress **stuWan**
<img width="700" height="300" alt="chrome_VrG8gT7vnZ (1)" src="https://github.com/user-attachments/assets/35f72b94-341b-4c44-bc36-24a2ed77245f" />

4. Une fois la machine démarrée, accéder à l’onglet **Console** pour commencer l’installation de pfSense (étape suivante). 

**Information utiles :**

Ces adresses MAC permettent de déterminer quelle interface correspond à quel réseau :  
- `stuWan` → interface reliée à Internet  
- `stuMgm` → interface de gestion (LAN)  
- `stuVmNet` → interface utilisée pour les machines virtuelles  

Nous utiliserons ces informations lors de la configuration des interfaces dans pfSense.

### 2.2 Installation de pfSense via la console
Une fois la machine **fwns2601** démarrée, nous pouvons procéder à l’installation de **pfSense** via la console intégrée de Proxmox.

### Accès à la console

Dans l’interface Proxmox, ouvrez l’onglet **Console** de la machine virtuelle **fwns2601**.  
C’est depuis cet écran que nous allons suivre le processus d’installation du système pfSense.

<img width="900" height="400" alt="image" src="https://github.com/user-attachments/assets/fb7a477a-0011-46c4-ac84-c808e31236df" />

### Lancement de l’installation

Depuis l’onglet **Console**, sélectionnez l’option **Install pfSense CE** puis suivez les étapes affichées à l’écran.  
Lorsqu’on vous demande de sélectionner l’interface reliée à `stuWan`, choisissez la carte réseau correspondante (identifiée précédemment via la MAC address).  

Nous devons ensuite attribuer une **adresse IP statique** à cette interface.

- **Adresse IP statique :** `172.31.90.26/24` (car notre groupe est le **n°26**)  
- **Passerelle et DNS :** `172.31.90.254`

Une fois ces valeurs entrées, appuyez sur **OK** pour continuer

### Finalisation de l’installation

Continuez à valider les options par défaut jusqu’à l’écran d’installation de **pfSense CE**.  
Le système s’installe automatiquement sur le disque virtuel, puis **redémarre** une fois le processus terminé.

### Configuration initiale après redémarrage


Une fois le redémarrage terminé, pfSense affiche le menu principal de configuration.  
Nous allons maintenant **assigner les interfaces réseau** manuellement à l’aide du menu CLI.


1. Sélectionnez l’option **1) Assign Interfaces**  
2. Attribuez les interfaces comme suit :
   - **WAN → vtnet0** (interface reliée à `stuWan`)  
   - **LAN → vtnet1** (interface reliée à `stuMgm`)  
   - **OPT1 → vtnet2** (interface reliée à `stuVmNet`)  

<img width="796" height="537" alt="image" src="https://github.com/user-attachments/assets/f5713fa6-49b1-4999-9fa8-66d35effc5a4" />

### Attribution des adresses IP

Nous allons maintenant configurer les adresses IP pour chaque interface.

| Interface | Rôle | Adresse IP | Masque | Passerelle | DNS |
|------------|------|-------------|---------|-------------|------|
| **WAN** | Accès Internet | `172.31.90.26` | `/24` | `172.31.90.254` | `172.31.90.254` |
| **LAN** | Gestion (MGM) | `172.31.80.226` | `/24` | — | — |

<img width="581" height="49" alt="image" src="https://github.com/user-attachments/assets/4ae30231-b1e0-481e-8ae7-dc1eed5f98b8" />

Lors de la configuration :
- Répondez **n** à la question *"Configure IPv4 via DHCP?"*  
- Entrez manuellement les adresses ci-dessus.  
- Ne configurez **aucun DHCP** à cette étape.

<img width="801" height="412" alt="image" src="https://github.com/user-attachments/assets/9f626f66-d76c-454b-b592-f34367c40506" />

### 2.3 Configuration via l’interface Web pfSense

Une fois connecté à l’interface Web de pfSense, nous pouvons configurer les différentes interfaces réseau et créer un VLAN permettant aux machines virtuelles d’accéder à Internet.


### Renommage des interfaces

Pour plus de clarté, nous renommons nos interfaces selon leur rôle dans le réseau.
1. Accédez à **Interfaces > Assignments**.  
2. Modifiez les noms pour qu’ils correspondent à notre environnement :  
   - **WAN** → connexion Internet (172.31.90.26)  
   - **MGM (LAN)** → gestion (172.31.80.226)  
   - **VMNets (OPT1)** → réseau des VMs  
3. Cliquez sur **Save** pour enregistrer.

<img width="1280" height="500" alt="Capture d'écran 2025-10-24 094940" src="https://github.com/user-attachments/assets/03f9490b-58f3-4379-a413-a08303271c4a" />


### Configuration de l’interface VLAN (OPT2)

1. Créez une vlan dans l'onglet VLANs
<img width="1164" height="356" alt="Capture d'écran 2025-10-24 100210" src="https://github.com/user-attachments/assets/47cc271e-180e-4ba7-bce7-2a398cec4af6" />

2. Cliquez sur l’interface **OPT2** pour la configurer.  
3. Cochez **Enable Interface**.  
4. Configurez les champs comme suit : 
   - **IPv4 Configuration Type :** `Static IPv4`  
   - **Adresse IPv4 :** `10.26.0.254/24`

<img width="1122" height="643" alt="image" src="https://github.com/user-attachments/assets/26737db7-49be-4fb5-8afc-59aab35352b5" />  
4. Appliquez les changements

### Ajout d’une règle Firewall

Pour permettre la communication entre les machines connectées à ce VLAN et Internet, il faut autoriser le trafic sur cette nouvelle interface.

1. Allez dans **Firewall > Rules > OPT2**.  
2. Cliquez sur **Add**.  
3. Créez une règle “allow all” :
   - **Action :** Pass  
   - **Protocol :** Any  
   - **Source :** Any  
   - **Destination :** Any  
4. Enregistrez et appliquez les changements.

<img width="1153" height="113" alt="image" src="https://github.com/user-attachments/assets/ce3162a2-a131-42c7-927d-40e76d14bb93" />


### Activation du serveur DHCP

Nous activons maintenant un serveur DHCP sur le VLAN pour que les VMs puissent obtenir une adresse IP automatiquement.

1. Allez dans **Services > DHCP Server > OPT2**.  
2. Cochez **Enable DHCP Server on OPT2 interface**.  
3. Définissez la plage d’adresses suivante :
   - **Range :** `10.26.0.50` → `10.26.0.100`
4. Cliquez sur **Save** et **Apply Changes**.

<img width="1163" height="600" alt="image" src="https://github.com/user-attachments/assets/ef8b87f5-4172-45a5-9e80-983f21638042" />

### Vérification finale

Votre configuration est correcte si :
- Vous pouvez joindre votre IP de gestion (`172.31.80.226`) depuis le **jump server**.  
- Les VMs créées sur Proxmox (connectées au VLAN 260) obtiennent une IP du **DHCP** (`10.26.0.x`).  
- Vous pouvez **ping www.google.com** depuis ces VMs (test de connectivité Internet).
<img width="1900" height="400" alt="image" src="https://github.com/user-attachments/assets/f782a29d-e0f7-4721-a834-d23045f8ae66" />  

**Etat Actuel:**
À ce stade, pfSense est complètement configuré et opérationnel
Nous avons maintenant :
- Un pare-feu fonctionnel avec trois interfaces (WAN, MGM, VLAN260).  
- Un VLAN prêt à accueillir les VMs avec DHCP et accès Internet.

## 3. Installation et configuration de Proxmox  
### 3.1 Introduction à Proxmox  


Nous allons désormais nous pencher sur **l’installation et la configuration de Proxmox**.  
Cet hyperviseur va nous permettre de **faire la communication entre nos machines virtuelles (VMs)**, mais aussi avec le réseau externe grâce à pfSense.  

En gros, Proxmox va servir de base pour héberger toutes nos VMs et les relier entre elles via des **bridges réseaux**, qui fonctionnent un peu comme des switchs virtuels.

### 3.2 Configuration réseau dans Proxmox  

Un bridge Linux (ex : `vmbr0`) agit comme un **commutateur virtuel**.  
Lorsqu’on y connecte une interface, c’est comme brancher un câble sur un switch physique.  

#### Dans la configuration du bridge, on peut :  
1. Relier le système de l’hyperviseur au switch virtuel (automatique si une IP est configurée).  
2. Activer la reconnaissance des **VLANs** pour gérer plusieurs zones réseau.  
3. Associer une interface physique (ex : `ens20`) afin de connecter le bridge au réseau externe.  

### 3.3 Installation de Proxmox VE  

Depuis n’importe quel ordinateur (dans l'infrastructure de l'ephec à cause de son firewall ou connectez-vous à distance à votre session de l'ephec grâce à l'infranet), ouvrez l’adresse suivante :  

**https://hyp-01.lab.ephec-ti.be**  

Les identifiants sont identiques à ceux utilisés pour le **jump server**.  

1. Sélectionnez la première VM correspondant à votre groupe, par exemple :  
   `hyps2601`  
2. Choisissez **Install Proxmox VE (Graphical)** pour faciliter la configuration.  

### 3.4 Attribution des adresses IP  

Lors de la configuration réseau pendant l’installation :  

- **Adresse IP** : `172.31.80.GID/24` (exemple pour notre groupe 26 → `172.31.80.26/24`)  
- **Passerelle (Gateway)** : `172.31.80.254`  
- **DNS** : `172.31.80.254`  
- **FQDN** : `hypsGID01.lab.ephec-ti.be` (exemple : `hyps2601.lab.ephec-ti.be`)  

 **Assurez-vous d’utiliser l’interface reliée au réseau de gestion (stuMgm)**.  
Vous pouvez vérifier cela via l’onglet **Hardware** de votre VM et la correspondance de la **MAC address** avec l'interface **stuMgm**.  

Une fois l’installation terminée, vous pourrez vous connecter à Proxmox, depuis la jump, via un navigateur à l’adresse :  

 `https://<votre-IP>:8006`  

### 3.5 Configuration initiale dans l’interface Web  

Connectez-vous à l’interface Web de votre Proxmox nouvellement installé.

<img width="1270" height="500" alt="Capture d'écran 2025-10-24 095557" src="https://github.com/user-attachments/assets/2b7f5950-0575-4276-afb3-5c1e51cb9ed4" />
  
Allez dans **Datacenter > Node (ex : hyps2601)** et sélectionnez l'onglet **Network** pour créer un nouveau **bridge réseau**.  

#### Création du bridge vmnets

1. Cliquez sur **Create > Linux Bridge**.  

2. Configurez comme suit :  
   - **Name** : `vmnets`  
   - **IPv4/CIDR** : *laisser vide*  
   - **VLAN aware** : coché  
   - **Bridge ports** : interface connectée à `stuVmNet` (ex : `ens19` en vérifiant la correspondance des **MacAddress**)  
   - **Comment** : `VM Network` 

3. Cliquez sur **Create**, puis sur **Apply Configuration** pour activer le bridge.  
<img width="1098" height="637" alt="image" src="https://github.com/user-attachments/assets/0e013cbf-5849-4297-a8ce-020c694f9ca1" />

 
### 3.6 Création du stockage ZFS   

Nous allons maintenant créer un volume **ZFS en miroir (RAID 1)** à partir des deux disques disponibles.  

1. Rendez-vous dans **Disks > ZFS** depuis la node.  
2. Cliquez sur **Create : ZFS**.  
3. Configurez :  
   - **Name** : `ZFS`  
   - **RAID Level** : `Mirror`  
   - **Compression** : `on`  
   - **Sélectionnez vos deux disques (/dev/vdb et /dev/vdc)**  
4. Cliquez sur **Create**. 

<img width="795" height="439" alt="image" src="https://github.com/user-attachments/assets/478fe924-921b-4af2-bf7a-e0cee0f3829b" />

Afin d'obtenir ce résutat : 

<img width="796" height="595" alt="Capture d'écran 2025-10-24 094030" src="https://github.com/user-attachments/assets/997eaa48-7e9e-4377-9bc0-d38dd7334978" />


### 3.7 Téléchargement d’une image ISO Debian  

1. Sous **Datacenter > Storage > local > ISO Images**, cliquez sur **Download from URL**.  

2. Renseignez l’URL suivante :    

```https://cdimage.debian.org/debian-cd/current/amd64/iso-cd/debian-13.1.0-amd64-netinst.iso```  

3. Cliquez sur **Download** et attendez la fin du transfert.  

<img width="1301" height="102" alt="image" src="https://github.com/user-attachments/assets/16cf16d1-ee92-4e42-b8e9-65ea4d1e5f73" />

## 4. Validation du réseau  

Maintenant que Proxmox et pfSense sont installés et configurés, on va vérifier que **tout communique correctement** entre nos machines.  
L’objectif ici est de tester la connectivité entre **pfSense**, **Proxmox** et le **réseau externe** (Internet).  

---

### 4.1 Test de communication pfSense ↔ Proxmox  

Depuis l’interface de **Proxmox**, on va créer une interface VLAN pour s’assurer que la communication avec pfSense fonctionne.  

1. Ouvrez l’interface Web Proxmox.  
2. Allez dans **Datacenter > Node (hyps2601) > Network**.  
3. Cliquez sur **Create > Linux VLAN**.  
4. Configurez comme suit :  
   - **Name** : `vmnets.GID0`  
   - **IPv4/CIDR** : `10.GID.0.253/24`  
   - **VLAN Tag** : `260`  
   - **Bridge ports** : `vmnets`  
   - Laissez le reste par défaut, puis cliquez sur **Create**.  

<img width="601" height="350" alt="Capture d'écran 2025-10-24 094653" src="https://github.com/user-attachments/assets/0e00f292-4ebe-4a47-bde1-d1372a5399da" />

5. Cliquez sur **Apply Configuration** pour appliquer les changements.  

 *Exemple pour le groupe 26 :*  
- `Name` → `vmnets.260`  

- `IPv4/CIDR` → `10.26.0.253/24`  

Une fois créé, vous pouvez tester la communication depuis le **shell de Proxmox** :  

```bash
ping 10.26.0.254
```  
<img width="608" height="217" alt="Capture d'écran 2025-10-24 100852" src="https://github.com/user-attachments/assets/2e317333-207a-4aee-973a-453fecac5f72" />

Si vous recevez des réponses, c’est que **Proxmox communique bien avec pfSense.**
### 4.2 Création de la VM

Maintenant que le réseaux est en place, vous pouvez créer votre VM.

1. Faites un click droit sur votre hyperviseur et sélectionnez **Create VM**
<img width="285" height="287" alt="Capture d'écran 2025-10-24 101247" src="https://github.com/user-attachments/assets/bca98d07-8c87-45c8-904d-9b39bf3db106" />

2. Laissez la configuration de base de la VM sauf pour :

 - **OS** : Indiquez l'ISO que vous avez configurez dans le disque local.
 - **Disks** : **Mettez 8Gb pour ne pas utiliser trop du stockage limité et choisisez **VitrIO Bloc** pour le **BUS/Device**.
 - **Network** : Désactivez le **FireWall** et configurer la même **VLAN** que celle configuré dans votre **FireWall**
<img width="706" height="476" alt="Capture d'écran 2025-10-24 101628" src="https://github.com/user-attachments/assets/fe3b5389-819e-4787-b2af-d64203706880" />

3. Créez la VM.

4. Allumez la VM et configurez-la.

<img width="1088" height="161" alt="Capture d'écran 2025-10-24 102750" src="https://github.com/user-attachments/assets/d6f94175-8b47-4358-94a0-8dc364e558fe" />

Indiquer le nom de la VM.

<img width="1089" height="116" alt="Capture d'écran 2025-10-24 102900" src="https://github.com/user-attachments/assets/503e0027-4030-4f7c-9746-8cafe15ae614" />

Nommer le domaine de la VM, comme nous avons créer le réseau, on peut choisir le nom de domaine.

<img width="1068" height="205" alt="Capture d'écran 2025-10-24 103106" src="https://github.com/user-attachments/assets/73ccc14f-d909-4334-affc-3f9c3a6f38a1" />

Indiquez le mot de passe root pour le super administrateur.

<img width="1078" height="321" alt="Capture d'écran 2025-10-24 103001" src="https://github.com/user-attachments/assets/c91de58a-5efe-4e2b-ba68-acd5aef21748" />

Le nom d'un autre utilisateur que le super administrateur.

<img width="1081" height="155" alt="Capture d'écran 2025-10-24 103036" src="https://github.com/user-attachments/assets/04dfe778-f0c5-4534-94fe-a151e70e0b60" />

Le mot de passe du nouvel utilisateur.

## 5. Conclusion
### 5.1 Résultats finaux

À la fin de ce laboratoire, nous avons réussi à mettre en place une infrastructure virtuelle fonctionnelle comprenant :
- **pfSense**, correctement installé et configuré comme **pare-feu et routeur** du réseau.

- **Proxmox**, opérationnel avec son bridge réseau et son **stockage ZFS en miroir (RAID 1)**.

- Une **VM Debian** reliée au VLAN 260, capable d’obtenir une adresse IP via le **DHCP de pfSense** et d’accéder à **Internet**.

Nous avons donc validé la communication entre tous les éléments de notre infrastructure :  
pfSense <-> Proxmox <-> VM <-> Internet.

Ce laboratoire nous a permis de comprendre le **fonctionnement global d’une infrastructure virtualisée**, ainsi que la **configuration réseau de base** nécessaire pour la suite des projets.
Nous sommes maintenant prêts à **déployer et configurer nos prochains services** sur cet environnement.

Les points d'entrée  
Quoi	|  Adresse |	Compte  
Bureau virtuel |	https://vdi.ephec.be |	he202289@students.ephec.be  
Jump (RDP) |	193.190.65.82:33896 |	stu26 / Pingouin01  
Proxmox de l'école |	https://hyp-01.lab.ephec-ti.be |	stu26 / Pingouin01 · realm PVE  
Le nœud qui héberge tes VMs |	https://hyp-06.lab.ephec-ti.be |	⚠️ 503 actuellement  
  
Réseau de management · 172.31.80.0/24  
Adresse	Machine |	Comment y aller  
172.31.80.26 |	hyps2601 |	https://172.31.80.26:8006 · root · PAM  
172.31.80.126 |	hyps2602 |	https://172.31.80.126:8006 · root · PAM  
172.31.80.226 |	pfSense (patte MGM) |	https://172.31.80.226 · admin / pfsense  
172.31.80.254 |	passerelle et DNS de l'école |	—  
— |	la jump est aussi sur ce réseau |	—  

Réseau WAN · 172.31.90.0/24  
Adresse |	Quoi  
172.31.90.26 |	pfSense, patte WAN  
172.31.90.26:1194 |	ton serveur OpenVPN  
172.31.90.254 |	passerelle vers Internet  

Réseau SAN · 10.250.0.0/24 · MTU 9000  
Adresse |	Quoi  
10.250.0.26 |	hyps2601, bridge san  
10.250.0.126 |	hyps2602, bridge san  
10.250.0.206 |	portail iSCSI du TrueNAS — à confirmer, la règle est 10.250.0.2 + numéro de l'hyperviseur physique, et vous êtes sur hyp-06  

Réseau de migration · 10.250.1.0/24  
Adresse |	Quoi  
10.250.1.26 |	hyps2601, bridge migration  
10.250.1.126 |	hyps2602, bridge migration  
 
VLAN 260 · 10.26.0.0/24 — les serveurs  
Adresse |	Quoi  
10.26.0.10 |	DC-SRV01, la VM 102  
10.26.0.253 |	hyps2601, interface vmnets.260, la patte de test du labo 1  
10.26.0.254 |	passerelle — pfSense OPT2  
10.26.0.50 à .100 |	ancienne plage DHCP de pfSense, inactive depuis le labo 3  

VLAN 261 · 10.26.1.0/24 — les clients  
Adresse |	Quoi  
10.26.1.51 |	le client Windows, VM 104  
10.26.1.254 |	passerelle — pfSense OPT3  

La séquence de vérification  
Depuis le Shell de hyps2601, dans cet ordre :  
```
ping -c 2 172.31.80.126
ping -c 2 172.31.80.226
ping -c 2 10.250.0.126
ping -c 2 10.250.1.126
ping -c 2 10.26.0.254
ping -c 2 10.26.0.10
```