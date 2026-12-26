# Presets

The shared catalogue of presets of ArduNextGen Configurator: named sets of ArduPilot parameter values for drones, devices and ESCs.

- One preset is one `.json` file in the format `ardunextgen-preset`, version 1. Only this format is kept here; a parameter file of another program is turned into a preset before it is added.
- `index.json` lists the presets for the search. It is written by `cargo run -p gcs-core --example preset_index` and checked by the tests of the application.
- A file name is its `id` plus `.json`: small letters, digits and dashes.

## Fields

| Field | Meaning |
| --- | --- |
| `kind` | `drone`, `device`, `esc` or `response` |
| `maker`, `model` | who makes the thing and what it is called, for the search |
| `official` | `true` only when the values were published by the maker of the thing; such a preset names its `source`. Everything else is `false`: our own presets, and files kept by the ArduPilot project |
| `title`, `about` | in Russian and English |
| `vehicle`, `firmware`, `series` | what the values were made for: `Copter`, `4.5.7`, `["4.5", "4.6"]`. A preset without them suits any version |
| `inputs` | `["port"]` when the user chooses the serial port; names then carry `{port}`, as in `SERIAL{port}_PROTOCOL` |
| `values` | parameter name to value |
| `bits` | bits to `set` and `clear` in a bitmask, the rest of the mask stays as it is on the board |
| `source`, `license` | where the values came from and their licence, when they are not our own |

The application shows how many parameters a preset would change on the connected board and writes nothing without the usual write step.

## Licence

A preset that names a `license` is under that licence. `iflight-chimera7.json` is made from `Tools/Frame_params/iflight-chimera7-4.2.param` of ArduPilot and is under GPL-3.0-or-later. The other presets are our own and may be used freely.
