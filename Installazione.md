[English](Installation) · **Italiano**

# Installazione

## Requisiti

| Cosa | Note |
|---|---|
| Windows 10 o 11, a 32 o 64 bit | Windows 7 SP1 dovrebbe funzionare ma non è ancora stato provato |
| [Microsoft Visual C++ 2013 Redistributable **(x86)**](https://www.microsoft.com/download/details.aspx?id=40784) | Serve ai componenti ereditati da BUSMASTER (motore dei database, libreria XML, driver PEAK). Quasi tutti i PC lo hanno già. Installa la versione **x86** anche su Windows a 64 bit |
| Il driver della tua interfaccia CAN / LIN | Dal produttore: PEAK, Vector, Kvaser, ETAS, IntrepidCS, IXXAT, ... Non serve per il driver *Simulation* |
| Solo per la simulazione dei nodi: MinGW (GCC per Windows, **32 bit**) | Vedi [Simulazione dei nodi](Simulazione-dei-nodi) |

I runtime C++ e MFC più recenti sono già dentro la cartella di BUSMASTER-NG.

## Installare

1. Scarica `BUSMASTER-NG_<versione>_win32.zip` dalla [pagina delle Release](https://github.com/teoCLMR/busmaster-ng/releases/latest).
2. Estrailo in una cartella in cui puoi scrivere, per esempio `C:\Tools\BUSMASTER-NG`.
3. Avvia `BUSMASTER.exe`. Puoi aggiungerlo alla barra delle applicazioni o creare un collegamento.

Non c'è ancora un programma di installazione. Per aggiornare estrai la nuova versione in una nuova cartella (o sopra
la vecchia). Per disinstallare cancella la cartella.

BUSMASTER-NG si può usare accanto a un BUSMASTER 3.2.2 installato: non condividono la cartella del programma.

## Interfacce supportate

In *CAN → Driver Selection* trovi: Simulation, ETAS BOA, ETAS ES581.3, ES581.4, ES582.1, ETAS ISOLAR-EVE, i-VIEW,
IntrepidCS neoVI, IXXAT VCI, Kvaser CAN, MHS Tiny-CAN, NSI CAN-API, PEAK USB, Vector XL e VScom CAN-API.
LIN: ETAS BOA, ISOLAR-EVE, Kvaser, PEAK e Vector XL.

Ognuna richiede il driver del produttore installato sul PC. Se un driver non si carica, BUSMASTER-NG dice quale file
manca e perché, e passa al driver *Simulation* (vedi [Risoluzione problemi](Risoluzione-problemi)).

## Windows 7

Il pacchetto della release è compilato per poter girare su Windows 7 SP1, ma nessuno l'ha ancora provato su un PC
Windows 7 reale. Se lo provi, raccontaci com'è andata in una [issue](https://github.com/teoCLMR/busmaster-ng/issues).
