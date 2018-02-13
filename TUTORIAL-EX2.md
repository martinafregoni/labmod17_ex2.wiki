# MODELLAZIONE SCRIVANIA LILLASEN

Il tutorial tratterà della modellazione dei cassetti della scrivania, del piano di lavoro e delle gambe principali.

## 1.CASSETTO
Ho iniziato la modellazione partendo dal cassetto: ho creato una chamferbox delle misure desiderate e ho poi aggiungo due loop vicino al bordo della "box" per poi poter estrudere una faccia e creare il laterale del cassetto.
![](https://github.com/martinafregoni/labmod17_ex2/blob/master/img/tutorial/Cassetto.PNG) 

Ho poi applicato un SYMMETRY per specchiare alla perfezione la parte appena creata in modo da ottenere la struttura completa del cassetto.
![](https://github.com/martinafregoni/labmod17_ex2/blob/master/img/tutorial/Cassetto%20(parte%202).PNG)

Ho infine aggiunto altri loop nella parte inferiore del modello per estrudere una faccia e creare il fondo del cassetto. In seguito alle revisioni effettuate con il professore ho corretto il modello eliminando gli edge di troppo e ho applicato il modificatore TURBOSMOOTH. Per mantenere gli spigoli del cassetto ho aggiunto loop di rinforzo (SWIFT LOOP) dove ne avevo bisogno.
![](https://github.com/martinafregoni/labmod17_ex2/blob/master/img/tutorial/Fondo%20cassetto.PNG)

## 2.PIANO SCRIVANIA
Nello stesso modo con cui ho creato la parte frontale del cassetto (CHAMFERBOX) ho creato il piano della scrivania. A seguito delle revisioni con il professore ho corretto il modello eliminando gli edge di troppo e applicando il modificatore TURBOSMOOTH. Ho infine aggiunto loop di rinforzo (SWIFT LOOP) dove ne avevo bisogno per mantenere gli spigoli del piano di lavoro.
![](https://github.com/martinafregoni/labmod17_ex2/blob/master/img/tutorial/Piano%20scrivania%20con%20cassetto.PNG)

Successivamente ho aggiunto dei loop per preparare il piano della scrivania a essere "bucato", per creare le cavità dei cassetti.
![](https://github.com/martinafregoni/labmod17_ex2/blob/master/img/tutorial/Predisposizione%20per%20buchi%20piano%20scrivania.PNG) 

Una volta aggiunti tutti i loop di cui avevo bisogno ho selezionato le facce da estrudere (comando EXTRUDE) verso l'interno, ho effettuato un INSET ed ho poi estruso verso l'interno per creare le cavità dei cassetti.
A seguito delle revisioni con il professore ho corretto il modello eliminando gli edge di troppo e applicando il modificatore TURBOSMOOTH. Ho poi aggiunto loop di rinforzo (SWIFT LOOP) per mantenere gli spigoli delle cavità.
![](https://github.com/martinafregoni/labmod17_ex2/blob/master/img/tutorial/Buchi%20scrivania.PNG)

Una volta carte tutte e tre le cavità ho copiato il primo cassetto creato in ogni cavità.
![](https://github.com/martinafregoni/labmod17_ex2/blob/master/img/tutorial/Copia%20cassetto.PNG)

## 3.FORI CASSETTI
A questo punto aggiungo dei loop per creare la struttura necessaria a forare i cassetti per avvitare i pomelli.
![](https://github.com/martinafregoni/labmod17_ex2/blob/master/img/tutorial/Creo%20foro%20per%20pomello.PNG)

Successivamente ho aggiunto loop (SWIFT LOOP) per creare i vertici necessari alla formazione del foro. 
![](https://github.com/martinafregoni/labmod17_ex2/blob/master/img/tutorial/Creo%20foro%20per%20pomello%20(parte%202).PNG)

Ho eliminato gli edge all'interno del quadrato più grande. Ho selezionato poi la faccia evidenziata in foto ed ho effettuato il comando GEOPOLY che ha connesso i vertici formando un poligono a 16 lati.
![](https://github.com/martinafregoni/labmod17_ex2/blob/master/img/tutorial/Creo%20foro%20per%20pomello%20(parte%203).PNG)

Successivamente alle revisioni con il professore ho corretto il modello effettuando il giusto procedimento per creare i fori con poligoni a 8 lati. Ho quindi eliminato gli edge di troppo e prima di effettuare il comando GEOPOLY ho effettuato un INSET.
![](https://github.com/martinafregoni/labmod17_ex2/blob/master/img/tutorial/Foro%20cassetto.PNG)

## 3.GAMBA LATERALE
Per modellare la gamba della scrivania sono partita da un cilindro a 8 facce. Ho poi aggiunto dei loop (selezionando il ring dei loop verticali ho effettuato un CONNECT) per fare in modo di estrudere una faccia e creare l'asta perpendicolare della gamba. Ho effettuato lo stesso procedimento nella parte superiore dell'asta e ho poi applicato un SYMMETRY per specchiare perfettamente il modello creato ottenendo la gamba nella sua totalità.
![](https://github.com/martinafregoni/labmod17_ex2/blob/master/img/tutorial/Gamba%20scrivania%20(parte%202).PNG)

Ho poi applicato il modificatore TURBOSMOOTH e aggiunto loop di rinforzo (SWIFT LOOP) per mantenere le parti spigolose.
![](https://github.com/martinafregoni/labmod17_ex2/blob/master/img/tutorial/Gamba%20scrivania%20dopo%20Turbosmooth.PNG)

## CONCLUSIONE
Ho poi forato le gambe con lo stesso procedimento con il quale ho forato i cassetti.
Ho creato le altre aste con delle semplici box, applicando il modificatore TURBOSMOOTH e aggiungendo LOOP di rinforzo.
Ho usato delle viti caricate nell'archivio da miei compagni e le ho modificate fino ad ottenere quelle che mi servivano.
Ho creato la brugola esagonale (necessaria per avvitare alcune viti della scrivania) partendo da un cilindro esagonale successivamente ruotato e scalato fino ad ottenere la forma desiderata.
Ho infine unito tutti gli elementi per creare ABACO, ESPLOSO e DETTAGLIO.

Ci tengo a precisare che le foto caricate nel tutorial non illustrano le correzioni effettuate successivamente alla revisione ma sono comunque spiegati tutti i passaggi che sono stati effettuati per modificare il modello e correggerlo.