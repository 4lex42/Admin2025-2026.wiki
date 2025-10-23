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

1. [Accès à l’environnement de travail](#1-accès-à-lenvironnement-de-travail)
   - Connexion au jump server  
   - Accès à Proxmox  
   - Identification des machines du groupe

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
<img width="1920" height="911" alt="chrome_qdcSotUdhC" src="https://github.com/user-attachments/assets/dd65e007-b219-46d1-8d1a-65b4545021a8" />  
Une fois ces informations encodées, nous pouvons cliquer sur **Login** pour accéder à l’environnement.

