# ADR-0011 — Tauri remplace Electron pour le client desktop

| Statut | Date | Auteurs | Veille liée |
|---|---|---|---|
| Accepté | 01/12/2026 | Équipe | — |

Remplace [ADR-0004 — Electron et React pour le client desktop](0004-electron-react.md).

## Contexte

ADR-0004 choisissait Electron en posant explicitement une condition de réévaluation : « à réévaluer face à Tauri si l'application desktop doit tourner sur la même box que le modèle de langage ». C'est exactement la situation réelle : la machine cible fait tourner le serveur de modèles (Ollama), jabfy-core, le broker MQTT et le simulateur, le tout sur processeur sans GPU dédié. Chaque mégaoctet de RAM compte dans le budget de la box.

L'interface reste en React + TypeScript servi par Vite dans les deux cas : seul le conteneur change.

## Options étudiées

1. **Rester sur Electron** — aucune réécriture, mais Chromium + Node embarqués : plusieurs centaines de Mo de RAM en permanence sur la machine qui fait aussi tourner le modèle.
2. **Tauri 2** — moteur web du système (WebView2 sous Windows) et cœur Rust : empreinte mémoire très inférieure, accès natif direct (informations système, API DWM) au prix d'une chaîne de compilation Rust.
3. **Application native** par système — écartée pour les mêmes raisons qu'en ADR-0004 (trois bases de code).

## Décision

Le client desktop migre sur **Tauri 2**. L'interface React existante est conservée ; le cœur Rust porte les sondes système (CPU, RAM via `sysinfo`) et les effets de fenêtre natifs (transparence, flou acrylique, coins arrondis).

## Conséquences

- L'empreinte mémoire du client chute d'un ordre de grandeur, ce qui laisse le budget au modèle de langage sur la même machine.
- Les informations système passent par des commandes Rust au lieu d'un preload Node — la surface de pont est plus petite et explicite.
- Le partage de code d'interface avec jabfy-web est inchangé : tout ce qui est React reste portable.
- La compilation Rust (rustup + Build Tools) devient un prérequis de développement ; la première compilation est longue.
- Les effets de fenêtre avancés dépendent des API système (acrylique Windows 11, DWM) : le rendu sur Linux et macOS devra être validé quand ces cibles compteront.
