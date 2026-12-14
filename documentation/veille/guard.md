# jabfy-guard

| Responsables | Code                                                                       | Mise à jour |
| ------------ | -------------------------------------------------------------------------- | ----------- |
| Loan, Joan   | Python 3.11 ; bibliothèque sur `main` depuis le 23/11/2026 ([guard#5](https://github.com/jabfy-corp/jabfy-guard/pull/5)), embarquée dans Core | 14/12/2026  |

> Raisons reconstituées à partir du code, des ADR et des mesures. À confirmer par les responsables.

## Le problème constaté

* **Le modèle peut proposer une action que personne n'a demandée** : c'est arrivé lors de nos mesures ([Intentions](../performance/intentions.md)).
* **Une consigne peut être piégée** (injection de prompt) : un texte lu par le modèle peut le pousser à ouvrir une porte ou désarmer une alarme.
* **Toutes les actions n'ont pas le même risque** : allumer une lampe n'est pas déverrouiller la porte d'entrée.

## Les technologies et pourquoi

| Besoin              | Choix                                                                                                              | Pourquoi                                                                                                                                                          | Écarté                                        |
| ------------------- | ------------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------- |
| Décider             | Règles déterministes en Python, refus par défaut ([ADR-0007](../architecture/adr/0007-ia-propose-guard-decide.md)) | Même entrée, même décision : testable, explicable. Un niveau de risque par action et par type d'appareil, des bornes sur les paramètres, des limites de fréquence | Voir le comparatif ci-dessous                 |
| Décrire les données | Pydantic, seule dépendance                                                                                         | Valide la commande et le contexte avant toute règle ; aucun serveur, réseau ou modèle nécessaire                                                                  | —                                             |
| Brancher Guard      | Bibliothèque appelée par le bus (`authorizer`)                                                                     | Pas de service de plus, pas d'appel réseau sur le chemin critique ([ADR-0006](../architecture/adr/0006-bus-et-guard-embarques.md))                                | Service séparé : latence et une panne de plus |

**Les solutions existantes :**

| Solution                                                                                                                                                               | Principe                                                                  | Pour Jabfy                                                                                      |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| Règles maison (choix actuel)                                                                                                                                           | Code Python, catalogue de risques, politiques en JSON                     | Simple, sans dépendance. Il faut écrire et tester nous-mêmes chaque règle                       |
| [Open Policy Agent](https://www.openpolicyagent.org/)                                                                                                                  | Moteur de politiques standard, langage Rego                               | Éprouvé, mais un service en Go et un langage de plus                                            |
| [Cedar](https://www.cedarpolicy.com/)                                                                                                                                  | Langage de permissions d'AWS, vérifiable formellement                     | Rigoureux, mais écrit en Rust, sans bibliothèque Python officielle                              |
| [Casbin](https://casbin.org/)                                                                                                                                          | Bibliothèque de contrôle d'accès par rôles ou attributs, existe en Python | Bon pour « qui peut faire quoi », pas pour les bornes de paramètres et les limites de fréquence |
| Modèle de modération ([Llama Guard](https://github.com/meta-llama/PurpleLlama)), règles de conversation ([NeMo Guardrails](https://github.com/NVIDIA/NeMo-Guardrails)) | Un modèle juge le texte                                                   | Filtre les contenus, mais sa décision est probabiliste : il peut se tromper ou être trompé      |

## Ce que la veille change

* **Deux approches à comparer, à la demande du mentor** : les règles déterministes maintenant, un modèle fine-tuné en Tek5. Le modèle ne pourra que s'ajouter aux règles (refuser plus), jamais les contourner.
* **La bibliothèque est sur `main` depuis le 23/11** et Core l'embarque, figée sur sa branche `main` ([core#19](https://github.com/jabfy-corp/jabfy-core/pull/19)). Prochaine étape : une version taguée, pour que Core et Deploy figent une version précise.
* **Limite connue : le Guard vérifie l'action, pas l'outil** (veille du 14/12). Il contrôle l'action demandée (liste blanche, refus par défaut), mais pas l'outil que l'agent a choisi pour la produire. Si l'IA est trompée (faux souvenir, nom d'appareil piégé) et appelle un outil que le Guard autorise pour cette action, rien ne le signale.
* **État aujourd'hui** : faiblesse de conception à anticiper, pas un trou actuel. Elle n'est pas exploitable par l'attaque MemMorph (empoisonnement de mémoire qui fait choisir un autre outil, arXiv 2605.26154) tant que jabfy-core n'a ni mémoire longue ni choix entre plusieurs outils ; aucun test ne la couvre encore.
* **Proposition (à valider en équipe)** : à traiter avant d'ajouter une mémoire longue ou plusieurs outils : (1) règle « outil attendu pour cette intention » dans le Guard ; (2) test où une mémoire empoisonnée désigne un autre outil, qui doit être refusé ; (3) revue de la politique du Guard. Suivi dans la [feuille de route](../projet/roadmap.md) (étape « Sécurité de la mémoire de l'agent »). Détail et références, dont l'édition 2026 de l'OWASP LLM Top 10 (03/08/2026, LLM03 Excessive Agency) : [Sécurité des agents IA](etudes/securite-agents.md).

## Sources

* [OWASP Top 10 pour les applications LLM : injection de prompt, actions excessives](https://genai.owasp.org/llm-top-10/)
* [Sécurité des agents IA : MemMorph et OWASP 2026](etudes/securite-agents.md)
* Les liens du tableau ci-dessus
