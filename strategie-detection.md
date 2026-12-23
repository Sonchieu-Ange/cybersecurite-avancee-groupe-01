# Stratégie de détection et de prévention des intrusions

## 1. Objectif et périmètre

Cette stratégie définit les moyens de surveillance, de détection et de prévention des activités malveillantes dans le système d'information. Elle repose sur quatre composants complémentaires :

- **Wazuh** : surveillance des hôtes critiques, collecte et analyse des événements.
- **NIDS** : observation passive du trafic réseau et détection des activités suspectes.
- **NIPS** : inspection en ligne et blocage des flux correspondant à des règles de prévention validées.
- **pfSense** : pare-feu assurant le filtrage des communications et la journalisation des événements réseau.

Le périmètre comprend le réseau local, les serveurs critiques, le service Web, la base de données, l'accès distant des administrateurs et les échanges avec les ressources Cloud.

**Principe :** Wazuh ne remplace pas un NIDS/NIPS spécialisé. La surveillance des hôtes, l'inspection réseau et le filtrage pare-feu sont des fonctions distinctes et complémentaires.

## 2. Actifs équipés d'un agent Wazuh

Les agents Wazuh sont installés uniquement sur les équipements critiques suivants :

| Actif | Agent Wazuh | Événements et activités à surveiller |
|---|---|---|
| Serveur de base de données | Oui | Authentifications, journaux système et DB disponibles, modifications de configuration et intégrité des fichiers |
| Serveur d'administration | Oui | Connexions privilégiées, authentifications, élévations de privilèges et événements système |
| Serveur Linux | Oui | Journaux système, comptes, services, intégrité et configuration de sécurité |
| Serveur hébergeant le service Web | Oui | Journaux système et Web disponibles, intégrité des fichiers et événements d'authentification |

Si le serveur Linux et le serveur Web correspondent à la même machine, un seul agent est installé sur cet hôte. L'inventaire doit confirmer les machines réelles afin d'éviter les doublons.

Les postes utilisateurs ne reçoivent pas d'agent dans cette stratégie initiale. Leur activité peut être partiellement visible au travers des capteurs réseau et des journaux des équipements intermédiaires.

## 3. Architecture logique

```mermaid
flowchart TB
    USERS["Utilisateurs et postes clients"]
    ADM["Administrateurs distants"]
    CLOUD["Ressources Cloud"]

    subgraph LAN["Réseau local"]
        DB["Serveur de base de données<br/>Agent Wazuh"]
        AS["Serveur d'administration<br/>Agent Wazuh"]
        LINUX["Serveur Linux<br/>Agent Wazuh"]
        WEB["Serveur Web<br/>Agent Wazuh"]
    end

    FW["pfSense<br/>Pare-feu et journaux"]
    NIDS["NIDS<br/>Surveillance passive"]
    NIPS["NIPS<br/>Inspection en ligne"]
    WAZUH["Wazuh Manager<br/>Analyse et centralisation"]
    DASH["Wazuh Dashboard"]

    USERS --> FW
    ADM --> FW
    CLOUD <--> FW
    FW <--> LAN
    FW -. "Copie de trafic via SPAN/TAP" .-> NIDS
    FW --> NIPS

    DB -->|"Événements agent"| WAZUH
    AS -->|"Événements agent"| WAZUH
    LINUX -->|"Événements agent"| WAZUH
    WEB -->|"Événements agent"| WAZUH
    FW -->|"Journaux pare-feu"| WAZUH
    NIDS -->|"Alertes réseau"| WAZUH
    NIPS -->|"Alertes et blocages"| WAZUH
    WAZUH --> DASH
```

Le schéma représente les fonctions et les échanges logiques. Le placement physique dépend des interfaces disponibles, du routage, des VLAN et du mode d'intégration retenu. Le NIDS ne voit que le trafic qui lui est présenté. Le NIPS doit être en ligne sur les chemins qu'il doit protéger.

## 4. Rôle des composants

### 4.1 Wazuh — surveillance des hôtes

Wazuh centralise et analyse les événements remontés par les agents des serveurs critiques. Les fonctions mobilisables, selon les modules et configurations activés, comprennent :

- collecte et analyse des journaux système et applicatifs ;
- détection d'échecs d'authentification et d'activités anormales ;
- surveillance de l'intégrité des fichiers (FIM) ;
- inventaire logiciel et détection des vulnérabilités ;
- évaluation de la configuration de sécurité (SCA) ;
- alertes fondées sur des règles ;
- réponse active sur les hôtes, après validation des scénarios.

Wazuh est une plateforme de type SIEM/XDR qui apporte des capacités de sécurité et de détection sur les endpoints instrumentés. La présence d'un agent ne signifie pas que tous les comportements possibles sont automatiquement détectés : les journaux, modules, règles et seuils doivent être configurés et testés. Wazuh ne remplace pas l'inspection du trafic par un NIDS/NIPS.

### 4.2 NIDS — détection passive

Le NIDS analyse une copie du trafic réseau sans intervenir dans son acheminement. Il vise notamment à détecter :

