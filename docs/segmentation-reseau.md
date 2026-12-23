# Segmentation du réseau par VLAN

## 1. Objectif

La segmentation VLAN consiste à diviser le réseau local en plusieurs
réseaux logiques indépendants. Elle permet de séparer les catégories
d'équipements et les usages, de limiter les communications entre les
segments et de mieux contrôler les accès aux ressources du système
d'information.

**Important :** les VLAN ci-dessous constituent une proposition de
segmentation à intégrer à l'architecture. 

## 2. Plan de segmentation proposé

  -------------------------------------------------------------------------
                   VLAN Nom              Éléments          Fonction
                                         concernés         
  --------------------- ---------------- ----------------- ----------------
                     10 UTILISATEURS     Postes et         Accès au service
                                         terminaux des     Web et aux
                                         utilisateurs      ressources
                                                           autorisées

                     20 SERVEURS         Serveur Linux et  Hébergement des
                                         service Web, si   services
                                         hébergé sur ce    informatiques
                                         serveur           

                     30 DONNÉES          Base de données,  Isolation des
                                         si hébergée       données et
                                         séparément        limitation des
                                                           accès

                     40 ADMINISTRATION   Postes ou         Administration
                                         équipements       du système
                                         utilisés par les  d'information
                                         administrateurs   

                     50 ACCÈS-DISTANT    Point d'arrivée   Encadrement des
                                         logique des       accès distants
                                         connexions        vers les
                                         distantes, selon  ressources
                                         la solution       autorisées
                                         utilisée          
  -------------------------------------------------------------------------

Les ressources Cloud ne sont pas associées à un VLAN local : elles sont
hébergées en dehors du réseau local. Leurs communications avec le
système d'information doivent être contrôlées selon les services
effectivement utilisés.


## 3. Principes de communication entre VLAN

  -----------------------------------------------------------------------
  VLAN source             Destination(ressources) Communication prévue
  ----------------------- ----------------------- -----------------------
  UTILISATEURS            Service Web             Autorisée selon le
                                                  besoin applicatif

  UTILISATEURS            DONNÉES                 Pas d'accès direct

  SERVEURS                DONNÉES                 Autorisée uniquement si
                                                  nécessaire au
                                                  fonctionnement du
                                                  service

  ADMINISTRATION          SERVEURS                Autorisée pour les
                                                  opérations
                                                  d'administration

  ADMINISTRATION          DONNÉES                 Réservée aux
                                                  administrateurs
                                                  habilités

  ACCÈS-DISTANT           ADMINISTRATION /        Autorisée après
                          ressources autorisées   authentification et
                                                  selon les droits
                                                  attribués

  VLAN locaux             Cloud                   Uniquement les
                                                  communications
                                                  nécessaires aux
                                                  services Cloud utilisés
  -----------------------------------------------------------------------

Les communications entre VLAN nécessitent une fonction de routage
inter-VLAN et des règles de contrôle adaptées. Aucun équipement
particulier n'est présumé dans cette proposition.

## 5. Points à valider avant déploiement

-   Déterminer les sous-réseaux IP et les passerelles de chaque VLAN.
-   Confirmer si le service Web et la base de données sont hébergés sur
    le même serveur Linux ou sur des systèmes distincts.
-   Confirmer la solution d'accès distant avant de décider si un VLAN
    spécifique est nécessaire.
-   Définir et tester les règles de communication entre VLAN.
-   Documenter les VLAN réellement créés et les équipements qui y sont
    raccordés.

## 6. Synthèse

La segmentation proposée distingue les utilisateurs, les serveurs, les
données, l'administration et, sous réserve de la solution technique
retenue, les accès distants. Elle vise à isoler les ressources sensibles
et à limiter les communications aux besoins opérationnels. Le plan devra
être ajusté en fonction de l'infrastructure effectivement déployée.
