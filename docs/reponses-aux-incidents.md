# PROCÉDURE DE RÉPONSE AUX INCIDENTS DE SÉCURITÉ
## CAMEROUN BUSINESS SERVICES (CBS)

**Organisation :** CAMEROUN BUSINESS SERVICES (CBS)  
**Version :** 1.0 – Document de travail  
**Périmètre :** Infrastructure informatique et ressources Cloud de CBS

---

# 1. OBJET ET OBJECTIFS

## 1.1. Objet

La présente procédure définit l'organisation et les modalités opérationnelles de réponse aux incidents de sécurité informatique au sein de CAMEROUN 
BUSINESS SERVICES (CBS).

Elle établit une chaîne de traitement allant de la détection technique d'un événement suspect jusqu'à la résolution de l'incident, au rétablissement 
des services et au retour d'expérience.

Elle complète la stratégie de détection et d'alerte fondée sur Wazuh, Suricata et pfSense.

## 1.2. Objectifs

Cette procédure vise à :

- Détecter et signaler rapidement les incidents.
- Qualifier les événements et déterminer leur gravité.
- Organiser l'escalade vers les responsables compétents.
- Limiter les conséquences d'un incident.
- Préserver les preuves numériques.
- Coordonner les interventions techniques et organisationnelles.
- Restaurer les services dans des conditions maîtrisées.
- Documenter les décisions et les actions.
- Améliorer continuellement le dispositif de sécurité.

# 2. PÉRIMÈTRE D'APPLICATION

La procédure s'applique aux composants du système d'information CBS identifiés dans le périmètre du projet :

| Actif | Incidents concernés |
|---|---|
| Réseau local | Activité réseau suspecte, communications non autorisées |
| Serveur Linux | Compromission, accès anormal, modification non autorisée |
| Serveur Web | Exploitation applicative, indisponibilité, accès frauduleux |
| Base de données | Accès non autorisé, extraction ou altération de données |
| Comptes utilisateurs | Vol d'identifiants, usurpation, élévation de privilèges |
| Accès distant | Tentatives de connexion anormales, compromission d'un compte administrateur |
| Ressources Cloud | Accès non autorisé, exposition de données, modification suspecte |
| Équipements réseau | Modification de configuration, compromission ou indisponibilité |

La procédure concerne les incidents confirmés et les événements suspects nécessitant une investigation.

# 3. ORGANISATION DE LA RÉPONSE AUX INCIDENTS

## 3.1. Principes fondamentaux

La réponse aux incidents repose sur les principes suivants :

**Réactivité :** toute alerte présentant un risque significatif doit être prise en compte rapidement.

**Proportionnalité :** les mesures de réponse doivent être adaptées à la gravité et à l'impact de l'incident.

**Traçabilité :** chaque décision et intervention doit être documentée.

**Préservation des preuves :** les journaux, configurations et éléments numériques utiles à l'investigation doivent être protégés.

**Continuité d'activité :** les actions de confinement et de correction doivent tenir compte de la disponibilité des services essentiels.

**Validation humaine :** les actions automatisées ayant un impact important doivent être encadrées et, lorsque nécessaire, validées par un responsable.

## 3.2. Rôles et responsabilités

| Acteur | Responsabilités |
|---|---|
| Système de détection | Identifier les événements et produire des alertes |
| Analyste / Administrateur technique | Analyser les alertes, qualifier les événements et proposer les mesures techniques |
| Responsable informatique | Coordonner les opérations et superviser le traitement |
| Direction | Arbitrer les décisions majeures et autoriser les actions à impact organisationnel |
| Responsable métier concerné | Évaluer les conséquences sur l'activité |
| Responsable du suivi documentaire | Assurer la traçabilité, le reporting et la clôture documentaire |

Ces fonctions constituent une organisation cible. Leur attribution à des personnes précises devra être validée par CBS.

# 4. SOURCES DE DÉTECTION ET DE SIGNALEMENT

## 4.1. Wazuh

Wazuh constitue la plateforme privilégiée pour la surveillance des hôtes critiques.

Les agents prévus dans le périmètre initial sont installés sur :

- Le serveur de base de données.
- Le serveur d'administration.
- Le serveur Linux.
- Le serveur hébergeant le service Web.

Wazuh permet notamment de remonter des événements liés aux authentifications, aux modifications de fichiers, aux activités système et aux comportements détectés par ses mécanismes de surveillance.

Les alertes sont centralisées et consultées depuis le dispositif de supervision.

## 4.2. Intégration d'un système SOAR

