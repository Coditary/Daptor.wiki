# Build

Daptor besteht aus zwei Build-Bäumen: **Rust** (Engine) und **C++** (UI).

---

## Architektur

```
cpp/build/daptor          ← starten
       │
       ▼
tui_debug.h (C API)
       │
       ▼
daptor-core (Rust staticlib)
       │
       ▼
debugpy / lldb-dap / rr
```

---

## Voraussetzungen

| Komponente | Pakete (Beispiele) |
|------------|-------------------|
| Rust | rustup, cargo |
| C++ | gcc/g++, CMake ≥ 3.20 |
| ncursesw | `ncurses-devel` / `libncursesw-dev` |
| pkg-config | `pkg-config` |

Optional: [Tuinator](https://github.com/Coditary/Tuinator) als Sibling-Checkout (`../Tuinator`) — vermeidet Git-Fetch bei jedem CMake-Lauf.

---

## Standard-Build

```bash
# Rust
cargo build -p daptor-cli
cargo build -p daptor-core

# C++ UI (inkl. Corrosion → Rust staticlib)
cmake -S cpp -B cpp/build
cmake --build cpp/build
```

Ergebnis: **`cpp/build/daptor`**

---

## Wrapper-Skript

```bash
./cpp/build-ui.sh              # bauen
./cpp/build-ui.sh run script.py   # bauen + starten
./cpp/build-ui.sh run --mock script.py
```

---

## Tuinator lokal

```bash
export TUINATOR_DIR=/pfad/zu/Tuinator
cmake -S cpp -B cpp/build
cmake --build cpp/build
```

Oder Sibling-Pfad: `Coditary-Bundle/Tuinator` neben dem Repo.

---

## Tests

```bash
# Unit + Integration (Rust)
cargo test -p daptor-core

# Launch-Resolver
cargo test -p daptor-core --test launch_resolve

# Headless DAP (braucht debugpy)
cargo run -p daptor-cli -- test script.py
```

Native Integrationstests bauen Fixtures unter `crates/daptor-core/tests/fixtures/native/` via `build.sh`.

---

## Clean Rebuild

```bash
rm -rf cpp/build target
cmake -S cpp -B cpp/build
cmake --build cpp/build
cargo build -p daptor-cli
```

---

## cbindgen Header

`include/tui_debug.h` wird aus Rust generiert (Corrosion/cbindgen beim Build). Nicht manuell editieren.

---

## Install (manuell)

Es gibt noch kein offizielles Install-Target. Manuell:

```bash
install -m755 cpp/build/daptor ~/.local/bin/
install -d ~/.config/daptor
install -m644 config/config.yaml config/definitions.yaml config/theme.json ~/.config/daptor/
```

---

## Mock-Modus

```bash
./cpp/build/daptor --mock script.py
```

Kein Rust-Backend, keine DAP-Verbindung — nur UI zum Testen von Layout/Theme.

---

## Umgebungsvariablen (Build)

| Variable | Wirkung |
|----------|---------|
| `TUINATOR_DIR` | Lokaler Tuinator-Pfad |
| `DAPTOR_TUINATOR_DIR` | CMake Cache-Override |
| `CARGO_TARGET_DIR` | Rust build output |

---

## CI-Hinweise

Typische Pipeline:

1. `cargo test -p daptor-core --test launch_resolve`
2. `cmake -S cpp -B cpp/build && cmake --build cpp/build`
3. Optional: Integrationstests mit debugpy + lldb-dap (nicht überall verfügbar)
