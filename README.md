# Obsidian-style Graph for Logseq OG

![Version](https://img.shields.io/github/v/release/Oyna64/logseq-obsidian-graph-og?label=version)

A smooth, interactive **global and local graph view** for **Logseq OG (Markdown/file-based version)**, inspired by Obsidian's graph view.

> This plugin is an **adaptation for Logseq OG** of [biel0091/logseq-obsidian-graph](https://github.com/biel0091/logseq-obsidian-graph) (MIT License, © biel0091). All credit for the original design and implementation goes to its author. See [Credits](#credits).

<img width="3240" height="1941" alt="Capture d&#39;écran_20261229_184035" src="https://github.com/user-attachments/assets/00cede2b-44ba-43d5-b81c-9a66dc004594" />
<img width="3448" height="1945" alt="Capture d&#39;écran_20261229_182600" src="https://github.com/user-attachments/assets/0b0e9db1-3568-47d3-a2a8-159cd3b91f7b" />


## Features

- **Smooth physics**: pages spread out from the center and settle naturally. Drag nodes around and the graph reacts.
- **Neighbor highlighting**: hover a page to light up its connections and fade out the rest.
- **Zoom-based labels**: page names fade in as you zoom, so big graphs stay readable.
- **Global and local modes**: see everything, or only a page and its neighbors (depth 1–5).
- **Docked local graph**: open the local graph next to your note. It follows you as you navigate.
- **Filters**: search by name or `tag:name`, and show or hide tags, journals, orphans and properties.
- **Page hierarchy** *(since v1.0.8)*: pages named `Parent/Child` are linked to their parent with a **dashed blue link**; virtual nodes are created for missing parents; the local graph always includes the parent and its siblings. Toggleable in the ⚙ filters panel; auto-disabled above 1500 hierarchical pages to keep the global graph stable.
- **Color groups**: color pages by name or tag (`tag:book`, `tag:project`, …). Tags and journals get their own colors.
- **Tunable forces**: center, repel, link force and link distance, with a "Restore defaults" button.
- **Timeline animation**: watch your graph grow in the order pages were created.
- **Theme aware**: uses your Logseq theme colors (light or dark).
- **Live updates**: the open graph refreshes automatically as you create and link pages.
- **Replaces the native graph** (optional): "Graph view" opens this graph instead.
- **In-app help**: run *Obsidian-style Graph: help* from the command palette for a shortcuts overview.
- **English and Portuguese**: follows your Logseq language.

## Requirements

- Logseq **OG version** (file-based / Markdown graphs), 1.0 or later.
- ⚠️ **Not compatible** with Logseq DB (database graphs). For DB graphs, use the [original plugin](https://github.com/biel0091/logseq-obsidian-graph).

## Installation

**From the Marketplace:** in Logseq OG, open **Plugins → Marketplace**, search for **"Obsidian-style Graph (OG)"** and click **Install**.

**Manually:**
1. Download the latest `logseq-obsidian-graph-og-vX.Y.Z.zip` from [Releases](https://github.com/Oyna64/logseq-obsidian-graph-og/releases) and unzip it.
2. In Logseq, enable **Settings → Advanced → Developer mode**.
3. Open **Plugins → Load unpacked plugin** and select the unzipped folder.

## Usage

Open the graph by any of these:
- the graph icon in the top toolbar
- `g o`: global graph
- `g l`: local graph of the current page, docked next to the note
- the command palette: *Obsidian-style Graph: global / local / help*
- Logseq's own **Graph view**, if "Open instead of the native graph" is on (default)

| Action | What it does |
|---|---|
| Click a node | Open the page |
| Shift/Ctrl + click | Open the page in the right sidebar |
| Right-click a node | Show its local graph |
| Drag a node | Move it |
| Scroll / drag background | Zoom / pan |
| `F` | Fit the whole graph on screen |
| `R` | Reload data |
| `/` or `Ctrl+F` | Search |
| `Esc` | Close |

All settings (filters, groups, display, forces) are in the ⚙ panel and are saved automatically.

## Differences from the DB version

Logseq OG does not expose the same real-time database API, so a few things work slightly differently:

| Feature | DB version (original) | OG version (this plugin) |
|---|---|---|
| Live updates | `logseq.DB.onChanged` (instant) | Polling every 3 seconds |
| Update latency | Instant | Up to 3 s |
| Page identity | UUID (`:block/uuid`) | Page name (`:block/name`) |
| DB properties | `logseq.property/*` available | Not available in file-based graphs |

Everything else (physics, filters, groups, forces, themes, docking, timeline) behaves the same.

## Credits

- **Original plugin and idea**: [biel0091/logseq-obsidian-graph](https://github.com/biel0091/logseq-obsidian-graph) — adapted here for Logseq OG. Original author: [biel0091](https://github.com/biel0091), MIT License.
- Graph rendering: [force-graph](https://github.com/vasturiano/force-graph) by Vasco Asturiano (MIT)
- Inspired by the graph view of [Obsidian](https://obsidian.md). This project is not affiliated with Obsidian or Logseq.
- See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

## License

[MIT](LICENSE)

Bug reports and ideas are welcome in [Issues](https://github.com/Oyna64/logseq-obsidian-graph-og/issues). A ⭐ on GitHub helps a lot!

---

## Français

Un **graphe global et local** fluide et interactif pour **Logseq OG (version Markdown)**, inspiré de la vue graphe d'Obsidian.

> Adaptation pour Logseq OG du plugin [biel0091/logseq-obsidian-graph](https://github.com/biel0091/logseq-obsidian-graph) (MIT, © biel0091), dont tout le mérite revient à son auteur.

**Fonctionnalités**
- Physique fluide : les pages s'étalent depuis le centre et se stabilisent. Glissez les nœuds, le graphe réagit.
- Mise en évidence des voisins au survol ; étiquettes par zoom.
- Modes global et local (profondeur 1–5), graphe local ancré à côté de la note.
- Filtres : recherche par nom ou `tag:nom`, afficher/masquer tags, journaux, orphelines, propriétés.
- **Nouveauté v1.0.8 — Hiérarchie des pages** : les pages `Parent/Enfant` sont reliées par un **lien en pointillé bleu** formant une **chaîne** (chaque niveau ne se lie qu'à son parent immédiat : `A/B/C` → `A→A/B→A/B/C`, jamais de lien direct `A→A/B/C`) ; nœuds virtuels pour les parents inexistants ; le graphe local inclut toujours la chaîne d'ancêtres complète et la fratrie ; désactivable dans ⚙ ; désactivée automatiquement au-delà de 1500 pages hiérarchiques.
- Groupes de couleurs par nom ou tag ; forces ajustables ; animation de timeline ; sensible au thème.
- Mises à jour automatiques (rafraîchissement toutes les 3 s).
- Remplace le graphe natif (option activable).
- Aide intégrée : palette de commandes → *Obsidian-style Graph: help / shortcuts*.

**Prérequis** : Logseq **OG** 1.0+ (version Markdown). ⚠️ Non compatible avec Logseq DB.

**Installation** : **Plugins → Marketplace**, cherchez **"Obsidian-style Graph (OG)"** et cliquez sur **Install**, ou chargez le dossier décompressé via **Plugins → Load unpacked plugin**.

**Raccourcis** : `g o` graphe global · `g l` graphe local · aide via la palette de commandes (Ctrl+K) · clic ouvre la page · Shift/Ctrl+clic barre latérale · clic droit graphe local · `F` ajuster · `R` recharger · `/` recherche · `Esc` fermer.

📖 [Récapitulatif complet des fonctionnalités](AIDE.md)