L'orientation privilégiée consiste à compléter Wazuh par un système SOAR ou des capacités équivalentes d'orchestration et d'automatisation.

Le dispositif pourra assurer :

- La réception des alertes.
- Leur enrichissement.
- Leur qualification et leur priorisation.
- La notification des intervenants.
- L'ouverture d'un dossier d'incident.
- Le déclenchement de scénarios de réponse approuvés.
- La conservation des traces des interventions.

Les actions automatiques devront être définies à l'avance et associées à des niveaux de risque.

Les opérations susceptibles d'interrompre un service, de bloquer un compte critique ou de modifier une configuration sensible nécessitent une validation appropriée.

## 4.3. Suricata en mode NIDS

Une alternative moins exigeante en ressources est conservée : Suricata en mode NIDS.

Dans cette configuration :

- Le trafic réseau est observé passivement.
- Les événements correspondant aux règles de détection génèrent des alertes.
- Les alertes sont analysées par les responsables techniques.
- Les mesures de réponse sont déclenchées selon la procédure définie.

Le NIDS ne bloque pas directement les communications. Il signale les événements observés.

Un éventuel blocage doit être effectué par un équipement ou mécanisme distinct, tel que pfSense, ou par un capteur IPS correctement déployé en ligne.

## 4.4. Journaux pfSense

Les journaux du pare-feu pfSense constituent une source complémentaire d'investigation.

Ils permettent notamment d'examiner :

- Les communications autorisées et refusées.
- Les tentatives d'accès à des services protégés.
- Les flux entre les zones réseau.
- Les événements liés aux accès distants.

L'intégration de ces journaux dans Wazuh devra être configurée et testée.

## 4.5. Signalement humain

Un incident peut également être signalé par un utilisateur, un administrateur ou un responsable métier.

Tout signalement doit être transmis au responsable informatique ou à la fonction désignée pour la réception des incidents.

Le signalement doit contenir, dans la mesure du possible :

- La description du comportement observé.
- La date et l'heure.
- L'équipement ou le service concerné.
- Les conséquences visibles.
- Les actions déjà entreprises.

# 5. CLASSIFICATION DES INCIDENTS

## 5.1. Catégories d'incidents

| Catégorie | Exemples |
|---|---|
| Compromission de compte | Vol d'identifiants, connexion anormale |
| Intrusion réseau | Tentative d'accès non autorisé, reconnaissance suspecte |
| Compromission système | Exécution malveillante, modification non autorisée |
| Incident applicatif | Exploitation Web, accès non autorisé à une fonction |
| Incident lié aux données | Extraction, modification ou suppression non autorisée |
| Incident de disponibilité | Déni de service, panne provoquée |
| Incident Cloud | Exposition de données ou compromission d'un compte Cloud |
| Incident de sécurité physique | Accès physique non autorisé à un équipement |

## 5.2. Niveaux de gravité

Quatre niveaux sont retenus.

| Niveau | Gravité | Critères indicatifs |
|---|---|---|
| P1 | Critique | Compromission majeure, fuite importante de données, indisponibilité critique ou propagation étendue |
| P2 | Élevée | Compromission probable ou confirmée d'un actif important, accès privilégié suspect |
| P3 | Modérée | Activité anormale nécessitant une investigation, sans impact majeur confirmé |
| P4 | Faible | Événement isolé, anomalie mineure ou alerte sans impact immédiat |

La classification initiale peut évoluer lorsque de nouveaux éléments sont découverts.

## 5.3. Critères de priorisation

La gravité doit être évaluée en tenant compte de :

- La criticité de l'actif concerné.
- La nature de l'activité détectée.
- La possibilité d'une compromission effective.
- L'étendue des ressources touchées.
- L'impact sur la confidentialité.
- L'impact sur l'intégrité.
- L'impact sur la disponibilité.
- Le risque de propagation.
- Les conséquences opérationnelles et organisationnelles.

# 6. PROCESSUS OPÉRATIONNEL DE RÉPONSE

## 6.1. Vue générale

Le processus de réponse suit le cycle suivant :

**Détection → Signalement → Qualification → Classification → Escalade → Confinement → Éradication → Rétablissement → Clôture → Retour d'expérience.**

## 6.2. Étape 1 : Détection

L'incident peut être détecté par :

- Une alerte Wazuh.
- Une alerte Suricata.
- Un événement pfSense.
- Un signalement humain.
- Une anomalie constatée lors d'une opération d'administration.

L'événement doit être enregistré avec sa source, son horodatage et les éléments disponibles.

## 6.3. Étape 2 : Qualification

