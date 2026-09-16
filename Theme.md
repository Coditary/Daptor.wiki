# Theme

Farben werden in **`theme.json`** definiert, referenziert von `config.yaml`:

```yaml
theme:
  file: theme.json
```

Override:

```bash
export DAPTOR_THEME=/pfad/zu/theme.json
```

---

## Struktur

```json
{
  "ui": {
    "background": [R, G, B],
    "text": [R, G, B],
    "muted": [R, G, B],
    "accent": [R, G, B],
    "divider": [R, G, B],
    "selected": { "fg": [...], "bg": [...], "bold": true },
    "colors": { ... }
  },
  "syntax": {
    "background": [R, G, B],
    "colors": { ... }
  }
}
```

RGB-Werte: `[0–255, 0–255, 0–255]`

---

## UI-Basis-Farben

| Key | Verwendung |
|-----|------------|
| `background` | Panel-Hintergrund |
| `text` | Standard-Text |
| `muted` | Deaktiviert / Placeholder |
| `accent` | Hervorhebungen, Divider-Fokus |
| `divider` | Split-Linien |
| `selected` | Listenauswahl |

---

## UI Detail-Farben (`ui.colors`)

| Key | Verwendung |
|-----|------------|
| `border_normal` | Panel-Rahmen |
| `border_focused` | Fokussierter Rahmen |
| `title_normal` | Tab-Titel |
| `title_focused` | Aktiver Tab |
| `label` | Form-Labels |
| `selection` | Textauswahl |
| `scope_header` | Scope-Sektions-Header |
| `variable_name` | Variablenname |
| `variable_value` | Variablenwert |
| `breakpoint_marker` | Breakpoint in Source |
| `console_stdout` | Console stdout |
| `console_stderr` | Console stderr |
| **`status_bar`** | **Footer / Statusleiste** |
| `divider` | Trennlinien |
| `control_play` | Play-Button |
| `control_step` | Step-Buttons |
| `control_stop` | Stop/Terminate |
| `scrollbar_thumb` | Scrollbar |
| `scrollbar_track` | Scrollbar-Hintergrund |

Details zum Footer: [Custom Footer](Custom-Footer).

---

## Syntax-Farben (`syntax.colors`)

| Key | Token-Typ |
|-----|-----------|
| `keyword` | Keywords |
| `string` | Strings |
| `comment` | Kommentare |
| `function` | Funktionsnamen |
| `type` | Typen |
| `number` | Zahlen |
| `variable` | Variablen |
| `default_text` | Fallback |
| `line_number` | Zeilennummern |
| `execution_row` | Aktuelle Ausführungszeile |
| `cursor_row` | Cursor-Zeile |

Tree-sitter muss für die Sprache installiert sein, sonst greift nur `default_text`.

---

## Style-Format

Einfach (nur Vordergrund):

```json
"string": [180, 220, 140]
```

Vollständig:

```json
"keyword": {
  "fg": [200, 140, 220],
  "bg": [40, 30, 50],
  "bold": true,
  "dim": false
}
```

---

## Beispiel: Dracula-inspiriert

```json
{
  "ui": {
    "background": [40, 42, 54],
    "text": [248, 248, 242],
    "muted": [98, 114, 164],
    "accent": [189, 147, 249],
    "divider": [68, 71, 90],
    "selected": { "fg": [40, 42, 54], "bg": [189, 147, 249] },
    "colors": {
      "border_focused": [189, 147, 249],
      "status_bar": { "fg": [248, 248, 242], "bg": [68, 71, 90] },
      "console_stderr": [255, 85, 85],
      "console_stdout": [80, 250, 123],
      "control_play": { "fg": [80, 250, 123], "bold": true }
    }
  },
  "syntax": {
    "background": [40, 42, 54],
    "colors": {
      "keyword": { "fg": [255, 121, 198], "bold": true },
      "string": [241, 250, 140],
      "comment": [98, 114, 164],
      "function": [141, 221, 255],
      "number": [189, 147, 249],
      "default_text": [248, 248, 242],
      "execution_row": { "fg": [248, 248, 242], "bg": [52, 80, 60], "bold": true },
      "cursor_row": { "fg": [248, 248, 242], "bg": [55, 58, 72] }
    }
  }
}
```

---

## Schema

Vollständiges Schema: [`schemas/theme.schema.json`](https://github.com/Coditary/Daptor/tree/main/schemas/theme.schema.json)

Unbekannte Keys werden ignoriert. Fehlende Keys fallen auf interne Defaults zurück.

---

## Tipps

1. **Footer + Accent abstimmen** — `status_bar.bg` und `accent` harmonisch wählen
2. **execution_row** — gut sichtbar halten (aktuelle Debug-Zeile)
3. **console_stderr** — deutlich von stdout unterscheiden
4. Theme-Änderungen erfordern **Neustart** von Daptor
