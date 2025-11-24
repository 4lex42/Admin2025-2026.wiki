# TP4 – Active Directory — FSMO Roles
### Aurélien Lannoye – Fabian Moné Canadell – Alex Laroy

***
## Description du laboratoire

Dans ce quatrième laboratoire, nous étudions les rôles FSMO (Flexible Single Master Operations) d’Active Directory.
Objectifs : comprendre le comportement d’Active Directory quand un rôle FSMO devient indisponible, réaliser des scénarios de panne sur chaque rôle, documenter les observations et fournir une procédure claire pour transférer / saisir (failover) ces rôles vers un autre contrôleur de domaine.

Environnement utilisé dans ce TP :
* Contrôleurs : DC1.g26.lab (détenteur initial des FSMO), DC2.g26.lab (DC secondaire)
* Domaines : g26.lab (domaine principal), g26b.lab (domaine secondaire dans la même forêt)

***
## Sommaire
1. Pré-requis
2. Déploiement du second Domain Controller (DC2)
3. Scénarios et observations par rôle FSMO
> * Schema Master
> * Domain Naming Master
> * RID Master
> * PDC Emulator
> * Infrastructure Master
4. Procédure de failover (transfert) des rôles FSMO
> * Transfert via GUI
> * Transfert via PowerShell
> * Vérification après transfert
> * Saisie forcée (seize) — en dernier recours
5. Questions théoriques et recommandations
6. Livrables attendus

***
## Pré-requis
* Deux serveurs Windows Server installés et connectés au réseau (DC1.g26.lab, DC2.g26.lab).
* Rôle Active Directory Domain Services (AD DS) installé sur les deux serveurs.
* Réplication AD fonctionnelle (vérifier SYSVOL et NTDS).
* Accès administrateur de domaine (Domain Admin).
* Outils disponibles : Active Directory Users and Computers, ADSI Edit, Active Directory Domains and Trusts, ntdsutil, PowerShell (module ActiveDirectory).

***
## Déploiement du second Domain Controller (DC2)
### Objectif
Avoir un second DC prêt à recevoir des rôles FSMO et à assurer la haute disponibilité.
### Étapes
1. Sur la machine destinée à DC2 : installer Windows Server et mettre à jour.
2. Ajouter le rôle Active Directory Domain Services.
3. Lancer la promotion : choisir Add a domain controller to an existing domain → g26.lab.
4. Vérifier que la réplication NTDS et SYSVOL est complète :
> * Vérifier les événements dans Event Viewer (Directory Service, File Replication Service / DFS Replication).
> * Sur DC1 et DC2 : repadmin /replsummary et repadmin /showrepl.
5. Vérifier la présence des deux DC dans AD : Get-ADDomainController -Filter *.

***
## Scénarios et observations par rôle FSMO
Pour chaque rôle : description du scénario, action effectuée, observations, explication.

### Schema Master
Scénario : le DC qui détient le Schema Master (DC1) est arrêté.
Action : tenter d’ajouter un nouvel attribut au schéma via ADSI Edit.
Observations :
* L’opération échoue avec un message du type "The schema master is not available for schema changes."
* Impossible d’appliquer des modifications de schéma tant que le Schema Master est indisponible.
Explication : le Schema Master est unique par forêt et garantit la cohérence des modifications structurelles du schéma. Sans lui, aucun changement structurel (ajout d’attribut, nouvelle classe d’objet) n’est autorisé.

***
## Domain Naming Master
Scénario : arrêt du DC détenant le Domain Naming Master (DC1).
Action : tenter d’ajouter un nouveau domaine à la forêt via Active Directory Domains and Trusts.
Observations :
* L’ajout échoue et renvoie une erreur indiquant que le Domain Naming Master est indisponible.
Explication : ce rôle gère l’ajout/suppression de domaines dans la forêt (partition de configuration). Sans lui, la topologie de la forêt ne peut être modifiée.

***
## RID Master
Scénario : RID Master (DC1) arrêté.
Action : création de 10 comptes utilisateurs via Active Directory Users and Computers.
Observations :
* Les DC locaux utilisent leur pool de RIDs pour créer des SIDs. Les premiers comptes se créent correctement.
* Après épuisement du pool RID local, la création échoue avec une erreur indiquant que le RID pool est vide ou que l’objet ne peut pas être créé.
Explication : le RID Master alloue des pools de RIDs aux DC. Si le pool local est épuisé et que le RID Master est indisponible, aucun nouveau SID ne peut être attribué et la création d’objets échoue.

