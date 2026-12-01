# `src/WidgetGrid.tsx`

> ⚠️ Page recopiée automatiquement depuis [jabfy-desktop/docs/code/widget-grid.md](https://github.com/jabfy-corp/jabfy-desktop/blob/main/docs/code/widget-grid.md). Toute modification faite ici sera écrasée : modifiez le repo d'origine.

> **Rôle** — Grille de cellules carrées de 128 px qui positionne les widgets explicitement.

44 lignes · statut : **actif**

## À retenir

- Cellules de `CELL_SIZE` 128 px avec `GAP_SIZE` 8 px (l.3-4) : un widget `2×1` fait donc 264×128 px.
- `column`/`row` optionnels épinglent un widget (`gridColumn: '4 / span 2'`) ; sans eux le flux automatique de CSS grid décide.
- Le composant est volontairement muet : aucune donnée, aucun état — toute la mise en page est déclarée dans [App.tsx](app.md).
