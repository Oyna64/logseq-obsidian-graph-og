# Obsidian-style Graph for Logseq OG

A smooth, interactive **global and local graph view** for **Logseq OG (Markdown version)**, inspired by Obsidian's graph view.

![Global graph](screenshots/global.png)

> **Note**: This is an adapted version of [logseq-obsidian-graph](https://github.com/biel0091/logseq-obsidian-graph) for Logseq OG (file-based/Markdown).

## ✨ Features

- **Smooth physics**: pages spread out from the center and settle naturally
- **Neighbor highlighting**: hover a page to light up its connections
- **Zoom-based labels**: page names fade in as you zoom
- **Global and local modes**: see everything, or only a page and its neighbors (depth 1–5)
- **Docked local graph**: open the local graph next to your note
- **Filters**: search by name or `tag:name`, show/hide tags, journals, orphans
- **Color groups**: color pages by name or tag
- **Tunable forces**: center, repel, link force and link distance
- **Timeline animation**: watch your graph grow in order of creation
- **Theme aware**: uses your Logseq theme colors (light or dark)
- **Live updates**: graph updates as you create pages (via polling every 3s)
- **English and Portuguese**: follows your Logseq language

## 📋 Requirements

- **Logseq OG 1.0+** (Markdown/file-based version)
- ⚠️ **NOT compatible** with Logseq DB (database version)

## 🚀 Installation

### From Marketplace (coming soon)

### Manual installation
1. Download the latest release from [Releases](https://github.com/VOTRE-USERNAME/logseq-obsidian-graph-og/releases)
2. Unzip the file
3. In Logseq OG, enable **Settings → Advanced → Developer mode**
4. Go to **Plugins → Load unpacked plugin** and select the unzipped folder

## 📖 Usage

Open the graph by:
- the graph icon in the top toolbar
- `g o`: global graph
- `g l`: local graph of current page
- command palette: *Obsidian-style Graph: global / local*

| Action | Result |
|--------|--------|
| Click a node | Open the page |
| Shift/Ctrl + click | Open in right sidebar |
| Right-click a node | Show local graph |
| Drag a node | Move it |
| Scroll / drag background | Zoom / pan |
| `F` | Fit all |
| `R` | Reload data |
| `/` or `Ctrl+F` | Search |
| `Esc` | Close |

## 🔧 Differences from DB version

| Feature | DB version | OG version |
|---------|------------|------------|
| Data loading | `logseq.DB.datascriptQuery` | ✅ Same |
| Live updates | `logseq.DB.onChanged` (instant) | ⚠️ Polling every 3s |
| Performance | Optimal | Good |

## 🙏 Credits

- Original plugin: [biel0091/logseq-obsidian-graph](https://github.com/biel0091/logseq-obsidian-graph) (MIT License)
- Graph rendering: [force-graph](https://github.com/vasturiano/force-graph) by Vasco Asturiano (MIT)
- Inspired by Obsidian's graph view

## 📄 License

MIT License - see [LICENSE](LICENSE) file for details

## 🐛 Bug reports & Feature requests

Please open an [Issue](https://github.com/VOTRE-USERNAME/logseq-obsidian-graph-og/issues) on GitHub.
