# Politique de contrôle des accès

## 1. Objet

La présente politique définit les règles d'accès aux ressources du
système d'information.Elle s'appuie sur les principes de moindres privilèges et de RABC. Elle vise à garantir que chaque utilisateur ou
administrateur accède uniquement aux ressources nécessaires à ses
fonctions.

Elle couvre le réseau local, le serveur Linux, le service Web, la base
de données, les comptes utilisateurs, l'accès distant des
administrateurs et les ressources hébergées dans le Cloud.

## 2. Principes directeurs

-   **Identification individuelle :** chaque personne dispose de son
    propre compte. Les comptes partagés sont interdits pour les usages
    humains.
-   **Moindre privilège :** chaque compte reçoit uniquement les droits
    indispensables à ses missions.
-   **Besoin d'en connaître :** l'accès aux données dépend des
    responsabilités de l'utilisateur.
-   **Séparation des rôles :** les fonctions d'utilisation,
    d'administration système, d'administration applicative et
    d'administration de la base sont séparées lorsque possible.
-   **Refus par défaut :** tout accès non explicitement autorisé est
    refusé.
-   **Traçabilité :** les accès et opérations sensibles sont journalisés
    et centralisés.
-   **Révision périodique :** les droits sont réexaminés et documentés régulièrement
    et lors de tout changement de fonction.

## 3. Catégories d'utilisateurs et droits

  --------------------------------------------------------------------------
  Profil            Ressources         Droits autorisés   Restrictions
                    accessibles                           
  ----------------- ------------------ ------------------ ------------------
  Utilisateur       Service Web        Utiliser les       Tous les autres accès
  standard                             fonctionnalités    sont refusés
                                       autorisées         au serveur ou à la
                                                          base

  Administrateur    Serveur Linux      Administrer le     Opérations
  système                              système et ses     techniques
                                       composants         nécessaires
                                                          uniquement

  Administrateur    Service Web et     Gérer et maintenir Pas de privilèges
  applicatif        configuration      l'application      système ou base
                    applicative                           non nécessaires

  Administrateur de Base de données    Administrer le     Accès limité aux
  base de données                      moteur et ses      besoins
                                       opérations de      d'administration
                                       maintenance        

  Compte de service Ressources         Exécuter les       Droits techniques
  applicatif        nécessaires à      opérations         minimaux, aucun
                    l'application      applicatives       usage humain
                                       prévues            

  Administrateur    Ressources         Administrer à      Accès limité et
  distant           d'administration   distance après     journalisé
                    autorisées         authentification   
  --------------------------------------------------------------------------

Ces profils décrivent les rôles à appliquer si ces fonctions existent
dans l'organisation. Une personne peut cumuler plusieurs rôles, mais
chaque droit doit être justifié.

## 4. Politique d'accès par ressource

### 4.1 Réseau local

-   L'accès au réseau local est réservé aux personnes et équipements
    autorisés.
-   Les utilisateurs accèdent aux ressources nécessaires à leur
    activité.
-   Les communications entre segments réseau sont limitées aux flux
    indispensables, conformément à la segmentation VLAN.
-   Les accès d'administration sont réservés aux personnes habilitées.

### 4.2 Service Web

-   Les utilisateurs accèdent au service Web au moyen de leur compte
    individuel lorsque l'application impose une authentification.
-   Les droits applicatifs sont attribués selon les rôles et
    responsabilités.
-   Les fonctions d'administration ne sont pas accessibles aux
    utilisateurs standards.
-   Les sessions sont protégées et fermées après déconnexion ou
    expiration selon les capacités de l'application.

### 4.3 Serveur Linux

-   L'accès au système est réservé aux administrateurs autorisés.
-   L'administration distante passe par le mécanisme d'accès distant
    prévu par l'organisation.
-   Les comptes personnels sont privilégiés ; les comptes génériques
    sont évités.
-   Les privilèges élevés sont utilisés uniquement lorsque nécessaires.
-   Les accès et opérations d'administration sont journalisés.

### 4.4 Base de données

-   La base de données est accessible uniquement aux composants et
    personnes autorisés.
-   Les utilisateurs du service Web ne disposent pas d'un accès direct à
    la base.
-   Le service applicatif utilise un compte technique dédié avec des
    permissions limitées.
-   Les comptes d'administration sont réservés aux administrateurs
    habilités.
-   Les opérations sensibles sont tracées selon les capacités du moteur.

### 4.5 Accès distant des administrateurs

-   L'accès distant est réservé aux administrateurs autorisés.
-   Chaque administrateur utilise une identité individuelle.
-   Une authentification multifacteur est exigée lorsque la solution le
    permet.
