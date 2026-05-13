# Suggested Print Settings

| Setting | Recommendation |
|---|---|
| Material | PETG or PLA+ |
| Layer height | 0.20 mm |
| Walls/perimeters | 3 |
| Infill | 20-30% |
| Supports | Usually not needed for the base; may depend on printer |
| Brim | Optional |
| Lid orientation | Top face upward |
| Base orientation | Open side upward |

## Fit Checks

Print the lid or a small test section first if possible.

- Confirm the ESP32 board fits between the standoffs.
- Confirm USB cable reaches the port opening.
- Confirm screw holes are not too tight.
- Confirm the lid lip seats inside the case.
- Confirm sensor window lines up with the sensor module.

## Design Adjustments

Useful macro values to edit:

```python
CASE_LENGTH = 92
CASE_WIDTH = 58
CASE_HEIGHT = 28
ESP32_LENGTH = 52
ESP32_WIDTH = 29
USB_WIDTH = 13
USB_HEIGHT = 8
```

