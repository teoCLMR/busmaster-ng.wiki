[English](Installation) · **Italiano**

# Installazione

## Requisiti

| Cosa | Note |
|---|---|
| Windows 10 o 11, a 32 o 64 bit | Anche Windows 7 SP1 (vedi sotto) |
| [Microsoft Visual C++ 2013 Redistributable **(x86)**](https://www.microsoft.com/download/details.aspx?id=40784) | Serve ai componenti ereditati da BUSMASTER (motore dei database, libreria XML, driver PEAK). L'installer lo aggiunge; con uno zip portable quasi tutti i PC lo hanno già, e BUSMASTER-NG all'avvio ti avvisa se manca. Installa la versione **x86** anche su Windows a 64 bit |
| Il driver della tua interfaccia CAN / LIN | Dal produttore: PEAK, Vector, Kvaser, ETAS, IntrepidCS, IXXAT, ... Non serve per il driver *Simulation* |
| Solo per la simulazione dei nodi: MinGW (GCC per Windows, **32 bit**) | Vedi [Simulazione dei nodi](Simulazione-dei-nodi) |

I runtime C++ e MFC più recenti sono già dentro la cartella di BUSMASTER-NG.

## Quale file scaricare

Dalla versione 3.4.2 la [pagina delle Release](https://github.com/teoCLMR/busmaster-ng/releases/latest) ha tre file,
con lo stesso programma dentro:

| File | Per |
|---|---|
| `BUSMASTER-NG_<versione>_setup.exe` | Installer, Windows 7 SP1, 10 e 11. La scelta più semplice |
| `BUSMASTER-NG_<versione>_win32.zip` | Portable, senza installazione, Windows 10 e 11 |
| `BUSMASTER-NG_<versione>_win32_win7.zip` | Portable, senza installazione, Windows 7 SP1 (aggiunge il runtime C universale che manca a Windows 7) |

Le versioni fino alla 3.4.1 hanno un solo zip, che funziona da Windows 7 a 11.

## Windows avvisa che il file non è sicuro

I file di BUSMASTER-NG non sono ancora firmati (un certificato di firma del codice costa, e questo progetto gratuito
non ce l'ha), quindi Windows non sa chi li ha creati:

- **"Windows ha protetto il PC"** (SmartScreen) quando avvii l'installer o `BUSMASTER.exe`: fai clic su *Ulteriori
  informazioni*, poi su *Esegui comunque*.
- Alcuni browser dicono che il file "non viene scaricato spesso": scegli *Mantieni*.

Scarica solo dalla [pagina delle Release](https://github.com/teoCLMR/busmaster-ng/releases/latest). Per controllare
che un file sia esattamente quello pubblicato, confronta il suo SHA-256 con il `sha256:...` mostrato accanto al file
in quella pagina:

```
Get-FileHash .\BUSMASTER-NG_3.5.0_setup.exe
```

(in PowerShell; metti il nome del tuo file.)

## Installare con l'installer

1. Avvia `BUSMASTER-NG_<versione>_setup.exe` e scegli *Installa per tutti gli utenti* (diritti di amministratore)
   o *Installa solo per me*.
2. Se manca il runtime Visual C++ 2013, l'installer lo aggiunge. Si installa per tutto il PC, quindi Windows può
   chiedere il permesso di amministratore. Su Windows 7 l'installer copia anche il runtime C universale.
3. Avvia BUSMASTER-NG dal menu Start, dove trovi anche *Format Converter* e il read-me. L'icona sul desktop è
   facoltativa.

Per aggiornare scegli *Help → Check for Updates*: se c'è una versione più recente, *Install now* scarica l'installer
(controllato con lo SHA-256 che GitHub indica per quel file), chiude BUSMASTER-NG, installa l'aggiornamento e lo riavvia.
*Help → Check at Startup* (spento se non lo attivi) fa il controllo a ogni avvio e avvisa solo quando c'è una versione
nuova. Windows chiede il permesso di amministratore se è installato per tutti gli utenti. Puoi anche avviare a mano
l'installer della nuova versione: sostituisce la vecchia nella stessa cartella.
Per disinstallare usa *Impostazioni → App* (o *Pannello di controllo → Programmi*) oppure *Disinstalla BUSMASTER-NG*
nel menu Start.

## Usare uno zip portable

1. Scarica lo zip per la tua versione di Windows.
2. Estrailo in una cartella in cui puoi scrivere, per esempio `C:\Tools\BUSMASTER-NG`.
3. Avvia `BUSMASTER.exe`. Puoi aggiungerlo alla barra delle applicazioni o creare un collegamento.

Per aggiornare estrai la nuova versione in una nuova cartella (o sopra la vecchia); per una copia portable
*Check for Updates* apre soltanto la pagina della release. Per disinstallare cancella la cartella.

## Dopo un aggiornamento

Le posizioni delle finestre e l'ultima configurazione sono salvate per versione: dopo un aggiornamento carica la tua
configurazione una volta (*File → Load*).

BUSMASTER-NG si può usare accanto a un BUSMASTER 3.2.2 installato: non condividono la cartella del programma.

## Interfacce supportate

In *CAN → Driver Selection* trovi: Simulation, ETAS BOA, ETAS ES581.3, ES581.4, ES582.1, ETAS ISOLAR-EVE, i-VIEW,
IntrepidCS neoVI, IXXAT VCI, Kvaser CAN, MHS Tiny-CAN, NSI CAN-API, PEAK PCAN-Basic, PEAK USB (Legacy), Vector XL e VScom CAN-API.
LIN: ETAS BOA, ISOLAR-EVE, Kvaser, PEAK e Vector XL.

Ognuna richiede il driver del produttore installato sul PC. **IXXAT VCI** funziona con il driver VCI V4 di IXXAT / HMS
dalla 3.7.6 (la 3.7.5 e le precedenti lo rifiutavano e dicevano che il driver non poteva essere avviato). Se un driver non si carica, BUSMASTER-NG dice quale file
manca e perché, e passa al driver *Simulation* (vedi [Risoluzione problemi](Risoluzione-problemi)).

## Interfacce PEAK

Dalla 3.7.5 in *CAN → Driver Selection* ci sono due driver PEAK:

- **PEAK PCAN-Basic** (nuovo, open source): per le interfacce PEAK-System (USB, PCI, PC Card, LAN). Serve il **driver
  PEAK** installato sul PC, che porta `PCANBasic.dll`: BUSMASTER-NG non la contiene. Ogni canale PEAK del PC compare
  nella selezione dell'hardware con il suo firmware, e la velocità si sceglie dalla lista (ci sono anche quelle
  speciali PEAK: 33,3, 47,6, 83,3 e 95,2 kbit/s). Sotto *Advanced* un canale può essere messo in **listen-only**:
  riceve soltanto, senza acknowledge né frame di errore, così puoi osservare un bus senza disturbarlo. Si può
  collegare anche un canale aperto in PCAN-View. I messaggi ricevuti portano il timestamp dell'interfaccia.
- **PEAK USB (Legacy)**: il vecchio driver del BUSMASTER originale, invariato. Una configurazione salvata con
  *PEAK USB* si apre ancora con lui.

La decodifica dei frame di errore del driver nuovo (tipo di errore e contatori) non è ancora provata.

## Windows 7

Su Windows 7 SP1 usa l'installer o lo zip `_win7` (fino alla 3.4.1: l'unico zip). Con lo zip installa il Visual
C++ 2013 Redistributable x86 come sopra.
BUSMASTER-NG **3.4.1** è stato provato su un PC Windows 7 pulito: parte, e il driver *Simulation* si connette e
invia messaggi. Usa la 3.4.1 o successive: con il driver *Simulation*, la 3.3.0 e la 3.4.0 si bloccano sullo
splash su un PC dove BUSMASTER non è mai stato installato.

Le altre funzioni e i driver delle interfacce non sono ancora stati provati su Windows 7. Se li provi, raccontaci
com'è andata in una [issue](https://github.com/teoCLMR/busmaster-ng/issues).
