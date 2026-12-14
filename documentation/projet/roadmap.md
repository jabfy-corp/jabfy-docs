# Roadmap et jalons

Cette page donne la vue d'ensemble des grandes étapes de développement. Chaque jalon validé devient une **milestone GitHub**, et chaque tâche une **issue** rattachée à cette milestone.

## Où en est le projet (27/10/2026, Autorisation et Voix mis à jour le 14/12/2026)

| Bloc | État |
|---|---|
| Bus JSON universel (jabfy-bus) | ✅ Sur `main` : adapters, vérification, exécution, audit, admission à usage unique, image Docker. 96 tests. |
| Raisonnement (jabfy-core) | ✅ `POST /act` sur `main`, 30 tests ; la version V0.0.1 est sur une branche |
| Autorisation (jabfy-guard) | ✅ Bibliothèque sur `main` depuis le 23/11/2026 ([guard#5](https://github.com/jabfy-corp/jabfy-guard/pull/5)) |
| Maison virtuelle 3D (jabfy-simulation) | 🟡 Fonctionnelle dans la V0.0.1, sur une branche |
| Lancement en une commande (jabfy-deploy) | 🟡 Fonctionnel dans la V0.0.1, sur une branche |
| **V0.0.1 : maison virtuelle pilotée par l'IA** | ✅ **Livrée et démontrable**, à partir de branches compatibles |
| Voix (jabfy-stt) | 🟡 Refonte en service d'écoute qui envoie le texte à Core (PR stt#9) ; mot d'activation à faire |
| Synthèse vocale (jabfy-tts) | 🟡 Bibliothèque Rust autour de Kokoro, pas encore utilisée par la voix |
| Clients (desktop, web, mobile) | ⚪ Squelettes, hors du périmètre actuel |
| Documentation | ✅ Site unique, doc de chaque composant synchronisée automatiquement, veille, architecture et premières mesures |

## Grandes étapes

| Phase | Objectif | État |
|---|---|---|
| 0 — Correctifs | CORS corrigés, fournisseur de modèle interchangeable | ✅ Terminée |
| 1 — Base du bus | Messages normalisés, vérification, exécution, audit | ✅ Terminée |
| 2 — V0.0.1 | Maison virtuelle pilotée par l'IA, en local, lancée en une commande | ✅ Livrée sur branches |
| 3 — Convergence | La V0.0.1 sur `main`, CI verte partout, un seul contrat d'API pour Core | 🔵 En cours |
| 4 — Commande vocale | « Jabfy, allume le salon » de bout en bout : wake word, transcription, Core, Guard, Bus, réponse vocale | ⚪ À venir |
| 5 — Matériel réel | Vrais appareils Zigbee via Zigbee2MQTT, sur une machine cible définie | ⚪ À venir |
| 6 — Clients et Matter | Interfaces desktop, web, mobile ; adapter Matter | ⚪ Après l'EIP si besoin |
| Plus tard — Sécurité de la mémoire de l'agent | Action 5 à faire avant d'ajouter une mémoire longue ; voir la [fiche sécurité des agents IA](../veille/etudes/securite-agents.md) (empoisonnement de mémoire, détournement du choix d'outil) | ⚪ À venir |

## Jalons proposés

À valider au RDV du 29/10, puis à créer comme milestones GitHub.

| Jalon | Contenu | Critère de fin | Date cible |
|---|---|---|---|
| J1 — V0.0.1 sur `main` | Fusion des branches V0.0.1 (core, guard, simulation, deploy), choix de l'emplacement du bus, CI de jabfy-simulation réparée | La V0.0.1 se lance depuis cinq clones de `main` | À fixer |
| J2 — Choix des modèles | Mesure du WER (STT) et des intentions (LLM) sur des jeux étendus ; machine cible définie ; actions 1 à 3 de la veille du 14/12/2026 (voir ci-dessous) | ADR « modèle par défaut » et « taille du modèle STT » acceptés | À fixer |
| J3 — Commande vocale | Wake word « Jabfy », voix branchée sur Core, réponse par Kokoro ; action 4 de la veille du 14/12/2026 (voir ci-dessous) | Une commande dite à voix haute allume une lampe de la maison virtuelle | À fixer |
| J4 — Matériel réel | Zigbee2MQTT avec une clé USB et quelques appareils | Le même scénario fonctionne sur de vrais appareils | À fixer |

## Actions issues de la veille du 14/12/2026

Chaque action vient d'une fiche de veille et se rattache à un jalon de la feuille de route. Rien n'est encore fait ni mesuré.

| # | Action | Vient de la fiche | Jalon | État |
|---|---|---|---|---|
| 1 | Mesurer les modèles locaux candidats sur les 10 consignes en français : LFM3 1.7B, Nemotron 3.5 Bolt E2B, Granite 4.2 3B, MiniCPM5 2B, puis Qwen3.5 4B et Gemma 4 E4B, avec Qwen2.5 1.5B (modèle actuel) comme référence (bonne action, JSON valide, latence CPU et GPU, taille) | [LLM local](../veille/etudes/llm-local.md) (candidats) | J2 — Choix des modèles | ⚪ À faire |
| 2 | Mesurer la transcription française sur 20 commandes domotiques enregistrées dans une vraie pièce : base actuelle (Whisper « base »), faster-whisper 1.2.1 avec VAD 6, Whisper-Large-V3-French distillé, Parakeet v3 (WER, latence médiane et p95, RAM) | [STT](../veille/etudes/stt.md) | J2 — Choix des modèles | ⚪ À faire |
| 3 | Mesurer l'effet du VAD activé par la PR stt#9 (dans jabfy-stt, le `stt.py` du 03/08/2026 n'a pas de `vad_filter` ; la refonte l'active) | [STT](../veille/etudes/stt.md) | J2 — Choix des modèles | ⚪ À faire |
| 4 | Entraîner le mot « Jabfy » en français avec openWakeWord, puis avec livekit-wakeword ; comparer sur 50 prononciations (3 personnes, 1 m et 3 m) et 2 h de bruit français (fausses activations par heure) | [Wake word](../veille/etudes/wake-word.md) | J3 — Commande vocale | ⚪ À faire |
| 5 | Guard : ajouter la règle « outil attendu pour cette intention », un test où une mémoire empoisonnée désigne un autre outil (doit être refusé), puis revoir la politique du Guard | [Guard](../veille/guard.md), [Sécurité des agents IA](../veille/etudes/securite-agents.md) | Plus tard : avant toute mémoire longue ou tout choix entre plusieurs outils | ⚪ Plus tard |

## Historique

| Date | Étape |
|---|---|
| 07/09/2026 | Client de modèle interchangeable (llama.cpp, Ollama) dans jabfy-core |
| 29/09 – 11/10/2026 | Raisonnement headless, intégration bus ↔ simulation, ligne V0.0.1 |
| 16/10/2026 | RDV de suivi : choix des objectifs EIP (1, 2, A, D) |
| 24/10/2026 | Mise en place du site de documentation |
| 26/10/2026 | V0.0.1 du bus fusionnée sur `main` (PR #6) ; documentation du bus |
| 27/10/2026 | Documentation de core, deploy, simulation, tts et voice ; veille, architecture et premières mesures de performance |
