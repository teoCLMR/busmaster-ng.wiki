[English](Node-simulation) · **Italiano**

# Simulazione dei nodi

Con la simulazione dei nodi scrivi il comportamento di una o più centraline in C/C++ (*handler*: quando arriva un
messaggio, quando premi un tasto, ogni n millisecondi, ...). BUSMASTER-NG li compila in una DLL e li fa girare sul
bus, anche con il driver *Simulation*.

*CAN → Simulation Windows → **Node Simulation*** (lo stesso per J1939 e LIN).

> Questa pagina vale per **BUSMASTER-NG 3.4.0 e successive**: al pacchetto della 3.3.0 mancavano i file necessari
> per compilare i nodi.

## Cosa serve: MinGW (GCC per Windows, 32 bit)

BUSMASTER-NG usa il compilatore gratuito GCC di MinGW per compilare i nodi. Non è incluso perché è grande.

- **Versione provata:** [WinLibs GCC 16.2.0, 32 bit, MSVCRT](https://github.com/brechtsanders/winlibs_mingw/releases/tag/16.2.0posix-14.0.0-msvcrt-r2),
  file `winlibs-i686-posix-dwarf-gcc-16.2.0-mingw-w64msvcrt-14.0.0-r2.zip` (circa 270 MB).
- Deve essere la versione a **32 bit** (`i686`): BUSMASTER-NG è un programma a 32 bit e non può caricare DLL a 64 bit.

### Installarlo (senza programma di installazione)

1. Scarica lo zip qui sopra.
2. Estrailo. Contiene una cartella `mingw32`.
3. Sposta quella cartella **accanto a `BUSMASTER.exe` e rinominala `MinGW`**, in modo da avere
   `...\BUSMASTER-NG\MinGW\bin\g++.exe`.

BUSMASTER-NG la trova lì da solo. In alternativa puoi mettere MinGW dove vuoi e aggiungere la sua cartella `bin` al
PATH di Windows.

## Compilare ed eseguire un nodo

1. Apri *Node Simulation*, aggiungi un nodo e crea un nuovo file `.cpp` (o aprine uno esistente).
2. Scrivi gli handler nell'editor delle funzioni.
3. *Build* (o *Build and Load*). La finestra di output mostra il risultato del compilatore.
4. Collegati: il nodo gira.

I nodi scritti per versioni vecchie di BUSMASTER vengono convertiti quando li apri. I nodi compilati con un altro
compilatore vanno **ricompilati** con MinGW a 32 bit.

## Quando manca qualcosa

La finestra di output dice cosa manca prima di chiamare il compilatore:

| Messaggio | Cosa fare |
|---|---|
| *MinGW (the GCC compiler for Windows, 32 bit) was not found* | Installa MinGW come sopra |
| *Node simulation files of BUSMASTER-NG are missing in ...* | La cartella di BUSMASTER-NG è incompleta: estrai di nuovo lo zip |
| Errori del compilatore (`error: ...`) | Riguardano il tuo codice: la riga è nel messaggio |

Segnala i problemi con un nodo in una [issue](https://github.com/teoCLMR/busmaster-ng/issues), con la versione di
MinGW (`g++ --version`) e, se puoi, un piccolo nodo che mostra il problema.
