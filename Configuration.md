# Configuration & Options

Customize Markify's behavior through the Options dialog and configuration files.

---

## Opening Options

- Click **Options** button in the main window
- Or press `Ctrl+O`

---

## Available Settings

### Formatting Options

| Option | Description | Default |
|--------|-------------|---------|
| **Format DAX Code** | Send DAX to daxformatter.com API | ❌ Off |
| **Format Power Query** | Send M to powerqueryformatter.com API | ❌ Off |
| **Extract Images** | Save embedded images to subfolder | ❌ Off |
| **Generate TOC** | Auto-create table of contents | ❌ Off |
| **YAML Front Matter** | Add Hugo/Jekyll metadata header | ❌ Off |

### Output Location

| Option | Behavior |
|--------|----------|
| **Same as source** | Saves `.md` next to `.docx` |
| **Custom folder** | All output goes to selected folder |

---

## Theme Selection

7 built-in color themes with carefully curated palettes:

### VS Code Dark (Default)
| Role | Color | Hex |
|------|-------|-----|
| Background | ![#1e1e1e](https://via.placeholder.com/20/1e1e1e/1e1e1e) | `#1e1e1e` |
| Foreground | ![#d4d4d4](https://via.placeholder.com/20/d4d4d4/d4d4d4) | `#d4d4d4` |
| Accent | ![#007acc](https://via.placeholder.com/20/007acc/007acc) | `#007acc` |
| Accent Hover | ![#0098ff](https://via.placeholder.com/20/0098ff/0098ff) | `#0098ff` |
| Secondary BG | ![#2d2d30](https://via.placeholder.com/20/2d2d30/2d2d30) | `#2d2d30` |
| Success | ![#4caf50](https://via.placeholder.com/20/4caf50/4caf50) | `#4caf50` |
| Warning | ![#ff9800](https://via.placeholder.com/20/ff9800/ff9800) | `#ff9800` |
| Error | ![#f44336](https://via.placeholder.com/20/f44336/f44336) | `#f44336` |

### VS Code Light
| Role | Color | Hex |
|------|-------|-----|
| Background | ![#ffffff](https://via.placeholder.com/20/ffffff/ffffff) | `#ffffff` |
| Foreground | ![#1e1e1e](https://via.placeholder.com/20/1e1e1e/1e1e1e) | `#1e1e1e` |
| Accent | ![#007acc](https://via.placeholder.com/20/007acc/007acc) | `#007acc` |
| Accent Hover | ![#0098ff](https://via.placeholder.com/20/0098ff/0098ff) | `#0098ff` |
| Secondary BG | ![#f3f3f3](https://via.placeholder.com/20/f3f3f3/f3f3f3) | `#f3f3f3` |
| Success | ![#388e3c](https://via.placeholder.com/20/388e3c/388e3c) | `#388e3c` |
| Warning | ![#f57c00](https://via.placeholder.com/20/f57c00/f57c00) | `#f57c00` |
| Error | ![#d32f2f](https://via.placeholder.com/20/d32f2f/d32f2f) | `#d32f2f` |

### Dracula
| Role | Color | Hex |
|------|-------|-----|
| Background | ![#282a36](https://via.placeholder.com/20/282a36/282a36) | `#282a36` |
| Foreground | ![#f8f8f2](https://via.placeholder.com/20/f8f8f2/f8f8f2) | `#f8f8f2` |
| Accent | ![#bd93f9](https://via.placeholder.com/20/bd93f9/bd93f9) | `#bd93f9` |
| Accent Hover | ![#ff79c6](https://via.placeholder.com/20/ff79c6/ff79c6) | `#ff79c6` |
| Secondary BG | ![#44475a](https://via.placeholder.com/20/44475a/44475a) | `#44475a` |
| Success | ![#50fa7b](https://via.placeholder.com/20/50fa7b/50fa7b) | `#50fa7b` |
| Warning | ![#ffb86c](https://via.placeholder.com/20/ffb86c/ffb86c) | `#ffb86c` |
| Error | ![#ff5555](https://via.placeholder.com/20/ff5555/ff5555) | `#ff5555` |

### Nord
| Role | Color | Hex |
|------|-------|-----|
| Background | ![#2e3440](https://via.placeholder.com/20/2e3440/2e3440) | `#2e3440` |
| Foreground | ![#eceff4](https://via.placeholder.com/20/eceff4/eceff4) | `#eceff4` |
| Accent | ![#88c0d0](https://via.placeholder.com/20/88c0d0/88c0d0) | `#88c0d0` |
| Accent Hover | ![#8fbcbb](https://via.placeholder.com/20/8fbcbb/8fbcbb) | `#8fbcbb` |
| Secondary BG | ![#3b4252](https://via.placeholder.com/20/3b4252/3b4252) | `#3b4252` |
| Success | ![#a3be8c](https://via.placeholder.com/20/a3be8c/a3be8c) | `#a3be8c` |
| Warning | ![#ebcb8b](https://via.placeholder.com/20/ebcb8b/ebcb8b) | `#ebcb8b` |
| Error | ![#bf616a](https://via.placeholder.com/20/bf616a/bf616a) | `#bf616a` |

### Solarized Dark
| Role | Color | Hex |
|------|-------|-----|
| Background | ![#002b36](https://via.placeholder.com/20/002b36/002b36) | `#002b36` |
| Foreground | ![#839496](https://via.placeholder.com/20/839496/839496) | `#839496` |
| Accent | ![#268bd2](https://via.placeholder.com/20/268bd2/268bd2) | `#268bd2` |
| Accent Hover | ![#2aa198](https://via.placeholder.com/20/2aa198/2aa198) | `#2aa198` |
| Secondary BG | ![#073642](https://via.placeholder.com/20/073642/073642) | `#073642` |
| Success | ![#859900](https://via.placeholder.com/20/859900/859900) | `#859900` |
| Warning | ![#b58900](https://via.placeholder.com/20/b58900/b58900) | `#b58900` |
| Error | ![#dc322f](https://via.placeholder.com/20/dc322f/dc322f) | `#dc322f` |

### Solarized Light
| Role | Color | Hex |
|------|-------|-----|
| Background | ![#fdf6e3](https://via.placeholder.com/20/fdf6e3/fdf6e3) | `#fdf6e3` |
| Foreground | ![#657b83](https://via.placeholder.com/20/657b83/657b83) | `#657b83` |
| Accent | ![#268bd2](https://via.placeholder.com/20/268bd2/268bd2) | `#268bd2` |
| Accent Hover | ![#2aa198](https://via.placeholder.com/20/2aa198/2aa198) | `#2aa198` |
| Secondary BG | ![#eee8d5](https://via.placeholder.com/20/eee8d5/eee8d5) | `#eee8d5` |
| Success | ![#859900](https://via.placeholder.com/20/859900/859900) | `#859900` |
| Warning | ![#b58900](https://via.placeholder.com/20/b58900/b58900) | `#b58900` |
| Error | ![#dc322f](https://via.placeholder.com/20/dc322f/dc322f) | `#dc322f` |

### High Contrast
| Role | Color | Hex |
|------|-------|-----|
| Background | ![#000000](https://via.placeholder.com/20/000000/000000) | `#000000` |
| Foreground | ![#ffffff](https://via.placeholder.com/20/ffffff/ffffff) | `#ffffff` |
| Accent | ![#00ff00](https://via.placeholder.com/20/00ff00/00ff00) | `#00ff00` |
| Accent Hover | ![#ffff00](https://via.placeholder.com/20/ffff00/ffff00) | `#ffff00` |
| Secondary BG | ![#1a1a1a](https://via.placeholder.com/20/1a1a1a/1a1a1a) | `#1a1a1a` |
| Success | ![#00ff00](https://via.placeholder.com/20/00ff00/00ff00) | `#00ff00` |
| Warning | ![#ffff00](https://via.placeholder.com/20/ffff00/ffff00) | `#ffff00` |
| Error | ![#ff0000](https://via.placeholder.com/20/ff0000/ff0000) | `#ff0000` |

> 💡 **Tip:** Theme changes apply immediately. Press `Ctrl+T` to cycle through themes.

---

## Detection Patterns (Advanced)

Customize code detection via JSON configuration.

### Accessing Pattern Editor
1. Open **Options**
2. Click **Edit Patterns**
3. JSON editor opens

### Pattern Structure
```json
{
  "power_query": {
    "keywords": ["let", "in", "#\"", "Source ="],
    "patterns": ["^let\\s*$", "^in\\s*$"]
  },
  "dax": {
    "keywords": ["CALCULATE", "SUMX", "FILTER", ":="],
    "patterns": ["^\\s*\\w+\\s*:?="]
  }
}
```

### Adding Custom Patterns
Add keywords or regex patterns to detect additional code types.

> ⚠️ Invalid JSON will be rejected. Use a JSON validator if needed.

---

## Preferences File

Settings are saved to `markify_prefs.json` in the application directory.

### Stored Preferences
- Last used theme
- Output folder path
- Formatting toggles
- Window size/position
- Recent files list

### Reset to Defaults
Delete `markify_prefs.json` to reset all settings.

---

## YAML Front Matter Options

When enabled, adds metadata header:

```yaml
---
title: "Document Title"
date: 2026-01-06
slug: document-title
draft: false
---
```

### Variables Available
| Variable | Value |
|----------|-------|
| `title` | Extracted from document |
| `date` | Conversion date |
| `slug` | URL-friendly title |
| `draft` | Always `false` |

---

## Template System

Create custom output templates.

### Template Variables
| Variable | Replacement |
|----------|-------------|
| `{{filename}}` | Source filename |
| `{{date}}` | Current date |
| `{{time}}` | Current time |
| `{{content}}` | Converted Markdown |

### Example Template
```markdown
# {{filename}}

> Converted on {{date}} at {{time}}

{{content}}
```

See [[Export Formats]] for more template options.
