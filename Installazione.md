[English](Installation) · **Italiano**

# Installazione

## Requisiti

| Cosa | Note |
|---|---|
| Windows 10 o 11, a 32 o 64 bit | Anche Windows 7 SP1 (vedi sotto) |
| [Microsoft Visual C++ 2013 Redistributable **(x86)**](https://www.microsoft.com/download/details.aspx?id=40784) | Serve ai componenti ereditati da BUSMASTER (motore dei database, libreria XML, driver PEAK). Quasi tutti i PC lo hanno già. Installa la versione **x86** anche su Windows a 64 bit |
| Il driver della tua interfaccia CAN / LIN | Dal produttore: PEAK, Vector, Kvaser, ETAS, IntrepidCS, IXXAT, ... Non serve per il driver *Simulation* |
| Solo per la simulazione dei nodi: MinGW (GCC per Windows, **32 bit**) | Vedi [Simulazione dei nodi](Simulazione-dei-nodi) |

I runtime C++ e MFC più recenti sono già dentro la cartella di BUSMASTER-NG.

## Installare

1. Scarica `BUSMASTER-NG_<versione>_win32.zip` dalla [pagina delle Release](https://github.com/teoCLMR/busmaster-ng/releases/latest).
2. Estrailo in una cartella in cui puoi scrivere, per esempio `C:\Tools\BUSMASTER-NG`.
3. Avvia `BUSMASTER.exe`. Puoi aggiungerlo alla barra delle applicazioni o creare un collegamento.

Non c'è ancora un programma di installazione. Per aggiornare estrai la nuova versione in una nuova cartella (o sopra
la vecchia). Le posizioni delle finestre e l'ultima configurazione sono salvate per versione: dopo un
aggiornamento carica la tua configurazione una volta (*File → Load*). Per disinstallare cancella la cartella.

BUSMASTER-NG si può usare accanto a un BUSMASTER 3.2.2 installato: non condividono la cartella del programma.

## Interfacce supportate

In *CAN → Driver Selection* trovi: Simulation, ETAS BOA, ETAS ES581.3, ES581.4, ES582.1, ETAS ISOLAR-EVE, i-VIEW,
IntrepidCS neoVI, IXXAT VCI, Kvaser CAN, MHS Tiny-CAN, NSI CAN-API, PEAK USB, Vector XL e VScom CAN-API.
LIN: ETAS BOA, ISOLAR-EVE, Kvaser, PEAK e Vector XL.

Ognuna richiede il driver del produttore installato sul PC. Se un driver non si carica, BUSMASTER-NG dice quale file
manca e perché, e passa al driver *Simulation* (vedi [Risoluzione problemi](Risoluzione-problemi)).

## Windows 7

Il pacchetto della release gira su Windows 7 SP1 (installa il Visual C++ 2013 Redistributable x86 come sopra).
BUSMASTER-NG **3.4.1** è stato provato su un PC Windows 7 pulito: parte, e il driver *Simulation* si connette e
invia messaggi. Usa la 3.4.1 o successive: con il driver *Simulation*, la 3.3.0 e la 3.4.0 si bloccano sullo
splash su un PC dove BUSMASTER non è mai stato installato.

Le altre funzioni e i driver delle interfacce non sono ancora stati provati su Windows 7. Se li provi, raccontaci
com'è andata in una [issue](https://github.com/teoCLMR/busmaster-ng/issues).
