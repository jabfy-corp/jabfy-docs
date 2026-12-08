# Administrer la doc et GitBook

Ce guide explique comment fonctionne toute la chaîne de la doc, de GitHub jusqu'au site, et comment la faire tourner sans l'aide de personne : modifier une page, ajouter un repo, relancer une synchronisation, réparer une panne.

Pour écrire une page, voir [Contribuer à la doc](contribuer.md). Pour la doc d'un repo, voir [Écrire la doc d'un repo](ecrire-la-doc.md).

## En une phrase

**GitHub est la seule source.** Le site GitBook ne fait qu'afficher le dossier `documentation/` de la branche `main` de jabfy-docs. On n'écrit jamais dans GitBook.

## La chaîne complète

```mermaid
flowchart LR
  subgraph repos[Repos des composants]
    core[jabfy-core/docs]
    bus[jabfy-bus/docs]
    autres[… autres repos/docs]
  end
  sync[Workflow « Sync composants »<br/>chaque nuit, ou à la main]
  docs[(jabfy-docs<br/>main)]
  check[Workflow « Check docs »<br/>liens internes]
  gitbook[GitBook Git Sync]
  site[Site public<br/>jabfy-corp.gitbook.io]

  repos -->|clone de docs/| sync
  sync -->|commit « docs: sync composants »| docs
  pr[PR sur jabfy-docs] -->|fusion| docs
  docs --> check
  docs -->|en ~1 minute| gitbook --> site
  core -.->|« Notify docs » : relance immédiate| sync
```

Deux façons de changer le site :

| Ce qu'on modifie | Où | Délai avant le site |
|---|---|---|
| Veille, architecture, ADR, suivi, performance, projet, protection | `documentation/` de jabfy-docs, par PR | ~1 minute après la fusion |
| Doc technique d'un composant | `docs/` du repo du composant, par PR | La nuit suivante (6h, heure de Paris), ou tout de suite en lançant la synchronisation à la main |

## Ce que contient jabfy-docs

| Chemin | Rôle | Qui le modifie |
|---|---|---|
| `documentation/` | Tout le contenu du site. **Seul dossier lu par GitBook.** | Vous, par PR |
| `documentation/SUMMARY.md` | Le sommaire du site. Une page absente du sommaire n'apparaît pas. | Vous, sauf la section « Composants » |
| `documentation/composants/<repo>/` | La doc d'un composant, recopiée depuis son repo | **Le script**, jamais à la main |
| `composants.txt` | La liste des repos à recopier | Vous, par PR |
| `scripts/sync_composants.py` | Le script de recopie | Rarement |
| `gitbook-docs.yaml` | La structure du site, écrite par GitBook | Personne |
| `benchmarks/` | Les scripts de mesure cités dans Performance | Vous, par PR |
| `.github/workflows/sync-composants.yml` | Lance la recopie | Rarement |
| `.github/workflows/check-docs.yml` | Vérifie les liens internes | Rarement |

## Le côté GitBook

**Réglage actuel**

- Site : <https://jabfy-corp.gitbook.io/jabfy-corp-docs/>, **public** depuis le 18/11/2026 (offre gratuite Basic). Il est indexé par les moteurs de recherche : **ni secret, ni donnée personnelle** dans `documentation/`.
- Un seul espace, « Documentation », relié par **Git Sync** au dossier `documentation/` de la branche `main` de jabfy-docs (`gitbook-docs.yaml`).
- Sens de synchronisation : GitHub → GitBook. GitBook relit `main` à chaque push.

**Ce qu'on fait dans GitBook** : rien d'autre que de l'administration.

- inviter ou retirer un membre de l'organisation GitBook ;
- changer la visibilité du site (public ou privé) ;
- vérifier ou reconnecter Git Sync, si le site ne bouge plus après une fusion.

**Ce qu'on ne fait jamais dans GitBook : modifier une page.**
GitBook écrirait alors un commit « GITBOOK-SITE » directement sur `main`, et peut déplacer des fichiers. C'est arrivé le 18/11/2026 : l'export avait laissé 26 pages en double, qu'il a fallu supprimer à la main. Si ça arrive quand même :

1. regarder le commit sur GitHub (`git log --oneline` sur jabfy-docs) ;
2. vérifier qu'aucune page n'a été dupliquée ou déplacée, et que les liens passent (`Check docs`) ;
3. reporter la modification dans le bon fichier par une PR normale.

**Si le site ne se met plus à jour**

1. Vérifier que la PR est bien fusionnée sur `main`.
2. Dans GitBook, ouvrir l'espace « Documentation » → réglages de **Git Sync** : l'état doit être synchronisé, sur le repo `jabfy-corp/jabfy-docs`, branche `main`, dossier `documentation`.
3. Si GitBook signale une erreur, relancer la synchronisation depuis ce même écran. En dernier recours, reconnecter Git Sync avec ces mêmes réglages, **dans le sens GitHub → GitBook**, sinon GitBook écraserait le repo.

