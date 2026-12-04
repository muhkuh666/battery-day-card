## Battery Day Card 2.5.1 🛠️

### Fixed / Behoben
- **Energy meters (kWh) with dropouts**: a short drop to 0 (or a jump back) of a meter such as the grid import counter was counted as one huge consumption (e.g. 6,550 kWh / 2,122 €). Dropouts and implausible jumps (> 200 kW average) are now ignored · **kWh-Zähler mit Aussetzern** wurden als riesiger Verbrauch gezählt – jetzt werden Aussetzer und unplausible Sprünge ignoriert
- **Chart full of grid lines**: a single outlier no longer blows up the scale; the grid is limited to ~10 lines per side · **Diagramm voller Gitterlinien** behoben, Skala robust gegen Ausreißer
- A grid **import meter** (kWh) is no longer mirrored as export · ein Netzbezugs-Zähler wird nicht mehr zusätzlich als Einspeisung gezeichnet
- "Measurement" (power/energy) now only applies to the battery sensors; PV, grid and consumption are always detected by their unit · „Sensor-Typ“ gilt nur noch für die Batterie-Sensoren

**Install:** HACS → Custom repositories → `https://github.com/muhkuh666/battery-day-card` (type **Dashboard**)

☕ Like it? [Buy me a coffee](https://buymeacoffee.com/muhkuh666)
