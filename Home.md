# Administration des Réseaux (Pratique)
### Cours T3012 – Année académique 2025-2026  

Ce dépôt a été créé dans le cadre du cours **d’Administration des Réseaux (partie pratique)** à l’**EPHEC**.  
Il a pour objectif de **documenter les différentes étapes de réalisation des différents travaux.  


## Groupe 26  
- **Alex Laroy**  
- **Aurélien Lannoye**  
- **Fabian Moné Canadell**  




Les cinq labos, en mots simples
Labo 1 — Connecter

Le problème : on a trois machines vides et rien autour. Elles ne se parlent pas, elles ne sortent pas.

Ce qu'on a fait : on a d'abord installé un pare-feu, pfSense, qui sert surtout de routeur — c'est lui qui relie notre petit monde au reste du réseau. On lui a donné trois pattes : une vers Internet, une pour l'administration, une pour les machines virtuelles.

Ensuite on a installé Proxmox, l'hyperviseur, celui qui fait tourner les machines virtuelles.

Et entre les deux, on a créé des switchs virtuels — les Linux bridges — pour que tout ce petit monde puisse se parler.

Enfin on a découpé le réseau des VMs en VLAN, pour que les machines soient séparées même si elles partagent le même câble.

La preuve que ça marche : une machine Debian qui reçoit son adresse toute seule et qui atteint Google.

Labo 2 — Partager

Le problème : un serveur tout seul, s'il tombe, tout tombe avec lui.

Ce qu'on a fait : on en a installé un second, et on les a mis en cluster. Ils se voient, ils se parlent, et on les administre depuis une seule interface.

Mais deux serveurs ne suffisent pas. Si les disques des machines virtuelles restent enfermés sur le serveur A, on ne peut pas les faire tourner sur le serveur B. Il fallait donc un disque commun, visible des deux : c'est le SAN.

On l'a branché en iSCSI, puis on a mis du LVM par-dessus pour pouvoir le découper en morceaux, un par machine.

Le résultat : une VM passe d'un serveur à l'autre en quelques secondes, sans s'éteindre — parce que son disque ne bouge pas, il est déjà visible des deux côtés.

Labo 3 — Centraliser

Le problème : sans annuaire, chaque machine a ses propres comptes, ses propres mots de passe, ses propres réglages. À dix machines c'est pénible, à cent c'est impossible.

Ce qu'on a fait : on a installé Windows Server et on l'a promu contrôleur de domaine, ce qui a créé le domaine g26.lab.

Il porte trois services qui vont ensemble :

l'annuaire, qui garde tous les comptes
le DNS, pour que les machines se trouvent par leur nom
le DHCP, pour qu'elles reçoivent leur adresse automatiquement

Puis on a rangé : des unités d'organisation comme des dossiers, des utilisateurs, des groupes.

Et on a ajouté des GPO — des réglages qu'on impose automatiquement à tout le monde, sans passer sur chaque machine. Chez nous : la politique de mot de passe, l'heure, et l'autorisation de se connecter à distance.

Labo 4 — Anticiper la panne

Le problème : l'Active Directory est conçu pour que tous les contrôleurs soient égaux. N'importe lequel peut modifier l'annuaire, et les autres se mettent à jour.

Sauf que cinq opérations ne supportent pas d'être faites à deux endroits en même temps. Pour celles-là, un seul serveur a le droit de décider. Ce sont les cinq rôles FSMO.

Et ils ne sont pas doublés : si le serveur qui les porte tombe, personne ne prend le relais tout seul.

Ce qu'on a fait : on a monté un second contrôleur de domaine, on a éteint le premier, et on a regardé ce qui cassait à chaque fois. Puis on a appris à déplacer ces rôles d'un serveur vers l'autre.

Labo 5 — Surveiller

Le problème : à ce stade l'infrastructure marche. Mais on ne sait rien de ce qui s'y passe. Un disque se remplit ? Un lien est tombé cette nuit ? On l'apprend quand quelqu'un se plaint.

L'idée : un serveur qui interroge en permanence tous les équipements et qui garde l'historique. C'est LibreNMS.

Il leur parle avec un protocole fait pour ça, SNMP. Chaque équipement fait tourner un petit programme, l'agent, dont le seul travail est de répondre aux questions : combien de mémoire, combien de trafic, depuis quand tu tournes.

Deux façons de fonctionner :

le serveur demande régulièrement — c'est le polling
l'équipement crie tout seul quand ça va mal — c'est le trap

Chez nous, ce labo n'a pas été terminé. Le serveur n'avait pas d'accès réseau, donc rien n'a pu être téléchargé.

