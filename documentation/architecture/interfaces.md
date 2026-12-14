# Interfaces

Les repos ne se parlent qu'à travers des contrats. Toute modification d'un contrat passe par une PR sur le repo qui le possède, et par un ADR si elle casse la compatibilité.

## Carte des contrats

| Contrat                    | Propriétaire                         | Format                                                              | Consommateurs              | Source de vérité                                                                                                 |
| -------------------------- | ------------------------------------ | ------------------------------------------------------------------- | -------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| Messages du bus            | jabfy-bus                            | JSON Schema 2020-12, `bus_version` 1.0                              | Adapters, Core, simulation | [`schemas/bus-message-1.0.json`](https://github.com/jabfy-corp/jabfy-bus/blob/main/schemas/bus-message-1.0.json) |
| API de proposition         | jabfy-core                           | HTTP/JSON, OpenAPI générée par FastAPI                              | Clients, simulation        | `/openapi.json` de Core                                                                                          |
| Inventaire de la maison    | jabfy-simulation                     | HTTP/JSON (`GET /api/ai/context`)                                   | Core                       | [Interfaces de jabfy-simulation](../composants/README.md)                                                    |
| Topics des appareils       | Zigbee2MQTT, émulé par la simulation | MQTT : `zigbee2mqtt/<id>` (état), `zigbee2mqtt/<id>/set` (commande) | jabfy-bus                  | Convention Zigbee2MQTT                                                                                           |
| Autorisation des commandes | jabfy-guard                          | API Python (`evaluate`, `load_policies`)                            | jabfy-bus (`authorizer`)   | Branche `guard-4-v001-deployment`                                                                                |
| Synthèse vocale            | jabfy-tts                            | API Rust (`JabfyTts`, `TtsStream`)                                  | Core (prévu)               | [Interfaces de jabfy-tts](../composants/README.md)                                                           |
| Suivi de la voix           | jabfy-stt                          | HTTP/JSON (`GET /state`)                                            | Interface web de la voix   | [Interfaces de jabfy-stt](../composants/README.md)                                                         |
| Serveur de modèles         | Ollama / llama.cpp                   | API compatible OpenAI                                               | Core, voice                | Spécification OpenAI Chat Completions                                                                            |

## Le bus, contrat entre tous les composants

Champs obligatoires : `bus_version`, `message_id`, `timestamp`, `message_type`, `source`. Toute donnée brute est conservée à côté de la valeur normalisée.

| `message_type`                         | Sens                                               | Produit par                    |
| -------------------------------------- | -------------------------------------------------- | ------------------------------ |
| `telemetry`, `state.changed`, `event`  | Mesure, changement d'état, événement d'un appareil | Adapters                       |
| `capability.report`, `health`          | Capacités déclarées, santé d'un composant          | Adapters                       |
| `user_situation`                       | Consigne de l'utilisateur, entrée du raisonnement  | Core                           |
| `command.requested`                    | Action proposée, en attente de vérification        | Raisonnement (Core)            |
| `command.approved`, `command.rejected` | Décision de la vérification                        | Verification Engine uniquement |
| `command.executed`                     | Action effectuée sur l'appareil                    | Execution Layer uniquement     |
| `audit`                                | Entrée du journal d'audit                          | Couche audit                   |
| `simulation`                           | Message propre au simulateur                       | Simulation Lab                 |

### Règles de version

* Ajouter un champ **optionnel** ou une valeur de `message_type` : version mineure, compatible.
* Supprimer, renommer ou rendre obligatoire un champ : version majeure, nouveau fichier `bus-message-2.0.json`, ADR obligatoire.
* Les deux versions coexistent tant qu'un composant consomme encore l'ancienne.

## L'API de Core : deux chemins à réconcilier

Depuis core#13 (23/11/2026), `main` expose deux chemins pour l'IA. Le contrat cible reste à figer ([core#20](https://github.com/jabfy-corp/jabfy-core/issues/20)).

| Route sur `main` | Ce qu'elle fait | Utilisée par |
| --- | --- | --- |
| `POST /prompt`, `GET /prompts/{id}` | Core transforme la demande en commandes publiées sur le bus, vérifiées puis exécutées ; l'exécution se suit étape par étape | Panneau IA de jabfy-simulation (`/api/ai/prompt`), jabfy-desktop |
| `POST /simulation/propose`, `GET /simulation/home` | Core propose ; la simulation applique après un clic | Panneau IA de jabfy-simulation (`/api/ai/propose`) |
| `POST /prompt/stream` (côté desktop : `POST /agent/prompt/stream`) | Même demande que `/prompt`, rendue en flux d'événements ; utilisée par l'onglet Voice du desktop | jabfy-desktop |
| `POST /act` | N'est plus actif depuis core#13 | — |

**Conversation sur plusieurs tours.** `POST /prompt` accepte un `conversation_id` facultatif (lettres, chiffres et `-`, 64 caractères au plus). Les demandes qui portent la même valeur partagent un fil : « allume la lampe » puis « éteins-la » désigne le même appareil. Le fil vit en mémoire de Core et disparaît au redémarrage. Détail : [fonctionnement de jabfy-core](../composants/README.md).

**Refus du guard.** Une valeur de paramètre hors schéma est refusée avec le code `INVALID_PARAMETERS`. Le refus des valeurs `nan`, `inf` et des listes est prévu dans la prochaine version du guard.

**Décision à prendre** : garder `/prompt` seul ou aussi `/simulation/propose`, le documenter en OpenAPI, puis aligner la simulation, jabfy-stt et les clients dessus.

## À mettre en place

* [ ] Choisir et figer l'API de Core (voir ci-dessus), puis publier son OpenAPI dans la doc.
* [ ] Générer la doc de référence des messages du bus à partir de `schemas/`, en CI.
* [ ] Valider en CI les exemples de messages contre le schéma (`jabfy-bus validate`).
* [x] Fusionner la bibliothèque jabfy-guard sur `main` (guard#5, 23/11/2026).
* [ ] Documenter l'API de jabfy-guard.
