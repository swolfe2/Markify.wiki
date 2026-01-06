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

7 built-in color themes:

| Theme | Style |
|-------|-------|
| **Default Dark** | Dark gray background |
| **Dracula** | Purple/pink accents |
| **Nord** | Arctic blue tones |
| **Solarized Dark** | Warm dark palette |
| **Solarized Light** | Warm light palette |
| **Monokai** | Classic editor colors |
| **One Dark** | Atom editor style |

Theme changes apply immediately.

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
