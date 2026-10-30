[English](Coming-from-the-original-BUSMASTER) · **Italiano**

# Dal BUSMASTER originale (3.2.2)

BUSMASTER-NG ha l'aspetto e il funzionamento di BUSMASTER 3.2.2: stesso ribbon, stesse finestre, stessi formati di
file.

## Cosa resta uguale

- Le **configurazioni** (`.cfx`) di BUSMASTER 3.2.x si aprono senza modifiche.
- **Database** (`.dbf`, `.ldf`), file di log e file della simulazione nodi hanno gli stessi formati.
- Sono supportati gli stessi driver delle interfacce.

## Cosa è nuovo o diverso

- **Load DBC** nella scheda CAN: non serve più convertire a mano i file DBC.
- I **convertitori DBC ↔ DBF** danno risultati corretti su ogni PC (vedi sotto).
- Visualizzazione nitida ad alta scala (125–200%); la Transmit window e altre finestre si possono ridimensionare.
- Un driver dell'interfaccia mancante non blocca più il programma all'avvio: compare un messaggio chiaro.
- La Message window e Signal Watch mostrano di nuovo le descrizioni dei valori dei segnali (perse da BUSMASTER 3.0).
- L'editor dei database CAN conserva esattamente factor e offset e accetta un range fisico con i decimali.
- La simulazione dei nodi funziona con un MinGW attuale ([Simulazione dei nodi](Simulazione-dei-nodi)).
- Le finestre Apri e Salva ricordano l'ultima cartella di ogni tipo di file.
- Nuovo nome, splash e icona; *Help → About* mostra la versione (3.4.2).
- Windows XP non è più supportato.

## Usare entrambe le versioni

BUSMASTER-NG non sostituisce BUSMASTER 3.2.2: puoi tenerli tutti e due. Il suo installer usa una cartella e una voce
del menu Start proprie, e gli zip portable non richiedono nessuna installazione.

## Controlla i vecchi database

BUSMASTER 3.2.2 convertiva i DBC usando il separatore decimale di Windows. Su un PC italiano o tedesco questo
produceva fattori, offset, minimi e massimi sbagliati (un fattore 0.5 diventava 0). Se i tuoi `.dbf` sono stati
convertiti così e hai ancora il DBC, caricalo di nuovo con *CAN → Load DBC* e usa il nuovo database.
