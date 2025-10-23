# Labo1-Discovery
## Objectif du labo "Discovery"

Dans cette documentation, vous pourrez suivre les étapes que nous avons réalisées pour **découvrir, installer et configurer l’environnement de virtualisation Proxmox VE**, ainsi qu’un **pare-feu pfSense** servant de routeur dans notre infrastructure réseau.

L’objectif de ce labo était de mettre en place les premières briques de notre réseau virtuel, en reliant correctement le pare-feu, l’hyperviseur et les machines virtuelles.  
À la fin du projet, nous devions obtenir un environnement fonctionnel où :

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
   - Installation de la VM pfSense  
   - Configuration des interfaces réseau  
   - Attribution des adresses IP  
   - Création du VLAN 260  
   - Activation du DHCP  
   - Vérification de la connectivité Internet  

3. [Installation de Proxmox](#3-installation-de-proxmox)
   - Installation de la VM Proxmox  
   - Configuration du bridge et du VLAN  
   - Mise en place du stockage ZFS  
   - Téléchargement de l’ISO Debian  

4. [Validation du réseau](#4-validation-du-réseau)
   - Test de communication pfSense ↔ Proxmox  
   - Vérification du VLAN 260  
   - Test de ping vers Internet  

5. [Déploiement d’une machine Debian](#5-déploiement-dune-machine-debian)
   - Création de la VM  
   - Installation de Debian  
   - Configuration du réseau (VLAN tag)  
   - Test de connexion Internet  

6. [Conclusion](#6-conclusion)
   - Résultats finaux  
   - Problèmes rencontrés  
   - Solutions apportées  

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

<img width="1908" height="700" alt="image" src="https://github.com/user-attachments/assets/445b1d83-6ef3-4817-aa78-01b925943c13" />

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
<img width="1920" height="750" alt="chrome_VrG8gT7vnZ" src="https://github.com/user-attachments/assets/761576cc-f8c9-4601-8c10-ccfd510109e2" />  
La machine **fwns2601** est celle que nous allons utiliser pour installer pfSense.

### Démarrage de la VM pfSense

Pour lancer la machine, il suffit de :
1. Sélectionner **fwns2601** dans la colonne de gauche.  
2. Cliquer sur le bouton **Start** en haut à droite.
3. Aller dans la colonne Hardware et ensuite trouvez la mac adrress **stuWan**
<img width="700" height="300" alt="chrome_VrG8gT7vnZ (1)" src="https://github.com/user-attachments/assets/35f72b94-341b-4c44-bc36-24a2ed77245f" />

4. Une fois la machine démarrée, accéder à l’onglet **Console** pour commencer l’installation de pfSense (étape suivante).  
