**English** · [Italiano](Dal-BUSMASTER-originale)

# Coming from the original BUSMASTER (3.2.2)

BUSMASTER-NG looks and works like BUSMASTER 3.2.2: same ribbon, same windows, same file formats.

## What stays the same

- **Configurations** (`.cfx`) of BUSMASTER 3.2.x open unchanged.
- **Databases** (`.dbf`, `.ldf`), log files and node simulation files are the same formats.
- The same interface drivers are supported.

## What is new or different

- **Load DBC** in the CAN tab: no need to convert DBC files by hand any more.
- The **DBC ↔ DBF converters** give correct results on every PC (see below).
- Sharp display at high scale (125–200%); the Transmit window and other windows can be resized.
- A missing interface driver no longer makes the program hang at start-up: you get a clear message.
- The Message window and Signal Watch show the value descriptions of signals again (lost since BUSMASTER 3.0).
- The CAN database editor keeps factors and offsets exactly and accepts a physical range with decimals.
- Node simulation works with a current MinGW ([Node simulation](Node-simulation)).
- Open and Save dialogs remember the last folder of each kind of file.
- New name, splash screen and icon; *Help → About* shows the version (3.5.0).
- Windows XP is no longer supported.

## Use both versions

BUSMASTER-NG does not replace BUSMASTER 3.2.2: you can keep both. Its installer uses its own folder and Start menu
entry, and the portable zips need no installation at all.

## Check your old databases

BUSMASTER 3.2.2 converted DBC files using the decimal symbol of Windows. On an Italian or German PC this produced
wrong factors, offsets, minimum and maximum values (a factor of 0.5 became 0). If your `.dbf` files were converted
that way and you still have the DBC, load the DBC again with *CAN → Load DBC* and use the new database.