-   Les accès sont limités aux ressources nécessaires à la mission.
-   Les sessions distantes sont journalisées et interrompues
    lorsqu'elles ne sont plus nécessaires.
-   Aucun accès distant n'est accordé à un utilisateur standard sans
    autorisation formelle.
-  Certaines resssources sont d'ofice inaccessible à distance.

La technologie utilisée pour l'accès distant n'est pas présumée et doit
être documentée.

### 4.6 Ressources Cloud

-   Chaque personne ou service accède uniquement aux ressources Cloud
    nécessaires.
-   Les accès humains et les identités techniques sont distingués.
-   Les droits sont attribués par rôle ou politique d'autorisation.
-   Les clés, jetons et secrets ne sont ni partagés ni stockés en clair.
-   Les accès sensibles sont journalisés lorsque le fournisseur le
    permet.
-   Les accès inutilisés ou injustifiés sont révoqués.

## 5. Gestion du cycle de vie des comptes

### 5.1 Création

La création d'un compte doit être justifiée par un besoin professionnel
et validée par une personne autorisée. Le compte est nominatif, associé
à un profil et doté de droits correspondant à la fonction de son
titulaire.

### 5.2 Modification

Lorsqu'un utilisateur change de fonction ou de responsabilités, ses
droits sont réévalués. Les privilèges devenus inutiles sont retirés.

### 5.3 Désactivation et suppression

Lorsqu'une personne quitte l'organisation ou n'a plus besoin d'un accès,
ses comptes et moyens d'authentification sont désactivés dans les
meilleurs délais. La suppression définitive tient compte des obligations
de conservation et de traçabilité.

### 5.4 Comptes techniques

Les comptes utilisés par les applications ou services doivent avoir un
responsable identifié, être limités à une fonction précise, disposer
uniquement des permissions nécessaires et utiliser des secrets protégés.

## 6. Authentification et protection des identifiants

-   Les identifiants sont personnels et confidentiels.
-   Les mots de passe respectent les exigences de sécurité définies par
    l'organisation.
-   L'authentification multifacteur est privilégiée pour les comptes
    administrateurs, l'accès distant et les services Cloud.
-   Les mécanismes de récupération de compte sont protégés.
-   Tout soupçon de compromission est signalé rapidement ; les
    identifiants concernés sont sécurisés ou révoqués.
-   Les mots de passe et secrets ne sont jamais transmis en clair.

## 7. Contrôle et traçabilité

Les événements suivants sont journalisés lorsque les systèmes le
permettent :

-   connexions réussies et échouées ;
-   création, modification, désactivation et suppression de comptes ;
-   changements de privilèges ;
-   connexions distantes des administrateurs ;
-   opérations d'administration du serveur Linux ;
-   opérations sensibles sur la base de données ;
-   accès et modifications importants dans les ressources Cloud.

Les journaux sont protégés contre les accès non autorisés et conservés
pendant une durée définie par l'organisation.

## 8. Revue des habilitations

Les droits sont réexaminés périodiquement et à chaque changement de
fonction, départ ou incident. La revue vérifie que les comptes ont un
responsable, que les droits restent justifiés, que les comptes
inutilisés sont désactivés et que les privilèges élevés sont
nécessaires.

## 9. Gestion des exceptions et incidents

Toute dérogation doit être justifiée, approuvée, limitée dans le temps
et documentée.

En cas de suspicion d'accès non autorisé : 
1. signaler l'incident au responsable désigné ; 
2. suspendre ou limiter les accès concernés si nécessaire ; 
3. préserver les journaux utiles à l'analyse ; 
4. réinitialiser ou révoquer les identifiants compromis ; 
5. rétablir les accès après vérification et autorisation.

## 10. Responsabilités

  -----------------------------------------------------------------------
  Acteur                              Responsabilités
  ----------------------------------- -----------------------------------
  Direction ou responsable désigné    Approuver la politique et les
                                      exceptions majeures

  Responsable informatique            Définir et contrôler les
                                      habilitations

  Administrateurs                     Appliquer les règles techniques et
                                      protéger les accès privilégiés

  Utilisateurs                        Protéger leurs identifiants et
                                      respecter les autorisations

  Responsables métier                 Justifier les besoins d'accès de
                                      leurs collaborateurs
  -----------------------------------------------------------------------

## 11. Application et mise à jour

Cette politique s'applique à toute entité accédant aux ressources du système d'information de CBS.

Elle doit être communiquée aux personnes concernées, révisée en cas
d'évolution de l'infrastructure ou des risques, et validée par le
responsable compétent.

**Statut du document :** politique de référence à faire valider et
adapter aux mécanismes d'authentification, aux rôles réels et aux
ressources effectivement déployées.
