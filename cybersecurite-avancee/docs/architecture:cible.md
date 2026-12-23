# Architecture cible de l'infrastructure informatique

## 1. Objectif et périmètre

Ce document présente une architecture cible de référence de CBS composée préalablement : 
- d'un réseau local d'entreprise (LAN) ; 
- d'un serveur Linux ; 
- d'un service Web accessible aux utilisateurs ; 
- d'une base de données ; 
- de plusieurs comptes utilisateurs ; 
- d'un accès distant réservé aux administrateurs ; 
- de ressources hébergées dans le Cloud.

L'architecture est générique : les adresses IP, les noms DNS, les fournisseurs Cloud, les versions logicielles et les équipements sont ici des suggestions. 
Les éléments proposés constituent une architecture cible à adapter à l'environnement réel.

## 2. Vue d'ensemble de l'architecture

> les utilisateurs accèdent au service Web en HTTPS. 
> Le serveur Web communique avec la base de données sur un réseau privé. 
> Les administrateurs passent par un VPN avant d'accéder aux interfaces d'administration. 
> Les échanges avec le Cloud sont limités aux services nécessaires.

## 3. Inventaire logique des composants

  ---------------------------------------------------------------------------------------
  Identifiant    Composant        Fonction           Zone logique     Accès attendu
  -------------- ---------------- ------------------ ---------------- -------------------
  NET-01         Internet         Réseau externe     Externe          Selon les règles du
                                                                      pare-feu

  SEC-01         Pare-feu /       Filtrage, routage  Périmètre        Administration
                 routeur          et NAT                              restreinte

  LAN-01         Commutateur      Interconnexion des LAN              Administration
                 réseau           équipements                         restreinte

  VLAN-10        Réseau           Postes et          LAN utilisateurs Service Web
                 utilisateurs     terminaux                           uniquement selon
                                  utilisateurs                        les besoins

  VLAN-20        Réseau serveurs  Hébergement des    LAN serveurs     Flux explicitement
                                  services internes                   autorisés

  VLAN-30        Réseau           Postes             LAN              Administrateurs
                 administration   d'administration   administration   autorisés
                                  et gestion                          

  SRV-01         Serveur Linux    Hébergement du     Zone serveurs    HTTPS depuis les
                                  service Web et/ou                   utilisateurs ; SSH
                                  de l'API                            depuis
                                                                      l'administration

  APP-01         Service Web      Interface          Sur SRV-01 ou    HTTPS et SSL
                                  applicative        zone Web dédiée  
                                  accessible aux                      
                                  utilisateurs                        

  DB-01          Base de données  Stockage des       Zone données     Depuis le serveur
                                  données            privée           applicatif
                                  applicatives                        uniquement

  VPN-01         Passerelle VPN   Accès distant      Périmètre        Comptes
                                  sécurisé                            administrateurs
                                                                      autorisés

  CLD-01         Ressources Cloud Stockage,          Cloud            Flux
                                  sauvegardes ou                      sortants/entrants
                                  services externes                   strictement
                                                                      nécessaires

  IAM-01         Comptes          Authentification   Applicatif /     Selon les rôles
                 utilisateurs     et attribution des système          
                                  droits                              
  ---------------------------------------------------------------------------------------

## 4. Segmentation réseau recommandée

La séparation en VLAN ou zones réseau réduit les communications inutiles
et limite les déplacements latéraux en cas de compromission.

  --------------------------------------------------------------------------
  Zone              Exemple de          Équipements        Politique
                    sous-réseau                            générale
  ----------------- ------------------- ------------------ -----------------
  Utilisateurs      `192.168.10.0/24`   Ordinateurs et     Accès aux
                                        terminaux          services
                                                           nécessaires,
                                                           notamment HTTPS

  Serveurs          `192.168.20.0/24`   Serveur Linux et   Flux entrants
                                        services internes  limités aux ports
                                                           requis

  Administration    `192.168.30.0/24`   Postes             Accès de gestion
                                        d'administration   réservé aux
                                                           administrateurs

  Données           `192.168.40.0/24`   Base de données,   Aucun accès
                                                           direct depuis le
                                                           réseau
                                                           utilisateurs

  DMZ               `192.168.50.0/24`   Services Web /     Seuls les
                                        reverse proxy      services publics
                                        exposé             nécessaires sont
                                                           publiés
  --------------------------------------------------------------------------

