# jabfy-desktop

| Responsable | Code | Mise à jour |
| ----------- | ---- | ----------- |
| Eloi | Tauri 2, React, TypeScript ; sur `main` depuis le 01/12/2026 ([desktop#5](https://github.com/jabfy-corp/jabfy-desktop/pull/5)) | 03/12/2026 |

> Raisons tirées de l'[ADR-0011](../architecture/adr/0011-tauri-remplace-electron.md) et du code.

## Le problème constaté

* **L'utilisateur a besoin d'une interface** pour parler à Jabfy, voir l'état de la maison et l'historique des actions.
* **L'interface ne doit porter aucune décision** : elle affiche et transmet, Core propose, Guard décide.
* **L'application tourne sur la même box que le modèle de langage**, sans GPU : chaque mégaoctet de mémoire qu'elle prend manque au modèle.

## Les technologies et pourquoi

| Besoin | Choix | Pourquoi | Écarté |
| --- | --- | --- | --- |
| Application de bureau | Tauri 2 ([ADR-0011](../architecture/adr/0011-tauri-remplace-electron.md)) | Utilise le moteur web du système au lieu d'embarquer Chromium : empreinte mémoire bien plus faible. Le cœur Rust lit les informations système (`sysinfo`) | Electron (choix initial, [ADR-0004](../architecture/adr/0004-electron-react.md)) : Chromium et Node embarqués, plusieurs centaines de Mo en permanence. Applications natives : trois bases de code |
| Interface | React et TypeScript | Conservée lors de la migration ; mêmes composants que le futur client web | — |
| Construction | Vite | Démarrage instantané en développement | — |

## Ce que la veille change

* **La veille du 18/11 proposait de réévaluer Tauri tant que le squelette était vide : c'est fait** (ADR-0011, 01/12/2026).
* **La compilation Rust devient un prérequis** pour développer l'application, et la première compilation est longue.
* **Le rendu sous Linux et macOS reste à valider** : les effets de fenêtre (transparence, flou) dépendent d'API propres à Windows.

## Sources

* [Tauri 2](https://v2.tauri.app/), [Electron](https://www.electronjs.org/)
* [sysinfo](https://crates.io/crates/sysinfo)
