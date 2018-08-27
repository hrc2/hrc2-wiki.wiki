# 1. Software
Download Z-Suite:
https://support.zortrax.com/downloads/

Import your design into Z-Suite.
* This can be done directly from Fusion 360:

`File` -> `3D Print` -> select part -> expand `Output` -> check `Send to 3D Print Utility` -> under `Print Utility` select `Custom` -> in `Application` select Z-Suite

In Z-Suite, orient your part(s) to minimize overhangs and account for strength (parts will unravel easiest in the z-axis).

Select `Print` and choose the options:
- Make sure that the material is correct.
- Select an appropriate layer thickness, quality, and infill.
- Support angle of 45^deg works best
- Keep fan speed on auto.

Select `Prepare to Print` then `Save to Print` and save the `*.zcode` file to a `ZORTRAX` SD card.
* The SD card **must** be named `ZORTRAX` otherwise it will not be recognized by the printer.
* There is a limit to the number of designs that can be on the SD card until the printers cannot read it.

# 2. Printing
Insert the SD card into the printer.

Navigate to `Models` and select the model.

Check:
- Print dimensions/time seem reasonable.
- There is enough material and there are no kinks in the material.
- The material spool unravels easily.

_Lightly_ sand the print bed with sandpaper.

Begin print.

# 3. Removing print
Use the metal "spatulas" to remove the print.
* If the print is difficult to remove, removing the print bed might make it easier: https://support.zortrax.com/removing-the-print-m200/

Again, _lightly_ sand the print bed for the next user.

# Maintenance
## Removing filament
## Loading filament

# Troubleshooting
## Filament not extruding
- Check that the motor extruder cable (the flat bundle of wires) is properly connected.
- Try _lightly_ sanding the nozzle to clear up any stuck material.
- If that still doesn't work, [the nozzle may need to be cleaned](https://support.zortrax.com/nozzle-cleaning/) or replaced.
## Prints not completing
- Ensure that there is enough material.
- Check that the filament is extruding; if not, then follow the above steps.
## Print head rams into print bed
- The conductive center of the print bed is used for leveling; if this part has too much plastic buildup or is worn then the leveling won't work.
- Try lightly sanding the print bed and extruder nozzle.
- If that still doesn't work, the print bed may need to be replaced.

Tips:
- The M300 takes longer to heat up due to the larger bed, so printing on the M200 is preferable.