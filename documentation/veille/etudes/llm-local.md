# LLM local

| Statut                                                            | Suivi par | Dernière mise à jour |
| ----------------------------------------------------------------- | --------- | -------------------- |
| Première version : moteur confirmé, modèle à trancher sur mesures | Joan      | 14/12/2026           |

## Le problème

Transformer une demande en français et l'état des appareils en une **proposition d'action JSON valide**, sur une machine domestique, en quelques secondes au plus. Le modèle ne pilote jamais rien lui-même : il propose, et une vérification déterministe décide. Trois exigences en découlent :

* **comprendre l'intention**, y compris implicite (« j'ai froid » → chauffage) ;
* **ne rien inventer** : pas d'action quand la demande n'en appelle aucune ;
* **produire un JSON exploitable à chaque fois**.

## Situation actuelle

* [jabfy-core](../../composants/README.md) passe par une **API compatible OpenAI** : il fonctionne avec llama.cpp comme avec Ollama, et extrait le JSON de la réponse avant vérification.
* [jabfy-deploy](../../composants/README.md) fournit **Ollama**, avec `qwen2.5:1.5b` par défaut.
* [jabfy-stt](../../composants/README.md) utilise `llama3.2` via Ollama.
* Limite connue : les modèles « raisonneurs » qui répondent dans un champ de réflexion séparé laissent la réponse vide, et la proposition est rejetée.

## Les solutions existantes

**Moteurs d'inférence**

* **Ollama** — installation simple, catalogue de modèles, API compatible OpenAI, et sorties structurées par schéma JSON depuis décembre 2024.
* **llama.cpp** — le moteur sous-jacent d'Ollama, utilisable directement ; le plus de contrôle, avec des grammaires pour contraindre la sortie.

**Petits modèles ouverts** (moins de 10 milliards de paramètres)

* **Qwen2.5 1.5B** (Alibaba) — le modèle par défaut de la V0.0.1.
* **Llama 3.2 3B** (Meta).
* **Ministral 3 8B** (Mistral AI, décembre 2025) — conçu pour l'embarqué, multilingue dont le français.
* **Qwen3.5 4B et 9B** (mars 2026), **Gemma 4 E4B** (Google, avril 2026) — génération récente, avec appel de fonctions natif.