**Recommandations de segmentation :**
- appliquer une politique « refus par défaut, autorisation explicite » entre les zones ; 
- placer la base de données dans un segment non exposé à Internet ; 
- le serveur Web est directement exposé, envisager une DMZ ; 
- ne pas exposer SSH, l'interface d'administration ni le port de la base de données sur Internet ; 
- journaliser les connexions inter-zones et les refus importants.

## 5. Flux réseau principaux

  ---------------------------------------------------------------------------------------------
  Source           Destination             Service / port  Finalité         Contrôle
                                           indicatif                        
  ---------------- ----------------------- --------------- ---------------- -------------------
  Utilisateurs     Service Web             TCP 443 (HTTPS) Consultation de  Certificat TLS
                                                           l'application    valide

  Internet         Pare-feu / reverse      TCP 443         Publication du   Filtrage,
                   proxy                                   service Web      protection
                                                                            applicative si
                                                                            disponible

  Administrateur   Passerelle VPN          Port VPN selon  Établissement du MFA, certificats ou
  distant                                  configuration   tunnel distant   clés, comptes
                                                                            nominatifs

  Réseau           Serveur Linux           TCP 22 (SSH)    Administration   Clés SSH, filtrage
  administration                                           Linux            par source,
                                                                            journalisation

  Serveur Web      Base de données         Port du moteur  Requêtes         Réseau privé,
                                           utilisé         applicatives     authentification,
                                                                            droits minimaux

  Serveur /        Cloud                   HTTPS/TLS 443   Sauvegarde,      Autorisations
  infrastructure                           ou ports        stockage ou API  minimales,
                                           documentés      Cloud            chiffrement

  Équipements      Serveur de              Selon protocole Supervision et   Réseau de gestion
  réseau           supervision/journaux,   retenu          centralisation   dédié
                   si présent                                               
  ---------------------------------------------------------------------------------------------


## 6. Comptes utilisateurs et habilitations

Les comptes doivent être individuels : aucun compte partagé pour les opérations courantes ou l'administration.

  -----------------------------------------------------------------------
  Rôle                    Périmètre d'accès       Privilèges recommandés
  ----------------------- ----------------------- -----------------------
  Utilisateur standard    Application Web         Utilisation des seules
                                                  fonctions autorisées

  Gestionnaire /          Application Web         Fonctions métier
  responsable métier                              supplémentaires selon
                                                  son rôle

  Administrateur système  Serveur Linux           Administration système
                                                  via VPN et SSH

  Administrateur          Service Web             Déploiement et
  applicatif                                      configuration
                                                  applicative selon
                                                  procédure

  Administrateur base de  Base de données         Gestion du moteur et
  données                                         des sauvegardes, sans
                                                  exposition publique

  Compte de service       Base de données et      Droits limités aux
  applicatif              services nécessaires    opérations de
                                                  l'application
  -----------------------------------------------------------------------

**Mesures de gestion des identités :** 
- attribuer un compte nominatif à chaque personne ; 
- appliquer le principe du moindre privilège ; -
- activer l'authentification multifacteur pour les accès sensibles lorsque possible ; 
- séparer les comptes quotidiens des comptes privilégiés ; -
- retirer rapidement les droits lors d'un départ ou d'un changement de fonction ; 
- conserver les journaux d'authentification et d'administration ; 
- stocker les secrets dans un gestionnaire de secrets ou un mécanisme sécurisé, jamais en clair dans le code.

## 7. Accès distant des administrateurs

Le chemin d'administration recommandé est :

1.  L'administrateur se connecte à la passerelle VPN.
2.  Il s'authentifie avec un compte nominatif et un second facteur si
    disponible.
