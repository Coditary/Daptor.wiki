# Launch-Profile

Debug-Targets werden in **`definitions.yaml`** konfiguriert (Standard: `~/.config/daptor/definitions.yaml`). Referenz in `config.yaml`:

```yaml
definitions: definitions.yaml
```

---

## Struktur

```yaml
default_profile: python

adapters:
  python: { ... }
  native: { ... }

profiles:
  python: { ... }
  cpp: { ... }
  rr: { ... }
```

| Abschnitt | Zweck |
|-----------|-------|
| `default_profile` | Fallback wenn kein Profil matcht |
| `adapters` | Wie der DAP-Adapter gestartet wird |
| `profiles` | Wann welcher Adapter für welches Target gilt |

---

## Adapter

```yaml
adapters:
  python:
    command: python3
    args: ["-m", "debugpy.adapter"]
    initialize:
      adapterID: debugpy
    launch:
      type: debugpy
      request: launch
      stopOnEntry: true
      justMyCode: false
      console: integratedTerminal
    ui:
      debugpy_launch_defaults: true

  native:
    command: lldb-dap
    args: []
    initialize:
      adapterID: lldb-dap
    launch:
      type: lldb
      request: launch
    ui:
      lldb_stdio: true
      line_buffered_console: true
      assume_function_breakpoints: true
```

| Adapter-Key | Beschreibung |
|-------------|--------------|
| `command` | Executable (Pflicht) |
| `args` | Argumente |
| `initialize` | DAP `initialize`-Request Felder |
| `launch` | Default Launch-Request Felder |
| `ui` | Daptor-spezifische UI-Hints |

---

## Profile

```yaml
profiles:
  python:
    adapter: python
    priority: 10
    match:
      extensions: [".py"]
    resolve:
      program: ${target}
```

| Key | Beschreibung |
|-----|--------------|
| `adapter` | Referenz auf `adapters.*` |
| `backend` | `dap` (Standard) oder `rr` |
| `priority` | Höher = bevorzugt bei mehreren Matches |
| `match` | Bedingungen für Auto-Auswahl |
| `resolve` | Template-Felder für Launch |
| `launch` | Zusätzliche Launch-Overrides |
| `prelaunch` | Shell-Befehle vor dem Start |
| `workspace` | Workspace-Root Template |
| `path_map` | Pfad-Umschreibungen |

---

## Match-Bedingungen

```yaml
match:
  extensions: [".py", ".pyw"]
  files: [go.mod]
  executable: true
  go_binary: true
```

| Key | Matcht wenn |
|-----|-------------|
| `extensions` | Dateiendung passt |
| `files` | Dateiname im Workspace existiert |
| `executable` | Target ist ausführbare Datei |
| `go_binary` | Go-ELF-Binary (heuristisch) |

---

## Resolve-Templates

Platzhalter in `resolve`-Werten:

| Template | Bedeutung |
|----------|-----------|
| `${target}` | Übergebenes Target (Pfad/Programm) |
| `${workspace}` | Workspace-Root |
| `${binary}` | Aufgelöster Binary-Pfad |
| `${binary_probe:path}` | Binary neben Source suchen |
| `${go_package:path}` | Go-Package aus Pfad |
| `${name:path}` | Letztes Pfad-Segment |
| `${package}` | Aufgelöstes Go-Package |

---

## Eingebaute Profile (Template)

| Profil | Match | Adapter |
|--------|-------|---------|
| `python` | `.py` | debugpy |
| `go` | `.go` | Delve |
| `go-mod` | `go.mod` | Delve |
| `go-binary` | Go-Executable | Delve |
| `go-build` | `.go` + prelaunch build | Delve |
| `native` | Executable | lldb-dap |
| `cpp` | `.cpp`, `.cc`, `.cxx` | lldb-dap + g++ prelaunch |
| `rr` | explizit | rr replay |

---

## CLI-Overrides

```bash
# Profil erzwingen
./cpp/build/daptor --profile cpp main.cpp

# Adapter erzwingen
./cpp/build/daptor --adapter native ./binary

# Binary überschreiben
./cpp/build/daptor --binary /tmp/out.bin --profile native source.c

# Workspace setzen
./cpp/build/daptor --workspace /projekt script.py
```

---

## Beispiel: Eigenes Rust-Profil (Skizze)

```yaml
profiles:
  rust:
    adapter: native
    priority: 12
    match:
      extensions: [".rs"]
    resolve:
      binary: ${workspace}/target/debug/${name:${target}}
      program: ${binary}
    prelaunch:
      - cargo build
```

> Erfordert lldb-dap mit Rust-Debug-Symbolen (`cargo build` mit debug=2).

---

## Beispiel: Python mit virtuellem Env

```yaml
adapters:
  python:
    command: /home/user/venv/bin/python
    args: ["-m", "debugpy.adapter"]
    # ...
```

Oder `prelaunch` im Profil:

```yaml
profiles:
  python-venv:
    adapter: python
    priority: 15
    match:
      files: [.venv/bin/python]
    resolve:
      program: ${target}
    workspace: ${workspace}
```

---

## Fehlerbehebung

**„no launch definitions found"**  
→ `definitions.yaml` anlegen oder Pfad in `config.yaml` prüfen.

**„rr requires a built executable"**  
→ `--profile rr` braucht kompilierte Binary, keine `.c`-Quelldatei.

**Falsches Profil gewählt**  
→ `--profile` setzen oder `priority` / `match` anpassen.