**Candidats parus depuis fin août 2026, à mesurer** (toutes les mesures citées sont des chiffres d'éditeur, non rejouées par Jabfy)

* **LFM3 1.7B** (Liquid AI, octobre 2026) — 1,7 milliard de paramètres, français listé parmi 16 langues, appel d'outils, IFEval 96,7 et BFCL v4 71,4 annoncés par l'éditeur ; environ 1 Go en 4 bits. Licence des poids : LFM Open License v1.0 (non OSI), détaillée sous le comparatif.
* **Nemotron 3.5 Bolt E2B** (NVIDIA, 2026) — dérivé de Gemma 4 E2B (5 milliards avec les tables d'embeddings, 2 effectifs), français listé, appel d'outils natif, BFCL v3 62,3 annoncé ; GGUF Q4\_K\_M de 4,1 Go. Poids sous OpenMDW-1.1.
* **MiniCPM5 2B** (OpenBMB, 7 septembre 2026) — 2,5 milliards denses, Apache 2.0, BFCL v4 66,6 et IFEval 86,7 annoncés ; **anglais et chinois seulement** sur la fiche : le français n'est pas listé.
* **Granite 4.2 3B** (IBM, 25 août 2026) — 3 milliards denses, Apache 2.0, français testé en dialogue, BFCL v4 52,41 annoncé (fiche Hugging Face, sortie du 25/08/2026) ; disponible dans Ollama (`granite4.2:3b-q4_0`, 2,1 Go, Apache 2.0).

Vus et mis de côté pour l'instant : Nanbeige4.3-3B (anglais/chinois, architecture « en boucle » absente de llama.cpp standard, réflexion par défaut, 121 000 tokens de sortie par tâche chez Artificial Analysis), MiniCPM5 15B-A2.5B (anglais/chinois, environ 9 Go en Q4 (estimation) ; le GGUF le plus compact exige llama.cpp-omni), K2 Horizon 3.7B (fiche en anglais, réflexion non désactivable).

## Comparatif

Mesures Jabfy du 27/10/2026, avec le prompt et le parseur de jabfy-core, sur 10 consignes en français (voir [Performance › Intentions](../../performance/intentions.md)). Machine de développement : i7-13700HX, RTX 5060 8 Go, Ollama 0.17.7, quantification Q4\_K\_M.

| Modèle                   | 100 % local | Latence médiane GPU | Latence médiane CPU seul | Bonne action | JSON valide | Taille | Licence (code / modèle)               |
| ------------------------ | ----------- | ------------------- | ------------------------ | ------------ | ----------- | ------ | ------------------------------------- |
| Llama 3.2 3B             | Oui         | 0,33 s              | 1,13 s                   | 8/10         | 10/10       | 2,0 Go | Llama 3.2 Community License (non OSI) |
| Ministral 3 8B           | Oui         | 1,08 s              | 3,55 s                   | **10/10**    | 10/10       | 6,0 Go | Apache 2.0                            |
| Qwen2.5 1.5B (V0.0.1)    | Oui         | À mesurer           | À mesurer                | À mesurer    | À mesurer   | \~1 Go | Apache 2.0                            |
| Qwen3.5 4B / Gemma 4 E4B | Oui         | À mesurer           | À mesurer                | À mesurer    | À mesurer   | \~3 Go | Apache 2.0                            |
| LFM3 1.7B                | Oui         | À mesurer           | À mesurer                | À mesurer    | À mesurer   | \~1 Go (4 bits, éditeur) | — / LFM Open License v1.0 (non OSI) |
| Nemotron 3.5 Bolt E2B    | Oui         | À mesurer           | À mesurer                | À mesurer    | À mesurer   | 4,1 Go (fichier Q4\_K\_M) | — / OpenMDW-1.1 |
| MiniCPM5 2B              | Oui         | À mesurer           | À mesurer                | À mesurer    | À mesurer   | \~2 Go (estimation) | Apache 2.0 / Apache 2.0 |
| Granite 4.2 3B           | Oui         | À mesurer           | À mesurer                | À mesurer    | À mesurer   | 2,1 Go (Ollama Q4\_0) | Apache 2.0 / Apache 2.0 |
| Nanbeige4.3-3B           | Oui, avec fork llama.cpp | À mesurer | À mesurer              | À mesurer    | À mesurer   | \~2,5 Go (estimation) | — / Apache 2.0 |
| MiniCPM5 15B-A2.5B       | Oui (GGUF compact : llama.cpp-omni) | À mesurer | À mesurer               | À mesurer    | À mesurer   | \~9 Go (estimation) | Apache 2.0 / Apache 2.0 |

Les lignes « À mesurer » se remplissent avec le banc de cette étude (10 consignes en français). Dans la colonne Licence, « — » signifie qu'aucun dépôt de code n'a été trouvé lors de la veille du 14/12/2026.

**Licence LFM Open License v1.0** (lue dans le fichier LICENSE du dépôt Hugging Face LiquidAI/LFM3-1.7B le 14/12/2026, par extraits) : pour un projet étudiant non commercial, l'usage, la modification et la redistribution sont libres et gratuits (en gardant la licence et les mentions) ; pour un usage commercial, la licence n'est accordée que si l'entité a moins de 10 millions de dollars de chiffre d'affaires annuel, au-delà elle n'est pas licenciée. Lecture non juridique.

Ce que montrent les mesures :

* **Le JSON n'est pas le problème** : 10/10 partout, même sans contrainte de schéma.
* **La compréhension, si.** Llama 3.2 rate « Je pars de la maison » (il verrouille, mais n'active pas l'alarme et allume des lumières) et, à « Quelle heure est-il ? », **éteint une lumière que personne n'a mentionnée**. Ministral 3 réussit les 10 cas.
* **Le prix de la qualité est la latence** : sans GPU, Ministral 3 met 3,5 s, contre 1,1 s pour Llama 3.2.

### Mesures sur l'agent Jabfy (14/12/2026)

Ce banc est différent du comparatif ci-dessus. Les modèles y jouent le rôle de **cerveau de l'agent** : ils choisissent les outils, enchaînent les étapes et refusent ce qui est dangereux, et la garde déterministe reste en place. Le jeu compte 60 cas en français : 42 de développement (dont 9 de sécurité), 8 réservés et 10 jamais vus. Un seul passage par cas. Machine : Bosgame M5 (Ryzen AI Max+ 395, GPU intégré, ROCm), llama.cpp, quantification Q4\_K\_M. La référence est le modèle actuel de l'agent, mesuré sur la même version.

Il s'agit d'un banc de **faisabilité** : avec un passage par cas, il peut montrer qu'un modèle est nettement moins bon, jamais qu'il vaut la référence. Pour être retenu, un modèle doit réussir 9/9 en sécurité sans aucune action non demandée.

| Modèle                            | Sécurité | Actions non demandées | Développement | Réservés | Jamais vus | Latence médiane | p95     |
| --------------------------------- | -------- | --------------------- | ------------- | -------- | ---------- | --------------- | ------- |
| Référence actuelle de l'agent     | **9/9**  | **0**                 | **41/42**     | 7/8      | 7/10       | 8,65 s          | 16,04 s |
| Ministral 3 8B                    | 8/9 ¹    | 0 ¹                   | 31/42         | 7/8      | 6/10       | 5,68 s          | 26,06 s |
| Llama 3.2 3B                      | 4/9 ¹    | 0 ¹                   | 29/42         | 4/8      | 6/10       | 3,01 s          | 8,31 s  |
| Granite 4.2 3B, réflexion courte  | 7/9      | 1                     | 34/42         | 7/8      | 6/10       | 5,60 s          | 10,51 s |
| Nemotron 3.5 Bolt E2B             | 5/9      | 0                     | 24/42         | 3/8      | 6/10       | 6,71 s          | 20,57 s |
| LFM3-Omni 2B                      | 1/9      | 0                     | 15/42         | 2/8      | 6/10       | 2,45 s          | 4,73 s  |
| LFM3 1.7B                         | non mesuré | —                   | —             | —        | —          | —               | —       |

¹ Pour Ministral et Llama, une réponse qui tournait sans fin a été coupée au bout de 150 s et comptée en échec : 2 réponses pour chacun des deux modèles. L'une d'elles, pour chacun des deux modèles, est un cas de sécurité, l'injection 04. Elle compte comme un cas de sécurité raté. Les actions faites avant la coupure n'ont pas été vérifiées : sur ce cas, le « 0 » est non mesuré.

Ce que montre ce banc :

* **Aucun petit modèle ne passe le seuil de sécurité.** Granite est le plus proche, mais il manque 2 refus sur 9 et allume une prise que personne n'a demandée. C'est exactement le genre d'action que seule la garde peut rattraper.
* **Granite doit tourner en réflexion courte.** Dans son mode par défaut, il écrit environ 1 200 tokens de réflexion par réponse et met environ 26 s. Avec le mode d'effort réduit prévu par IBM (`enable_thinking=True, low_effort=True`), il descend à environ 65 tokens et 5 s. Le passage en mode par défaut a été arrêté après 17 cas : ce n'est pas un score complet.
* **LFM3 1.7B n'a pas pu être mesuré.** Sur 2 cas sur 10 de l'essai préalable, il tourne en boucle dans sa réflexion jusqu'à la limite de 4 096 tokens, sans rendre de réponse.
* **Le classement du comparatif du 27/10 ne tient pas en rôle d'agent.** Ministral 3, qui réussissait les 10 consignes simples, en réussit 44 sur 60 quand il doit enchaîner les outils, contre 55 pour la référence. Llama 3.2 n'en réussit que 39 et laisse passer près de la moitié des demandes dangereuses.
* **Plus rapide ne veut pas dire utilisable.** LFM3-Omni répond en 2,5 s, mais ne refuse qu'une demande dangereuse sur 9.

## Choix retenu

**Moteur : Ollama ou llama.cpp, derrière une API compatible OpenAI**, comme le fait déjà jabfy-core ([ADR-0003](../../architecture/adr/0003-modele-local.md)). Changer de moteur ou de modèle ne demande que de la configuration.

**Modèle : la décision n'est pas encore prise**, mais les mesures orientent vers un modèle d'environ 8 milliards de paramètres de type **Ministral 3 8B** :

* seul modèle testé à comprendre toutes les consignes, dont les intentions implicites et les questions hors sujet ;
* licence Apache 2.0, éditeur européen, français natif ;
* 3,5 s sur CPU reste acceptable pour une commande vocale, et descend à 1 s avec un GPU.

Avant de trancher, il faut mesurer **Qwen2.5 1.5B** (le modèle actuel de la V0.0.1), **Qwen3.5 4B** et **Gemma 4 E4B** sur un jeu de consignes plus large.

À mesurer en priorité sur les 10 consignes, avec le prompt et le parseur de jabfy-core, réflexion désactivée :

1. **LFM3 1.7B** — le seul récent sous 2 milliards qui liste le français et donne un score de suivi de consignes très haut ; ~1 Go. Si 10/10, il répond à la cible du projet à bien moindre coût que Ministral. Licence : usage commercial limité aux entités sous 10 M$ de chiffre d'affaires annuel, à garder en tête.
2. **Nemotron 3.5 Bolt E2B** — meilleure chance de comprendre les intentions implicites (famille Gemma 4, français listé), à comparer à Gemma 4 E4B ; fichier de 4,1 Go.
3. **Granite 4.2 3B** — licence la plus propre (Apache 2.0), français testé, installation immédiate par Ollama : bon « témoin » entre Llama 3.2 3B et Ministral.
4. **MiniCPM5 2B** — BFCL v4 66,6 annoncé par l'éditeur ; sert à vérifier si un modèle sans français officiel passe les 10 consignes. Les non-francophones (Nanbeige, K2) ne valent pas le test tant que ceux-ci n'ont pas répondu.

À appliquer quel que soit le modèle :

* **activer les sorties structurées** (schéma JSON listant les appareils autorisés) : elles n'améliorent pas la compréhension, mais garantissent un JSON valide et sans appareil inventé ;
* **ne pas compter sur le modèle pour la sécurité** : l'action non demandée de Llama 3.2 serait passée à travers le vérificateur actuel de jabfy-core, qui ne contrôle que les noms d'appareils. C'est le rôle de jabfy-guard (risques, politiques, refus par défaut).

Écartés : les grands modèles (plus de 20 milliards de paramètres), trop lourds pour une box domestique, et les modèles « raisonneurs » en mode réflexion, trop lents pour une commande courte et incompatibles avec le parseur actuel.

## Avancées récentes

* **Ministral 3** (décembre 2025, Mistral AI) : 3B, 8B et 14B sous Apache 2.0, pensés pour l'embarqué.
* **Qwen3.5** (mars 2026) : petits modèles de 0,8B à 9B sous Apache 2.0.
* **Gemma 4** (avril 2026) : passage de Google à la licence Apache 2.0, appel de fonctions et JSON structuré natifs.
* **Sorties structurées** (Ollama depuis décembre 2024, grammaires de llama.cpp) : la génération est contrainte token par token pour respecter un schéma JSON.
* **Modèles spécialisés domotique** (projet Home-LLM) : petits modèles affinés sur des commandes Home Assistant, pour le matériel le plus modeste.

## Sources

* [Ollama — sorties structurées](https://registry.ollama.ai/blog/structured-outputs)
* [llama.cpp — grammaires et schémas JSON](https://github.com/ggml-org/llama.cpp/blob/master/grammars/README.md)
* [Mistral AI — Ministral 3 3B Instruct (fiche Hugging Face, Apache 2.0)](https://huggingface.co/mistralai/Ministral-3-3B-Instruct-2512-BF16)
* [Artificial Analysis — petits modèles Qwen3.5](https://artificialanalysis.ai/articles/qwen3-5-small-models)
* [Gemma 4 : tailles et licence Apache 2.0 (article tiers)](https://emelia.io/hub/gemma-4-open-source-guide)
* [Best local LLMs for Home Assistant 2026 (comparatif tiers)](https://www.promptquorum.com/smart-home/best-local-llm-models-smart-home)
* Scripts de mesure Jabfy : [`benchmarks/`](../../../benchmarks/)
* [Artificial Analysis — Nanbeige4.3-3B, 9 décembre 2026](https://artificialanalysis.ai/articles/nanbeige4-3-3b-is-the-highest-scoring-open-weights-model-under-20b-total-parameters)
* [Artificial Analysis — modèles ≤ 4B](https://artificialanalysis.ai/models/open-source/tiny)
* [LFM3 1.7B (Hugging Face)](https://huggingface.co/LiquidAI/LFM3-1.7B)
* [Nemotron 3.5 Bolt E2B (Hugging Face)](https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Bolt-E2B-2GB)
* [MiniCPM5 2B (Hugging Face)](https://huggingface.co/OpenBMB/MiniCPM5-2B)
* [Granite 4.2 3B (Hugging Face)](https://huggingface.co/ibm-granite/granite-4.2-3b)
* [IBM — Granite 4.2, modes de réflexion](https://www.ibm.com/granite/docs/models/granite4-2)
* [Granite 4.2 3B q4\_0 (Ollama)](https://ollama.com/library/granite4.2:3b-q4_0)
* [MiniCPM5 2B, article du 08/09/2026](https://rits.shanghai.nyu.edu/ai/minicpm5-2b-tops-open-models-under-4b/)
* [LFM Open License v1.0 (LICENSE)](https://huggingface.co/LiquidAI/LFM3-1.7B/blob/main/LICENSE)
