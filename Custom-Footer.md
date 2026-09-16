# Custom Footer

Der **Footer** ist die unterste Zeile im Terminal — technisch die **Statusleiste** (`StatusBar`). Sie zeigt Kontext zum aktuellen Debug-Zustand.

```
┌──────────────────────────────────────────────────────────────────────────┐
│  Connected | focus: Source | follow: off                                 │
└──────────────────────────────────────────────────────────────────────────┘
```

---

## Was der Footer anzeigt

Der Inhalt wird **dynamisch** zusammengesetzt (nicht per Config-Text editierbar):

| Segment | Quelle | Beispiel |
|---------|--------|----------|
| Statusmeldung | Letzte Aktion / Fehler | `Memory written at offset 128` |
| Aktuelle Datei | Geöffnete Source | `\| main.py` |
| Zeilennummer | Source-Cursor | `\| ln 42` |
| Stop-Ort | Wenn abweichend | `\| stopped @ lib.py:10` |
| Follow-Modus | Toggle per `f` | `\| follow: on` |
| Verbindung | DAP-Status | `\| Connected` |
| Fokus | Aktive UI-Zone | `\| focus: Memory` |

Bei schmalem Terminal wird der linke Teil gekürzt (`...`), rechts bleiben Follow + Connection + Focus sichtbar.

---

## Footer stylen (theme.json)

Die **Farben** des Footers konfigurierst du in `theme.json`:

```json
{
  "ui": {
    "background": [24, 24, 30],
    "text": [220, 220, 225],
    "colors": {
      "status_bar": {
        "fg": [0, 0, 0],
        "bg": [80, 160, 200],
        "bold": false
      }
    }
  }
}
```

| Key | Bedeutung |
|-----|-----------|
| `fg` | Textfarbe `[R, G, B]` (0–255) |
| `bg` | Hintergrundfarbe |
| `bold` | Optional, fetter Text |

Alternativ als einfaches RGB-Array (Vorder- und Hintergrund gleich):

```json
"status_bar": [200, 220, 255]
```

Theme-Pfad in `config.yaml`:

```yaml
theme:
  file: theme.json
```

Oder absolut:

```bash
export DAPTOR_THEME=~/.config/daptor/dark-footer.json
```

---

## Beispiel: Dunkler Footer (Minimal)

`~/.config/daptor/theme.json`:

```json
{
  "ui": {
    "background": [18, 18, 22],
    "text": [200, 200, 210],
    "muted": [100, 100, 110],
    "accent": [0, 200, 180],
    "divider": [50, 50, 58],
    "selected": { "fg": [0, 0, 0], "bg": [0, 200, 180], "bold": true },
    "colors": {
      "border_focused": [0, 200, 180],
      "status_bar": { "fg": [180, 180, 190], "bg": [30, 30, 36] },
      "console_stderr": [255, 100, 100],
      "console_stdout": [160, 210, 160],
      "control_play": { "fg": [80, 255, 120], "bold": true }
    }
  },
  "syntax": {
    "background": [18, 18, 22],
    "colors": {
      "keyword": { "fg": [180, 130, 210], "bold": true },
      "string": [160, 200, 130],
      "comment": [90, 120, 90],
      "function": [110, 170, 240],
      "number": [130, 190, 210],
      "default_text": [200, 200, 210],
      "execution_row": { "fg": [255, 255, 255], "bg": [24, 70, 44], "bold": true },
      "cursor_row": { "fg": [255, 255, 255], "bg": [40, 40, 48] }
    }
  }
}
```

---

## Beispiel: Kontrast-Footer (CI/Cyan)

Passend zum Standard-Template, Footer kräftiger hervorgehoben:

```json
"status_bar": {
  "fg": [0, 20, 30],
  "bg": [0, 220, 220],
  "bold": true
}
```

---

## Beispiel: Warm / Retro

```json
"status_bar": {
  "fg": [40, 30, 20],
  "bg": [220, 180, 100]
}
```

Kombiniere mit passendem `divider` und `accent` für ein stimmiges Gesamtbild.

---

## Follow-Modus (`follow: on/off`)

Der Footer zeigt, ob **Follow Execution** aktiv ist:

- **`follow: off`** — Source springt nicht automatisch mit
- **`follow: on`** — Source folgt dem aktuellen Stack-Frame

Toggle: Taste **`f`** (oder dein remapped `follow_execution` in `config.yaml`).

---

## Statusmeldungen beeinflussen

Viele Aktionen schreiben kurz in den linken Footer-Teil:

| Aktion | Beispiel-Meldung |
|--------|------------------|
| Breakpoint setzen | `Breakpoint added at main.py:10` |
| Memory schreiben | `Memory written at offset 64` |
| Panel tauschen | `Renamed panel: Locals` |
| Layout resize | `Left 28%` |
| Escape in Eingabe | `Memory input cancelled` |

Diese Meldungen sind programmintern — du kannst sie indirekt „steuern“, indem du die beschriebenen Aktionen ausführst.

---

## Footer vs. Controls vs. Bottom

| Zone | Position | Inhalt |
|------|----------|--------|
| **Controls** | Ganz oben | Play, Pause, Step, Restart |
| **Bottom** | Über dem Footer | REPL, Console, Network |
| **Footer** | Ganz unten (1 Zeile) | Status, Fokus, Verbindung |

Nur der Footer nutzt `ui.colors.status_bar` aus dem Theme. Controls haben eigene Styles (`control_play`, `control_step`, …).

---

## Grenzen (Stand 0.1)

| Anpassbar | Nicht anpassbar |
|-----------|-----------------|
| Footer-Farben (`theme.json`) | Footer-Text-Template |
| Follow on/off | Reihenfolge der Segmente |
| Indirekt via Aktionen | Eigene statische Footer-Zeile |

Eine konfigurierbare Footer-Format-String-Option ist für spätere Versionen geplant.

---

## Schnell-Checkliste Custom Footer

1. `cp config/theme.json ~/.config/daptor/theme.json`
2. `ui.colors.status_bar` anpassen
3. Optional: `DAPTOR_THEME` setzen für separates Theme
4. Daptor neu starten
5. Footer unten prüfen — bei schmalem Terminal Terminalbreite testen
