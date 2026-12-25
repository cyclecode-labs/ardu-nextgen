# ArduNextGen Configurator

A desktop configurator for flight controllers that run [ArduPilot](https://ardupilot.org) firmware. It connects over USB, reads the parameters, and walks through the setup device by device: motors, receiver, flight modes, battery, GPS, compass, video, OSD, failsafe. It also installs ArduPilot firmware and keeps a backup of the parameters before every change.

This is an independent program. The ArduPilot project neither publishes nor supports it.

![Overview: what is still missing before the first flight](images/overview.jpg)

## Status: alpha

Version 0.1.0 is the first public build. Expect rough edges, and check what the program wrote before you fly.

**Take the propellers off before you connect the board.**

## Download

Windows 10 or 11, 64-bit: take the installer from the [latest release](https://github.com/cyclecode-labs/ardu-nextgen/releases).

Build 0.1.0 has been withdrawn. The next build will appear on the same page.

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

## Screenshots

The screens below are in English; the connected "drone" is the built-in simulator, except for the flight log.

### Vibration and step response from a flight log

The log here is a real one: an 11-minute flight on ArduCopter 4.5.7, with gyro batch logging before and after the filters.

The spectrum shows the gyro noise before the filters (dashed) and after them (solid). Below it, the same noise by throttle: a slanted band is the motors, a vertical band is a frame resonance. After the filters the bands should be gone.

![Vibration spectrum before and after the filters, and noise by throttle](images/log-vibration.jpg)

The program names the main vibration frequency, says where it comes from and which filter removes it. The step response is averaged over the stick moves found in the log.

![Main vibration frequency and the step response](images/log-response.jpg)

### Motor notch filter

The chart draws what the notch lets through and compares it with what is on the board now. Moving the throttle slider shows how the notch follows the motors. Nothing is written until you press the button in the bar at the bottom.

![Notch filter chart on the filters screen](images/filters-notch.jpg)

### Starting values from the build

Battery, motor KV and propeller size give the starting battery thresholds, filters and thrust curve.

![Starting values from the build](images/build.jpg)

### Connection

![Connection screen](images/connect.jpg)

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

## Licence

The program is free to use, for personal and commercial purposes. The source code is not published. It is provided as is, without warranty of any kind: see [LICENSE.md](LICENSE.md).

Open-source components inside the program are listed in [THIRD-PARTY.md](THIRD-PARTY.md).

## Feedback

Problems and suggestions: [issues](https://github.com/cyclecode-labs/ardu-nextgen/issues). Please include the board, the firmware version and what you did.
