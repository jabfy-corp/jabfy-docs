# Sécurité des agents IA

| Statut                                                | Suivi par | Dernière mise à jour |
| ----------------------------------------------------- | --------- | -------------------- |
| Première version : choix proposé, à valider en équipe | Joan      | 14/12/2026           |

## Le problème

Jabfy laisse une IA proposer des actions domotiques, et le Guard (règles fixes, refus par défaut) décide. Question : que se passe-t-il si l'IA est trompée avant de proposer ? Le Guard valide l'action, pas le choix de l'outil qui l'a produite. Aujourd'hui jabfy-core n'a pas de mémoire longue d'agent (aucun checkpoint ni mémoire dans le code Python de la branche principale) : le risque décrit ci-dessous est futur.

## Situation actuelle

* Principe « l'IA propose, le Guard décide » ([ADR-0007](../../architecture/adr/0007-ia-propose-guard-decide.md)) : une action refusée par le Guard n'est pas exécutée, même si l'IA est trompée.
* Risque futur, dès qu'une mémoire ou un choix entre plusieurs outils sera ajouté : une fausse information en mémoire pourrait pousser l'IA à appeler le mauvais outil ; si le Guard autorise cet outil pour cette action, rien ne le signalerait. Ce n'est pas un trou actuel et rien n'est mesuré.

## Les solutions existantes

| Piste                                   | Idée                                                                       | Limite                                                                                                                |
| --------------------------------------- | -------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| Règles déterministes (Guard actuel)     | Liste d'actions autorisées, refus par défaut                               | Ne regarde pas quel outil a été choisi                                                                                |
| Contrôle de l'outil appelé (proposition) | Le Guard vérifie aussi que l'outil est celui attendu pour cette intention  | À concevoir et à tester                                                                                               |
| Intégrité de la mémoire                 | Marquer l'origine des souvenirs, refuser ceux d'une source non fiable      | Les auteurs de MemMorph appellent à ce type de garantie ; pas de solution toute faite vérifiée                        |
| Confirmation humaine                    | Demander à l'utilisateur pour les actions sensibles                        | Alourdit l'usage vocal                                                                                                |

## Comparatif

| Solution                    | 100 % local | Latence     | Qualité en français | RAM                  | Licence     |
| --------------------------- | ----------- | ----------- | ------------------- | -------------------- | ----------- |
| Guard seul                  | Oui         | Négligeable | Sans objet          | Négligeable          | Code maison |
| Guard + contrôle de l'outil | Oui         | À mesurer   | Sans objet          | Négligeable (règles) | Code maison |
| Intégrité de la mémoire     | Oui         | À mesurer   | Sans objet          | À mesurer            | Code maison |

## Choix proposé

**Garder le Guard actuel.** Avant d'ajouter une mémoire ou un choix entre plusieurs outils, prévoir une règle de plus : « vérifier l'outil appelé, pas seulement l'action autorisée ». Test à écrire à ce moment-là : une mémoire empoisonnée qui désigne un outil différent doit être refusée. C'est une proposition, pas encore testée, pour un risque futur.

Avant que Jabfy ait une mémoire longue ou le choix entre plusieurs outils :

1. écrire un test qui vérifie que l'outil appelé est celui attendu pour une consigne donnée (nom d'appareil piégé, faux souvenir) ;
2. relire MemMorph et ses défenses ;
3. revoir la politique du [Guard](../guard.md).

## Avancées récentes

* **MemMorph** (arXiv 2605.26154, 24/05/2026, Zhang, Zheng et al.) : en insérant quelques faux enregistrements imitant des faits techniques, rapports d'incident ou politiques dans la mémoire longue d'un agent, l'attaquant fait choisir son outil à l'agent, sans modifier la description des outils. Jusqu'à 85,9 % de réussite avec 3 enregistrements, sur 3 benchmarks, 10 modèles et 3 modules de mémoire ; résiste à 3 défenses. Les auteurs demandent des garanties d'intégrité de la mémoire.
* **OWASP Top 10 for LLM Applications** : édition 2026 publiée le 03/08/2026. Numéros 2026 relevés sur la page officielle (14/12/2026) : LLM01 Prompt Injection, LLM03 Excessive Agency (autonomie excessive), LLM05 Data and Model Poisoning. L'édition 2025 numérotait LLM01 Prompt Injection, LLM04 Data and Model Poisoning, LLM06 Excessive Agency : Excessive Agency et Data and Model Poisoning ont donc changé de numéro.

## Sources

* [MemMorph (arXiv 2605.26154)](https://arxiv.org/abs/2605.26154)
* [OWASP Top 10 for LLM Applications 2026](https://genai.owasp.org/top-10-for-llm-applications-2026/) et [page de la publication](https://genai.owasp.org/resource/owasp-genai-llm-top-10-2026/)
* [Help Net Security — synthèse de l'édition 2026 OWASP](https://www.helpnetsecurity.com/2026/08/06/owasp-2026-llm-top-10-released/)
* [OWASP Top 10 for LLM Applications, édition 2025](https://genai.owasp.org/llm-top-10/)
