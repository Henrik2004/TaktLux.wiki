# Fixtures
 
## Wege zu einem Profil
- **Eigener Kanal-Editor:** Kanäle selbst zusammenstellen.
- **OFL Online-Suche:** Open Fixture Library direkt durchsuchen (Internet nötig, Index wird 24 h zwischengespeichert).
- **Datei-Import:** OFL (`.json`) oder QLC+ (`.qxf`), mit Modus-Auswahl und Kanal-Vorschau.
 
Prüfe importierte Profile mit dem Handbuch der Lampe, bevor du sie live einsetzt.
 
## Profil im Repository beisteuern
Lege eine `.json`-Datei in `fixtures/` ab:
 
```json
{
  "id": "brand-model-8ch",
  "manufacturer": "Brand",
  "name": "Model Name (8ch)",
  "category": "head",
  "visualType": 0,
  "channels": [
    { "role": "pan" },
    { "role": "tilt" },
    { "role": "dimmer" },
    { "role": "strobe" },
    { "role": "r" },
    { "role": "g" },
    { "role": "b" },
    { "role": "w" }
  ]
}
```
Danach `node tests/verify.mjs` ausführen und einen Pull Request öffnen.
 
## Kanal-Rollen
| Rolle | Bedeutung |
|---|---|
| `dimmer` | Dimmer (Master) |
| `dimmer_fine` | Dimmer Fine (16-bit) |
| `r` | Rot (Red) |
| `g` | Grün (Green) |
| `b` | Blau (Blue) |
| `w` | Weiß (White) |
| `amber` | Amber / Warmweiß |
| `uv` | UV |
| `cyan` | Cyan (CMY) |
| `magenta` | Magenta (CMY) |
| `yellow` | Yellow / Gelb (CMY) |
| `cto` | CTO (Warm-Korrektur) |
| `pan` | Pan (Horizontal) |
| `pan_fine` | Pan Fine (16-bit) |
| `tilt` | Tilt (Vertikal) |
| `tilt_fine` | Tilt Fine (16-bit) |
| `speed` | Pan/Tilt Speed |
| `zoom` | Zoom (Beam ↔ Wash) |
| `focus` | Focus |
| `frost` | Frost-Filter |
| `iris` | Iris |
| `strobe` | Shutter / Strobe |
| `shutter` | Shutter (Offen / Strobe) |
| `color_wheel` | Color Wheel / Farbrad |
| `gobo` | Gobo |
| `gobo_rot` | Gobo-Rotation |
| `prism` | Prisma (Ein/Aus) |
| `prism_rot` | Prisma-Rotation |
| `control` | Steuerung / Lamp / Reset |
| `halogen_dim` | Halogen Blinder (Pre-Heat + Cap) |
| `halogen_dim_2` | Halogen Blinder Ch 2 (R / Pre-Heat) |
| `seg_r` | Segment Rot (KLS / Bar / Ring) |
| `seg_g` | Segment Grün (KLS / Bar / Ring) |
| `seg_b` | Segment Blau (KLS / Bar / Ring) |
| `seg_w` | Segment Weiß (Ring / Bar) |
| `laser_mode` | Laser Mode / Enable |
| `laser_pattern` | Laser Pattern |
| `fx_speed` | Effekt-Speed (Derby / Macro) |
| `fx_rotation` | Effekt-Rotation (CW / CCW) |
| `fx_program` | Effekt-Programm / Strobe-Macro |
| `fog` | Nebel / Haze / CO2 |
| `fixed` | Fixwert (0–255) |