- scans et tentatives de reconnaissance ;
- signatures d'exploits connus ;
- communications suspectes vers ou depuis les serveurs ;
- connexions inhabituelles entre segments ;
- certains comportements de commande et contrôle ou d'exfiltration, selon la visibilité disponible.

La copie de trafic peut provenir d'un port miroir (SPAN) ou d'un TAP réseau. Le NIDS génère des alertes ; il ne bloque pas directement les paquets.

### 4.3 NIPS — prévention en ligne

Le NIPS inspecte les flux qui le traversent et peut bloquer ou rejeter ceux qui correspondent à des règles de prévention. Il vise notamment à :

- bloquer certaines signatures d'attaques réseau ;
- empêcher des communications malveillantes identifiées ;
- limiter certains scans ou tentatives d'exploitation ;
- protéger les chemins réseau menant aux serveurs critiques.

Un capteur connecté uniquement à un port miroir ne peut pas bloquer le trafic : le NIPS doit être déployé en ligne. Son activation peut introduire de la latence, des faux positifs ou une interruption de service. Il faut commencer par l'observation, puis activer progressivement le blocage.

### 4.4 pfSense — filtrage et contrôle réseau

pfSense assure notamment :

- le filtrage des flux entrants, sortants et inter-VLAN ;
- le contrôle des accès au service Web ;
- la limitation des communications vers les serveurs critiques ;
- l'encadrement des accès distants selon la solution retenue ;
- la journalisation des événements de filtrage et des services disponibles ;
- la transmission de journaux à Wazuh, si cette intégration est configurée.

Le pare-feu applique des règles de communication. Le NIPS recherche des signatures ou comportements d'intrusion dans le trafic. Ces fonctions se complètent.

## 5. Positionnement réseau

### NIDS

Le NIDS doit recevoir une copie des flux prioritaires :

- utilisateurs vers le service Web ;
- serveur Web vers base de données ;
- communications d'administration ;
- trafic entre réseau local et Internet ;
- échanges avec les ressources Cloud, dans la limite de la visibilité disponible.

Pour couvrir plusieurs segments, les équipements réseau doivent pouvoir fournir les copies de trafic nécessaires. La couverture réelle doit être documentée.

### NIPS

Le NIPS doit être placé en ligne sur les chemins à protéger. Les emplacements prioritaires sont :

- trafic entrant destiné au service Web ;
- flux entre le réseau local et Internet ;
- communications inter-segments vers les serveurs critiques, si le routage permet cette inspection.

Il ne faut pas supposer que tout le trafic est inspecté : seuls les flux traversant le capteur sont couverts. Le chiffrement TLS limite l'inspection du contenu si le capteur ne dispose pas d'une visibilité adaptée.

### Technologie possible

Suricata peut être étudié pour les fonctions NIDS et NIPS. Son déploiement peut être réalisé sur une plateforme dédiée ou via une intégration compatible avec pfSense, selon la version et les capacités disponibles. Il faut vérifier le mode réellement pris en charge et configuré : une installation en mode IDS passif n'assure pas automatiquement une prévention inline.

## 6. Centralisation dans Wazuh

| Source | Données à centraliser | Objectif |
|---|---|---|
| Agent du serveur de base de données | Journaux système et DB disponibles, authentifications, intégrité | Détecter les accès et modifications suspects |
| Agent du serveur d'administration | Authentifications, privilèges, événements système | Surveiller les comptes privilégiés |
| Agent du serveur Linux | Journaux système, comptes, services, intégrité | Détecter les compromissions et dérives |
| Agent du serveur Web | Journaux système et Web, intégrité | Détecter les activités affectant le serveur et le service |
| pfSense | Journaux de filtrage, événements système et VPN disponibles | Mettre les communications en contexte |
| NIDS | Alertes et événements réseau | Détecter les menaces observées |
| NIPS | Alertes et actions de blocage | Suivre les tentatives bloquées |

L'intégration nécessite de définir le transport des journaux, leur format, leur collecte et les règles d'analyse correspondantes. La réception d'un journal ne garantit pas automatiquement son interprétation : le parsing et les déclenchements d'alertes doivent être testés.

## 7. Scénarios de détection prioritaires

| ID | Scénario | Source principale | Traitement attendu |
|---|---|---|---|
| DET-01 | Échecs répétés d'authentification sur un serveur critique | Wazuh | Alerte et vérification du compte et de l'origine |
| DET-02 | Connexion privilégiée inhabituelle | Wazuh / journaux système | Investigation prioritaire |
| DET-03 | Modification inattendue de fichiers sensibles | Wazuh FIM | Alerte et vérification du changement |
| DET-04 | Scan ou reconnaissance réseau | NIDS | Alerte et identification de la source |
| DET-05 | Signature d'exploitation dirigée vers le service Web | NIDS / NIPS | Alerte et blocage si règle validée |
| DET-06 | Tentative répétée de communication interdite entre segments | pfSense / NIDS | Journalisation et investigation |
| DET-07 | Connexion distante administrateur inhabituelle | pfSense / Wazuh | Vérification de l'identité et de la session |
| DET-08 | Communication suspecte vers une destination externe | NIDS / pfSense | Analyse du serveur source |
| DET-09 | Modification non planifiée de la configuration du serveur ou du service Web | Wazuh | Alerte et comparaison avec le changement attendu |
| DET-10 | Activité anormale liée à la base de données | Journaux DB / Wazuh / NIDS | Investigation selon les événements disponibles |

