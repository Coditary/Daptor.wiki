# Custom Sidebar

Die **Sidebar** ist die linke Spalte mit Tab-Panels (Variablen, Breakpoints, Memory, …). Sie wird vollständig über `layout.docks.left` in `config.yaml` definiert.

---

## Grundprinzip

```yaml
layout:
  sidebar_pct: 28          # Breite in % (1–99)
  bottom_pct: 30           # Höhe des unteren Bereichs
  docks:
    left:
      - panel: variables
      - panel: threads
      - panel: breakpoints
    center:
      - panel: source
    bottom:
      - panel: repl
      - panel: console
```

Jeder Eintrag in `left` wird ein **Tab** in der Sidebar. Mit `[` / `]` (oder `<` / `>`) wechselst du zwischen den Tabs.

---

## Panel-Einträge

### Kurzform (String)

```yaml
left:
  - variables
  - watches
  - breakpoints
```

Entspricht `{ panel: variables }` usw.

### Langform (Objekt)

```yaml
left:
  - panel: variables
    scope: Locals
    label: "Meine Locals"
```

| Key | Typ | Beschreibung |
|-----|-----|--------------|
| `panel` | string | Panel-Typ (Pflicht) |
| `scope` | string | Nur `variables`: DAP-Scope-Name filtern |
| `breakpoint` | string | Nur `breakpoints`: `source`, `function`, `data`, `exception` |
| `thread_filter` | string | Nur `threads`: `stopped` oder `running` |
| `thread_id` | int | Nur `threads`: feste Thread-ID |
| `thread_name` | string | Nur `threads`: Anzeige-Label für Thread-Panel |
| `label` | string | Eigener Tab-Name (sonst auto-generiert) |

---

## Verfügbare Panel-Typen (Sidebar)

| `panel`-Wert | Aliase | Beschreibung |
|--------------|--------|--------------|
| `variables` | `scopes`, `scope` | DAP-Scopes und Variablen |
| `watches` | `watch` | Watch-Ausdrücke |
| `threads` | `stacks`, `stack` | Call Stack / Threads |
| `breakpoints` | `breakpoint` | Breakpoint-Listen |
| `memory` | — | Hex-Memory-View |
| `disassembly` | `disassembly_asm`, `asm` | Disassembly (Mnemonics) |
| `disassembly_bytes` | `bytes` | Disassembly (Raw Bytes) |
| `runtime_source` | — | Von der Runtime geladene Quellen |
| `file_tree` | `files` | Workspace-Dateibaum |
| `resources` | — | DAP-Resources |

Panels wie `source`, `repl`, `console`, `network` gehören typischerweise in `center` bzw. `bottom`, können aber auch links platziert werden.

---

## Beispiel 1: Minimal (Debugging-fokussiert)

Schlanke Sidebar — nur Locals, Stack, Breakpoints:

```yaml
layout:
  sidebar_pct: 22
  bottom_pct: 25
  docks:
    left:
      - panel: variables
        scope: Locals
        label: Locals
      - panel: threads
      - panel: breakpoints
    center:
      - panel: source
    bottom:
      - panel: repl
      - panel: console
```

---

## Beispiel 2: Vollständig (alle Debug-Panels)

Entspricht dem Repository-Template, leicht erweitert:

```yaml
layout:
  sidebar_pct: 30
  bottom_pct: 35
  docks:
    left:
      - panel: variables
        scope: Locals
        label: Locals
      - panel: variables
        scope: Globals
        label: Globals
      - panel: watches
      - panel: threads
      - panel: breakpoints
        breakpoint: source
        label: BP · Source
      - panel: breakpoints
        breakpoint: data
        label: BP · Data
      - panel: memory
      - panel: disassembly
      - panel: file_tree
      - panel: resources
    center:
      - panel: source
    bottom:
      - panel: repl
      - panel: console
      - panel: network
```

---

## Beispiel 3: Low-Level / Reverse Debugging

Für C/C++ und rr — Memory und Disassembly im Vordergrund:

```yaml
layout:
  sidebar_pct: 35
  bottom_pct: 20
  docks:
    left:
      - panel: memory
        label: Mem
      - panel: disassembly
        label: ASM
      - panel: disassembly_bytes
        label: Hex
      - panel: variables
        scope: Locals
      - panel: threads
      - panel: breakpoints
    center:
      - panel: source
    bottom:
      - panel: console
```

Memory-Tasten (wenn Memory-Panel fokussiert):

| Key | Aktion |
|-----|--------|
| `g` | Adress-Eingabe (Hex oder `&symbol`) |
| `/` | Suche in geladenem Memory |
| `e` | Hex-Zeile bearbeiten (schreiben) |
| `n` / `N` | Nächster / vorheriger Suchtreffer |
| `Esc` | Eingabe abbrechen |

---

## Beispiel 4: Multi-Scope Variablen

Mehrere Variablen-Tabs mit festen Scope-Filtern:

```yaml
left:
  - panel: variables
    scope: Locals
    label: "◆ Locals"
  - panel: variables
    scope: Globals
    label: "◆ Globals"
  - panel: variables
    scope: "Registers"
    label: "◆ Regs"
```

Der `scope`-Name muss exakt dem DAP-Scope-Namen entsprechen (Groß/Kleinschreibung beachten).

---

## Beispiel 5: Thread-Filter

Nur gestoppte Threads anzeigen:

```yaml
left:
  - panel: threads
    thread_filter: stopped
    label: Stopped Threads
  - panel: threads
    thread_filter: running
    label: Running
```

---

## Tab-Labels

Ohne `label` generiert Daptor automatisch:

- Basis: Panel-Typ (`Variables`, `Memory`, …)
- Mit Scope: `Variables · Locals`
- Mit Breakpoint-Filter: `Breakpoints · Source`

Mit `label` überschreibst du den Tab-Namen komplett — praktisch für kurze Namen auf schmalen Terminals.

---

## Sidebar-Breite

```yaml
layout:
  sidebar_pct: 25   # 25 % der Terminalbreite
```

Zur Laufzeit: **`Alt + ←`** schmaler, **`Alt + →`** breiter (zeigt kurz den neuen Wert in der Statusleiste).

---

## Panels zur Laufzeit verschieben

Du kannst Tabs per **Maus** zwischen links, mitte und unten ziehen — unabhängig von der Start-Config. Beim Neustart gilt wieder `config.yaml`.

---

## Center und Bottom

Die Sidebar ist nur `docks.left`. Center und Bottom folgen demselben Schema:

```yaml
docks:
  center:
    - panel: source
  bottom:
    - panel: repl
    - panel: console
    - panel: network
```

Ein Panel-Typ sollte idealerweise nur **einmal** vorkommen — doppelte `memory`-Einträge erzeugen zwei unabhängige Instanzen.

---

## Tipps

1. **Schmale Terminals** — weniger Tabs, kurze `label`-Namen, `sidebar_pct: 20`
2. **Python** — Locals + Watches + Breakpoints reichen meist
3. **C/C++** — Memory + Disassembly hinzufügen
4. **Config testen** — nach Änderung Daptor neu starten (Layout wird beim Start geladen)
