# Vite no. 112628 utilizzata per il montaggio dello sgabello NORRÅKER di IKEA
## Creazione modello di partenza
- Andare sotto la voce **Dynamics Objects** e selezionare **Spring**
- Il primo comando **Turns** che compare indica il numero di giri che, poi, andranno a rappresentare la filettatura della vite
- Inserire no. 12 per la voce **Segs/Turn** poichè la croce finale che andremo a creare sulla testa della vite avrà bisogno, per la sua modellazione, di 12 **Edges**
- Impostare no. 4 per la voce **Sides** che andrà a rappresentare il numero di Edges della sezione della Spring
![](https://raw.githubusercontent.com/puccesco/labmod17_ex2/master/img/tutorial/1.png)
## Inizio della modellazione
- Cliccando con il tasto destro sulla Spring, richiamare il comando **Convert To Editable Poly**
- Selezionare l'Edge interno della nostra Spring ed eliminarlo
![](https://raw.githubusercontent.com/puccesco/labmod17_ex2/master/img/tutorial/4.png)
- A questo punto, restando ancora nella sezione **Edge**, collegare con il comando **Bridge** gli Edges superiori con qulli inferiori (come da immagine)
![](https://raw.githubusercontent.com/puccesco/labmod17_ex2/master/img/tutorial/5.png)
- Una volta collegati tutti gli Edges superiori con quelli inferiori, sotto la voce **Border**, selezionare quello inferiore della nostra Spring.
- Adesso tornare sotto la voce **Edges** e, tenendo premuto **Alt**, deselezionare gli Edges paralleli al piano xz o yz (come da immagine)
 ![](https://raw.githubusercontent.com/puccesco/labmod17_ex2/master/img/tutorial/6.png)
- Tenendo premuto il tasto **Shift** con il comando **Select and Move** attivato, trascinare verso il basso gli Edges appena selezionati.
- Adesso selezionare tutti i vertici, facenti parte dei soliti Edges, ed allinearli lungo l'asse z con il comando **Align Z** richiamato premendo la lettera **x**
- Eliminare la faccia, come da immagine
 ![](https://raw.githubusercontent.com/puccesco/labmod17_ex2/master/img/tutorial/7.png)
- Aggiungere un loop, richiamando il comando **Swift Loop**, vicino all'estremità inferiore del modello
- Andare sotto la voce Edge e selezionare il comando **Insert Vertex**, inserendo così due vertici: uno sopra ed uno sotto al loop appena aggiunto
![](https://raw.githubusercontent.com/puccesco/labmod17_ex2/master/img/tutorial/8.png)
- A questo punto chiudere tutto con il comando **Bridge**. Si andrà a formare così l'estremità inferiore della filettatura della vite
- Selezionare il bordo inferiore della vite e, tenendo premuto il tasto **Shift**, muoverlo verso il basso di quanto dovrà essere la lunghezza della punta della nostra vite
![](https://raw.githubusercontent.com/puccesco/labmod17_ex2/master/img/tutorial/9.png)
- Con il comando **Select and Uniform Scale** attivato, scalare il più possibile verso l'interno il Border selezionato e chiuderlo richiamando il comando **Cap**
![](https://raw.githubusercontent.com/puccesco/labmod17_ex2/master/img/tutorial/10.png)
- Selezionare il Border che andrà a creare la filettatura della vite e, ancora con il comando **Scale** attivato, scalare verso l'esterno lungo gli assi xy. Questo per dare più volume alla filettatura
- Sempre con il Border selezionato, applicare nella voce **Crease** un valore equivalente ad **1**, ovvero la massima spigolosità che può assumere il modello, nella parte selezionata, una volta attivato l'algoritmo di suddivisione.
 ![](https://raw.githubusercontent.com/puccesco/labmod17_ex2/master/img/tutorial/11.png)
- Applicare il solito procedimento adottato nella parte inferiore della vite, anche per la parte superiore.
- A questo punto con l'aiuto dei comandi **Scale** e **Move** modellare la "testa" della vite
![](https://raw.githubusercontent.com/puccesco/labmod17_ex2/master/img/tutorial/12.png)
- Arrivati nella situazione come da immagine, selezionare i 4 **Vertex** interessati (dei 12 inizialmente creati con la Spring) e con il comando **Scale** "stringerli" verso l'interno fino a quando non si raggiunge il corretto posizionamento
![](https://raw.githubusercontent.com/puccesco/labmod17_ex2/master/img/tutorial/13.png)
- A questo punto con il tasto **Shift** premuto trascinare il Border della croce appena formatasi e chiudere il tutto con il comando **Cap**
![](https://raw.githubusercontent.com/puccesco/labmod17_ex2/master/img/tutorial/14.png)
## Fine della modellazione
- Questo sarà il risultato finale della vite, applicandogli un algoritmo di suddivisione (**Turbosmooth**) a **3** livelli di iterazione
![](https://raw.githubusercontent.com/puccesco/labmod17_ex2/master/img/tutorial/15.png)