## La recopie des composants

**Ce que fait le workflow « Sync composants »** (`.github/workflows/sync-composants.yml`) :

1. Il clone uniquement le dossier `docs/` de chaque repo listé dans `composants.txt`.
2. Il lance `scripts/sync_composants.py`, qui :
   - ignore les fichiers et dossiers dont le nom commence par `_` ou `.` (par exemple `docs/_interne/`, jamais publié) ;
   - ajoute en haut de chaque page le bandeau « Page recopiée automatiquement depuis… » ;
   - réécrit vers GitHub les liens qui sortent de `docs/` (par exemple `../schemas/x.json`) ;
   - crée un `README.md` pour chaque dossier qui n'en a pas ;
   - pose un fichier témoin `.synchro` dans chaque dossier qu'il gère ;
   - régénère la section « Composants » de `SUMMARY.md`, dans l'ordre où le `docs/README.md` de chaque repo cite ses pages.
3. Il commite « docs: sync composants » sur `main`, s'il y a un changement.

**Quand il se lance**

| Déclencheur | Quand |
|---|---|
| Automatique | Chaque nuit à 5h UTC (6h à Paris). GitHub peut décaler ou sauter un lancement quand ses serveurs sont chargés. |
| À la main | jabfy-docs → **Actions** → **Sync composants** → **Run workflow** |
| Par un repo | Le workflow « Notify docs » d'un repo, après un push sur `main` qui touche `docs/` (voir plus bas) |

**Règles de sécurité du script**

- Un dossier **sans** `.synchro` a été écrit à la main dans jabfy-docs : le script ne le modifie ni ne le supprime jamais.
- Un repo dont le clone échoue garde la doc déjà publiée.
- Un repo retiré de `composants.txt` voit son dossier généré supprimé du site.

**Lancer la recopie sur sa machine**, pour voir le résultat avant de pousser :

```sh
cd jabfy-docs
mkdir -p _sources
for repo in $(sed -e 's/#.*//' composants.txt); do
  git clone --quiet --depth 1 --filter=blob:none --sparse \
    "https://github.com/jabfy-corp/${repo}.git" "_sources/${repo}" \
    && git -C "_sources/${repo}" sparse-checkout set docs
done
python3 scripts/sync_composants.py --sources _sources
git status   # voir ce qui a changé ; ne pas commiter _sources/
rm -rf _sources
```

Le script n'utilise que la bibliothèque standard de Python : rien à installer.

## Ajouter un nouveau repo au site