L'analyste ou l'administrateur technique vérifie :

- La fiabilité de l'alerte.
- L'identité de l'actif concerné.
- Le type d'événement.
- Les comptes éventuellement impliqués.
- Les journaux disponibles.
- Les signes d'une compromission effective.

Il doit distinguer une alerte non pertinente, un événement suspect et un incident confirmé.

## 6.4. Étape 3 : Classification et escalade

Après qualification, un niveau de gravité est attribué.

| Niveau | Escalade |
|---|---|
| P1 – Critique | Responsable informatique et direction immédiatement |
| P2 – Élevé | Responsable informatique et intervenants techniques concernés |
| P3 – Modéré | Administrateur ou analyste responsable |
| P4 – Faible | Enregistrement, surveillance et traitement planifié |

Pour un incident P1, la direction doit être informée afin d'arbitrer les mesures ayant un impact majeur sur l'activité.

## 6.5. Étape 4 : Confinement

Le confinement vise à empêcher la propagation ou à limiter les conséquences de l'incident.

Les mesures possibles comprennent :

- Isoler temporairement un hôte compromis.
- Bloquer une communication malveillante sur le pare-feu.
- Désactiver temporairement un compte compromis.
- Révoquer des sessions ou des jetons d'accès.
- Restreindre un accès distant.
- Isoler un service exposé.
- Appliquer une règle de filtrage temporaire.

Les mesures doivent être documentées et autorisées selon leur niveau d'impact.

Avant toute intervention, les éléments de preuve utiles doivent être préservés lorsque cela est possible sans aggraver le risque.

## 6.6. Étape 5 : Éradication

L'éradication consiste à supprimer la cause de l'incident.

Elle peut comprendre :

- La suppression d'un programme malveillant.
- La correction d'une vulnérabilité exploitée.
- La suppression de comptes ou accès non autorisés.
- La rotation des identifiants compromis.
- La correction d'une configuration dangereuse.
- La mise à jour des composants concernés.
- La vérification de l'absence de mécanismes de persistance.

Une vérification doit être réalisée avant de considérer l'incident comme éradiqué.

## 6.7. Étape 6 : Rétablissement

Le rétablissement vise à remettre les services en fonctionnement dans des conditions maîtrisées.

Il comprend :

- La restauration des systèmes si nécessaire.
- La vérification de l'intégrité des données.
- Le contrôle des comptes et privilèges.
- La validation des configurations.
- La vérification des communications réseau.
- La surveillance renforcée des actifs concernés.

Les sauvegardes utilisées doivent être vérifiées avant restauration.

Le rétablissement d'un service critique doit être validé par le responsable compétent.

## 6.8. Étape 7 : Clôture

L'incident peut être clôturé lorsque :

- La cause a été identifiée ou suffisamment maîtrisée.
- Les mesures correctives ont été appliquées.
- Les services sont rétablis ou une solution de continuité est approuvée.
- Les risques résiduels sont documentés.
- Les responsables concernés ont été informés.
- Le dossier contient les preuves et décisions disponibles.

## 6.9. Étape 8 : Retour d'expérience

Chaque incident significatif doit faire l'objet d'une analyse rétrospective.

Cette analyse doit identifier :

- La cause initiale.
- Les facteurs ayant facilité l'incident.
- Les moyens de détection utilisés.
- Les difficultés rencontrées.
- L'efficacité des mesures de réponse.
- Les conséquences sur l'activité.
- Les améliorations nécessaires.

Les conclusions doivent alimenter le plan d'amélioration de la sécurité.

# 7. SCÉNARIOS DE RÉPONSE

## 7.1. Scénario A : Compromission d'un compte administrateur

**Détection :**
- Alertes d'authentification inhabituelles dans Wazuh.
- Connexions depuis des sources ou contextes anormaux.
- Signalement d'une activité non reconnue.

**Qualification :**
- Vérifier les journaux d'authentification.
- Identifier les sessions et ressources concernées.
- Déterminer si l'accès est légitime.

**Confinement :**
- Désactiver temporairement le compte si la compromission est confirmée ou fortement suspectée.
- Révoquer les sessions actives.
- Restreindre les accès distants concernés.

**Éradication :**
- Réinitialiser les identifiants.
- Vérifier les privilèges.
- Rechercher les modifications effectuées par le compte.

**Rétablissement :**
- Réactiver un accès sécurisé après validation.
- Renforcer les contrôles d'authentification.
- Surveiller les nouvelles connexions.

## 7.2. Scénario B : Activité réseau suspecte

