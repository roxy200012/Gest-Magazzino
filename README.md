GESTMAGAZZINO è un’applicazione COBOL avanzata per la gestione di prodotti, fornitori, inventario e reportistica.
Il programma utilizza file sequenziali, file temporanei, ordinamento tramite SORT, controlli di validazione e due menu interattivi (magazzino + fornitori).

⚙️ Architettura del programma
Il progetto è composto da:

Programma principale COBOL (GESTMAGAZZINO)

Archivio prodotti (MAGAZZINO.DAT)

Archivio fornitori (FORNITORI.DAT)

File temporanei (MAGAZZINO.DAT.TEMP, FORNITORI.DAT.TEMP)

Area di lavoro per ordinamento (SORT-WORK)

Strutture di report in WORKING-STORAGE

📁 Struttura dei file
MAGAZZINO.DAT
Record prodotto:

Codice
05 CODICE-PROD     PIC 9(5)
05 DESCRIZIONE     PIC X(30)
05 QUANTITA        PIC 9(4)
05 PREZZO          PIC 9(4)V99
05 CODICE-FORN-P   PIC 9(5)
FORNITORI.DAT
Record fornitore:

Codice
05 CODICE-FORN     PIC 9(5)
05 NOME-FORN       PIC X(30)
05 TELEFONO-FORN   PIC 9(10)
05 CITTA-FORN      PIC X(20)
File temporanei
Utilizzati per:

Modifica prodotti

Eliminazione prodotti

Modifica fornitori

Eliminazione fornitori

Ordinamento

🧭 Flusso generale del programma
Inizializzazione

Reset variabili

Lettura data/ora di sistema

DISPLAY '* DATA E ORA DI LANCIO DEL PROGRAMMA'

Menu principale (magazzino)

Inserisci prodotto

Visualizza prodotti

Ricerca prodotto

Calcola valore magazzino

Modifica quantità

Elimina prodotto

Ricerca per descrizione

Ordinamento per codice / descrizione

Confronto tra due prodotti

Stampa report inventario

Accesso al menu fornitori

Menu fornitori

Inserisci fornitore

Visualizza fornitori

Ricerca fornitore

Modifica fornitore

Elimina fornitore

Ritorno al menu principale

Statistiche finali

🔍 Funzionalità tecniche
1. Inserimento prodotto
Validazione codice prodotto

Validazione descrizione

Validazione quantità

Validazione prezzo

Scrittura in append su MAGAZZINO.DAT

2. Inserimento fornitore
Validazione codice fornitore

Nome alfabetico

Numero telefono numerico

Città alfabetica

Scrittura in append su FORNITORI.DAT

3. Visualizzazione prodotti
Lettura sequenziale con alert scorte basse:

IF QUANTITA < 100 DISPLAY '*ATTENZIONE*: SCORTE INFERIORI A 100 PEZZI'

4. Ricerca prodotto
Per codice

Per descrizione

Con visualizzazione fornitore associato

5. Ricerca fornitore
Per codice

Per codice fornitore associato al prodotto

6. Calcolo valore magazzino
Somma di:

Codice
VALORE-PRODOTTO = QUANTITA * PREZZO
7. Modifica quantità prodotto
Ricerca prodotto

Conferma

Scrittura su file temporaneo

8. Eliminazione prodotto / fornitore
Copia selettiva su file temporaneo

Sovrascrittura archivio originale

9. Ordinamento prodotti
Per codice:
Codice
SORT FILE-MAGAZZINO-SORT
    ON ASCENDING KEY CODICE-PROD-SORT
    USING FILE-MAGAZZINO
    GIVING FILE-MAGAZZINO-TEMP
Per descrizione:
Codice
SORT FILE-MAGAZZINO-SORT
    ON ASCENDING KEY DESCRIZIONE-DS-SORT
    USING FILE-MAGAZZINO
    GIVING FILE-MAGAZZINO-TEMP
10. Confronto tra due prodotti
Confronto di:

Codice

Descrizione

Quantità

Prezzo

Fornitore

11. Stampa report inventario
Utilizza strutture dedicate:

WS-INTESTAZIONE-REPORT

WS-RIGA-REPORT

WS-AST (linee di separazione)

Output tabellare con:

Codice

Descrizione

Quantità

Prezzo

Valore totale

Nome fornitore

🛡 Validazioni implementate
Il programma include controlli su:

Codice prodotto/fornitore numerico

Descrizione alfabetica

Quantità numerica

Prezzo numerico con decimali

Nome fornitore alfabetico

Telefono numerico

Città alfabetica

Esempio reale dal file:

DISPLAY '* IL CAMPO NON PUO ESSERE VUOTO'

🧪 Gestione dei file
Apertura file
OPEN EXTEND per inserimento

OPEN INPUT per lettura

OPEN OUTPUT per file temporaneo

Scrittura
Codice
WRITE REC-PRODOTTO
WRITE REC-FORNITORI
Chiusura
Gestione errori tramite FILE STATUS.

▶️ Compilazione ed esecuzione
Compilazione (GnuCOBOL)
Codice
cobc -x gestmagazzino.cbl -o gestmagazzino
Esecuzione
Codice
./gestmagazzino
📊 Report finale
Il programma genera:

Inventario completo

Valore totale magazzino

Lista prodotti con fornitore associato

Alert scorte basse

🎯 Obiettivo del progetto
Questo programma è un esercizio completo di:

Gestione archivi sequenziali COBOL

Manipolazione record

Validazione input

Ordinamento con SORT

Reportistica avanzata

Logica gestionale reale (prodotti + fornitori)
