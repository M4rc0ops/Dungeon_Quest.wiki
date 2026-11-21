Durante lo sviluppo di Dungeon Quest sono stati seguiti alcuni principi di progettazione con l'obiettivo di rendere il codice più leggibile, organizzato e facilmente modificabile.

Principi SOLID

Particolare attenzione è stata dedicata alla separazione delle responsabilità: le diverse classi si occupano di compiti specifici, evitando di concentrare troppe funzionalità in un unico componente.

Ad esempio, la gestione delle schermate, la visualizzazione della mappa e la rappresentazione degli elementi del gioco sono affidate a classi distinte. Questa organizzazione favorisce la manutenzione del codice e rende più semplice intervenire sulle singole funzionalità.

Sono stati inoltre utilizzati l'incapsulamento e l'ereditarietà per organizzare i dati e le caratteristiche condivise tra le diverse classi del gioco.

Clean Code

Per migliorare la qualità del codice sono stati adottati alcuni accorgimenti:

Nomi descrittivi: classi, metodi e variabili utilizzano nomi che ne rendono comprensibile la funzione.

Separazione delle responsabilità: ogni classe cerca di occuparsi di un compito specifico.

Riutilizzo del codice: le funzionalità comuni vengono organizzate in componenti riutilizzabili, evitando ripetizioni inutili.

Centralizzazione degli stili: le regole grafiche sono raccolte in un foglio CSS condiviso, così da mantenere uniforme l'aspetto delle schermate.

Organizzazione del progetto: le classi sono suddivise in package in base alle loro responsabilità.

Queste scelte contribuiscono a mantenere Dungeon Quest più semplice da comprendere, correggere e ampliare nel tempo.