# Flux d'une demande

## Essayer la maison depuis le Desktop

Les cinq PR du 9 décembre 2026 proposent le parcours suivant sur leurs branches d’intégration.

1. Depuis `jabfy-deploy`, copier `.env.exemple` vers `.env` à la première installation. Choisir `JABFY_AI_BACKEND=ollama` (par défaut) ou `JABFY_AI_BACKEND=llama.cpp`. Pour llama.cpp, renseigner aussi `JABFY_GGUF_PATH` avec le chemin du modèle GGUF local.
2. Lancer `python3 scripts/deploy.py up`, puis `python3 scripts/deploy.py model`. Avec Ollama, cette seconde commande télécharge le modèle. Avec llama.cpp, elle affiche son alias. Les modules STT et site web sont facultatifs et se sélectionnent via `JABFY_MODULES`.
3. Depuis un autre terminal dans le même dépôt, lancer `python3 scripts/deploy.py desktop` avec la branche Desktop correspondante dans le dépôt voisin. L’onglet **Maison 3D** ouvre le simulateur local (port 8080 par défaut). Il conserve la caméra quand on change d’onglet. La maison reprend le logo et le thème clair ou sombre du Desktop. Le réglage jour/nuit, lui, change la lumière extérieure simulée que Jabfy peut consulter.
4. Demander « Quelles lampes sont allumées ? » ou « Fais-moi un rapport sur le détecteur de fumée de la cuisine ». Core consulte l’état de la maison et affiche une réponse en français. Avec « Allume la lampe du salon », la confirmation dépend du résultat renvoyé par le bus. Si une étape échoue, la réponse le signale.
5. Pour écouter la réponse, préparer les modèles Kokoro et espeak-ng dans le dépôt TTS voisin, renseigner `JABFY_TTS_ASSETS` et `JABFY_TTS_URL` dans le `.env` de Deploy, puis relancer `up` pour appliquer la configuration. Dans un terminal dédié, lancer `python3 scripts/deploy.py tts`. Le Desktop et le panneau IA du simulateur peuvent lire la réponse terminée. Si la synthèse est indisponible, le texte reste consultable.

Branches et prérequis détaillés dans [Deploy #12](https://github.com/jabfy-corp/jabfy-deploy/pull/12), [Desktop #8](https://github.com/jabfy-corp/jabfy-desktop/pull/8), [Simulation #11](https://github.com/jabfy-corp/jabfy-simulation/pull/11), [Core #25](https://github.com/jabfy-corp/jabfy-core/pull/25) et [TTS #15](https://github.com/jabfy-corp/jabfy-tts/pull/15).

## Parcours historique V0.0.1 avec le bouton « Appliquer »

```mermaid
sequenceDiagram
  autonumber
  actor U as Utilisateur
  participant S as jabfy-simulation
  participant C as jabfy-core
  participant L as Ollama
  participant G as jabfy-guard
  participant B as jabfy-bus
  participant M as Mosquitto

  U->>S: tape une consigne dans le panneau IA
  S->>C: demande de proposition (modèle, consigne)
  C->>S: GET /api/ai/context (inventaire de la maison)
  S-->>C: pièces, appareils, états
  C->>L: prompt + inventaire
  L-->>C: proposition en JSON
  C->>C: extraction et validation du JSON
  C-->>S: proposition validée
  S-->>U: affiche la proposition
  U->>S: clique sur « Appliquer »
  S->>B: command.requested
  B->>G: authorizer : autoriser la commande ?
  G-->>B: allow ou deny
  B->>B: écrit l'audit, avant tout envoi
  B->>M: publication sur zigbee2mqtt/[appareil]/set
  M-->>S: nouvel état de l'appareil virtuel
  S-->>U: mise à jour de la scène 3D
```

Points importants :

* **aucune proposition n'est exécutée automatiquement** : l'utilisateur garde la main ;
* **les commandes manuelles** (clic sur un appareil dans la scène 3D) suivent le même chemin Guard → Bus → audit ;
* **si l'écriture de l'audit échoue, la commande n'est pas envoyée**.

## Cible : du mot d'activation à la réponse vocale

```mermaid
sequenceDiagram
  autonumber
  actor U as Habitant
  participant V as jabfy-stt
  participant C as jabfy-core
  participant L as Modèle local
  participant G as jabfy-guard
  participant B as jabfy-bus
  participant D as Appareil
  participant T as jabfy-tts

  U->>V: « Jabfy, allume le salon »
  Note over V: wake word, puis enregistrement jusqu'au silence
  V->>V: transcription (faster-whisper)
  V->>C: demande en texte
  C->>L: prompt + inventaire
  L-->>C: proposition JSON
  C->>B: command.requested
  B->>G: évaluation (risque, politiques, contexte)
  G-->>B: allow ou deny
  B->>B: audit, avant tout envoi
  B->>D: commande dans le protocole de l'appareil
  D-->>B: nouvel état
  B-->>C: command.executed ou command.rejected
  C->>T: réponse en texte
  T->>U: voix, phrase par phrase
```

Sur les branches du 9 décembre, la partie texte → voix utilise déjà le service HTTP de jabfy-tts. La boucle complète depuis le micro reste à intégrer. L’envoi des transcriptions STT vers Core est désactivé dans Deploy et la synthèse démarre une fois la réponse complète.

## Étapes mesurées

Chaque étape a son chronomètre, pour savoir où part le temps. Détail dans [Performance › Latence](../performance/latence.md).

| Étape                              | Composant               | Mesure             | Valeur mesurée (27/10/2026)                |
| ---------------------------------- | ----------------------- | ------------------ | ------------------------------------------ |
| Détection du wake word             | jabfy-stt             | `t_wake`           | Pas encore de wake word                    |
| Fin de parole → texte              | jabfy-stt             | `t_stt`            | À mesurer                                  |
| Demande → proposition              | jabfy-core + modèle     | `t_llm`            | 0,3 à 3,6 s selon le modèle et le matériel |
| Proposition → décision → exécution | jabfy-bus + jabfy-guard | `t_verif + t_exec` | 0,65 ms avec audit sur disque              |
| Texte → premier son                | jabfy-tts               | `t_tts`            | À mesurer                                  |
