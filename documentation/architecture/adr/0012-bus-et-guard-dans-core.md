# ADR-0012 — Le bus et Guard tournent dans Core

| Statut  | Date       | Auteurs | Veille liée                         |
| ------- | ---------- | ------- | ----------------------------------- |
| Accepté (consigné a posteriori) | 03/12/2026 | Équipe | [jabfy-bus](../../veille/bus.md), [jabfy-core](../../veille/core.md) |

Remplace [ADR-0006 — Bus et Guard embarqués comme bibliothèques dans la V0.0.1](0006-bus-et-guard-embarques.md).

## Contexte

L'ADR-0006 embarquait le bus et Guard dans la simulation pour la V0.0.1, et laissait une question ouverte : une seconde ligne, sur la branche `core-12-bus-integration`, les embarquait dans Core. Il fallait choisir avant de tout fusionner sur `main`.

Contraintes : la règle « l'IA propose, Guard autorise, le bus exécute » ([ADR-0007](0007-ia-propose-guard-decide.md)) ne doit pas changer ; la pile tourne sur une seule box ; Core doit pouvoir agir sans client ouvert, par exemple sur un capteur de présence ou une commande vocale.

## Options étudiées

1. **Dans la simulation** (V0.0.1) — rien à refaire, mais les commandes de l'IA ne passent par le bus que si la maison virtuelle tourne, et tout serait à refaire sur du vrai matériel.
2. **Dans Core** — Core reçoit la demande, publie chaque commande sur le bus, qui la fait vérifier par Guard puis l'exécute. Marche aussi sans interface, et sur du vrai matériel.
3. **Un service séparé** — découplage maximal, mais une API de plus à sécuriser, un appel réseau par commande et une pièce de plus à déployer.

## Décision

**Le bus et Guard tournent dans le processus de Core, comme bibliothèques** (option 2), depuis la fusion de [core#13](https://github.com/jabfy-corp/jabfy-core/pull/13) le 23/11/2026. Core publie chaque commande en `command.requested` ; le moteur de vérification du bus la soumet à Guard, et l'exécution n'accepte que la commande approuvée.

Le repo jabfy-bus reste le propriétaire du **schéma de message** (`bus-message-1.0.json`) et des **adapters de protocoles**. Core l'utilise comme dépendance.

## Conséquences

- Core peut agir sans client : une demande, un capteur ou, demain, une transcription de jabfy-stt suivent le même chemin vérifié.
- Une décision de Guard reste un simple appel de fonction : pas d'API à sécuriser, pas de latence réseau.
- `POST /act` n'est plus actif. Deux chemins coexistent, `/prompt` et `/simulation/propose` : le contrat cible est à figer ([core#20](https://github.com/jabfy-corp/jabfy-core/issues/20)).
- **Core dépend du bus et de Guard** : il leur faut des versions taguées pour que Core et jabfy-deploy figent une version précise. Aujourd'hui, Core suit la branche `main` de Guard ([core#19](https://github.com/jabfy-corp/jabfy-core/pull/19)).
- La simulation garde sa propre instance du bus et de Guard pour les commandes manuelles de l'interface 3D. À terme, elle redevient une simple maison virtuelle, et ces commandes passent aussi par Core.
- La fuite de mémoire de la déduplication du bus ([Performance du bus](../../performance/bus.md)) touche maintenant Core, qui tourne en continu : sa correction devient prioritaire.
