# Reconnaissance vocale (STT)

| Statut                                                   | Suivi par | Dernière mise à jour |
| -------------------------------------------------------- | --------- | -------------------- |
| Première version : choix confirmé, mesure de WER à faire | Elias     | 14/12/2026           |

## Le problème

Transcrire en texte une demande orale en français, sur la machine, assez vite pour que la réponse paraisse immédiate, et assez juste pour que le modèle de langage comprenne l'intention. Les erreurs qui coûtent cher sont celles sur les noms de pièces et d'appareils, et sur les nombres (« mets le chauffage à 21 »).

## Situation actuelle

[jabfy-stt](../../composants/README.md) utilise **faster-whisper** avec Whisper `base`, sur CPU, quantifié en `int8`, langue forcée en français. Dans `stt.py` de la branche principale (version du 03/08/2026), faster-whisper tourne sans `vad_filter` : le détecteur de parole de faster-whisper n'est donc pas activé. La refonte en démon d'écoute (PR stt#9, ouverte, non fusionnée) l'active (`vad_filter=True`) et fixe faster-whisper 1.2.1.

## Les solutions existantes

* **Whisper (OpenAI)** — modèle de référence, multilingue (99 langues), en plusieurs tailles : `tiny` (39 M de paramètres), `base` (74 M), `small` (244 M), `medium` (769 M), `large-v3` (1,55 Md) et `turbo` (809 M, presque aussi précis que `large-v3` mais bien plus rapide).
* **faster-whisper** — réimplémentation de Whisper sur CTranslate2 : mêmes modèles et même précision, jusqu'à 4 fois plus rapide, et moins de mémoire grâce à la quantification `int8`.
* **whisper.cpp** — Whisper en C/C++, optimisé pour le CPU et l'embarqué.
* **Vosk** — moteur basé sur Kaldi, très léger, avec reconnaissance en flux (le texte arrive pendant que l'on parle).
* **Parakeet TDT 0.6B v3 (NVIDIA)** — modèle récent pour 25 langues européennes dont le français, très rapide sur GPU NVIDIA.
* **Voxtral (Mistral AI)** — modèles de transcription récents, à l'aise en français, mais plus lourds (3 milliards de paramètres pour le plus petit).

## Comparatif

| Solution                       | 100 % local | Latence                                  | Qualité en français                       | Mémoire                                     | Licence             |
| ------------------------------ | ----------- | ---------------------------------------- | ----------------------------------------- | ------------------------------------------- | ------------------- |
| faster-whisper `base` (actuel) | Oui         | Faible sur CPU                           | Correcte, nettement en dessous de `small` | \~1 Go                                      | MIT (code et poids) |
| faster-whisper `small`         | Oui         | Moyenne sur CPU                          | Bonne                                     | \~2 Go                                      | MIT                 |
| faster-whisper `turbo`         | Oui         | Élevée sur CPU, faible sur GPU           | Très bonne                                | \~6 Go                                      | MIT                 |
| whisper.cpp                    | Oui         | Faible à moyenne sur CPU selon la taille | Identique à Whisper (mêmes poids)         | Selon la taille, réduite par quantification | MIT                 |
| Vosk, grand modèle français    | Oui         | Faible, en flux                          | WER 14,7 % sur Common Voice               | 1,4 Go                                      | Apache 2.0          |
| Vosk, petit modèle français    | Oui         | Très faible, en flux                     | WER 24 % sur Common Voice                 | 41 Mo                                       | Apache 2.0          |
| Parakeet TDT 0.6B v3           | Oui         | Très faible sur GPU NVIDIA               | Bonne (25 langues européennes)            | GPU NVIDIA recommandé ; CPU possible, à mesurer | CC BY 4.0           |
| Voxtral Mini                   | Oui         | Élevée sans GPU                          | Très bonne en français                    | GPU recommandé (3 Md de paramètres)          | Apache 2.0          |

**Moteurs plus récents, WER annoncés** (compléments du 14/12/2026). Version de référence pour la comparaison : faster-whisper 1.1.1 avec Silero VAD v5 (01/01/2025) ; les chiffres de qualité viennent des éditeurs ou de classements publics, rien n'a été rejoué par Jabfy.

| Moteur                                                       | 100 % local                                          | Latence                                                          | Qualité en français (WER annoncé)                                                                                     | Mémoire / taille                              | Licence                         |
| ------------------------------------------------------------ | ---------------------------------------------------- | ---------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- | --------------------------------------------- | ------------------------------- |
| faster-whisper + Whisper `large-v3` (modèle de référence des WER publiés) | Oui                                  | À mesurer ; pas de streaming (fenêtre de 30 s)                   | ~7,8 % en moyenne sur phrases courtes (fiche distil-large-v3-fr) ; FLEURS ~5 %, Common Voice ~13 % (tableau Illuin)    | 1,55 Md de paramètres ; ~2,9 Go en `int8`     | MIT (code et poids) |
| faster-whisper 1.2.1, même modèle                            | Oui                                                  | À mesurer (VAD v6 aussi rapide selon l'éditeur)                  | Identique (même modèle) ; seul le découpage parole/silence change                                                     | Identique                                     | MIT                             |
| Whisper-Large-V3-French (bofenghuang), affiné en français    | Oui, format faster-whisper fourni                    | À mesurer ; versions distillées (2 à 16 couches de décodeur) plus rapides | Common Voice 13 : 7,28 % ; MLS : 3,98 %                                                                  | 1,55 Md (moins pour les distillées)           | MIT                             |
| Parakeet TDT 0.6B v3 (NVIDIA, 14/08/2025)                    | Oui sur GPU NVIDIA (recommandé) ; CPU possible, à mesurer | À mesurer ; pas de streaming                                  | FLEURS 5,15 % ; MLS 4,97 % ; CoVoST 6,05 % ; 5,38 % au classement Open ASR                                            | 0,6 Md                                        | CC BY 4.0                       |
| Kyutai STT 1B en_fr                                          | Oui                                                  | Streaming, 0,5 s de délai                                        | Pas de chiffre FR trouvé                                                                                              | 1 Md ; GPU ou Apple Silicon                   | CC BY 4.0                       |
| Cohere Transcribe                                            | Oui                                                  | À mesurer ; pas de streaming                                     | 4,02 % FR au classement Open ASR                                                                                      | 2 Md ; GPU, sherpa-onnx                       | Apache 2.0                      |

Ces WER ne sont pas sur les mêmes jeux de test ni avec la même normalisation (ponctuation, casse) : ils donnent un ordre de grandeur, pas un classement. Aucun ne porte sur des commandes domotiques courtes, ni sur le modèle `base` utilisé aujourd'hui.

Mémoire : ordres de grandeur publiés par OpenAI pour Whisper, et par Alpha Cephei pour Vosk. Les WER Vosk sont ceux publiés par Alpha Cephei ; ceux de Jabfy, sur nos propres phrases de commande, restent à mesurer : voir [Performance › WER](../../performance/stt-wer.md).

## Choix retenu

**faster-whisper**, déjà en place dans jabfy-stt, est confirmé :

* même qualité que Whisper, plus rapide et plus léger, et licence MIT pour le code comme pour les poids ;
* fonctionne sans GPU, ce qui correspond à la cible « box domestique ».

Une décision reste à prendre sur **la taille du modèle** : `base` est rapide mais fait plus d'erreurs ; `small` est probablement le bon compromis sur CPU. Elle sera tranchée par la mesure du WER sur notre jeu de phrases.

Ce que montrent les compléments du 14/12/2026 :

* Passer de la version de référence 1.1.1 à la 1.2.1 de faster-whisper : risque faible (pas de rupture d'API annoncée), gain possible seulement si le VAD est activé, ce qui n'est pas le cas dans `stt.py` de la branche principale (la PR stt#9, ouverte, l'active).
* La vraie question n'est pas la version du moteur mais le modèle : un Whisper affiné en français (même moteur, remplacement direct) ou Parakeet v3 (moteur différent) sont les deux pistes pour améliorer le WER français ; leur écart avec `large-v3` brut reste à mesurer sur des phrases Jabfy.
* Kyutai STT fonctionne en streaming en français, mais demande un GPU ; aucun chiffre de qualité en français n'est publié.

Solutions écartées pour l'instant :

* **Vosk** : plus léger et en flux, mais sensiblement moins précis. À garder en réserve pour un satellite très peu puissant.
* **Voxtral** : très bon, mais pensé pour un GPU, que la cible n'aura pas forcément. À suivre. Parakeet v3, lui aussi pensé pour un GPU, reste candidat au banc (voir plus bas).
* **Whisper d'origine (openai-whisper)** : même précision que faster-whisper, mais plus lent.

## À mesurer

Même banc pour tous, CPU seul puis GPU :

1. 20 commandes domotiques en français, enregistrées dans une vraie pièce, avec et sans bruit de fond : WER et « bonne commande comprise » ;
2. latence de la fin de parole au texte (médiane et p95) ;
3. VAD v5 contre v6 : faux départs sur 10 minutes de télé ou de musique sans commande ;
4. RAM au repos et en charge ;
5. candidats dans l'ordre : modèle Whisper `base` actuel, modèle Whisper `base` en faster-whisper 1.2.1 avec VAD, Whisper-Large-V3-French distillé, Parakeet v3.

## Avancées récentes

* **faster-whisper 1.2.1** (31/10/2025, MIT) : dernière version publiée au 14/12/2026, rien de plus récent sur PyPI. Par rapport à la version de référence (1.1.1, 01/01/2025) :

| Point                      | Référence : 1.1.1 (01/01/2025)                                           | 1.2.0 (06/08/2025)                                                                     | 1.2.1 (31/10/2025)                                                                       |
| -------------------------- | ------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| Détecteur de parole (VAD)  | Silero v5                                                           | Silero v5                                                                              | **Silero v6**                                                                            |
| Modèles reconnus           | `large-v3`, `large-v3-turbo` (depuis 1.1.0)                         | + `distil-large-v3.5` (modèle anglais : sans intérêt pour Jabfy)                       | Idem                                                                                     |
| Mode batch                 | Batch 4 fois plus rapide (depuis 1.1.0), correctif mémoire du VAD   | Silence retiré en batch, index de morceaux corrigé                                     | Fusion seulement sans `clip_timestamps`, plus de jetons « nocaptions » parasites         |
| Téléchargement             | Hub HF                                                              | Révision précise, modèles privés                                                       | Relance confiée à huggingface_hub                                                        |
| API publique               | —                                                                   | Pas de rupture annoncée                                                                | Pas de rupture annoncée                                                                  |

Pour un usage simple (une phrase, pas de batch), le seul changement de fond est le VAD. Il ne joue que si `vad_filter=True` est passé à `transcribe`, ce que `stt.py` de la branche principale ne fait pas (la PR stt#9, ouverte, le fait dans `sttd/engine.py`).

* **Silero VAD v6 face à v5** (chiffres de l'éditeur, article du 26/08/2025) :

| Critère                                      | v5                                                  | v6                           |
| -------------------------------------------- | --------------------------------------------------- | ---------------------------- |
| Erreurs totales (validation multi-domaines)  | Référence                                           | −11 %                        |
| Erreurs sur audio bruité                     | Référence                                           | −16 %                        |
| Bruit pur ESC-50 (précision)                 | 0,61                                                | 0,65                         |
| Bruit privé Silero (précision)               | 0,44                                                | 0,53                         |
| Taille / vitesse                             | ~2 Mo, moins de 1 ms par morceau de 30 ms sur 1 thread CPU | Inchangé selon l'éditeur |
| Licence                                      | MIT                                                 | MIT                          |

  Un portage tiers (MLX) trouve qualité et latence « essentiellement équivalentes » sur des réunions en anglais : le gain annoncé porte surtout sur le bruit. Pour un assistant vocal dans une pièce (télé, cuisine), l'effet attendu est moins de faux départs ; c'est une hypothèse, à mesurer.

* **Whisper `large-v3-turbo`** (fin 2024) : qualité proche de `large-v3` pour une fraction du temps de calcul.
* **Parakeet TDT 0.6B v3** (2025) : NVIDIA étend à 25 langues européennes, dont le français, un modèle auparavant anglais.
* **Voxtral** (2025) : Mistral AI publie sous licence Apache 2.0 des modèles de transcription à l'aise en français.

## Sources

* [OpenAI Whisper — tailles et mémoire des modèles](https://github.com/openai/whisper)
* [faster-whisper (SYSTRAN)](https://github.com/SYSTRAN/faster-whisper)
* [whisper.cpp](https://github.com/ggml-org/whisper.cpp)
* [Vosk — catalogue des modèles et WER](https://alphacephei.com/vosk/models)
* [NVIDIA Parakeet TDT 0.6B v3 — fiche du modèle](https://catalog.ngc.nvidia.com/orgs/nvidia/-/collections/parakeet-tdt-0.6b/)
* [Voxtral vs Whisper 2026 (comparatif tiers)](https://weesperneonflow.ai/en/blog/2026-03-31-voxtral-whisper-open-source-speech-models-comparison-2026/)
* [Best open source speech-to-text models in 2026 (comparatif tiers)](https://northflank.com/blog/best-open-source-speech-to-text-stt-model-in-2026-benchmarks)
* [faster-whisper — versions publiées](https://github.com/SYSTRAN/faster-whisper/releases) et [index PyPI](https://pypi.org/pypi/faster-whisper/json)
* Silero VAD v6 : [article de l'éditeur (Habr)](https://habr.com/en/articles/940750), [dépôt silero-vad](https://github.com/snakers4/silero-vad), [portage MLX](https://huggingface.co/mlx-community/silero-vad-v6)
* [Parakeet TDT 0.6B v3 (Hugging Face)](https://huggingface.co/nvidia/parakeet-tdt-0.6b-v3)
* Whisper en français : [whisper-large-v3-french (bofenghuang)](https://huggingface.co/bofenghuang/whisper-large-v3-french), [distil-large-v3-fr](https://huggingface.co/eustlb/distil-large-v3-fr), [whisper-large-v3-french-illuin](https://huggingface.co/BrunoHays/whisper-large-v3-french-illuin)
* [Panorama et classement Open ASR (05/11/2026, mis à jour le 08/12/2026)](https://micdrop.dev/blog/top-open-source-speech-to-text-models)
