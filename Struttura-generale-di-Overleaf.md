Overleaf, in passato chiamato sharelatex, è un progetto Open Source che permette la creazione, gestione e modifica di file LaTeK con una semplice interfaccia web.   

Attraverso l' [Overleaf Toolkit](https://github.com/overleaf/toolkit) è possibile installare, aggiornare e in generale gestire Overleaf.   
Overleaf funziona utilizzando [docker-compose](https://docs.docker.com/compose/), tool che permette di definire e eseguire appliczioni che utilizzano più [docker containers](https://www.docker.com/resources/what-container/).  

Overleaf è costituito da 4 docker container: 
*  mongo: istanza di [MongoDB](https://www.mongodb.com/), database non relazionale nel quale vengono salvati i dati relativi a utenti e documenti.
*  redis: istanza [Redis](https://redis.io/) che viene usata per memorizzare i dati sulle sessioni degli utenti e sui cambiamenti dei documenti in sospeso prima che vengano spostati su mongoDB ([più informazioni](https://github.com/overleaf/overleaf/wiki/Data-and-Backups#redis)).
*  sharelatex: contiene l'applicazione di sharelatex (overleaf), compresa la parte web.
*  nginx: instanza [nginx](https://nginx.org/), è il server HTTP/HTTPS che si occupa di fornire l'interfaccia web per accedere all'applicazione.

Di base il toolkit gestisce tutti i container, tuttavia se si vogliono utilizzare container esterni è possibile farlo.
Consiglio di leggere anche: [Funzionamento di Overleaf Toolkit](https://github.com/SimoSera/sharelatex/wiki/Funzionamento-di-Overleaf-Toolkit)

ref: https://github.com/overleaf/overleaf/wiki/Data-and-Backups#data-storage  
