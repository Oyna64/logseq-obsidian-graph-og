# 📖 Aide & Fonctionnalités — Obsidian-style Graph (OG)

Récapitulatif complet des possibilités du plugin.
*(Une version condensée est aussi accessible dans Logseq : Ctrl+K → "Obsidian-style Graph: help")*

---

## 🚀 Ouvrir le graphe

| Méthode | Action |
|---------|--------|
| 🖱️ Barre d'outils | Icône graphe (en haut de l'application) |
| ⌨️ `g o` | Graphe **global** (toutes les pages) |
| ⌨️ `g l` | Graphe **local** de la page courante (ancré à côté de la note) |
| ⌨️ Ctrl+K | **Aide** (palette de commandes → "Obsidian-style Graph: help") |
| 🔍 Ctrl+K | Palette de commandes → "Obsidian-style Graph" |
| 🖱️ Vue Graph native | Remplacée par ce graphe (option activable dans ⚙) |

---

## 🖱️ Navigation dans le graphe

| Action | Résultat |
|--------|----------|
| **Cliquer** sur un nœud | Ouvrir la page |
| **Shift/Ctrl + cliquer** | Ouvrir dans la barre latérale droite |
| **Clic droit** sur un nœud | Afficher son graphe local |
| **Glisser** un nœud | Le déplacer manuellement |
| **Molette** | Zoom |
| **Glisser l'arrière-plan** | Déplacement (pan) |
| **Survoler** un nœud | Mettre en évidence ses voisins |

---

## ⌨️ Touches dans le graphe

| Touche | Action |
|--------|--------|
| `F` | Ajuster tout le graphe à l'écran (fit) |
| `R` | Recharger les données |
| `/` ou `Ctrl+F` | Rechercher une page |
| `Esc` | Fermer le graphe |

---

## ⚙️ Panneau de configuration (icône engrenage)

### 🎯 Filtres
- **Recherche** par nom de page ou `tag:nom`
- Afficher/masquer : **tags**, **journaux**, **pages orphelines** (sans liens), **propriétés**, **pages internes Logseq**

### 🌳 Hiérarchie des pages (Parent/Enfant)
- Les pages de type `Parent/Enfant` (ex. `Livres/Physics`) sont reliées à leur parent par un **lien en pointillé bleu**
- Les liens forment une **chaîne** : chaque niveau ne se lie qu'à son parent immédiat (`A/B/C` → `A→A/B→A/B/C`), jamais de lien direct entre un ancêtre et un descendant lointain
- Un **nœud virtuel** est créé pour les parents qui n'existent pas encore
- Le graphe local d'une page hiérarchique **inclut toujours la chaîne d'ancêtres complète et ses frères/sœurs**, quelle que soit la profondeur réglée
- Désactivable via l'interrupteur « Hiérarchie des pages » dans les filtres ⚙
- **Sécurité** : désactivée automatiquement au-delà de 1500 pages hiérarchiques (évite la saturation du graphe global)

### 🎨 Groupes de couleurs
- Colorer les pages par **nom** ou **tag** (ex. `tag:livre`, `tag:projet`)
- Le premier groupe qui correspond définit la couleur
- Option "Colorer tags et journaux automatiquement"

### 🌪️ Forces physiques (réglables par curseurs)
- **Force centrale** : attraction vers le centre
- **Répulsion** : distance entre les nœuds
- **Force de lien** : intensité des liaisons
- **Distance de lien** : longueur des liens
- Bouton "Rétablir les valeurs par défaut"

### 🖥️ Affichage
- **Flèches** directionnelles sur les liens
- **Taille des nœuds**
- **Épaisseur des liens**
- **Seuil de fondu du texte** (les noms apparaissent au zoom)
- **Utiliser les couleurs du thème** Logseq
- **Remplacer le graphe natif** de Logseq
- **Animation timeline** : le graphe se construit dans l'ordre de création des pages

---

## 🔄 Mises à jour automatiques

Le graphe ouvert se met à jour automatiquement toutes les **3 secondes**
(quand vous créez des pages ou des liens), car Logseq OG n'expose
pas d'événement de modification en temps réel.

---

## 💾 Paramètres

Tous vos réglages (filtres, groupes, affichage, forces) sont
**sauvegardés automatiquement** et restaurés au prochain lancement.

---

## 🙏 Crédits

Adapté de [biel0091/logseq-obsidian-graph](https://github.com/biel0091/logseq-obsidian-graph)
(MIT License, © 2026 biel0091) pour Logseq OG.
Rendu du graphe : [force-graph](https://github.com/vasturiano/force-graph) (MIT).
