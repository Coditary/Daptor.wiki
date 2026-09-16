# Daptor Wiki

**Daptor** ist ein Terminal-Debugger auf Basis des [Debug Adapter Protocol (DAP)](https://microsoft.github.io/debug-adapter-protocol/). Die UI basiert auf [Tuinator](https://github.com/Coditary/Tuinator), die DAP-Engine auf Rust.

> Status: **Early development (0.1)**

---

## Inhalt

| Seite | Beschreibung |
|-------|--------------|
| [Erste Schritte](Erste-Schritte) | Installation, Build, erster Debug-Lauf |
| [Konfiguration](Konfiguration) | `config.yaml`, Pfade, Umgebungsvariablen |
| [Custom Sidebar](Custom-Sidebar) | Linkes Panel-Layout anpassen |
| [Custom Footer](Custom-Footer) | Statusleiste (Footer) stylen und verstehen |
| [Launch-Profile](Launch-Profile) | `definitions.yaml`, Adapter, Profile |
| [Panels](Panels) | Alle Panel-Typen und Filter |
| [Tastenkürzel](Tastenkuerzel) | Standard-Keys und Remapping |
| [Theme](Theme) | `theme.json`, Farben, Syntax-Highlighting |
| [Build](Build) | Rust + C++ Build, CLI, Mock-Modus |

---

## Kurzüberblick

```
┌─────────────────────────────────────────────────────────────┐
│  Controls (Continue, Step, Restart, …)                      │
├──────────┬──────────────────────────────────────────────────┤
│ Sidebar  │  Source (Mitte)                                  │
│ (links)  │                                                  │
│          │                                                  │
├──────────┴──────────────────────────────────────────────────┤
│  Bottom (REPL, Console, Network, …)                         │
├─────────────────────────────────────────────────────────────┤
│  Footer / Statusleiste                                      │
└─────────────────────────────────────────────────────────────┘
```

Daptor teilt den Bildschirm in **vier Zonen**:

1. **Controls** — oben, Debug-Steuerung (Play, Step, …)
2. **Sidebar** — links, konfigurierbare Panel-Tabs (Variablen, Breakpoints, …)
3. **Center + Bottom** — Source in der Mitte, REPL/Console unten
4. **Footer** — unterste Zeile mit Status, Dateiname, Fokus

Alles Layout-relevante liegt in `~/.config/daptor/config.yaml`. Farben in `theme.json`. Debug-Targets in `definitions.yaml`.

---

## Unterstützte Targets

| Sprache / Runtime | Adapter | Start |
|-------------------|---------|-------|
| Python | [debugpy](https://github.com/microsoft/debugpy) | `daptor script.py` |
| C / C++ (ELF) | [lldb-dap](https://github.com/llvm/llvm-project) | Auto-Profil oder `--profile native` |
| Go | [Delve](https://github.com/go-delve/delve) | Profil `go` in `definitions.yaml` |
| Reverse (Linux) | [rr](https://rr-project.org/) | `--profile rr ./binary` |

---

## Config-Dateien

| Datei | Pfad | Zweck |
|-------|------|-------|
| `config.yaml` | `~/.config/daptor/` | Layout, Keybindings, Theme-Pfad |
| `definitions.yaml` | `~/.config/daptor/` | Adapter + Launch-Profile |
| `theme.json` | `~/.config/daptor/` | UI- und Syntax-Farben |

Starter-Templates liegen im Repository unter [`config/`](https://github.com/Coditary/Daptor/tree/main/config).

```bash
mkdir -p ~/.config/daptor
cp config/config.yaml ~/.config/daptor/config.yaml
cp config/definitions.yaml ~/.config/daptor/definitions.yaml
cp config/theme.json ~/.config/daptor/theme.json
```

---

## Schnellstart (30 Sekunden)

```bash
# Voraussetzungen: Rust, CMake, ncursesw, debugpy
python3 -m pip install debugpy

# Build
cargo build -p daptor-cli
cmake -S cpp -B cpp/build && cmake --build cpp/build

# Config kopieren (einmalig)
mkdir -p ~/.config/daptor
cp config/config.yaml config/definitions.yaml config/theme.json ~/.config/daptor/

# Debuggen
./cpp/build/daptor /pfad/zu/deinem/script.py
```

Mock-Modus (UI ohne Backend):

```bash
./cpp/build/daptor --mock /pfad/zu/script.py
```

---

## Nächste Schritte

- Sidebar umbauen → [Custom Sidebar](Custom-Sidebar)
- Footer-Farben ändern → [Custom Footer](Custom-Footer)
- Eigenes C++/Go-Profil → [Launch-Profile](Launch-Profile)
- Keys anpassen → [Tastenkürzel](Tastenkuerzel)
