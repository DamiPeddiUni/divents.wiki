# Intro

## Team members
* Damiano Pedoni 209257 [Github profile](https://github.com/DamiPeddiUni)
* Erica Sofia Melotti 208961 [Github profile](https://github.com/ericamelotti)
* Riccardo Monticello 213899 [Github profile](https://github.com/adomonti)

## Project idea
L'obiettivo di questo progetto è far conoscere ai cittadini le iniziative proposte da locali, musei e privati, dando supporto a piccole e grandi aziende. Si pone inoltre come intento la diminuzione del tempo di ricerca di eventi, attività e occasioni culturali e la creazione di interfacce che sappiano guidare nel percorso di scoperta in maniera chiara, fornendo così un servizio che sia facilmente utilizzabile.

Nello specifico, il servizio offerto da “divents” si pone come obiettivi:
* Facilitare la ricerca di eventi, attività e occasioni culturali all’utente, tramite una serie di filtri e interfacce intuitive
* Facilitare il processo, fornendo un semplice strumento di prenotazione all’utente e un efficace strumento di gestione all’organizzatore dell’evento
* Fornire visibilità ad eventi che rientrano nell’interesse del pubblico, altrimenti ignorati da potenziali clienti
* Fornire supporto ai gestori di locali e creatori di eventi privati nel tenere traccia dei partecipanti, con la possibilità di notificare posticipazioni, annullamenti o avvisi vari
* Mostrare all’organizzatore statistiche riguardanti ogni evento pubblicato

## Links
* [Repository Github](https://github.com/DamiPeddiUni/divents)
* [Documentazione API](https://divents.docs.apiary.io/#)
* [Divents su Heroku](https://divents.herokuapp.com/)
***

# Sezione generale

## Organizzazione repository
Il nostro repository è suddiviso in due sezioni principali: “divents_frontend” e “divents_server”. 
Nella prima cartella è presente la sezione di frontend del progetto, realizzata in Vue.
Nella seconda cartella si trova il server, realizzato in node con una lista di tutte le dipendenze nel file “package.json”. In “app.js” vengono definite tutte le chiamate API, mentre nella cartella “models” si trovano tutti i modelli utilizzati con Mongoose. La connessione al database è stata divisa dalla dichiarazione delle API per permettere un corretto testing.


## Strategia branching
Git Feature Branch Workflow
Il nostro progetto si compone di un branch main principale e di numerosi branch secondari, uno per ogni feature che è stata sviluppata da uno dei componenti. Una volta che la feature risulta conclusa, viene effettuato il merge con il branch principale, in maniera tale da offrire agli altri componenti del gruppo la nuova funzionalità.

## Definition of done
Il nostro gruppo ha definito come “done” un lavoro che è stato scritto completamente in ogni sua funzionalità, testato da più di un componente del gruppo e inserito nel branch principale dello sviluppo. Inoltre un requisito importante è la documentazione di ogni API, per permettere agli altri componenti del gruppo di capire meglio le varie funzionalità.

***

# Sezione sprint 1

## Goal
L'obiettivo per questo sprint era di poter consegnare un’app funzionante con le features principali (quali la registrazione degli utenti, la creazione di eventi, la registrazione ad essi e la verifica delle prenotazioni)  in modo da poter mostrare all’utente una versione non completa ma ben rappresentativa della Web App. In questo modo può essere migliorata la comprensione delle richieste da parte dell’utente e possono essere eliminati i potenziali bug che si scoprono nell’utilizzo quotidiano.

## Sprint planning
Durante la pianificazione dello sprint abbiamo calcolato la nostra capacity e in relazione ad essa abbiamo deciso quali user stories implementare per la milestone #5. Abbiamo quindi ampliato la tabella del product backlog, inserendo i tasks e l’effort stimato per ognuno di essi. 
Sono stati assegnati i primi task ad ogni componente del gruppo e abbiamo scelto di comune accordo un orario per il daily scrum.

Durante i daily scrum ogni componente del gruppo ha avuto la possibilità di esporre il proprio lavoro, i propri risultati e le difficoltà riscontrate. In caso di necessità più componenti del gruppo si sono riuniti per affrontare problemi e ostacoli.

Nella scelta dei successivi task, ogni componente del gruppo ha fatto attenzione a scegliere un’area ( tra frontend, backend e documentazione ) non ancora da lui trattata, secondo la metodologia agile.

Giorno per giorno sono stati aggiornati i lavori in corso e il burndown chart che ne consegue è visualizzabile qui di seguito.
Un documento spreadsheet è stato utilizzato per segnare i tasks non ancora implementati, in corso e finiti.

Il Product Backlog è visualizzabile a questa [pagina](https://docs.google.com/spreadsheets/d/1rxfZL9SCCHMGERWI_VLZwN2qIivPXWhAWAuUwU1Pw1k/edit#gid=0) nei primi due fogli.

![Burndown chart](https://i.imgur.com/Kv4Sjdz.png)

## Test cases
La tabella dei test cases è visualizzabile a questa [pagina](https://docs.google.com/spreadsheets/d/1rxfZL9SCCHMGERWI_VLZwN2qIivPXWhAWAuUwU1Pw1k/edit#gid=1713160083) nel terzo foglio.

## Sprint review
Durante questo meeting abbiamo discusso i risultati ottenuti e li abbiamo condivisi con il gruppo verificando la completezza nell’implementazione delle diverse user stories. La web app è stata utilizzata da tutti i componenti del gruppo per verificarne la correttezza. Di conseguenza abbiamo ridefinito gli ultimi aspetti da migliorare per consegnare un prodotto “potentially shippable”

## Product backlog refinement
Durante lo sprint non abbiamo modificato il product backlog in quanto ci siamo trovati in accordo con le scelte iniziali intraprese.

## Sprint retrospective
Abbiamo concluso il primo sprint con lo Sprint retrospective meeting durato all'incirca un’ora e mezza. Durante esso sono state discusse le modalità di lavoro singole e di gruppo. Ci riteniamo soddisfatti dell’impegno e della serietà con cui ogni membro ha partecipato attivamente. Alcuni membri hanno incontrato difficoltà iniziali nell’implementazione del frontend in quanto erano alle prime esperienze.
Riguardo alle metodologie Agile, tutti i componenti del gruppo hanno avuto modo di esporre le proprie opinioni e idee senza essere giudicato, ci siamo riuniti giornalmente per i daily scrum, abbiamo usato il planning poker come tecnica di decisione della stima dell’effort. La pianificazione è stata seguita correttamente e la documentazione delle API è stata creata.
Ci riteniamo dunque abbastanza soddisfatti del lavoro svolto.
 
***

# Sezione sprint 2

## Goal
L'obiettivo per questo sprint era di poter consegnare un’app funzionante con tutte le features presenti nel product backlog (esclusa la mappa) in modo da poter mostrare all’utente una versione non del tutto completa, ma quasi, della Web App. Il goal comprende anche il testing di alcune API e il deploy dell’applicazione.

## Sprint planning
Durante la pianificazione dello sprint abbiamo rivalutato la nostra capacity e in relazione ad essa abbiamo deciso quali user stories implementare per la milestone #6, tenendo conto del tempo e dell’effort necessario per modificare API del primo sprint, eseguire svariati test su di esse ed eseguire il deploy dell’applicazione web.
Sono stati assegnati i primi task ad ogni componente del gruppo e abbiamo rinnovato di comune accordo lo stesso orario dello sprint precedente per il daily scrum.

Durante i daily scrum ogni componente del gruppo ha avuto la possibilità di esporre il proprio lavoro, i propri risultati e le difficoltà riscontrate. In caso di necessità più componenti del gruppo si sono riuniti per affrontare problemi e ostacoli.

Nella scelta dei successivi task, ogni componente del gruppo ha fatto attenzione a scegliere un’area ( tra frontend, backend e documentazione ) non ancora da lui trattata, secondo la metodologia agile.

Giorno per giorno è stata aggiornata la Divents board riportante i task da eseguire, quelli in esecuzione e quelli conclusi. L’assegnazione dei task, la stima del tempo rimanente per completarli e il burndown chart sono visualizzabili [qui](https://docs.google.com/spreadsheets/d/19tkbZGG4p2cs5Vu2knv_ZUbggU67LlErFtFhGGuORbA/edit?usp=sharing).

![Burndown chart](https://i.imgur.com/oUm97fa.png)

## Test cases
La tabella dei test cases è visualizzabile a questa [pagina](https://docs.google.com/spreadsheets/d/19tkbZGG4p2cs5Vu2knv_ZUbggU67LlErFtFhGGuORbA/edit#gid=1713160083) nel terzo foglio.

## Sprint review
Durante questo meeting abbiamo discusso i risultati ottenuti e il lavoro mancante. Ci siamo accorti del problema di non aver implementato l’utilizzo del token e ci siamo accordati sui possibili rimedi. Abbiamo individuato le API che avrebbero dovuto subire modifiche e ci siamo divisi i compiti rimanenti. 

## Product backlog refinement
Durante lo sprint non abbiamo modificato il product backlog in quanto ci siamo trovati in accordo con le scelte iniziali intraprese.

## Sprint retrospective
Abbiamo concluso il secondo sprint con lo Sprint retrospective meeting durato all'incirca un’ora. Durante esso sono state discusse le modalità di lavoro singole e di gruppo. L’implementazione delle user stories in questo sprint è risultata più agevolata rispetto allo sprint precedente grazie all’esperienza accumulata.
Abbiamo realizzato che l’aggiunta dei token ha impiegato un quantitativo non indifferente di ore in quanto è andato a toccare api già implementate, le relative documentazioni e il frontend (che si occupa di passare il token).
Anche il testing è risultato inizialmente un po’ insidioso in quanto ci siamo accorti che richiedeva un’implementazione delle API differente dal modo in cui le avevamo implementate.
Riguardo alle metodologie Agile, tutti i componenti del gruppo hanno avuto modo di esporre le proprie opinioni e idee senza essere giudicati, ci siamo riuniti giornalmente per i daily scrum e abbiamo utilizzato la Divents board. La pianificazione è stata seguita correttamente e la documentazione delle API è stata aggiornata.


# Sezione finale
## CI/CD
Abbiamo provato ad implementare una strategia di Continuous Delivery per la nostra applicazione. La struttura della repository però non ci ha permesso di implementarla con successo in quanto Heroku richiedeva che il file package.json fosse nella directory principale. Noi, avendo nella root directory una divisione tra backend e frontend, non potevamo usufruire di questa opzione. La soluzione che abbiamo quindi trovato è stata quella di creare una repository all’interno della cartella divents_server che puntasse direttamente alla repo di heroku. Una volta che viene eseguito il push a questa repo, Heroku si occupa di compilare e ricaricare l’applicazione sul server. 
Anche per quanto riguarda la Continuous Integration abbiamo riscontrato difficoltà. Heroku offre un servizio di CI ma non siamo riusciti ad implementarlo in tempo date le nostre conoscenze limitate. 

## Diagramma infrastrutturale
![Diagramma infrastrutturale](https://i.imgur.com/oCkLIXUh.jpg)

## Stack tecnologico utilizzato
![Stack tecnologico](https://i.imgur.com/zUTiljQh.jpg)

## Conclusioni
Ci riteniamo soddisfatti di quanto prodotto seppur non del tutto completo come immaginato prima di iniziare il primo sprint. 

 


