# 📦 GUIDE DE PUBLICATION SUR LE MARKETPLACE LOGSEQ

## ✅ Vérification des droits d'auteur

### Ce qui a été fait pour respecter les droits :

1. ✅ **LICENSE** : Copyright (c) 2026 biel0091 - **préservé intact**
2. ✅ **Header dans main.js** : Mention explicite de l'auteur original et du lien GitHub
3. ✅ **README.md** : Crédite biel0091 et le plugin original
4. ✅ **THIRD_PARTY_NOTICES.md** : Mentions force-graph et @logseq/libs
5. ✅ **Aucune modification du code original** : Seules des adaptations pour OG

### Conclusion :
**Vous ne causez AUCUN tort à l'auteur original.** Vous respectez :
- La licence MIT (qui autorise la modification et la distribution)
- L'attribution obligatoire (présente dans le header et le README)
- L'intégrité du travail original

---

## 🚀 PROCÉDURE OFFICIELLE DE PUBLICATION

### Étape 1 : Créer un repository GitHub

1. Aller sur [github.com/new](https://github.com/new)
2. Nom : `logseq-obsidian-graph-og`
3. Description : *Obsidian-style Graph for Logseq OG (Markdown version)*
4. Public
5. **NE PAS** cocher "Add a README file" (nous avons déjà tout)
6. Créer le repository

### Étape 2 : Uploader le code

**Option A : Interface web (simple)**
1. Dans le repo vide, cliquer sur "uploading an existing file"
2. Glisser-déposer **tout le contenu** de `work/plugin_og/`
3. Commit message : `Initial release v1.0.1`
4. Commit

**Option B : Ligne de commande**
```bash
cd work/plugin_og
git init
git add .
git commit -m "Initial release v1.0.1"
git branch -M main
git remote add origin https://github.com/[Votre-username]/logseq-obsidian-graph-og.git
git push -u origin main
```

### Étape 3 : Créer une Release GitHub

1. Dans votre repo, aller dans **Releases** (colonne de droite)
2. Cliquer **"Create a new release"**
3. **Choose a tag** : `v1.0.1` (créer nouveau tag)
4. **Target** : `main`
5. **Release title** : `v1.0.1 - Compatible Logseq OG`
6. **Description** :
```markdown
## Obsidian-style Graph for Logseq OG

Smooth, interactive global and local graph view for Logseq OG (Markdown version).

### ✨ Features
- Global and local graph modes
- Smooth physics and neighbor highlighting
- Filters, color groups, tunable forces
- Theme aware (light/dark)
- Live updates (polling every 3s)

### 📥 Installation
1. Download `logseq-obsidian-graph-og.zip` below
2. Unzip the file
3. In Logseq OG: Settings → Advanced → Developer mode (enable)
4. Plugins → Load unpacked plugin → select the unzipped folder

### 🙏 Credits
Adapted from [biel0091/logseq-obsidian-graph](https://github.com/biel0091/logseq-obsidian-graph)
Original author: biel0091
```

7. **Attacher le fichier** : Glisser `logseq-obsidian-graph-og-v1.0.1.zip`
8. Cliquer **"Publish release"**

**Note** : Le workflow GitHub Actions (`.github/workflows/publish.yml`) créera automatiquement le zip quand vous poussez le tag `v1.0.1`.

### Étape 4 : Soumettre au Marketplace Logseq

1. **Forker** le repo officiel : [github.com/logseq/marketplace](https://github.com/logseq/marketplace)
   - Cliquer sur "Fork" en haut à droite

2. **Dans votre fork**, créer un dossier :
   ```
   packages/logseq-obsidian-graph-og/
   ```

3. **Créer le fichier** `packages/logseq-obsidian-graph-og/manifest.json` :
```json
{
  "title": "Obsidian-style Graph (OG)",
  "description": "Smooth, interactive global and local graph view for Logseq OG (Markdown version), inspired by Obsidian's graph view.",
  "author": "[Votre nom]",
  "repo": "[Votre-username]/logseq-obsidian-graph-og",
  "icon": "https://raw.githubusercontent.com/[Votre-username]/logseq-obsidian-graph-og/main/icon.svg",
  "theme": false,
  "web": false,
  "effect": false,
  "supportsDB": false,
  "supportsDBOnly": false,
  "sponsors": []
}
```

4. **Commit** le changement :
   - Message : `Add logseq-obsidian-graph-og`
   - Commit directly to `main`

5. **Créer une Pull Request** :
   - Aller sur votre fork sur GitHub
   - Cliquer **"Contribute" → "Open pull request"**
   - Titre : `Add Obsidian-style Graph (OG)`
   - Description :
```markdown
## Plugin submission: logseq-obsidian-graph-og

**Repository**: https://github.com/[Votre-username]/logseq-obsidian-graph-og

**Description**: Obsidian-style graph view for Logseq OG (Markdown version). Adapted from biel0091's plugin with compatibility modifications.

**Checklist**:
- [x] Release v1.0.1 created with zip attached
- [x] README explains what the plugin does
- [x] At least one image/screenshot showing the plugin in action
- [x] Credits to original author (biel0091)
- [x] MIT License preserved
- [x] supportsDB: false (OG only)

**Original plugin**: https://github.com/biel0091/logseq-obsidian-graph
```

6. **Attendre la revue** : L'équipe Logseq vérifiera votre soumission (quelques jours généralement)

---

## 📸 AVANT DE SOUMETTRE : Ajouter des captures d'écran

Le marketplace exige **au moins une image** montrant le plugin en action.

### Créer un dossier `screenshots/` :
```bash
mkdir screenshots
```

### Ajouter des captures :
1. `global-dark.png` - Graphe global en mode sombre
2. `global-light.png` - Graphe global en mode clair
3. `hover-highlight.png` - Mise en évidence des voisins
4. `settings-panel.png` - Panneau de configuration

### Mettre à jour le README :
Ajouter en haut du README :
```markdown
![Global graph](screenshots/global-dark.png)
```

---

## 🔄 MISE À JOUR AUTOMATIQUE

Le workflow GitHub Actions (`.github/workflows/publish.yml`) créera automatiquement le zip quand vous poussez un tag :

```bash
git tag v1.0.2
git push origin v1.0.2
```

Le zip sera automatiquement attaché à la release GitHub.

---

## ✅ CHECKLIST FINALE

Avant de soumettre :

- [ ] Repository GitHub créé et public
- [ ] Code uploadé (main.js, index.html, package.json, etc.)
- [ ] README.md clair avec instructions
- [ ] Au moins une capture d'écran dans le README
- [ ] LICENSE présente (MIT, crédit à biel0091)
- [ ] THIRD_PARTY_NOTICES.md présent
- [ ] Header dans main.js mentionnant l'auteur original
- [ ] Release v1.0.1 créée avec zip attaché
- [ ] package.json contient les bonnes métadonnées
- [ ] manifest.json prêt pour le marketplace
- [ ] Pull Request soumise au repo logseq/marketplace

---

## 🌍 PARTAGER LA COMMUNAUTÉ

En parallèle de la soumission au marketplace :

### Forum Logseq
1. [discuss.logseq.com](https://discuss.logseq.com)
2. Nouveau sujet : *"[Plugin] Obsidian-style Graph for Logseq OG"*

### Reddit
1. [reddit.com/r/logseq](https://reddit.com/r/logseq)
2. Post avec lien GitHub et captures

---

## 📞 SUPPORT

Si vous avez des questions sur la soumission :
- Issues du repo marketplace : [github.com/logseq/marketplace/issues](https://github.com/logseq/marketplace/issues)
- Email : support@logseq.com

---

**Bonne chance avec votre publication ! 🚀**
