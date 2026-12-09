# Klee Viewer

Questo repository comprende tutto il sorgente per la visualizzazione dell'edizione digidale del manoscritto di Paul Klee.

## Struttura del repository

* `doc` <br />
Contiene tutta la documentazione del repository: la **struttura adottata del TEI**, il **modello XSLT** e il **contenuto del pacchetto `klee-viewer`**.
* `lib` <br />
Vi sono tutte le **librerie** utili alla trasformazione dall'XML di Euporia in XML TEI (Saxon).
* `references` <br />
Comprende alcuni documenti che possono essere utili ai fini dello sviluppo (un esempio di Pavese e alcuni appunti tratti da un seminario)
* `src` <br />
Tutto il sorgente di conversione da XML del DSL in Euporia. Le sottocartelle principali sono le seguenti:
  * `conversion` <br />
  I file principali di versione: in **`input`** sono inclusi i sorgenti da convertire, in **`output`** il risultato delle conversioni, mentre in **`stylesheet`** i fogli di conversione.
  * `euporia_schemas` <br />
  Alcuni file utili per ricostruire la conversione in XML TEI cercando di capire il tag adatto allo scopo.

## Generazione del TEI

Per far ciò bisogna aprire il terminale nella cartella principale di `klee-viewer` ed eseguire il seguente comando:

``` java -jar ./lib/saxon-he-12.9.jar -s:./src/conversion/input/annoParsed.xml -xsl:./src/conversion/stylesheet/parsedToTEI.xsl -o:./src/conversion/output/parsed.xml ```

Modificando `input` e `stylesheet` il risultato sarà disponibile in `output`.

## Edizione allineata

La pagina `klee-aligned.html` legge il TEI di Sync da
`/db/apps/discept-sync/data/alignments/discept/discept.xml` (con fallback al percorso
piatto usato dalle installazioni precedenti). Mostra il testo completo delle edizioni
contenute nel TEI allineato, non le edizioni diplomatica e critica di `data/klee.xml`.
Le due colonne hanno selettori lingua indipendenti; passando il cursore sui token,
sulle frasi o sui capoversi vengono evidenziati i target `Literal` e `Semantic`
definiti nel TEI. La navigazione per numero pagina usa i `pb/@n` del Sync, risolve
le pagine assenti su quella disponibile più vicina e sincronizza lo scorrimento delle
due edizioni. I `pb/@facs` aggiornano il facsimile laterale; le figure ritagliate dal
facsimile sono mostrate e allineate in tutte le edizioni. Titoli, intestazioni e
marcatura inline sono conservati nel rendering.

## Aggiornamento del pacchetto

La release `0.2.13` evita di ricompilare gli ODD e reindicizzare l’intera raccolta
durante un aggiornamento quando sono già presenti tutti e tre i moduli generati
(`klee-web.xql`, `klee-print.xql` e `klee-epub.xql`) e non è presente un report di
compilazione fallita. In installazioni nuove o incomplete resta attiva la procedura
completa, così da generare i moduli e applicare gli indici. La release `0.2.14`
include questo percorso rapido e aggiorna l’interfaccia Aligned con navigazione e
scorrimento sincronizzati e figure interattive. La release `0.2.15` corregge l’ordine
delle dichiarazioni nel modulo XQuery dell’edizione allineata.
La release `0.2.16` mostra una sola pagina per volta, uniforma il rendering al
contenitore tipografico della critica, sincronizza lo scorrimento delle edizioni
e azzera la posizione quando si cambia pagina. Il controllo superiore mostra un
solo numero pagina.
