Durante lo sviluppo sono stati seguiti alcuni principi di progettazione con l'obiettivo di rendere il codice più leggibile, organizzato e facilmente modificabile.

Particolare attenzione è stata dedicata al rispetto dei principi SOLID:

* Single Responsibility Principle (SRP): ogni classe ha una responsabilità ben definita. Nel progetto una classe si dedica alla creazione del singolo piano, un altra si dedica alla creazione dell'eroe, e cosi via. Ciò viene svolto per evitare di concentrare tutte le funzionalità in un'unica classe.

* Open/Closed Principle (OCP): le classi sono progettate in modo da poter aggiungere nuove funzionalità senza dover modificare il codice già esistente. Nel progetto, sulla singola classe che crea i nemici, viene utilizzata l'ereditarietà che permette di estendere la creazione del boss. Ciò permetterebbe anche di introdurre nuovi nemici o nuovi tipi

* Liskov Substitution Principle (LSP): una classe derivata può essere utilizzata al posto della propria classe base senza causare comportamenti imprevisti. Questo principio riguarda soprattutto le gerarchie di ereditarietà utilizzate per rappresentare gli elementi del gioco.

* Interface Segregation Principle (ISP): vengono utilizzare interfacce specifiche e semplici, evitando di obbligare una classe a implementare metodi che non le servono. Questo favorisce una migliore organizzazione delle funzionalità.

* Dependency Inversion Principle (DIP): le componenti principali non dipendono direttamente dai dettagli di implementazione, ma da astrazioni. Questo permette di ridurre i collegamenti troppo stretti tra le diverse parti del programma.

***


Per migliorare la qualità del codice sono stati adottati alcuni accorgimenti:

* Nomi descrittivi: classi, metodi e variabili utilizzano nomi che ne rendono comprensibile la funzione.

* Separazione delle responsabilità: ogni classe cerca di occuparsi di un compito specifico.

* Riutilizzo del codice: le funzionalità comuni vengono organizzate in classi o metodi riutilizzabili, evitando ripetizioni.

* Centralizzazione degli stili: le regole grafiche sono raccolte in un foglio CSS condiviso, così da mantenere uniforme l'aspetto delle schermate.


Queste scelte contribuiscono a mantenere il gioco più semplice da comprendere, correggere e ampliare nel tempo.