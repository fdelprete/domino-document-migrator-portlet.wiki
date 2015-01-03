Nel primo tab una serie di sezioni espandibili consente di impostare e avviare il task di importazione:

## Domino server connection

![Figura 4 - La sezione Domino server connection](https://github.com/fdelprete/domino-document-migrator-portlet/blob/master/wiki-images/image007.png)
Figura 4 - La sezione Domino server connection

Qui definisco il server domino e le credenziali per accedere allo stesso (username e password).

La connessione avviene tramite Domino Internet Inter-ORB Protocol (**DIIOP**) cioè CORBA over IIOP.

Per la gestione della comunicazione con il server Domino e l’accesso ai suoi oggetti è necessario includere nel classpath della portlet il file NCSO.jar (che si trova nella directory domino/java della cartella data sul server Domino).

E’ possibile verificare l’effettiva connessione con il server remoto facendo click sul pulsante “Test the Domino server connection”.

## Domino database setup

![Figura 5 - La sezione Domino database setup](https://github.com/fdelprete/domino-document-migrator-portlet/blob/master/wiki-images/image009.png)
Figura 5 - La sezione Domino database setup

Qui definisco:

* il nome file del database (esempio: myfolder\mydb.nsf)

* il nome della vista (che conterrà la selezione dei documenti i cui allegati mi interessa importare)

* il nome del campo contenente l’allegato o gli allegati (dovrà essere un campo di tipo _Notes Rich Text_)

E’ possibile verificare l’effettiva esistenza del database e della vista (e la possibilità di accedervi) facendo click su “Test the database connection”.

Il test prova anche a verificare l’esistenza del campo indicato, ma solo nel primo documento della vista.

## Documents and Media

![Figura 6 - La sezione Documents and Media](https://github.com/fdelprete/domino-document-migrator-portlet/blob/master/wiki-images/image011.png)
Figura 6 - La sezione Documents and Media

Qui posso selezionare la cartella della libreria Document and Media su cui andrò a memorizzare i file estratti dal database Notes.

## File Description

TO DO

## Categories and tags extraction

![Figura 7 - La sezione Categories and tags extraction](https://github.com/fdelprete/domino-document-migrator-portlet/blob/master/wiki-images/image013.png)
Figura 7 - La sezione Categories and tags extraction

Qui posso abilitare l’estrazione di eventuali tag [ e categorie: to do] indicando quale campo del documento Notes li contiene.

Il campo dovrà essere o un campo di testo semplice (un solo tag) o un campo testo a valori multipli (in cui ogni valore rappresenta un tag).

TO DO: added the categories extraction parameters

## Background task execution

![Figura 8 - La sezione Background task execution e il pulsante per la validazione ed il salvataggio dei parametri di configurazione](https://github.com/fdelprete/domino-document-migrator-portlet/blob/master/wiki-images/image015.png)
Figura 8 - La sezione Background task execution e il pulsante per la validazione ed il salvataggio dei parametri di configurazione

Qui tramite il pulsante “**[Start the import task](Start the import task)**” posso avviare l’esecuzione in background del task di importazione.

Se il pulsante non è attivo devo prima fare click su “**[Validate and save](Validate and save)**”.

L’action collegata, verificherà la correttezza dei dati inseriti (accesso al server, accesso al database, esistenza della vista) e salverà tali parametri nelle preferenze della portlet.