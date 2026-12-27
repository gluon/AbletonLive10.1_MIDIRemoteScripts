# Ableton Live 10.1.19 MIDI Remote Scripts

Unofficial repository for Ableton Live 10.1.19 MIDI Remote Scripts Python sources, by Julien Bayle / Structure Void.

> **This repository is a frozen archive.** It is kept as a reference for Live 10. It is not developed any further, and issues and pull requests are closed.

## Sources for the other versions of Live

| Live version | Repository |
| --- | --- |
| Live 12 | [AbletonLive12_MIDIRemoteScripts](https://github.com/gluon/AbletonLive12_MIDIRemoteScripts) |
| Live 11 | [AbletonLive11_MIDIRemoteScripts](https://github.com/gluon/AbletonLive11_MIDIRemoteScripts) |
| Live 10.1 | this repository |
| Live 9.6 | [AbletonLive9_RemoteScripts](https://github.com/gluon/AbletonLive9_RemoteScripts) |

## Documentation

The unofficial documentation these scripts never had: [midiremotescripts.structure-void.com](https://midiremotescripts.structure-void.com?utm_source=github&utm_medium=readme&utm_campaign=live10)

It covers the Live Object Model from Live 9 to Live 12 ([Live 10 reference](https://midiremotescripts.structure-void.com/reference/live10/Live.runtime/)), the framework itself, and how to go from an idea to a working script. It replaces the XML page that used to be linked here.

## Controlling Live from other software

If you want to control Live rather than write a Remote Script, have a look at [LiveOSCQuery](https://github.com/gluon/LiveOSCQuery). It is a free and open source Remote Script that exposes Live as an OSCQuery server, for Live 12.1 and later ([more about it](https://structure-void.com/tools/liveoscquery/)).

## What is in here

- The decompiled Python sources of the scripts shipped with Live 10.1.19. The `ATOMSQ` script was added in July 2020.
- These are Python 2.7 sources. Live 11 and later run Python 3, so these scripts will not work there as they are.
- `_Generic/testing` is only available as `.pyc` files.

If you try to modify a script, keep a copy of your original `MIDI Remote Scripts` folder.

## Formations en français

Formations finançables, à Marseille ou en ligne : [Ableton Live Suite](https://structure-void.com/formations/ableton-live) et [Max for Live](https://structure-void.com/formations/max-for-live).

## Support

No support is given, only source files. Please don't contact Ableton about this repository.
