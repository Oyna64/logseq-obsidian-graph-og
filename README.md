# Obsidian-style Graph pour Logseq OG (version Markdown)

Extension **adaptée** du plugin [logseq-obsidian-graph](https://github.com/biel0091/logseq-obsidian-graph) original pour être compatible avec **Logseq OG 1.0** (version file-based/Markdown).

## ✨ Fonctionnalités

Toutes les fonctionnalités de la version originale sont préservées :

- 🎨 **Physique fluide** : les pages s'étalent depuis le centre et se stabilisent naturellement
- 🔍 **Mise en évidence des voisins** : survolez une page pour illuminer ses connexions
- 📏 **Étiquettes par zoom** : les noms des pages apparaissent au fur et à mesure du zoom
- 🌐 **Modes global et local** : voir tout, ou seulement une page et ses voisins (profondeur 1–5)
- 📌 **Graphe local ancré** : ouvrez le graphe local à côté de votre note
- 🎯 **Filtres** : recherche par nom ou `tag:nom`, afficher/masquer les tags, journaux, orphelines
- 🎨 **Groupes de couleurs** : colorer les pages par nom ou tag (`tag:livre`, `tag:projet`, …)
- ⚙️ **Forces ajustables** : centre, répulsion, force de lien et distance de lien
- 🎬 **Animation de timeline** : regardez votre graphe grandir dans l'ordre de création des pages
- 🌓 **Sensible au thème** : utilise les couleurs de thème de Logseq (clair ou sombre)
- 🔄 **Mises à jour en direct** : le graphe ouvert se met à jour quand vous créez et liez des pages (via polling)
- 🌍 **Anglais et Portugais** : suit la langue de Logseq

## 📋 Prérequis

- **Logseq OG 1.0** ou supérieur (version Markdown/file-based)
- ⚠️ **Non compatible** avec Logseq DB (version base de données)

## 🚀 Installation

### Méthode manuelle (Load unpacked plugin)

1. Télécharger le dossier du plugin et le décompresser
2. Dans Logseq, activer **Settings → Advanced → Developer mode**
3. Ouvrir **Plugins → Load unpacked plugin** et sélectionner le dossier

## 📖 Utilisation

Ouvrez le graphe par l'une de ces méthodes :
- l'icône de graphe dans la barre d'outils supérieure
- `g o` : graphe global
- `g l` : graphe local de la page courante, ancré à côté de la note
- la palette de commandes : *Obsidian-style Graph: global / local*
- La vue **Graph** de Logseq elle-même, si "Open instead of the native graph" est activé (par défaut)

| Action | Résultat |
|---|---|
| Cliquer sur un nœud | Ouvrir la page |
| Shift/Ctrl + cliquer | Ouvrir la page dans la barre latérale droite |
| Clic droit sur un nœud | Afficher son graphe local |
| Faire glisser un nœud | Déplacer le nœud |
| Molette / faire glisser l'arrière-plan | Zoom / déplacement |
| `F` | Ajuster tout le graphe à l'écran |
| `R` | Recharger les données |
| `/` ou `Ctrl+F` | Rechercher |
| `Esc` | Fermer |

Tous les paramètres (filtres, groupes, affichage, forces) sont dans le panneau ⚙ et sont sauvegardés automatiquement.

## 🔧 Différences avec la version DB

| Fonctionnalité | Version DB (originale) | Version OG (adaptée) |
|---|---|---|
| Chargement des données | `logseq.DB.datascriptQuery` | ✅ Identique (compatible) |
| Mises à jour en direct | `logseq.DB.onChanged` (événements natifs) | ⚠️ Polling toutes les 3 secondes |
| Détection des modifications | Instantanée | Légère latence (3s) |
| Performance | Optimale | Bonne (polling raisonnable) |
| UUID des pages | `:block/uuid` | ⚠️ Utilisation de `:block/name` (pas d'UUID dans OG) |
| Propriétés logseq.property/* | Disponibles | ⚠️ Non disponibles dans OG |

**Note** : La version OG utilise un système de polling pour détecter les changements dans le graphe, car Logseq OG n'expose pas d'événement `onChanged` natif. Cela introduit une latence de quelques secondes, mais reste tout à fait utilisable.

## 🙏 Crédits

- Plugin original : [biel0091/logseq-obsidian-graph](https://github.com/biel0091/logseq-obsidian-graph) (MIT License)
- Graph rendering : [force-graph](https://github.com/vasturiano/force-graph) by Vasco Asturiano (MIT)
- Inspiré par la vue graphe d'[Obsidian](https://obsidian.md)
- Ce projet n'est pas affilié à Logseq ou Obsidian

## 📄 Licence

MIT License - voir le fichier [LICENSE](LICENSE) pour plus de détails

## 🐛 Signaler un bug

Les rapports de bugs et suggestions sont les bienvenus dans les [Issues](https://github.com/votre-username/logseq-obsidian-graph-og/issues).