**Détection :**
- Alerte Suricata NIDS.
- Journaux pfSense.
- Événements corrélés dans Wazuh, si l'intégration est opérationnelle.

**Qualification :**
- Identifier les adresses sources et destinations.
- Examiner les protocoles et les ports.
- Déterminer les actifs concernés.
- Vérifier si le trafic correspond à une activité autorisée.

**Confinement :**
- Ajouter une règle de blocage sur pfSense si nécessaire et autorisé.
- Isoler un hôte compromis si le risque est confirmé.
- Surveiller les communications similaires.

**Éradication et rétablissement :**
- Corriger la cause.
- Vérifier les services concernés.
- Contrôler la disparition du comportement détecté.

**Précaution :** une alerte NIDS seule ne prouve pas automatiquement une compromission. Elle nécessite une investigation.

## 7.3. Scénario C : Compromission du serveur Web

**Détection :**
- Alertes Wazuh.
- Journaux du serveur Web.
- Alertes de l'analyse de sécurité applicative.
- Événements réseau Suricata.

**Qualification :**
- Identifier les requêtes suspectes.
- Examiner les journaux applicatifs et système.
- Déterminer si des données ou fonctions ont été compromises.

**Confinement :**
- Restreindre temporairement l'accès au service.
- Appliquer des règles de filtrage adaptées.
- Maintenir les autres services internes protégés.

**Éradication :**
- Corriger la vulnérabilité exploitée.
- Supprimer les éléments malveillants.
- Vérifier les comptes et fichiers modifiés.

**Rétablissement :**
- Redéployer ou restaurer le service depuis une source vérifiée.
- Réaliser des tests applicatifs.
- Surveiller les nouvelles requêtes.

## 7.4. Scénario D : Accès non autorisé à la base de données

**Détection :**
- Alertes Wazuh.
- Journaux du moteur de base de données.
- Flux anormaux détectés sur le réseau.

**Qualification :**
- Identifier le compte utilisé.
- Examiner les connexions.
- Déterminer les données potentiellement consultées ou modifiées.

**Confinement :**
- Suspendre le compte compromis.
- Restreindre les flux vers la base de données.
- Isoler le serveur si nécessaire.

**Éradication :**
- Corriger les droits excessifs.
- Renouveler les secrets compromis.
- Vérifier l'intégrité des données.

**Rétablissement :**
- Restaurer les données si nécessaire.
- Valider les accès applicatifs.
- Renforcer la surveillance.

## 7.5. Scénario E : Indisponibilité d'un service critique

**Détection :**
- Signalement utilisateur.
- Indisponibilité détectée par les mécanismes de surveillance.
- Journaux système ou réseau.

**Qualification :**
- Déterminer si la panne est technique, accidentelle ou malveillante.
- Identifier les composants touchés.
- Évaluer les conséquences sur les activités.

**Confinement :**
- Limiter les effets sur les autres services.
- Activer les mécanismes de continuité disponibles.

**Rétablissement :**
- Corriger la cause.
- Restaurer le service.
- Vérifier son fonctionnement.
- Documenter les éventuelles pertes de données.

# 8. GESTION DES PREUVES NUMÉRIQUES

## 8.1. Principes de conservation

Les éléments numériques utiles à l'investigation doivent être collectés et protégés.

Ils peuvent comprendre :

- Journaux Wazuh.
- Journaux pfSense.
- Alertes Suricata.
- Journaux système Linux.
- Journaux applicatifs.
- Journaux de base de données.
- Captures réseau pertinentes.
- Copies de configurations.
- Informations relatives aux comptes et sessions.

## 8.2. Traçabilité

Pour chaque élément collecté, il faut enregistrer :

- L'identifiant de l'incident.
- La nature de la preuve.
- La source.
- La date et l'heure de collecte.
- L'identité de la personne ayant effectué la collecte.
- Le lieu de conservation.
- Les éventuels transferts ou accès.

Lorsque cela est possible, une empreinte cryptographique, par exemple SHA-256, doit être calculée afin de vérifier l'intégrité du fichier collecté.

Les preuves doivent être conservées dans un espace protégé avec des droits d'accès limités.

# 9. COMMUNICATION ET GOUVERNANCE

## 9.1. Communication interne

La communication doit être proportionnée à la gravité de l'incident.

Pour un incident critique, la direction et les responsables concernés doivent être informés rapidement.

Les communications doivent éviter de diffuser inutilement des informations sensibles ou des détails techniques permettant d'aggraver la situation.

## 9.2. Décisions relevant de la direction

La direction doit intervenir notamment lorsque :

