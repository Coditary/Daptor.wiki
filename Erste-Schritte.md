# Erste Schritte

## Voraussetzungen

### Python-Debugging

```bash
python3 -m pip install debugpy
```

### Build-Toolchain

| Tool | Zweck |
|------|-------|
| Rust (`cargo`, `rustc`) | DAP-Engine + CLI |
| CMake ≥ 3.20 | C++ UI Build |
| C++20 Compiler | Tuinator UI |
| `pkg-config` + **ncursesw** dev | Terminal-Rendering |

Fedora: `ncurses-devel`  
Debian/Ubuntu: `libncursesw-dev`

### Optional: Syntax-Highlighting

Tree-sitter-Grammatiken unter:

```
~/.local/share/dap/tree-sitter/<sprache>/
```

Oder per Config: `paths.tree_sitter_dir` in `config.yaml`.

---

## Repository klonen & bauen

```bash
git clone https://github.com/Coditary/Daptor.git
cd Daptor

# Rust-Engine + CLI
cargo build -p daptor-cli

# C++ UI (fetcht Tuinator beim ersten Mal)
cmake -S cpp -B cpp/build
cmake --build cpp/build
```

Das UI-Binary liegt unter `cpp/build/daptor`.

**Schneller UI-Build** (Wrapper-Skript):

```bash
./cpp/build-ui.sh          # nur bauen
./cpp/build-ui.sh run script.py   # bauen + starten
```

---

## Konfiguration einrichten

Daptor liest Config aus dem XDG-Verzeichnis:

```
~/.config/daptor/          # oder $XDG_CONFIG_HOME/daptor/
├── config.yaml
├── definitions.yaml
└── theme.json
```

Einmalig aus den Repository-Templates kopieren:

```bash
mkdir -p ~/.config/daptor
cp config/config.yaml ~/.config/daptor/config.yaml
cp config/definitions.yaml ~/.config/daptor/definitions.yaml
cp config/theme.json ~/.config/daptor/theme.json
```

---

## Ersten Debug-Lauf starten

### Python

```bash
./cpp/build/daptor mein_script.py
```

Daptor wählt automatisch das `python`-Profil (Extension `.py`).

### Native Binary (C/C++)

```bash
g++ -g -O0 -o mein_programm main.cpp
./cpp/build/daptor ./mein_programm
```

Das `native`-Profil wird für ausführbare Dateien gewählt.

### C++ Source direkt (mit Prelaunch-Build)

```bash
./cpp/build/daptor --profile cpp main.cpp
```

Das `cpp`-Profil kompiliert via `g++` und startet lldb-dap.

### Reverse Debugging (rr, Linux)

```bash
rr record ./mein_programm
./cpp/build/daptor --profile rr ./mein_programm
```

### Mock-Modus (nur UI)

```bash
./cpp/build/daptor --mock mein_script.py
```

Kein debugpy/lldb nötig — nützlich zum Testen von Layout und Theme.

---

## Über die Rust-CLI starten

```bash
cargo run -p daptor-cli -- run mein_script.py
cargo run -p daptor-cli -- run --mock mein_script.py
```

Die CLI ersetzt den Prozess durch `cpp/build/daptor`.

---

## Headless DAP-Test (ohne UI)

```bash
cargo run -p daptor-cli -- test mein_script.py
```

Startet debugpy, stepped einmal, continued — nur Terminal-Output, kein TUI.

---

## CLI-Optionen

```
daptor [optionen] <target> [program-args...]

  --mock              UI ohne DAP-Backend
  --profile <name>    Profil aus definitions.yaml erzwingen
  --adapter <name>    Adapter erzwingen
  --binary <path>     Binary-Pfad überschreiben
  --workspace <path>  Workspace-Root überschreiben
```

---

## Typischer Workflow

1. **Start** — Programm pausiert an Entry/Breakpoint
2. **Source** — Mitte zeigt Quellcode, Cursor auf aktueller Zeile
3. **Sidebar** — Variablen, Stacks, Breakpoints durch `[` / `]` wechseln
4. **Steppen** — `n` (over), `i` (into), `u` (out), `c` (continue)
5. **Breakpoint** — `b` im Source-Fokus
6. **REPL** — `r` fokussiert den Ausdrucks-Evaluator unten
7. **Beenden** — `q` oder `Esc` (wenn kein Input-Feld aktiv)

---

## Umgebungsvariablen

| Variable | Wirkung |
|----------|---------|
| `DAPTOR_CONFIG` | Absoluter Pfad zu `config.yaml` |
| `DAPTOR_THEME` | Absoluter Pfad zu `theme.json` |
| `DAP_TREE_SITTER_DIR` | Tree-sitter Grammatik-Verzeichnis |
| `XDG_CONFIG_HOME` | Basis für Config-Ordner |

---

## Häufige Probleme

**„no launch definitions found"**  
→ `definitions.yaml` fehlt. Template nach `~/.config/daptor/` kopieren.

**Terminal flackert / braucht TTY**  
→ Daptor direkt in einem Terminal starten, nicht per Pipe oder IDE-Task ohne TTY.

**Kein Syntax-Highlighting**  
→ Tree-sitter-Grammatik für die Sprache installieren oder `paths.tree_sitter_dir` setzen.

**lldb-dap nicht gefunden**  
→ LLVM/lldb-dap installieren; im `native`-Adapter muss `lldb-dap` im PATH liegen.
