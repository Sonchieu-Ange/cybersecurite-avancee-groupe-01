# Cartographie du système d'information

## 1. Périmètre

Cette cartographie représente uniquement les éléments mentionnés dans la
description de l'organisation. Elle ne suppose pas la présence
d'équipements ou de services supplémentaires.

*Éléments recensés :*
 - un réseau local d'entreprise ; 
 - un serveur Linux ; 
 - un service Web accessible aux utilisateurs ; 
 - une base de données ; 
 - plusieurs comptes utilisateurs ; 
 - un accès distant destiné aux administrateurs ; 
 - des ressources hébergées dans le Cloud.

## 2. Inventaire des actifs de l'organisation

Un actif est une ressource ayant de la valeur pour le fonctionnement du
système d'information et devant être identifiée et protégée.

### 2.1 Actifs matériels et infrastructures

  --------------------------------------------------------------------------------------------
  ID                Actif             Description       Fonction dans le système d'information
  ----------------- ----------------- ----------------- --------------------------------------
  A-01              Réseau local      Infrastructure    Permet l'interconnection et les 
                    d'entreprise      réseau locale     communications au sein de l'organisation

  A-02              Serveur Linux     Serveur reposant  Fournit des
                                      sur le système    capacités de
                                      d'exploitation    traitement et
                                      Linux             d'hébergement
  ------------------------------------------------------------------------

### 2.2 Actifs logiciels et services

  ------------------------------------------------------------------------
  ID                Actif             Description       Fonction dans le
                                                        système
                                                        d'information
  ----------------- ----------------- ----------------- ------------------
  A-03              Service Web       Service           Fournit une
                                      accessible aux    interface ou des
                                      utilisateurs      fonctionnalités
                                                        accessibles via le
                                                        Web

  A-04              Base de données   Système de        Conserve les
                                      stockage de       données clients exploitées
                                      données           par le système
                                                        d'information

  A-05              Compte     	      Moyen d'accès     Permet
                    administrateur    distant réservé   l'administration à
                                      aux               distance de
                                      administrateurs   l'infrastructure
  ------------------------------------------------------------------------

### 2.3 Actifs informationnels

  ------------------------------------------------------------------------
  ID                Actif             Description       Fonction dans le
                                                        système
                                                        d'information
  ----------------- ----------------- ----------------- ------------------
  A-06              Données de la     Informations      Données
                    base de données   enregistrées dans nécessaires au
                                      la base           fonctionnement du
                                                        service

  A-07              Comptes           Comptes associés  Permettent
                    utilisateurs      aux différents    l'identification
                                      utilisateurs      et l'accès aux
                                                        services

  A-08              Ressources Cloud  Ressources        Ressources
                                      hébergées dans un informatiques
                                      environnement     externalisées
                                      Cloud             utilisées par
                                                        l'organisation
  ------------------------------------------------------------------------

## 3. Synthèse des actifs recensés

  Catégorie                     Actifs
  ----------------------------- -------------------------------------------------
  Infrastructure réseau         Réseau local d'entreprise
  Infrastructure système        Serveur Linux
  Services applicatifs          Service Web
  Gestion des données           Base de données et données associées
  Gestion des identités         Comptes utilisateurs
  Administration                Compte et accès distant administrateur
  Infrastructure externalisée   Ressources hébergées dans le Cloud


## 4. Informations non précisées dans la description

Les éléments suivants ne peuvent pas être déterminés à partir des informations données sur CBS et ne sont donc pas représentés :

-   le nombre et le type de postes clients ;
-   les équipements physiques constituant le réseau local (Switch, routeur);
-   le fournisseur, le modèle de service et la nature des ressources Cloud ;
-   les relations techniques exactes entre le serveur, la base de données et le Cloud

## 5. Conclusion

Le système d'information décrit comprend un réseau local, un serveur
Linux, un service Web, une base de données, des comptes utilisateurs, un
mécanisme d'accès distant destiné aux administrateurs et des ressources
Cloud.

Les actifs identifiés couvrent les infrastructures, les services, les
données, les identités et les personnes qui utilisent ou administrent le
système d'information. Cette cartographie constitue un inventaire
initial du périmètre décrit, sans extrapolation sur les équipements ou
les dispositifs de sécurité non mentionnés.