Ces scénarios sont des objectifs de détection. Leur efficacité dépend de la disponibilité des journaux, de la visibilité réseau et de la qualité des règles configurées.

## 8. Qualification et réponse aux alertes

| Gravité | Exemple | Traitement |
|---|---|---|
| Information | Événement attendu ou informatif | Conservation et suivi |
| Faible | Activité inhabituelle sans impact établi | Vérification lors du suivi courant |
| Moyenne | Activité suspecte répétée ou tentative bloquée | Analyse et recherche d'événements associés |
| Élevée | Compromission possible d'un serveur critique ou usage suspect d'un compte privilégié | Investigation prioritaire et confinement selon procédure |
| Critique | Compromission confirmée ou attaque affectant un actif essentiel | Escalade immédiate, confinement contrôlé et procédure de réponse à incident |

### Réponse automatique

- Commencer en mode détection et observation.
- Tester les règles sur un environnement maîtrisé.
- Documenter les exceptions nécessaires aux flux légitimes.
- N'activer le blocage automatique qu'après validation.
- Prévoir une procédure de retour arrière.
- Éviter les blocages susceptibles d'interrompre le service Web, la base de données ou l'accès d'administration.

Les réponses actives Wazuh et les blocages NIPS doivent être coordonnés pour éviter les actions contradictoires ou les interruptions involontaires.

## 9. Déploiement progressif

### Phase 1 — Préparation
- Recenser les serveurs critiques et confirmer les rôles des machines.
- Vérifier si le serveur Linux et le serveur Web sont distincts.
- Définir les flux et segments à surveiller.
- Identifier les interfaces et capacités de pfSense.
- Choisir les emplacements logiques du NIDS et du NIPS.

### Phase 2 — Wazuh
- Déployer et configurer la plateforme centrale.
- Installer les agents uniquement sur les serveurs critiques retenus.
- Vérifier la remontée des événements.
- Activer progressivement la collecte, FIM, SCA et les autres fonctions pertinentes.
- Configurer les alertes prioritaires.

### Phase 3 — NIDS
- Déployer le capteur en mode passif.
- Configurer la copie des flux utiles.
- Vérifier la visibilité des communications prioritaires.
- Ajuster les règles et réduire les faux positifs.
- Transmettre les alertes à Wazuh.

### Phase 4 — NIPS
- Déployer le capteur en ligne sur les chemins retenus.
- Commencer par des règles maîtrisées.
- Valider les flux légitimes et les performances.
- Activer progressivement le blocage.
- Documenter les règles, exceptions et procédures de retour arrière.

### Phase 5 — Intégration et validation
- Centraliser les journaux pfSense et les alertes NIDS/NIPS dans Wazuh.
- Tester chaque scénario de détection.
- Vérifier la qualité et le contexte des alertes.
- Tester l'escalade et les procédures de confinement.
- Réviser les règles selon les résultats.

## 10. Indicateurs de suivi

- disponibilité de la plateforme Wazuh ;
- nombre d'agents connectés parmi les serveurs critiques attendus ;
- taux de réception des journaux prévus ;
- couverture des flux prioritaires par le NIDS ;
- nombre d'alertes par gravité et par source ;
- volume de faux positifs ;
- nombre de blocages NIPS et pertinence des blocages ;
- délai de qualification et de prise en charge des alertes ;
- résultats des tests périodiques des scénarios.

## 11. Limites et précautions

- Les agents installés uniquement sur les serveurs critiques ne fournissent pas une visibilité endpoint complète sur les postes utilisateurs.
- Le NIDS ne peut analyser que les paquets qui lui sont présentés.
- Le NIPS ne bloque que les flux qui traversent son chemin d'inspection.
- Le chiffrement TLS limite l'inspection du contenu applicatif sans visibilité adaptée.
- Les journaux doivent être activés, conservés et transmis correctement.
- Wazuh ne remplace ni pfSense, ni un capteur réseau IDS/IPS spécialisé.
- Une règle de blocage mal configurée peut provoquer une interruption de service.

## 12. Synthèse

La stratégie repose sur une défense complémentaire :

1. **pfSense** contrôle les communications et applique les règles de filtrage.
2. **Wazuh et ses agents** surveillent les serveurs critiques et centralisent les événements.
3. **NIDS** observe le trafic réseau pour détecter les activités suspectes.
4. **NIPS** inspecte en ligne les flux retenus et bloque ceux correspondant à des règles validées.
5. **Wazuh Dashboard et les procédures d'exploitation** permettent de qualifier les alertes et d'organiser la réponse.

L'efficacité dépend de la couverture réelle des flux, de la qualité des journaux, de la configuration des règles et de tests réguliers. Les composants doivent être intégrés progressivement afin de préserver la disponibilité des services critiques.
