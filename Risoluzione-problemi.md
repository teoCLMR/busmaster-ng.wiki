[English](Troubleshooting) · **Italiano**

# Risoluzione problemi

## Manca "MSVCR120.dll" o "MSVCP120.dll"

Dalla 3.4.2 BUSMASTER-NG lo controlla da solo all'avvio: il messaggio indica il *Visual C++ 2013 Redistributable* e
propone di aprire la pagina di download. Le versioni precedenti mostrano solo l'errore di Windows sulla DLL mancante.

Installa il [Microsoft Visual C++ 2013 Redistributable **(x86)**](https://www.microsoft.com/download/details.aspx?id=40784),
anche su Windows a 64 bit, poi riavvia BUSMASTER-NG.

## Un messaggio dice che un driver non si è caricato

BUSMASTER-NG dice quale file del driver e perché, per esempio:
- *the file ... is missing in the folder ...*: la cartella di BUSMASTER-NG è incompleta. Estrai di nuovo lo zip;
- *Windows cannot load it (error ...)*: di solito il driver del produttore dell'interfaccia non è installato, o è di
  un'altra versione;
- *the file loads, but the driver could not be started*: manca il driver del produttore, o l'interfaccia non è
  collegata. Con **IXXAT VCI** e il driver VCI V4 era anche il messaggio fino alla 3.7.5, che rifiutava la versione 4
  del driver: aggiorna alla 3.7.6 o successive.

Poi BUSMASTER-NG passa al driver *Simulation*, così puoi continuare a lavorare. Installa il driver del produttore e
scegli di nuovo l'interfaccia in *CAN → Driver Selection*.

Se non parte nemmeno il driver *Simulation*, l'installazione è danneggiata: estrai di nuovo lo zip.

## Un canale PEAK non si collega

Con il driver *PEAK PCAN-Basic* il motivo è scritto nella finestra di trace:
- *PCANBasic.dll was not found*: installa il driver PEAK-System (www.peak-system.com), che porta quel file;
- il canale è usato da un altro programma: chiudilo, oppure metti il canale in *listen-only* sotto *Advanced* se
  vuoi solo osservare il bus. Si può collegare anche un canale che PCAN-View ha aperto.

Il vecchio driver *PEAK USB (Legacy)* richiede `CanApi2.dll`, che si trova nella cartella di BUSMASTER-NG.

## "The simulation engine BusEmulation.exe could not be started"

Il driver *Simulation* usa `BusEmulation.exe`, nella cartella di BUSMASTER-NG. BUSMASTER-NG lo registra da solo per
il tuo utente di Windows; se non ci riesce, apri un prompt dei comandi nella cartella di BUSMASTER-NG ed esegui
`BusEmulation.exe /RegServerPerUser`, poi riavvia BUSMASTER-NG. Se la cartella è su un disco di rete o bloccata da
un programma di sicurezza, copiala prima in una cartella locale.

Le versioni 3.3.0 e 3.4.0 non mostrano questo messaggio: si bloccano sullo splash. Aggiorna alla 3.4.1 o successive.

## Un nodo non si compila

La finestra di output dice cosa manca prima di chiamare il compilatore (MinGW, o file della cartella di
BUSMASTER-NG). Vedi [Simulazione dei nodi](Simulazione-dei-nodi).

## I messaggi si vedono senza nomi né segnali

Non c'è un database associato, oppure gli id dei messaggi non ci sono. Carica il DBC (*CAN → Load DBC*) o associa il
`.dbf`, e attiva *Message Window → Interpret*.

## I valori dei segnali sembrano sbagliati

- Il `.dbf` è stato convertito con BUSMASTER 3.2.2? Ricarica il DBC con *Load DBC* (vedi
  [Database e DBC](Database-e-DBC)).
- Segnali float e multiplexati hanno limiti noti, spiegati nella stessa pagina.

## Finestre o testi troppo piccoli, troppo grandi o sfocati

BUSMASTER-NG si adatta alla scala dello schermo di Windows (125%, 150%, 200%). Se cambi la scala mentre è aperto,
riavvialo. Segnalaci le finestre che si vedono ancora male, con la scala che usi e uno screenshot.

## Il programma si blocca o si chiude

[Apri una issue](https://github.com/teoCLMR/busmaster-ng/issues/new/choose) con:
- la versione (*Help → About*), la versione di Windows e la scala dello schermo;
- l'interfaccia e il driver che usi;
- cosa hai fatto, passo per passo;
- in caso di chiusura improvvisa: l'evento *Application Error* nel Visualizzatore eventi di Windows e, se c'è, il file
  di dump nella cartella `DumpFiles` accanto a `BUSMASTER.exe`.

Non allegare file con dati riservati (database, log o configurazioni di clienti).
