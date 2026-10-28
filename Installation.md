**English** · [Italiano](Installazione)

# Installation

## Requirements

| What | Notes |
|---|---|
| Windows 10 or 11, 32 or 64 bit | Windows 7 SP1 should work but has not been tested yet |
| [Microsoft Visual C++ 2013 Redistributable **(x86)**](https://www.microsoft.com/download/details.aspx?id=40784) | Needed by components inherited from BUSMASTER (database engine, XML library, PEAK driver). Most PCs already have it. Install the **x86** version also on 64-bit Windows |
| The driver of your CAN / LIN interface | From the interface vendor: PEAK, Vector, Kvaser, ETAS, IntrepidCS, IXXAT, ... Not needed for the *Simulation* driver |
| Node simulation only: MinGW (GCC for Windows, **32 bit**) | See [Node simulation](Node-simulation) |

The newer C++ and MFC runtimes are already inside the BUSMASTER-NG folder.

## Install

1. Download `BUSMASTER-NG_<version>_win32.zip` from the [Releases page](https://github.com/teoCLMR/busmaster-ng/releases/latest).
2. Extract it to a folder you can write to, for example `C:\Tools\BUSMASTER-NG`.
3. Start `BUSMASTER.exe`. You can pin it to the taskbar or create a shortcut.

There is no setup program yet. To update, extract the new version to a new folder (or over the old one).
To uninstall, delete the folder.

BUSMASTER-NG can be used next to an installed BUSMASTER 3.2.2: they do not share the program folder.

## Supported interfaces

In *CAN → Driver Selection* you find: Simulation, ETAS BOA, ETAS ES581.3, ES581.4, ES582.1, ETAS ISOLAR-EVE,
i-VIEW, IntrepidCS neoVI, IXXAT VCI, Kvaser CAN, MHS Tiny-CAN, NSI CAN-API, PEAK USB, Vector XL and VScom CAN-API.
LIN: ETAS BOA, ISOLAR-EVE, Kvaser, PEAK and Vector XL.

Each one needs the driver of its vendor installed on the PC. If a driver cannot be loaded, BUSMASTER-NG says which
file is missing and why, and switches to the *Simulation* driver (see [Troubleshooting](Troubleshooting)).

## Windows 7

The release package is built so that it can run on Windows 7 SP1, but nobody has tested it on a real Windows 7 PC
yet. If you try it, please tell us how it went in an [issue](https://github.com/teoCLMR/busmaster-ng/issues).
