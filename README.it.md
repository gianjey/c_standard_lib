# The Standard C Library (source code)

[English](README.md) | **Italiano**

## Informazioni su questo repository

<img src="images/cover.jpg" alt="Copertina di The Standard C Library di P.J. Plauger" width="200" align="right">

Questo è un fork di [wuzhouhui/c_standard_lib](https://github.com/wuzhouhui/c_standard_lib). Contiene il codice sorgente del libro *The Standard C Library* di P.J. Plauger (Prentice-Hall, 1992): un'implementazione completa della libreria standard del C, così come la presenta il libro. I file provengono dal dischetto di codice del libro, versione 2.0, che, come dicono le sue note, corregge errori segnalati dopo la pubblicazione e può quindi differire in piccoli dettagli dal testo stampato.

Le note originali del dischetto sono in [`README.TXT`](README.TXT), lasciato così com'è. Quel file contiene anche l'avviso su diritti e limitazioni dell'autore e dell'editore del dischetto (Dinkumware, Ltd.): va letto prima di usare o ridistribuire il codice.

La copertina è una piccola riproduzione, mostrata solo per identificare il libro; appartiene al suo editore.

Cosa contiene il repository (i nomi di file e cartelle sono in maiuscolo, come sul dischetto): 254 file `.c`, 31 file `.h` e un file `.CPP`.

- Dodici cartelle con il nome degli header standard, con i file `.c` presentati nel testo, 200 in tutto: `ASSERT` (1), `CTYPE` (16), `ERRNO` (1), `FLOAT` (1), `LOCALE` (12), `MATH` (36), `SETJMP` (2), `SIGNAL` (2), `STDIO` (57), `STDLIB` (33), `STRING` (23), `TIME` (16). `README.TXT` parla di quindici cartelle e dice che `limits`, `stdarg` e `stddef` sono vuote; queste tre qui non sono presenti.
- `_HEADERS`: i 25 file `.h` del libro, cioè i 15 header standard e quelli interni (`XALLOC.H`, `XLOCALE.H`, `XMATH.H`, `XSTATE.H`, `XSTDIO.H`, `XSTRXFRM.H`, `XTIME.H`, `XTINFO.H`, `YFUNS.H`, `YVALS.H`).
- `_TEST`: i 18 programmi di test del libro (`T*.C`), uno o più per header.
- `_UNIXVAX` (12 file): i file dipendenti dal sistema per ULTRIX (UNIX su VAX), compreso il `RAISE.C` di esempio.
- `_UNIX68K` (12 file): versioni degli stessi file che usano i nomi UNIX convenzionali delle chiamate di sistema, con `YVALS.H` modificato per GCC su workstation Sun UNIX (680X0).
- `_TC86` (10 file): i file da modificare per il compilatore Turbo C++.
- `_DUMMY` (9 file): versioni semplici di alcuni file dipendenti dal sistema, in genere funzioni che falliscono sempre.

Non ci sono makefile né file di progetto. `README.TXT` dice che il codice non è preconfezionato per alcun ambiente operativo e rimanda all'Appendice A del libro ("Interfaces") per ciò che serve per usarlo.

Verifica di compilazione (29 dicembre 2026, MinGW gcc 15.2 su Windows; sola compilazione, con `-std=c89 -ffreestanding -fno-builtin -nostdinc` e `_HEADERS` come cartella degli header: niente è stato collegato o eseguito, e il codice non è stato modificato). 58 file terminano con il carattere di fine file del DOS (Ctrl-Z, 0x1A), che gcc rifiuta; tra questi ci sono vari header, quindi così come sono compilano solo 19 dei 227 file `.c` delle dodici cartelle degli header, di `_TEST` e di `_DUMMY`. Su una copia da cui quel carattere è stato tolto ne compilano 224 su 227. I tre che non compilano sono `SETJMP/SETJMP.C` e `SETJMP/LONGJMP.C`, che usano le macro `_JBFP`, `_JBOFF` e `_JBMOV` non definite da nessun `YVALS.H` del repository, e `_DUMMY/XFSPOS.C`, dove `_Fspos` è definita con il terzo parametro di tipo `long *` mentre `STDIO.H` la dichiara con `long`. Sulla stessa copia, i file di `_UNIXVAX`, `_UNIX68K` e `_TC86` superano un controllo di sintassi con il proprio `YVALS.H`.

Esecuzione dei programmi di test del libro (30 dicembre 2026, MinGW gcc 16.2 a 32 bit su Windows, su una copia senza il carattere Ctrl-Z; il repository non è stato modificato). La libreria è stata compilata come prevede l'Appendice A del libro, fornendo la parte dipendente dal sistema: i 198 file `.c` delle undici cartelle degli header diverse da `SETJMP`, con i nove dipendenti dal sistema (`REMOVE`, `RENAME`, `SYSTEM`, `TIME`, `TMPNAM`, `XFGPOS`, `XFOPEN`, `XFSPOS`, `XGETMEM`) presi da `_UNIXVAX`, sono stati compilati con `-std=c89 -ffreestanding -fno-builtin -nostdinc -mfpmath=sse -msse2` e gli header di `_HEADERS`. Due file sono stati scritti per questa verifica e non fanno parte del repository: un `YVALS.H` per x86 a 32 bit (valori per la virgola mobile come in quello per Turbo C++, `int` a 32 bit come in quelli per UNIX) e circa 130 righe di C che realizzano, sulle API di Windows, le chiamate di sistema che i file di `_UNIXVAX` si aspettano (`_Read`, `_Write`, `_Open`, `_Close`, `_Lseek`, `_Sbrk`, `_Time` e le altre) e il punto di ingresso del programma. Ogni programma di test è stato collegato con `-nostdlib` solo a questa libreria, così che nulla provenga dalla libreria C del compilatore (gli eseguibili importano solo `KERNEL32.dll`). Sono stati compilati 17 dei 18 programmi di `_TEST`, tutti tranne `TSETJMP.C`, e tutti e 17 terminano con la loro riga `SUCCESS` e codice di uscita 0. Senza `-mfpmath=sse -msse2`, cioè con l'aritmetica x87 che gcc usa per impostazione predefinita su x86 a 32 bit, tre di essi si fermano su un'asserzione: `TMATH1.C` (`modf`), `TSTDIO1.C` (lettura di un `long double`) e `TSTDLIB.C` (`atof`).

| | |
|---|---|
| <img src="images/test-programs.png" alt="I 17 programmi di test eseguiti uno dopo l'altro: ognuno stampa SUCCESS testing seguito dal nome del proprio header" width="430"><br>L'ultima riga stampata da ciascuno dei 17 programmi di test | <img src="images/test-output.png" alt="Output dei programmi di test TCTYPE, TFLOAT e TTIME: le classi di caratteri, le proprietà dei tipi in virgola mobile e la data corrente" width="430"><br>L'output completo di tre di essi: `TCTYPE.C`, `TFLOAT.C` e `TTIME.C`. Tutto è stampato dalla `printf` del libro |

Il README originale, in inglese, è il file [`README.TXT`](README.TXT).
