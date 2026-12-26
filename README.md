# Pico ESPHome Devices

A family of Raspberry Pi Pico W based boards for ESPHome / Home Assistant.

| Folder | Description |
| --- | --- |
| `Single_Switch/` | Single relay switch board |
| `Quad_Switch/` | Four-relay switch board |
| `MultiIO/` | Multi-I/O board |
| `Motion_Sensor/` | Motion sensor board |
| `Libraries/` | Shared custom KiCad symbols (`Symbols/`) and footprints (`Footprints/`) |
| `Mechanical/` | Shared mechanical parts (e.g. DIN rail holder) |

## Opening the projects

The projects are made with KiCad 10. Open the `.kicad_pro` file in a project folder. Each project's
`sym-lib-table` and `fp-lib-table` point at the shared libraries with
`${KIPRJMOD}/../Libraries/...`, so keep the repository folder structure as it is.

To add a new shared part, put it in `Libraries/` and add it to the library tables of the projects
that need it.

ESPHome configs live in each project's `YAML/` folder. Credentials go in a `secrets.yaml` next to
the config (gitignored). Copy `secrets.yaml.example` to start one.

## Disclaimer: use at your own risk

**These designs are provided AS-IS, with no warranty of any kind. They are not fit for any
purpose, and especially not for switching mains voltage.**

Some of these boards are designed to switch mains voltage. Mains voltage can kill you, burn
your house down, and void your insurance. Nothing here has been certified, safety tested or
independently reviewed. Mistakes may be lurking in the schematics, layouts, footprints and
firmware.

If you build any of these projects and blow something up, set something on fire, or hurt yourself
or anyone else, that's on you. Not on the author. If you aren't qualified to work with mains
wiring, don't. Ask a qualified electrician.
