# TP4 – Active Directory — FSMO Roles

Aurélien Lannoye

Fabian Moné Canadell

Alex Laroy

---

## Sommaire
1. Introduction  
2. Préparation de l’environnement  
   - Mise en place d’un second contrôleur de domaine  
3. Gestion des rôles FSMO en ligne de commande  
4. Commandes de vérification  
5. Scénarios de panne des rôles FSMO  
   - Schema Master  
   - Domain Naming Master  
   - RID Master  
   - PDC Emulator  
   - Infrastructure Master  
6. Transfert (failover) des rôles FSMO  
7. Analyse globale des impacts  
8. Bonnes pratiques  
9. Conclusion

---

## 1. Introduction

Dans ce laboratoire, nous avons étudié les rôles FSMO (*Flexible Single Master Operations*) au sein d’Active Directory.  
Le but est de comprendre l’utilité de chaque rôle, d’observer le comportement du domaine lorsqu’un rôle devient indisponible et d’apprendre à transférer ces rôles vers un autre contrôleur de domaine en cas de besoin.

Ce travail met en évidence l’importance de ces rôles pour le bon fonctionnement d’un environnement Active Directory.

> La mise en place initiale de l’Active Directory et du premier contrôleur de domaine est décrite dans le wiki du TP3.

---

---

## 2. Préparation de l’environnement

### Mise en place d’un second contrôleur de domaine

Afin de pouvoir tester les rôles FSMO et leur transfert, un second contrôleur de domaine a été ajouté à l’infrastructure.

Une machine a été installée à l’aide d’un bootloader, puis un serveur Windows a été configuré à partir d’une image ISO.  
Ce serveur a ensuite été intégré au domaine existant afin de servir de contrôleur de domaine secondaire.

---

## 3. Gestion des rôles FSMO en ligne de commande

Les rôles FSMO peuvent être transférés via l’outil en ligne de commande `ntdsutil`.

Depuis **PowerShell**, ouvert via *Server Manager*, les commandes suivantes sont utilisées :

```
ntdsutil
roles
connect to server DC-SRV0X   # DC qui va recevoir les rôles
quit
```
Une fois connecté au contrôleur de domaine cible, il est possible de transférer un rôle précis à l’aide des commandes suivantes :  
```
transfer schema master
transfer naming master
transfer rid master
transfer pdc
transfer infrastructure master
```

---

## 4. Commandes de vérification
Pour connaître à tout moment le contrôleur de domaine détenteur des rôles FSMO, la commande suivante est utilisée :
```
netdom query fsmo
```
Elle permet de vérifier que les rôles ont bien été transférés.

---

## 5. Scénarios de panne des rôles FSMO

Chaque rôle FSMO a été testé en simulant l’arrêt du contrôleur de domaine qui le possède.### 5.1 Schema Master
***Situation***  

Le contrôleur de domaine détenant le rôle ***Schema Master*** est arrêté.  

***Manipulation***  

- Arrêt du DC concerné.

- Tentative de modification du schéma Active Directory à l’aide de ***ADSI Edit***, en ajoutant un nouvel attribut.

***Résultat et analyse***  

La modification du schéma échoue.  
Cela s’explique par le fait que le Schema Master est l’unique autorité capable de valider les changements du schéma au niveau de la forêt. Tant qu’il est indisponible, aucune modification structurelle n’est autorisée.

### 5.2 Domain Naming Master
***Situation***  

Le rôle ***Domain Naming Master*** n’est plus accessible.  

***Manipulation***  

- Arrêt du DC détenant ce rôle.

- Tentative d’ajout d’un nouveau domaine via l’outil Active Directory Domains and Trusts.

***Résultat et analyse***  

La création du domaine échoue.  
Le Domain Naming Master gère les ajouts et suppressions de domaines dans la forêt. Sans ce rôle, la structure de la forêt ne peut pas être modifiée.

### 5.3 RID Master
***Situation***  

Le contrôleur de domaine possédant le rôle ***RID Master*** est hors ligne.  

***Manipulation***  

- Arrêt du DC concerné.

- Tentative de création de plusieurs comptes utilisateurs via Active Directory Users and Computers.

