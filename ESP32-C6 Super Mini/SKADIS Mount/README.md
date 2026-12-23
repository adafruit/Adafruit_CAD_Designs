# ESP32-C6 Super Mini SKADIS Mount

Hangs the ESP32-C6 Super Mini edge-on from an IKEA SKADIS pegboard. The board's edge slides into slit jaws in the mount, with no screws. The fit is checked against a simplified board model drawn from the published 25.56 x 18 mm size, not a measured board.

![Turntable render](<ESP32-C6 Super Mini SKADIS Mount.gif>)

![Still render](<ESP32-C6 Super Mini SKADIS Mount.jpg>)

Mounted edge: The short antenna edge, so USB-C points away from the panel.

The jaw slit is 1.4 mm, for a PCB about 1.0 to 1.3 mm thick. For a thicker board, change `PCB_Thickness` in the `Spreadsheet`. The jaws cover the first two pins on each side at the antenna end, so those need to be free of soldered headers. No hardware needed.

## Files

| File | What |
|---|---|
| `.3mf` | Ready to slice, print flat as oriented |
| `.step` | For any CAD tool |
| `.FCStd` | FreeCAD source, dimensions in the `Spreadsheet` |
