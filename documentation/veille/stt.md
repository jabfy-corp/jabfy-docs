# jabfy-stt

| Responsable | Code | Mise à jour |
| ----------- | ---- | ----------- |
| Elias | Python ; ancien code sur `main`, refonte en service d'écoute dans la PR [stt#9](https://github.com/jabfy-corp/jabfy-stt/pull/9) (Eloi) | 14/12/2026 |

> Anciennement jabfy-voice, renommé le 01/12/2026. Raisons reconstituées à partir du code, des ADR et des mesures. À confirmer par le responsable.

## Le problème constaté

* **Comprendre le français parlé, sur la machine**, assez vite pour une conversation.
* **Savoir quand l'utilisateur parle à Jabfy** : il n'y a pas encore de mot d'activation, donc le bruit et les conversations partent en transcription, puis vers Core.
* **Savoir quand il a fini de parler** : la fin de phrase est détectée avec un seuil de volume. Un bruit de fond prolonge l'écoute, une voix faible la coupe.
* **Ne pas envoyer n'importe quoi à Core** : avec la langue forcée en français, une phrase en anglais donne un texte faux mais plausible, qui peut déclencher une commande.

## Les technologies et pourquoi

| Besoin | Choix | Pourquoi | Écarté |
| --- | --- | --- | --- |
| Rôle du service | Écoute seule : micro, détection de la parole, transcription, puis envoi du texte à Core (PR stt#9) | Le modèle de langage et la voix appartiennent à Core et à jabfy-tts ; toute action passe par Guard et le bus | Ancienne boucle complète (micro, Ollama, voix) : contournait Core |
| Voix vers texte | faster-whisper, modèle `base` sur CPU, filtre de parole Silero absent de la branche principale, activé dans la PR stt#9 ouverte ([ADR-0008](../architecture/adr/0008-faster-whisper.md)) | Whisper est le meilleur modèle libre en français ; cette version est jusqu'à 4 fois plus rapide que l'originale, pour la même qualité | Vosk : léger mais moins précis. Whisper original : plus lent. API cloud : contraire au 100 % local |
| Micro | `sounddevice` et `numpy` (PR stt#9) | Remplace PyAudio et `audioop`, supprimé de Python 3.13 | PyAudio et `audioop` : ne tournent plus sous Python 3.13 |
| Fin de parole | Seuil de volume et durée de silence, réglables par variables d'environnement | Simple et testable sans micro | Voir « Ce que la veille change » |
| Mot d'activation | Aucun pour l'instant ([stt#10](https://github.com/jabfy-corp/jabfy-stt/issues/10)) | — | Proposé : openWakeWord, avec un modèle « Jabfy » entraîné par l'équipe ([Wake word](etudes/wake-word.md)) |
| Suivi | Petite page web Flask (`GET /state`) | Une page de suivi, vite écrite | Les autres API Python sont en FastAPI ([ADR-0002](../architecture/adr/0002-fastapi.md)) : à aligner |

## Ce que la veille change

* **La refonte corrige deux problèmes relevés le 18/11** : `audioop` disparaît, et la voix ne parle plus directement à Ollama.
* **Le mot d'activation reste le premier manque** ([stt#10](https://github.com/jabfy-corp/jabfy-stt/issues/10)) : sans lui, tout son au-dessus du seuil part vers Core.
* **Un seuil de confiance est prévu** ([stt#12](https://github.com/jabfy-corp/jabfy-stt/issues/12)) : faster-whisper donne une confiance par segment (`avg_logprob`, `no_speech_prob`), qui permet d'écarter une phrase mal comprise ou dans une autre langue.
* **La taille du modèle reste à choisir sur mesure** : enregistrer les phrases de test, puis comparer `base` et `small` en taux d'erreur et en temps ([stt#11](https://github.com/jabfy-corp/jabfy-stt/issues/11), [STT](etudes/stt.md)).

## Sources

* [faster-whisper](https://github.com/SYSTRAN/faster-whisper), [Silero VAD](https://github.com/snakers4/silero-vad), [python-sounddevice](https://python-sounddevice.readthedocs.io/)
* [PEP 594 : suppression de modules dont `audioop`](https://peps.python.org/pep-0594/)
* Études détaillées : [STT](etudes/stt.md), [Wake word](etudes/wake-word.md)