***Résultat et analyse***  

La création de nouveaux utilisateurs finit par échouer.  
Le RID Master attribue des plages de RID aux contrôleurs de domaine. Une fois le stock local épuisé, le DC ne peut plus créer de nouveaux objets si le RID Master est indisponible.

### 5.4 PDC Emulator
***Situation***  

Le rôle ***PDC Emulator*** est indisponible.  

***Manipulation***  

- Arrêt du DC détenant le rôle.

- Modification du mot de passe d’un utilisateur.

- Vérification de la propagation du changement.

***Résultat et analyse***  

Le changement de mot de passe peut être effectué, mais sa propagation vers les autres contrôleurs de domaine n’est pas immédiate.  
Le PDC Emulator joue un rôle central dans la gestion des mots de passe, de la synchronisation horaire et de l’authentification. Son absence peut entraîner des incohérences temporaires.

### 5.5 Infrastructure Master
***Situation***  

Le contrôleur de domaine détenant le rôle ***Infrastructure Master*** est arrêté.  

***Manipulation***  

- Arrêt du DC concerné.

- Déplacement d’un utilisateur entre deux domaines de la forêt.

- Vérification des références via ADSI Edit.

***Résultat et analyse***  

Les références liées à l’objet déplacé ne sont pas mises à jour correctement.  
L’Infrastructure Master est chargé de maintenir la cohérence des références inter-domaines. Lorsqu’il est indisponible, ces références peuvent rester obsolètes.

## 6. Transfert (failover) des rôles FSMO
***Objectif***  

Déplacer un ou plusieurs rôles FSMO vers un autre contrôleur de domaine.  

***Procédure***  

1. Ouvrir une invite de commande avec des droits administrateur.

2. Lancer l’outil ```ntdsutil``` :
```
ntdsutil
roles
connections
connect to server nom_du_nouveau_dc
quit
```

3. Transférer les rôles souhaités :
```
transfer schema master
transfer naming master
transfer rid master
transfer pdc
transfer infrastructure master
```

4. Quitter l’outil :
```
quit
```
## 7. Analyse globale des impacts
| Rôle FSMO | Impact observé |
|:--------|--------:|
| Schema Master| Modification du schéma impossible |
| Domain Naming Master | Ajout ou suppression de domaines impossible |
| RID Master | Création de nouveaux objets impossible |
| PDC Emulator | Problèmes de synchronisation et d’authentification |
| Infrastructure Master | Références inter-domaines incorrectes | 

## PDC 

1️⃣ Autorité sur les mots de passe

2️⃣ Gestion des verrouillages de compte
* Les tentatives échouées sont comptabilisées
* Le verrouillage du compte est décidé par le PDC Emulator

3️⃣ Référence de temps du domaine

4️⃣ Traitement prioritaire des GPO
* Les modifications de GPO sont écrites sur le PDC

5️⃣ Compatibilité legacy
* Anciennes applis
* Scripts
* Outils hérités

## 8. Bonnes pratiques

Pour limiter les conséquences d’une panne FSMO dans un environnement réel, il est recommandé de :

- disposer de plusieurs contrôleurs de domaine,

- surveiller l’état des services Active Directory,

- documenter les procédures de transfert des rôles FSMO,

- tester régulièrement les scénarios de basculement.

## 9. Conclusion

Ce TP nous a permis de mieux comprendre le rôle critique des FSMO dans Active Directory.  
Chaque rôle remplit une fonction spécifique et son indisponibilité entraîne des limitations précises mais parfois bloquantes.  
La maîtrise des procédures de transfert est donc essentielle pour garantir la continuité du service. 

## 10. Questions bonus

Que se passe-t-il s’il n’y a PAS de RID Master ?
Court terme : ça semble fonctionner

Les utilisateurs peuvent encore se connecter

Les GPO continuent de s’appliquer

L’AD “a l’air OK”

Parce que les DC utilisent encore leurs RID en réserve
 Moyen / long terme : ça casse

Quand un DC n’a plus de RID disponibles :

Impossible de créer :

Nouveaux utilisateurs

Nouveaux groupes

Nouveaux ordinateurs joints au domaine 