- L'activité de l'entreprise est fortement affectée.
- Des données sensibles sont potentiellement compromises.
- Une interruption prolongée est envisagée.
- Une décision de continuité ou de reprise doit être prise.
- Une communication externe est nécessaire.
- Des ressources supplémentaires doivent être mobilisées.

Les obligations de notification éventuelles devront être évaluées selon la nature des données, les contrats et les dispositions réglementaires applicables.

## 9.3. Reporting

Un rapport d'incident doit être établi pour les incidents significatifs.

Il doit présenter :

- Le résumé de l'événement.
- La chronologie.
- Les actifs concernés.
- Les impacts identifiés.
- Les actions entreprises.
- Les décisions prises.
- L'état de rétablissement.
- Les risques résiduels.
- Les recommandations.

# 10. INDICATEURS DE PERFORMANCE

Le fonctionnement de la procédure doit être évalué à l'aide d'indicateurs.

| Indicateur | Définition |
|---|---|
| MTTD | Délai moyen entre la survenue estimée et la détection |
| MTTA | Délai moyen entre la détection et la prise en charge |
| MTTR | Délai moyen de résolution ou de rétablissement, selon la définition retenue |
| Nombre d'incidents P1/P2 | Mesure des incidents majeurs |
| Taux d'incidents documentés | Part des incidents disposant d'un dossier complet |
| Couverture de supervision | Part des actifs critiques effectivement supervisés |
| Taux de réussite des exercices | Part des scénarios correctement traités |
| Taux de clôture des actions correctives | Part des actions d'amélioration terminées |

Les objectifs chiffrés devront être fixés après une première période d'observation.

# 11. EXERCICES ET AMÉLIORATION CONTINUE

La procédure doit être testée périodiquement au moyen d'exercices contrôlés.

Les exercices pourront simuler :

- Une compromission de compte administrateur.
- Une alerte réseau Suricata.
- Une tentative d'accès non autorisé à la DMZ.
- Une indisponibilité du serveur Web.
- Une restauration de données.

Chaque exercice devra faire l'objet d'un compte rendu indiquant les objectifs, les participants, les résultats et les améliorations identifiées.

Les modifications apportées à la procédure devront être documentées et validées.

# 12. FICHE DE DÉCLARATION D'INCIDENT

Chaque incident doit être enregistré selon le modèle suivant.

| Champ | Informations |
|---|---|
| Identifiant | INC-AAAA-NNN |
| Date et heure de détection | À renseigner |
| Source de détection | Wazuh / Suricata / pfSense / Signalement |
| Déclarant | À renseigner |
| Actif concerné | À renseigner |
| Description | À renseigner |
| Catégorie | À renseigner |
| Niveau de gravité | P1 / P2 / P3 / P4 |
| État | Nouveau / En analyse / En cours / Résolu / Clôturé |
| Responsable technique | À renseigner |
| Responsable décisionnel | À renseigner |
| Mesures de confinement | À renseigner |
| Mesures correctives | À renseigner |
| Preuves collectées | À renseigner |
| Date de rétablissement | À renseigner |
| Date de clôture | À renseigner |
| Retour d'expérience | À renseigner |

# 13. VALIDATION ET RESPONSABILITÉS

La présente procédure constitue une proposition organisationnelle et opérationnelle pour CBS.

Avant son adoption, les éléments suivants devront être validés :

- La désignation des responsables.
- Les niveaux de gravité et les délais cibles.
- Les circuits d'escalade.
- Les autorisations d'intervention.
- Les règles de conservation des preuves.
- Les modalités de communication.
- Les conditions de déclenchement des actions automatisées.
- Les modalités de reporting à la direction.

La direction de CBS devra approuver la procédure et désigner les fonctions responsables de son application.


# 14. CONCLUSION

La réponse aux incidents constitue un élément essentiel de la sécurisation du système d'information de CAMEROUN BUSINESS SERVICES.

L'efficacité du dispositif repose sur l'articulation entre la détection technique, l'analyse, la prise de décision, les interventions opérationnelles 
et la gouvernance.

Wazuh, complété par un système SOAR, représente l'orientation privilégiée pour centraliser et orchestrer le traitement des alertes. Suricata en mode 
NIDS demeure une alternative adaptée à un environnement disposant de ressources plus limitées, avec un traitement principalement manuel.

La mise en application de cette procédure permettra de structurer la réaction face aux incidents, de renforcer la traçabilité et de réduire les délais 
de prise en charge, sous réserve de sa validation et de son adaptation aux responsabilités réelles de CBS.