3.  Le VPN lui attribue un accès limité au réseau d'administration (à distance, certaines actions ne peuvent pas être opérées).
4.  Il rejoint le serveur Linux en SSH depuis une source autorisée.
5.  Les opérations privilégiées sont réalisées avec élévation contrôlée
    des privilèges et sont journalisées.

**À proscrire :** 
- l'exposition directe du port SSH à l'ensemble d'Internet ; 
- l'utilisation de mots de passe faibles ou partagés ; -
- l'accès direct à la base de données depuis Internet ; 
- les comptes administrateurs permanents utilisés pour les tâches ordinaires.

## 8. Ressources Cloud

Les ressources Cloud peuvent notamment héberger : 
- des sauvegardes chiffrées ; 
- des fichiers ou objets applicatifs ; 
- un service de supervision ou de journalisation ; 
- des services externes consommés par l'application.

Une architecture réelle devra préciser le fournisseur, le modèle de service sollicité, la région
d'hébergement, les ressources utilisées, les identités techniques, les flux réseau et les responsabilités de sécurité.

**Contrôles recommandés :** 
- chiffrer les données en transit et au repos ; 
- limiter les accès par rôles et politiques IAM ; 
- activer la journalisation des accès ; 
- protéger les clés et secrets ; 
- définir une politique de rétention et de suppression ; 
- tester périodiquement la restauration des sauvegardes ; 
- vérifier les exigences de résidence et de conformité des données.

## 9. Principales mesures de sécurité

  -----------------------------------------------------------------------
  Domaine                             Mesures minimales
  ----------------------------------- -----------------------------------
  Périmètre réseau                    Pare-feu, filtrage entrant/sortant,
                                      règles documentées

  Système Linux                       Mises à jour, services inutiles
                                      désactivés, durcissement, comptes
                                      limités

  Service Web                         HTTPS, mises à jour, validation des
                                      entrées, gestion sécurisée des
                                      sessions

  Base de données                     Réseau privé, comptes dédiés,
                                      privilèges minimaux, sauvegardes

  Identités                           Comptes nominatifs, MFA pour les
                                      accès sensibles, revue des droits

  Administration distante             VPN, SSH par clés, filtrage des
                                      sources, journalisation

  Cloud                               IAM restrictif, chiffrement,
                                      journalisation, sauvegardes
                                      contrôlées

  Supervision                         Centralisation des journaux,
                                      alertes, synchronisation horaire

  Continuité                          Sauvegardes régulières, tests de
                                      restauration, procédure de reprise
  -----------------------------------------------------------------------

## 10. Points à confirmer pour produire la cartographie réelle

Les informations suivantes sont nécessaires pour remplacer cette
architecture de référence par une cartographie fidèle à l'installation :

1.  Le nombre de postes et d'utilisateurs.
2.  Le plan d'adressage IP et les VLAN réellement configurés.
3.  Le rôle exact du serveur Linux : serveur Web seul, serveur
    applicatif, ou hébergement combiné.
4.  Le moteur et l'emplacement de la base de données.
5.  Le nom de domaine, le DNS et le mécanisme de publication du service
    Web.
6.  Le type de VPN et les méthodes d'authentification des
    administrateurs.
7.  Le fournisseur Cloud, les services utilisés et les flux associés.
8.  Les équipements réseau présents (routeur, pare-feu, commutateurs,
    bornes Wi-Fi).
9.  Les mécanismes existants de sauvegarde, supervision et
    journalisation.

## 11. Synthèse

L'architecture proposée repose sur un LAN segmenté, un serveur Linux
hébergeant le service Web, une base de données isolée, des comptes à
privilèges différenciés, un accès distant d'administration via VPN et
des échanges maîtrisés avec le Cloud.

Le principe central est de n'autoriser que les flux nécessaires : les
utilisateurs accèdent à l'application en HTTPS, l'application seule
communique avec la base de données, et les administrateurs passent par
un chemin d'accès distant sécurisé et journalisé.
