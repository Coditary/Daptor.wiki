# Panels

Übersicht aller Panel-Typen, ihrer Region und spezieller Filter.

---

## Regionen

| Region | Config-Key | Typische Panels |
|--------|------------|-----------------|
| Sidebar (links) | `layout.docks.left` | Variables, Memory, Breakpoints, … |
| Center (mitte) | `layout.docks.center` | Source |
| Bottom (unten) | `layout.docks.bottom` | REPL, Console, Network |

---

## Alle Panel-Typen

| Config-Name | Aliase | Region | Beschreibung |
|-------------|--------|--------|--------------|
| `variables` | `scopes`, `scope` | Sidebar | DAP Scopes + Variablen, expandierbar |
| `watches` | `watch` | Sidebar | Evaluierte Watch-Ausdrücke |
| `threads` | `stacks`, `stack` | Sidebar | Call Stack, Thread-Wechsel |
| `breakpoints` | `breakpoint` | Sidebar | Source/Data/Function/Exception BP |
| `memory` | — | Sidebar | Hex-Dump, Suche, Schreiben |
| `disassembly` | `asm`, `disassembly_asm` | Sidebar | Disassembly (Instruktionen) |
| `disassembly_bytes` | `bytes` | Sidebar | Disassembly (Byte-Ansicht) |
| `runtime_source` | — | Sidebar | Runtime-geladene Quellen |
| `file_tree` | `files` | Sidebar | Workspace-Dateien |
| `resources` | — | Sidebar | DAP Resources |
| `source` | — | Center | Quellcode + Breakpoints |
| `repl` | — | Bottom | DAP Evaluate (Ausdrücke) |
| `console` | — | Bottom | stdout/stderr des Debuggees |
| `network` | — | Bottom | HTTP-Traffic + Compose |

---

## Variables (Scopes)

```yaml
- panel: variables
  scope: Locals
```

- **`scope`** filtert auf einen DAP-Scope-Namen
- Ohne Filter: alle Scopes als aufklappbare Sektionen
- Enter auf Variable: Wert bearbeiten (wenn Adapter unterstützt)
- Expand/Collapse mit Enter auf Scope-Header

---

## Watches

```yaml
- panel: watches
```

- `a` — neue Watch hinzufügen
- Enter auf Watch — Ausdruck bearbeiten
- Enter auf leere Zeile — neue Watch
- Esc — Eingabe abbrechen

---

## Threads / Stack

```yaml
- panel: threads
  thread_filter: stopped
  thread_id: 1
  thread_name: "MainThread"
```

| Filter | Wirkung |
|--------|---------|
| `thread_filter: stopped` | Nur blockierte Threads |
| `thread_filter: running` | Nur laufende Threads |
| `thread_id` | Feste Thread-ID |
| `thread_name` | Label im Tab |

Enter auf Frame — Source zu diesem Frame öffnen.

---

## Breakpoints

```yaml
- panel: breakpoints
  breakpoint: source
```

| `breakpoint` | Zeigt |
|--------------|-------|
| `source` | Datei:Zeile Breakpoints |
| `function` | Funktions-Breakpoints |
| `data` | Data Breakpoints |
| `exception` | Exception Breakpoints |

Enter — Bedingung bearbeiten. Space — enabled/disabled togglen.

---

## Memory

```yaml
- panel: memory
```

| Key (Memory-Fokus) | Aktion |
|--------------------|--------|
| `g` | Adresse eingeben (0x… oder `&symbol`) |
| `/` | In geladenem Memory suchen |
| `e` | Hex-Zeile editieren |
| `n` / `N` | Nächster/vorheriger Suchtreffer |
| `Enter` | Adresse/Suche/Eingabe bestätigen |
| `Esc` | Eingabe abbrechen |
| `Tab` | Zwischen Adress- und Suchfeld |

Refresh-Button (↻) in der Titelleiste lädt Memory neu.

---

## Disassembly

Zwei Varianten:

```yaml
- panel: disassembly      # Mnemonics
- panel: disassembly_bytes # Raw hex
```

Aktualisiert sich beim Stoppen; Refresh über Titelleiste.

---

## Source (Center)

```yaml
center:
  - panel: source
```

| Key (Source-Fokus) | Aktion |
|--------------------|--------|
| `b` / Space | Breakpoint togglen |
| `j` / `k` / Pfeile | Zeilen navigation |
| `p` | File Picker |
| `f` | Follow execution togglen |
| Maus-Klick | Cursor setzen |

---

## REPL

```yaml
bottom:
  - panel: repl
```

- DAP `evaluate` im aktuellen Frame
- `r` — Fokus von überall
- Pfeil hoch/runter — History
- Enter — Ausdruck senden

---

## Console

```yaml
bottom:
  - panel: console
```

- Zeigt Programm-Output (stdout/stderr)
- Bei interaktiven Programmen: hier tippen wenn stdin an Debuggee gebunden
- Esc — Eingabemodus verlassen

---

## Network

```yaml
bottom:
  - panel: network
```

| Key (Network-Fokus) | Aktion |
|---------------------|--------|
| `v` | Traffic ↔ Compose umschalten |
| `f` | Filter |
| `d` | Detail |
| `e` | Export |
| `r` | Replay |
| `s` | Send |
| `n` | New template |

Compose-Templates: `.daptor/compose-templates.json` im Workspace.

---

## File Tree

```yaml
- panel: file_tree
```

- Workspace-Dateien browsen
- Enter — Datei in Source öffnen

---

## Resources

```yaml
- panel: resources
```

DAP `readResource` — vom Adapter bereitgestellte Ressourcen.

---

## Mehrfach-Instanzen

Du kannst denselben Panel-Typ mehrfach eintragen — jede Instanz ist unabhängig:

```yaml
left:
  - panel: variables
    scope: Locals
  - panel: variables
    scope: Globals
  - panel: breakpoints
    breakpoint: source
  - panel: breakpoints
    breakpoint: data
```

Tab-Namen werden automatisch unterschieden (`Variables · Locals`, …) oder via `label` gesetzt.
