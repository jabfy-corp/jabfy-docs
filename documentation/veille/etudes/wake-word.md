# Wake word

| Statut                                                | Suivi par | Dernière mise à jour |
| ----------------------------------------------------- | --------- | -------------------- |
| Première version : choix proposé, à valider en équipe | Simeon    | 14/12/2026           |

## Le problème

Jabfy doit détecter en continu un mot d'activation (« Jabfy ») sur le micro, sans rien envoyer hors de la maison. C'est le seul composant qui écoute en permanence : il doit consommer très peu de CPU, réagir vite, et surtout se déclencher le moins possible par erreur (télévision, conversation). Le mot « Jabfy » n'existe dans aucun modèle prêt à l'emploi : il faudra entraîner un modèle sur mesure, si possible en français.

## Situation actuelle

[jabfy-stt](../../composants/README.md) n'a pas de wake word : il commence à enregistrer dès que le volume dépasse un seuil, puis s'arrête après un silence. L'assistant réagit donc à tout son assez fort.

## Les solutions existantes

* **openWakeWord** — bibliothèque Python, utilisée par Home Assistant. Les modèles s'entraînent à partir de voix synthétiques, ce qui permet de créer un mot personnalisé sans enregistrer des centaines de locuteurs. Tourne sur CPU, y compris sur un Raspberry Pi. Version de référence : **0.6.0**, du 11/02/2024.
  * Maintenance : près de 3 ans sans publication, point de vigilance ; le moteur reste celui de Home Assistant, avec une large base d'utilisateurs.
  * Audio traité par tranches de 80 ms (16 kHz) ; un cœur de Raspberry Pi 3 fait tourner 15 à 20 modèles en temps réel.
  * Cible annoncée : moins de 0,5 fausse activation par heure et moins de 5 % de ratés, après réglage du seuil. Ce sont des objectifs, pas des mesures publiées.
  * Entraînement : notebooks Colab (modèle basique en moins d'une heure) à partir de voix de synthèse et d'environ 30 000 h de négatifs (parole, bruit, musique).
  * Limite : le README dit « seul l'anglais est supporté » (voix de synthèse anglaises). Un « Jabfy » prononcé en français reste à tester.
* **microWakeWord** — moteur conçu pour ESPHome, qui tourne directement sur un microcontrôleur ESP32-S3. C'est lui qui équipe le micro-satellite Home Assistant Voice Preview Edition.
* **Porcupine (Picovoice)** — moteur commercial, très léger et précis, avec création de mots personnalisés en français depuis la console Picovoice.
* **livekit-wakeword** (LiveKit, 2026) — détection locale ; l'entraînement passe par des voix générées via un projet LiveKit Cloud.
* **sherpa-onnx KWS** (k2-fsa) — détection de mots-clés en flux, sur CPU, à vocabulaire ouvert sans entraînement.
* **Rhasspy Raven** — correspondance de gabarits : on enregistre sa propre voix.
* **Snowboy** — ancien moteur open source, abandonné : écarté d'office.

## Comparatif

| Solution                       | 100 % local                                                               | Latence                                 | Mot « Jabfy » en français          | Ressources            | Licence (code / modèle)                                                 |
| ------------------------------ | ------------------------------------------------------------------------- | --------------------------------------- | ---------------------------------- | --------------------- | ----------------------------------------------------------------------- |
| openWakeWord                   | Oui                                                                       | Temps réel, par fenêtres audio de 80 ms | À entraîner sur voix synthétiques  | Faible, CPU           | Apache 2.0 / **modèles pré-entraînés CC BY-NC-SA 4.0 (non commercial)** |
| microWakeWord                  | Oui, sur le microcontrôleur                                               | Temps réel                              | À entraîner (outillage plus lourd) | Très faible, ESP32-S3 | Apache 2.0                                                              |
| Porcupine                      | Inférence locale, mais une clé liée à un compte Picovoice est obligatoire | Temps réel                              | Oui, via la console Picovoice      | Très faible           | SDK Apache 2.0, mots personnalisés soumis aux conditions du compte      |
| Détection par silence (actuel) | Oui                                                                       | Immédiate                               | Sans objet : pas de mot            | Quasi nulle           | Code Jabfy                                                              |

Compléments du 14/12/2026, avec openWakeWord 0.6.0 pour base de comparaison (le mot d'activation visé est « Jabfy », sur la box domestique, sans GPU garanti, décrite dans la fiche [STT](stt.md)). Les chiffres viennent des éditeurs ou de bancs publics : rien n'a été rejoué par Jabfy.

| Solution                           | 100 % local                                                      | Latence / CPU                                                                                                    | Qualité annoncée                                                                                          | Français                                                  | Taille                                              | Licence                                                                                    | Utile pour Jabfy ?                                                |
| ---------------------------------- | ---------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- | --------------------------------------------------------- | --------------------------------------------------- | ------------------------------------------------------------------------------------------ | ----------------------------------------------------------------- |
| openWakeWord 0.6.0 (base)          | Oui ; entraînement par notebooks (Colab)                                      | Tranches de 80 ms ; 15 à 20 modèles sur 1 cœur de Pi 3                                                           | Objectif : moins de 0,5 fausse activation/h, moins de 5 % de ratés                                        | Non officiel, à tester                                    | ~1 à 5 Mo par mot (source tierce)                   | Apache 2.0 / modèles fournis CC BY-NC-SA                                                   | **Oui**, reste la base tant qu'aucune mesure ne la bat            |
| livekit-wakeword                   | Détection oui ; **entraînement non** (voix générées via LiveKit Cloud) | ~1 ms par pas de 80 ms sur 1 thread ; 16,5 ms de CPU par seconde d'audio contre 29,5 pour openWakeWord           | À 0,5 fausse activation/h : 89 % détectés contre 46 % pour openWakeWord (banc de l'éditeur)               | « Toute langue » annoncée, français non listé explicitement | ~7 Mo (standard), 451 Ko (micro, ESP32)             | Apache 2.0                                                                                 | **À tester** : meilleur sur le papier, mais l'entraînement passe par un cloud |
| microWakeWord (ESPHome)            | Oui                                                              | Prévu pour microcontrôleurs (TFLite Micro)                                                                       | Pas de chiffre publié                                                                                     | Non précisé ; voix de synthèse Piper                      | ~50 à 100 Ko (source tierce)                        | Apache 2.0                                                                                 | **Plus tard** : seulement si Jabfy ajoute des satellites ESP32    |
| sherpa-onnx KWS (k2-fsa)           | Oui                                                              | Flux, CPU                                                                                                        | Pas de chiffre trouvé                                                                                     | **Pas de modèle KWS français trouvé** (zh/en)             | ~3 M de paramètres (modèle zh-en)                   | Apache 2.0 (code)                                                                          | **Non pour l'instant** : vocabulaire ouvert sans entraînement, mais pas en français |
| Porcupine (Picovoice)              | Oui à l'exécution, mais clé d'accès requise                      | 0,6 % de CPU sur Pi 5 (éditeur)                                                                                  | 97 % détectés pour moins de 1 fausse alarme / 10 h (éditeur)                                              | **Oui**                                                   | —                                                   | SDK Apache 2.0, clé et mots personnalisés liés au compte                    | **Non** : payant, fermé, dépend d'une clé                         |
| Rhasspy Raven                      | Oui                                                              | Léger                                                                                                            | Pas de chiffre ; correspondance de gabarits                                                               | Oui (on enregistre sa propre voix)                        | Très faible                                         | Open source                                                                                | **Non**, sauf démo : précision limitée hors voix enregistrée      |

Chaque éditeur mesure sur son propre banc. Le banc LiveKit peut favoriser LiveKit (l'éditeur le dit) ; les chiffres Porcupine sont une moyenne sur ses mots intégrés. Aucun chiffre ne porte sur un mot français ni sur « Jabfy ».

Mesure de référence : les faux déclenchements par heure, définis dans [Performance › Wake word](../../performance/wake-word.md).

## Choix proposé

**openWakeWord pour le prototype**, avec un modèle « Jabfy » entraîné par l'équipe :

* il s'intègre directement à jabfy-stt, en Python, sur la même machine ;
* l'entraînement par voix synthétiques permettrait de produire un modèle en français sans campagne d'enregistrement, si des voix de synthèse françaises conviennent (à tester) ;
* **les modèles pré-entraînés ne peuvent pas être utilisés commercialement** (CC BY-NC-SA 4.0). Il faut entraîner notre propre modèle et vérifier la licence des données d'entraînement utilisées, qui peut elle aussi être non commerciale.

**microWakeWord pour plus tard**, si Jabfy passe sur des satellites matériels dédiés (vision « nœuds basse consommation ») : il tourne sur un composant à quelques euros, sans ordinateur.

**Porcupine est écarté** : son fonctionnement dépend d'un compte chez un fournisseur, et son offre gratuite s'est arrêtée le 30/06/2026. C'est contraire au principe de souveraineté de Jabfy.

Ce choix est proposé dans l'[ADR-0013](../../architecture/adr/0013-mot-d-activation.md).

Ce que montrent les comparaisons du 14/12/2026 :

* Garder openWakeWord comme base : local de bout en bout, gratuit, éprouvé par Home Assistant.
* Le vrai risque n'est pas la maintenance mais le **français** : aucun moteur ouvert ne livre un modèle français prêt à l'emploi. Il faudra entraîner « Jabfy » nous-mêmes.
* livekit-wakeword est le seul concurrent sérieux : compatible avec l'esprit d'openWakeWord, plus précis et moins gourmand selon son banc. Son point faible pour Jabfy : l'entraînement dépend du cloud LiveKit, contraire au « 100 % local » si on l'applique aussi à l'outillage.
* Porcupine reste écarté (voir « Choix proposé »).

## À mesurer

Même banc pour tous les moteurs :

1. entraîner « Jabfy » avec openWakeWord (voix de synthèse françaises si possible) et avec livekit-wakeword ;
2. 50 prononciations réelles par au moins 3 personnes, à 1 m et 3 m, avec et sans bruit : taux de détection ;
3. fausses activations par heure sur 2 h de télé, radio et conversation en français ;
4. CPU et RAM sur la machine cible, et délai entre la fin du mot et le déclenchement.

## Avancées récentes

* Home Assistant a fait passer la détection du mot d'activation **sur l'appareil lui-même** (ESP32-S3) avec microWakeWord, ce qui évite d'envoyer le flux audio en continu vers un serveur.
* L'entraînement sur voix synthétiques, popularisé par openWakeWord, rend la création d'un mot personnalisé accessible à une petite équipe.
* **livekit-wakeword** (LiveKit, 2026) : concurrent d'openWakeWord, annoncé plus précis et moins gourmand en CPU par son éditeur.
* **Porcupine** : fin de l'offre gratuite, voir « Choix proposé » ci-dessus.

## Sources

* [openWakeWord — README et licence des modèles (Hugging Face)](https://huggingface.co/davidscripka/openwakeword/raw/main/README.md)
* [openWakeWord sur PyPI](https://pypi.org/project/openwakeword)
* [Home Assistant — Voice chapter 7 : microWakeWord, licence Apache 2.0](https://www.home-assistant.io/blog/2024/06/26/voice-chapter-7/)
* [Home Assistant — Voice chapter 6 : wake word sur ESP32-S3](https://www.home-assistant.io/blog/2024/02/21/voice-chapter-6/)
* [ESPHome — composant Micro Wake Word](https://esphome.io/components/micro_wake_word/)
* [Picovoice — Porcupine](https://picovoice.ai/platform/porcupine) et [tarifs](https://picovoice.ai/pricing)
* [Picovoice — présentation de l'offre gratuite (mise à jour janvier 2025)](https://picovoice.ai/blog/introducing-picovoices-free-tier)
* [openWakeWord (dépôt GitHub)](https://github.com/dscripka/openWakeWord) et [son index PyPI](https://pypi.org/pypi/openwakeword/json)
* [livekit-wakeword (dépôt GitHub)](https://github.com/livekit/livekit-wakeword) et [livekit-wakeword sur PyPI](https://pypi.org/project/livekit-wakeword/)
* [microWakeWord (dépôt GitHub)](https://github.com/kahrendt/microWakeWord) et [tailles comparées (bigiron.cc)](https://www.bigiron.cc/guides/microwakeword-vs-openwakeword-custom-wake-word-tuning)
* [sherpa-onnx KWS](https://k2-fsa.github.io/sherpa/onnx/kws/index.html)
* [Porcupine (dépôt GitHub)](https://github.com/Picovoice/porcupine) ; [fin de l'offre gratuite au 30/06/2026, confirmée par Picovoice (Home Assistant Community)](https://community.home-assistant.io/t/fyi-picovoice-confirmed-free-tier-accesskeys-will-stop-working-after-june-30-2026/1012744)
* [Panorama des outils de wake word (outspoken.cloud, éditeur concurrent, à lire avec recul)](https://outspoken.cloud/blog/best-wake-word-tools)
