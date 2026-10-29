**English** · [Italiano](Installazione)

# Installation

## Requirements

| What | Notes |
|---|---|
| Windows 10 or 11, 32 or 64 bit | Also Windows 7 SP1 (see below) |
| [Microsoft Visual C++ 2013 Redistributable **(x86)**](https://www.microsoft.com/download/details.aspx?id=40784) | Needed by components inherited from BUSMASTER (database engine, XML library, PEAK driver). Most PCs already have it. Install the **x86** version also on 64-bit Windows |
| The driver of your CAN / LIN interface | From the interface vendor: PEAK, Vector, Kvaser, ETAS, IntrepidCS, IXXAT, ... Not needed for the *Simulation* driver |
| Node simulation only: MinGW (GCC for Windows, **32 bit**) | See [Node simulation](Node-simulation) |

The newer C++ and MFC runtimes are already inside the BUSMASTER-NG folder.

## Install

1. Download `BUSMASTER-NG_<version>_win32.zip` from the [Releases page](https://github.com/teoCLMR/busmaster-ng/releases/latest).
2. Extract it to a folder you can write to, for example `C:\Tools\BUSMASTER-NG`.
3. Start `BUSMASTER.exe`. You can pin it to the taskbar or create a shortcut.

There is no setup program yet. To update, extract the new version to a new folder (or over the old one).
Window positions and the last configuration are stored per version: after an update, load your configuration
once (*File → Load*).
To uninstall, delete the folder.

BUSMASTER-NG can be used next to an installed BUSMASTER 3.2.2: they do not share the program folder.

## Supported interfaces

In *CAN → Driver Selection* you find: Simulation, ETAS BOA, ETAS ES581.3, ES581.4, ES582.1, ETAS ISOLAR-EVE,
i-VIEW, IntrepidCS neoVI, IXXAT VCI, Kvaser CAN, MHS Tiny-CAN, NSI CAN-API, PEAK USB, Vector XL and VScom CAN-API.
LIN: ETAS BOA, ISOLAR-EVE, Kvaser, PEAK and Vector XL.

Each one needs the driver of its vendor installed on the PC. If a driver cannot be loaded, BUSMASTER-NG says which
file is missing and why, and switches to the *Simulation* driver (see [Troubleshooting](Troubleshooting)).

## Windows 7

The release package runs on Windows 7 SP1 (install the Visual C++ 2013 Redistributable x86 as above).
BUSMASTER-NG **3.4.1** was tested on a clean Windows 7 PC: it starts, and the *Simulation* driver connects and
sends messages. Use 3.4.1 or later: with the *Simulation* driver, 3.3.0 and 3.4.0 hang on the splash screen on a
PC where BUSMASTER was never installed.

The other functions and the interface drivers are not tested on Windows 7 yet. If you try them, please tell us
how it went in an [issue](https://github.com/teoCLMR/busmaster-ng/issues).
