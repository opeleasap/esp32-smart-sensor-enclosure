# ESP32 Smart Sensor Enclosure

This is a FreeCAD project for a 3D-printable ESP32 smart sensor enclosure. It is designed as a portfolio-ready electronics/CAD project with printable parts, hardware planning, and documentation.

## Features

- ESP32 DevKit-style board space
- USB access opening
- Sensor window
- Side ventilation slots
- LED and reset access holes
- Internal PCB standoffs
- Screw-on lid
- Separate wall-mount bracket
- Optional STL export from the FreeCAD macro

## Folder Structure

| Folder | Purpose |
|---|---|
| `CAD` | FreeCAD macro that generates the enclosure |
| `STL` | Export destination for printable STL files |
| `Docs` | BOM, print settings, assembly notes, and portfolio text |
| `Images` | Place screenshots/renders/photos here |

## Run In FreeCAD

1. Open FreeCAD.
2. Go to `Macro > Macros...`.
3. Copy `CAD/esp32_smart_sensor_enclosure.FCMacro` into your FreeCAD macro folder.
4. Select the macro.
5. Click `Execute`.

## Export STL Files

Open the macro and change:

```python
EXPORT_STL = False
```

to:

```python
EXPORT_STL = True
```

Run the macro again. Printable STL files will be exported into the `STL` folder.

