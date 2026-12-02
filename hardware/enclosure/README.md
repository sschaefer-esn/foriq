# Enclosure

3D-printable two-part enclosure for the M5Stick S3 with a magnet mount, the one we
use on our own presses and hammers. Outer size approx. 57 × 57 × 35 mm.

| File | Part |
|---|---|
| `case.stl` | Case with magnet seat on the back |
| `lid.stl` | Lid |

## Parts per sensor

| Qty | Part |
|---|---|
| 1 | M5Stack StickS3 |
| 1 | Printed case and lid, matte PLA |
| 4 | M3 heat-set threaded inserts |
| 4 | M3 × 6 mm countersunk screws (DIN 7991), stainless steel |
| 1 | Rubber-coated neodymium pot magnet, Ø 43 mm, with M4 thread |
| 1 | M4 × 6 mm screw for the magnet |
| 1 | USB-C power supply, 5 V, at least 2 A |
| 1 | USB-C cable, about 2 m, robust |

Do not print with metal-filled or conductive filament: it shields the Wi-Fi antenna.

## Assembly

1. Print case and lid in PLA with the default settings of your printer.
2. Press the four M3 heat-set inserts into the screw holes with a soldering iron and
   let them cool.
3. Fasten the magnet to the back of the case through its M4 thread.
4. Insert the StickS3 unopened, USB-C port pointing down.
5. Put the lid on and fix it with the four M3 screws.
6. Set the sensor up in the Foriq app via USB-C
   ([getting started](../../docs/agents/getting-started.md)), then mount it on a
   clean, flat, ferromagnetic surface of the machine away from hot parts.

## Notes

This is a hobby design, not a certified product. If you build devices and pass them
on, you are the manufacturer and responsible for CE, WEEE and battery rules yourself.
Keep the magnet at least 15 cm away from pacemakers and other implants, and mind your
fingers when it snaps onto steel.

The files fall under the repository licence (AGPL-3.0-only, see [`LICENSE`](../../LICENSE)).
