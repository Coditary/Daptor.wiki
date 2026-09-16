# Tastenkürzel

Standard-Keys sind in `config.yaml` unter `keybindings` remappable.

---

## Debug-Steuerung

| Taste | Aktion | Config-Key |
|-------|--------|------------|
| `c` | Continue / Pause | `continue` |
| `n` | Step Over | `step_over` |
| `i` | Step Into | `step_into` |
| `u` | Step Out | `step_out` |
| `b` | Breakpoint togglen (Source) | `breakpoint` |
| Space | Breakpoint togglen (Alt.) | (fest, nicht in config) |
| `F5` | Continue | `continue_fn` |
| `F9` | Breakpoint | `breakpoint_fn` |
| `F10` | Step Over | `step_over_fn` |
| `F11` | Step Into | `step_out_fn` |
| `Shift+F11` | Step Out | (fest) |
| `F12` | Step Out | `step_out_fn` |

Controls-Leiste oben: **`1`–`9`** senden Play/Pause, Step, Restart, Terminate, …

---

## Navigation & Fokus

| Taste | Aktion | Config-Key |
|-------|--------|------------|
| `Tab` | Fokus zwischen Zonen | — |
| `[` / `]` | Panel-Tab prev/next | `panel_prev` / `panel_next` |
| `<` / `>` | Panel-Tab prev/next (Alt.) | (fest) |
| `r` | REPL fokussieren | `focus_repl` |
| `f` | Follow Execution togglen | `follow_execution` |
| `p` | File Picker (Source) | `file_picker` |
| `q` | Beenden | `quit` |
| `Esc` | Beenden / Eingabe abbrechen | (fest) |

---

## Layout

| Taste | Aktion |
|-------|--------|
| `Alt + ←` | Sidebar schmaler |
| `Alt + →` | Sidebar breiter |
| `Alt + ↑` | Bottom-Tray kleiner |
| `Alt + ↓` | Bottom-Tray größer |
| `Ctrl + Tab` | Layout-Leaf wechseln |
| Maus Drag | Divider verschieben |

---

## Listen-Navigation (in den meisten Panels)

| Taste | Aktion |
|-------|--------|
| `j` / `↓` | Nächster Eintrag |
| `k` / `↑` | Vorheriger Eintrag |
| Enter | Aktivieren / Expand / Edit |
| Esc | Inline-Edit abbrechen |

---

## Memory-Panel

| Taste | Aktion |
|-------|--------|
| `g` | Adress-Feld |
| `/` | Such-Feld |
| `e` | Hex-Zeile bearbeiten |
| `n` / `N` | Suchtreffer next/prev |
| Esc | Eingabe abbrechen |

---

## Network-Panel

| Taste | Aktion |
|-------|--------|
| `v` | View umschalten |
| `f`, `d`, `e`, `r`, `s`, `n` | Panel-Aktionen |

---

## Remapping in config.yaml

```yaml
keybindings:
  continue: c
  step_over: n
  step_into: i
  step_out: u
  breakpoint: b
  focus_repl: r
  follow_execution: f
  file_picker: p
  panel_prev: "["
  panel_next: "]"
  quit: q
  continue_fn: f5
  step_over_fn: f10
  step_into_fn: f11
  step_out_fn: f12
  breakpoint_fn: f9
```

### Binding-Syntax

| Wert | Bedeutung |
|------|-----------|
| `c`, `n`, … | Einzelzeichen |
| `space` | Leertaste |
| `escape` / `esc` | Escape |
| `tab` | Tab |
| `enter` | Enter |
| `f1` … `f12` | Funktionstasten |
| `ctrl+x` | Mit Modifikator |
| `alt+x` | Alt + Taste |
| `shift+x` | Shift + Taste |

Kombinationen: `ctrl+shift+f5`

---

## Eingabe-Modus

Wenn du in einem **Textfeld** bist (REPL, Watch, Memory, Breakpoint-Condition):

- **`Esc`** bricht ab und kehrt zur Liste zurück
- **`Enter`** bestätigt
- **`q`** und **`Esc`** beenden **nicht** die App solange ein Input aktiv ist

---

## Beispiel: vim-artige Keys

```yaml
keybindings:
  continue: space
  step_over: l
  step_into: j
  step_out: k
  breakpoint: b
  focus_repl: ":"
  panel_prev: h
  panel_next: l
  quit: q
```

> Achtung: Konflikte mit Panel-internen Keys (`j`/`k` in Listen) prüfen.
