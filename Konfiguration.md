# Konfiguration

Daptor speichert Benutzer-Einstellungen unter **`~/.config/daptor/`** (XDG). Drei Dateien bilden das System:

| Datei | Inhalt |
|-------|--------|
| `config.yaml` | Layout, Keybindings, Theme-Pfad, Pfade |
| `definitions.yaml` | DAP-Adapter und Launch-Profile |
| `theme.json` | Farben für UI und Syntax |

JSON/YAML-Schemas im Repository: [`schemas/`](https://github.com/Coditary/Daptor/tree/main/schemas).

---

## config.yaml — Grundstruktur

```yaml
definitions: definitions.yaml

theme:
  file: theme.json

paths:
  tree_sitter_dir: ~/.local/share/dap/tree-sitter

layout:
  sidebar_pct: 25
  bottom_pct: 35
  docks:
    left: [...]
    center: [...]
    bottom: [...]

keybindings:
  continue: c
  step_over: n
  # ...
```

### `definitions`

Relativer oder absoluter Pfad zur Launch-Definitionen. Standard: `definitions.yaml` im selben Ordner.

Alternativ können `adapters` und `profiles` **inline** in `config.yaml` stehen — für kleine Setups.

### `theme.file`

Pfad zur Theme-JSON, relativ zum Config-Verzeichnis. Siehe [Theme](Theme).

### `paths.tree_sitter_dir`

Verzeichnis mit Tree-sitter-Grammatiken pro Sprache. Tilde (`~`) wird expandiert.

### `layout`

| Key | Typ | Default | Beschreibung |
|-----|-----|---------|--------------|
| `sidebar_pct` | 1–99 | 25 | Breite der linken Spalte in % |
| `bottom_pct` | 1–99 | 35 | Höhe des unteren Bereichs in % |
| `docks.left` | Panel-Liste | siehe Template | Sidebar-Tabs |
| `docks.center` | Panel-Liste | `[source]` | Mittlerer Bereich |
| `docks.bottom` | Panel-Liste | repl, console, … | Unterer Bereich |

Details zur Sidebar: [Custom Sidebar](Custom-Sidebar).

---

## Config-Pfad überschreiben

```bash
export DAPTOR_CONFIG=/pfad/zu/meiner/config.yaml
./cpp/build/daptor script.py
```

`DAPTOR_THEME` überschreibt den Theme-Pfad unabhängig von `theme.file`.

---

## Layout zur Laufzeit anpassen

Neben der Config kann das Layout **interaktiv** geändert werden:

| Aktion | Steuerung |
|--------|-----------|
| Sidebar/Bottom vergrößern | `Alt` + Pfeiltasten |
| Panel-Tabs wechseln | `[` / `]` (Sidebar oder Bottom fokussiert) |
| Panels per Drag & Drop | Maus — Tabs zwischen Regionen ziehen |
| Fokus zwischen Zonen | `Tab` |

> Layout-Persistenz beim Beenden ist geplant, noch nicht implementiert.

---

## Mehrere Config-Profile

Du kannst mehrere Config-Dateien pflegen und per Umgebungsvariable wählen:

```bash
DAPTOR_CONFIG=~/.config/daptor/work.yaml ./cpp/build/daptor app.py
DAPTOR_CONFIG=~/.config/daptor/minimal.yaml ./cpp/build/daptor app.py
```

Jede Datei kann eigene `layout.docks` und `keybindings` referenzieren.

---

## Validierung

Die Schemas unter `schemas/config.schema.yaml` und `schemas/theme.schema.json` dokumentieren alle erlaubten Keys. Bei unbekannten Keys in `config.yaml` werden diese ignoriert (striktes Schema nur für externe Validatoren).