***
## PDC Emulator
Scénario : éteindre le DC détendeur du PDC Emulator (DC1).
Action : changer le mot de passe d’un utilisateur et tester l’authentification sur d’autres DC.
Observations :
* Le mot de passe peut être changé localement sur un DC, mais la réplication prioritaire des changements de mot de passe peut être retardée.
* Authentifications échouent ou sont incohérentes jusqu’à synchronisation correcte.
* Problèmes potentiels de synchronisation horaire (Kerberos), GPO et verrouillage des comptes.
Explication : le PDC Emulator gère la réplication prioritaire des mots de passe, la gestion des verrouillages de comptes, la synchronisation temporelle et certains mécanismes rétrocompatibles NT. Son absence provoque des dysfonctionnements d’authentification.

***
## Infrastructure Master
Scénario : Infrastructure Master indisponible (DC1 arrêté).
Action : déplacer un objet (utilisateur) entre g26.lab et g26b.lab puis vérifier les références via ADSI Edit.
Observations :
* L’objet est déplacé, mais les références (attributs référençant l’objet) sur d’autres DC/domains peuvent rester obsolètes.
* Les mises à jour des références inter-domaines tardent ou ne se réalisent pas correctement.
Explication : l’Infrastructure Master met à jour les références d’objets entre domaines. S’il est indisponible, les références croisées ne sont pas consolidées correctement.

***
## Failover — Transfert des rôles FSMO
Dans ce TP nous avons choisi de transférer (move) les rôles suivants de DC1 → DC2 :
* RID Master
* PDC Emulator
Ci-dessous la procédure générale (GUI + PowerShell) et la manière de vérifier.

# Transfert via GUI (méthode recommandée si les deux DC sont en ligne)
1. Schema Master : (outil administrateur sur le serveur qui exécute l’AD mmc Schema)
> * Ouvrir la console Active Directory Schema (si non présente, enregistrer regsvr32 schmmgmt.dll puis mmc → Add/Remove Snap-in → Active Directory Schema).
> * Clic droit → Change Schema Master → sélectionner DC2.g26.lab → Change.
2. Domain Naming Master : Active Directory Domains and Trusts → clic droit sur Active Directory Domains and Trusts → Operations Master → Change → sélectionner DC2.g26.lab.
3. RID / PDC / Infrastructure : Active Directory Users and Computers → clic droit sur le domaine → Operations Masters → onglets RID, PDC, Infrastructure → Change pour chacun → sélectionner DC2.g26.lab.
### Transfert via PowerShell (préférable pour automatisation)
Ouvrir PowerShell en tant qu’administrateur sur un DC (ou sur un poste avec RSAT) et exécuter :
`Import-Module ActiveDirectory

### Transfert de tous les rôles FSMO vers DC2
Move-ADDirectoryServerOperationMasterRole -Identity "DC2.g26.lab" -OperationMasterRole 0,1,2,3,4

### Vérifier la disponibilité (liste des rôles)
netdom query fsmo`

Ici, les valeurs 0..4 correspondent aux 5 rôles (ordre standard). On peut cibler un rôle précis en entrant son nom (ex: SchemaMaster, DomainNamingMaster, PDCEmulator, RIDMaster, InfrastructureMaster).

### Vérification après transfert
1. Exécuter sur un DC :
`netdom query fsmo`
2. Résultat attendu (exemple si PDC et RID transférés) :
`Schema master               DC1.g26.lab
Domain naming master        DC1.g26.lab
PDC                        DC2.g26.lab
RID pool manager           DC2.g26.lab
Infrastructure master      DC1.g26.lab
The command completed successfully.
`
3. Ou avec PowerShell :
`Get-ADForest | Format-List SchemaMaster,DomainNamingMaster
Get-ADDomain -Identity g26.lab | Format-List PDCEmulator,RIDMaster,InfrastructureMaster
`

***
## Saisie forcée (seize) — en dernier recours
Si le DC qui détenait un rôle FSMO est définitivement HS (hardware failure, perte d’accès réseau, restauration impossible), il est nécessaire de saisir le(s) rôle(s) sur un autre DC. Ce procédé doit être fait avec précaution : il peut conduire à des conflits si l’ancien DC revient en ligne.
### Étapes (ntdsutil) — exemple de saisie d’un rôle
1. Ouvrir une invite de commande en administrateur sur le DC cible (ex. DC2).
2. Lancer ntdsutil :
`ntdsutil
roles
connections
connect to server DC2.g26.lab
quit
seize schema master    <-- exemple pour schema
seize naming master
seize rid master
seize pdc
seize infrastructure master
quit
quit
`
3. Redémarrer DC2.
4. Vérifier les rôles avec netdom query fsmo.
Avertissement : la commande seize doit être utilisée uniquement si le DC source ne reviendra pas. Si le DC source revient, il devra être décommissionné proprement ou réinstallé, car il ne doit pas posséder à nouveau ces rôles sans procédure de restauration contrôlée.
ons théoriques et recommandations
