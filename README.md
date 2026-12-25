# ArduNextGen Configurator

A desktop configurator for flight controllers that run [ArduPilot](https://ardupilot.org) firmware. It connects over USB, reads the parameters, and walks through the setup device by device: motors, receiver, flight modes, battery, GPS, compass, video, OSD, failsafe. It also installs ArduPilot firmware and keeps a backup of the parameters before every change.

This is an independent program. The ArduPilot project neither publishes nor supports it.

## Status: alpha

Version 0.1.0 is the first public build. Expect rough edges, and check what the program wrote before you fly.

**Take the propellers off before you connect the board.**

## Download

Windows 10 or 11, 64-bit: take the installer from the [latest release](https://github.com/cyclecode-labs/ardu-nextgen/releases).

The installer is not signed, so Windows SmartScreen warns about an unknown publisher. The release page gives the SHA-256 of the file.

The program tells you when a newer version is published (Help → Check for updates). It does not download or install anything by itself.

## What it does

- Connects over USB, TCP or UDP. No account and no server are needed.
- Shows what is still missing before the first flight, with the pre-arm messages of the autopilot in plain words.
- Writes parameters only after the full list is loaded, checks every value against the parameter descriptions of the firmware version, saves a backup first and reads the value back.
- Installs official ArduPilot builds through the board's bootloader and shows which parameters the new firmware changed.
- Keeps a profile for every drone: backups, logs and a history of what was done.
- Reads flight logs and draws the step response and the vibration spectrum for PID and filter tuning.
- Interface in English and Russian.

A demo mode ("Try without a drone") runs a built-in simulator, so you can look around without a board.

## What was checked on real hardware

Checked on one board, a Holybro Kakute H7 Mini with ArduCopter 4.6.3 and 4.7.3:

- connecting and reading the parameters;
- writing parameters, with refusals for values outside the allowed range;
- backups and a staged restore;
- installing firmware: the same version, an update and a downgrade;
- entering the bootloader and starting the firmware again.

Not checked on any real board yet:

- the first installation over DFU on a board that comes with Betaflight or INAV;
- rebooting an ArduPilot board into DFU;
- relays;
- compass mounting and declination;
- a cable pulled out during a firmware write.

Other boards and other vehicle types (Plane, Rover) were not tried. If you try one, please open an issue and say how it went.

## Feedback

Problems and suggestions: [issues](https://github.com/cyclecode-labs/ardu-nextgen/issues). Please include the board, the firmware version and what you did.
