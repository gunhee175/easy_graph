# easy_graph

[한국어](README.md) | **English**

An Obsidian-style graph view that draws your indented outline as you type. It is a single HTML file with no installation or build step. The user interface is in Korean.

```
Obsidian
  Productivity
  Data visualization
    D3.js
      HTML/CSS
  Workflow
    Productivity
```

## Features

### Outline editor
- The graph updates as you type. Indentation defines parent and child.
- `Tab` / `Shift+Tab` indents or outdents multiple lines; `Enter` keeps the current indentation.
- Handles Korean IME composition.
- Line wrap toggle and drag-to-resize editor (200–800px)
- Import `.md` / `.txt`, export under a chosen file name, load demo data

### Node syntax
| Syntax | Effect |
|---|---|
| `[red]` `[blue]` `[green]` `[black]` prefix | Sets the node border color |
| `\n` or `\ㅜ` inside a label | Line break within the node (`\ㅜ` works with a Korean keyboard layout) |
| Leading `-`, `*` | List markers are ignored |

### Graph interaction
| Action | Result |
|---|---|
| Drag a node | Move and pin it |
| Double-click | Unpin |
| Right-click a node | Show only that tree (focus mode); right-click the background to leave |
| Mouse wheel / drag background | Zoom / pan |
| `Shift` + drag | Box select (multi-select mode) |
| `Shift` + click | Add or remove from selection (multi-select mode) |

### Display settings
- Dark / light theme
- Node colors: by depth, gray, or black and white
- Toggle labels, node numbers (depth and sibling order), links, arrows, and tree hulls
- Link thickness and font weight that vary by depth
- Font (Hamchorom Batang, Noto Serif KR, sans-serif), corner style, border width, node size, depth size ratio
- Merge nodes with the same name, live fit to screen, readability compensation when zoomed out
- Physics controls: repulsion, link distance, center gravity, node collision

### Auto save
The outline, node positions, and settings are stored in the browser's `localStorage`, so you can pick up where you left off.

## Getting started

Download `easy_graph.html` and open it in a browser. Libraries and fonts are loaded from CDNs, so an internet connection is required.

```bash
git clone https://github.com/gunhee175/easy_graph.git
cd easy_graph
open easy_graph.html   # macOS (Windows: start, Linux: xdg-open)
```

## Technical details

### Stack
| Item | Detail |
|---|---|
| Structure | Single HTML file (HTML + CSS + vanilla JavaScript) |
| Visualization | [D3.js v7](https://d3js.org/), SVG |
| Fonts | Pretendard, Noto Serif KR, Hamchorom Batang (CDN) |
| Storage | `localStorage` (no server) |

### Data flow
```
textarea input → parseOutline() → nodes / links → updateGraph() → D3 force simulation → SVG
                                                      └→ autoSave() → localStorage
```

### Parser
- The position of the first non-space character in each non-empty line is its indentation; a stack resolves the parent. Indent width is not fixed, only relative size matters.
- A node ID is the name in merge mode, or the `parent>child` path otherwise.
- Each node carries `depth`, `siblingIndex`, and `rootId`.
- When a name changes during editing, the previous node on the same line is reused, so it keeps its position.

### Layout (force simulation)
- Uses `forceLink`, `forceManyBody`, `forceCollide`, `forceX`, and `forceY`.
- A custom `cluster` force pulls nodes of the same root toward their centroid and pushes tree centroids apart when they are closer than 280.
- The collision radius comes from label width measured with Canvas `measureText()`.
- Dragging a node sets `fx` / `fy` to pin it.

### Rendering
- D3 data joins (enter / update / exit) update only what changed.
- Links use `userSpaceOnUse` linear gradients to blend the colors of both end nodes.
- A link ends where it meets the target node's rectangle, pulled back by the arrow length when arrows are on.
- Tree hulls are drawn with `d3.polygonHull` and `curveBasisClosed`.
- Node and font sizes shrink as `base × ratio^depth` (default ratio 0.92).
- Font weight is spread from 900 to 100 according to the tree's maximum depth.
- When zoom `k < 1`, nodes are enlarged by `(1/k)^c` (`c` is a setting, default 0.6).
- Zoom range is 0.1x to 8x.

### Storage keys
All keys use the `graph-` prefix. The main ones are `graph-outline` (text) and `graph-node-positions` (coordinates and pin state).

## Note
A personal project inspired by Obsidian's graph view. It is not affiliated with Obsidian.