1. **Dans le nouveau repo** : créer `docs/` avec au moins un `docs/README.md`, en suivant [Écrire la doc d'un repo](ecrire-la-doc.md), puis le fusionner sur `main`.
2. **Dans jabfy-docs** : ajouter le nom du repo dans `composants.txt`, dans le bloc des repos publics ou dans celui des repos privés. Faire une PR et la fusionner.
3. **Repo privé seulement** : le jeton `DOCS_SYNC_TOKEN` de jabfy-docs doit pouvoir le lire (voir [Secrets](#secrets)). Sinon le clone échoue, avec un avertissement dans le workflow.
4. **Lancer la synchronisation à la main** (Actions → Sync composants → Run workflow), puis vérifier :
   - le commit « docs: sync composants » sur `main` ;
   - la nouvelle entrée dans la section « Composants » du sommaire ;
   - la page sur le site, une minute plus tard.
5. **Facultatif, pour une mise à jour immédiate** : copier `.github/workflows/notify-docs.yml` depuis jabfy-core dans le nouveau repo, et lui donner accès au secret `DOCS_DISPATCH_TOKEN`.

**Renommer un repo** (comme jabfy-voice → jabfy-stt) : changer son nom dans `composants.txt`. À la synchronisation suivante, l'ancien dossier est supprimé et le nouveau créé. Penser à corriger les liens des autres pages vers l'ancien dossier : `Check docs` les signale.

**Retirer un repo** : le supprimer de `composants.txt`. Son dossier disparaît du site à la synchronisation suivante.

## Ajouter ou déplacer une page écrite à la main

1. Créer le fichier dans le bon dossier de `documentation/`, en partant d'un [modèle](contribuer.md#modèles).
2. L'ajouter dans `documentation/SUMMARY.md`, **hors** de la section « Composants », que le script réécrit.
3. Pour déplacer une page : la déplacer avec `git mv`, corriger le sommaire, puis chercher les liens vers l'ancien chemin :
   ```sh
   grep -rn "ancien-nom.md" documentation/
   ```
4. Ouvrir la PR : `Check docs` doit être vert avant la fusion.

## Secrets

Ce sont des jetons GitHub (*fine-grained personal access tokens*), pas des clés GitBook : GitBook n'a besoin d'aucune clé, il passe par son application GitHub.

| Secret | Où | Permission | Sert à | État au 09/12/2026 |
|---|---|---|---|---|
| `DOCS_SYNC_TOKEN` | jabfy-docs | **Contents : Read** sur les repos listés | Lire les repos privés pendant la recopie. Sans lui, seuls les repos publics sont lus. | Existe |
| `DOCS_DISPATCH_TOKEN` | Chaque repo qui a « Notify docs » (jabfy-core, jabfy-deploy) | **Contents : Read and write** sur jabfy-docs uniquement | Relancer la recopie juste après un push | **Manquant** : « Notify docs » échoue avec `401 Bad credentials`. La doc arrive quand même la nuit suivante. |

**Créer `DOCS_DISPATCH_TOKEN`** (il faut être admin de l'organisation) :

1. GitHub → photo de profil → **Settings** → **Developer settings** → **Personal access tokens** → **Fine-grained tokens** → **Generate new token**.
2. Resource owner : **jabfy-corp**. Repository access : **Only select repositories** → **jabfy-docs**. Permissions : **Contents : Read and write**. Choisir une date d'expiration et la noter.
3. jabfy-corp → **Settings** → **Secrets and variables** → **Actions** → **New organization secret**. Nom : `DOCS_DISPATCH_TOKEN`. Accès : les repos qui ont « Notify docs ».

   Un secret d'organisation n'est accessible aux repos **privés** qu'avec un plan GitHub payant. Pour un repo privé, créez plutôt le secret dans le repo lui-même (Settings → Secrets and variables → Actions).
4. Vérifier : dans le repo, Actions → dernier « Notify docs » → **Re-run jobs**. Il doit passer au vert, et un « Sync composants » doit démarrer dans jabfy-docs.

**À l'expiration d'un jeton**, les workflows échouent avec `401 Bad credentials` : recréer le jeton avec les mêmes réglages et remplacer la valeur du secret.

## Vérifications automatiques

| Workflow | Quand | Ce qu'il vérifie |
|---|---|---|
| Check docs | Chaque PR et chaque push sur `main` de jabfy-docs | Les liens internes entre fichiers `.md` (lychee, hors ligne). Les liens vers Internet ne sont pas testés. |
| PR validation | Chaque PR | La PR contient `Closes #N` vers une issue existante |
| Sync composants | Chaque nuit, à la main, ou par « Notify docs » | Voir plus haut. Un avertissement « Clone impossible » signale un repo inaccessible. |

## Dépannage

| Symptôme | Cause probable | Que faire |
|---|---|---|
| Une page modifiée dans un repo n'apparaît pas sur le site | La recopie n'a pas encore tourné | Lancer « Sync composants » à la main |
| « Notify docs » est rouge avec `401 Bad credentials` | `DOCS_DISPATCH_TOKEN` absent ou expiré | Voir [Secrets](#secrets) |
| « Clone impossible : <repo> » dans Sync composants | Repo privé illisible par `DOCS_SYNC_TOKEN`, ou nom faux dans `composants.txt` | Vérifier le nom, puis les droits du jeton |
| Une modification dans `documentation/composants/<repo>/` a disparu | Le script a écrasé la page recopiée | Modifier la page dans le `docs/` du repo d'origine |
| Une page existe mais n'apparaît pas sur le site | Elle n'est pas dans `SUMMARY.md` | L'ajouter au sommaire |
| « Check docs » est rouge | Un lien vers un fichier déplacé ou supprimé | Le journal du workflow donne le fichier et le lien : corriger le chemin |
| Pages en double, ou commit « GITBOOK-SITE » sur `main` | Quelqu'un a modifié une page dans GitBook | Voir [Le côté GitBook](#le-côté-gitbook) |
| Le site ne bouge plus du tout | Git Sync déconnecté | Voir [Si le site ne se met plus à jour](#le-côté-gitbook) |
| Des messages de GitHub manquent sur Discord | Le webhook GitTrack n'existe que sur jabfy-tts et jabfy-mobile | Ajouter le webhook à l'organisation (sans rapport avec le site) |

## Ce qui reste à améliorer

- Créer `DOCS_DISPATCH_TOKEN`, pour que la doc de Core et de Deploy arrive tout de suite.
- Ajouter « Notify docs » aux autres repos qui ont un `docs/`.
- Remplacer les jetons personnels par une application GitHub de l'organisation, pour qu'ils ne dépendent pas du compte d'une seule personne.
