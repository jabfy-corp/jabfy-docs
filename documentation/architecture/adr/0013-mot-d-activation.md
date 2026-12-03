# ADR-0013 — openWakeWord pour le mot d'activation

| Statut  | Date       | Auteurs | Veille liée                         |
| ------- | ---------- | ------- | ----------------------------------- |
| Proposé (à valider le 10/12/2026) | 03/12/2026 | Elias | [Wake word](../../veille/etudes/wake-word.md) |

## Contexte

jabfy-stt n'a pas de mot d'activation : tout son au-dessus d'un seuil de volume part en transcription, puis vers Core. Les conversations et le bruit de fond peuvent donc devenir des commandes. Le parcours cible commence par « Jabfy » ([Flux d'une demande](../flux.md)), et l'issue [stt#10](https://github.com/jabfy-corp/jabfy-stt/issues/10) attend ce choix.

Contraintes : 100 % local, sur CPU, à côté du modèle de langage ; un mot en français que personne ne propose tout fait ; un usage commercial possible plus tard.

## Options étudiées

1. **openWakeWord** — bibliothèque Python, sur CPU, utilisée par Home Assistant. Un modèle personnalisé s'entraîne sur des voix synthétiques, sans campagne d'enregistrement. Code sous Apache 2.0, mais **modèles pré-entraînés sous CC BY-NC-SA 4.0** (non commercial).
2. **microWakeWord** — tourne directement sur un microcontrôleur ESP32-S3. Très économe, mais outillage plus lourd, et pensé pour des satellites matériels que Jabfy n'a pas encore.
3. **Porcupine (Picovoice)** — léger et précis, mots personnalisés en français, mais une clé liée à un compte chez le fournisseur est obligatoire, et les conditions de l'offre gratuite sont floues.
4. **Garder la détection par volume** — rien à faire, mais le problème reste entier.

## Décision proposée

**openWakeWord pour le prototype, avec un modèle « Jabfy » entraîné par l'équipe sur des voix synthétiques.** Il s'intègre directement à jabfy-stt (Python, même machine) et ne dépend d'aucun compte.

**microWakeWord plus tard**, si Jabfy passe sur des satellites matériels. **Porcupine est écarté** : il dépend d'un compte chez un fournisseur, contraire au principe de souveraineté de Jabfy.

## Conséquences

- **Ne pas utiliser les modèles pré-entraînés d'openWakeWord** (non commerciaux) : entraîner le nôtre, et vérifier aussi la licence des données d'entraînement.
- Mesurer les faux déclenchements par heure et le taux de détection ([Performance › Wake word](../../performance/wake-word.md)) avant de valider le modèle.
- jabfy-stt n'enregistre une phrase qu'après le mot d'activation ; la détection par volume ne sert plus qu'à repérer la fin de la phrase.
