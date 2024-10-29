# Il mio processo di Update da 3.0.1 a 5.2.1(latest)

In questo file son descritti tutti i passaggi e i comandi che ho eseguito per effettuare l'aggiornamento.     
Come descritto nel file sulla procedura di [Update](https://github.com/SimoSera/sharelatex/wiki/Update), sono necessari vari passaggi per aggiornare dalla versione `3.0.1` all'ultima versione, ossia la `5.2.1`.     
In particolare dovermo:    
* Aggiornare da `3.0.1` a `3.5.13`, che richiede l'aggiornamento di MongoDB da `4.0` a `4.2` e poi a `4.4` e di effettuare il processo di Full History Migration.
* Aggiornare da `3.5.13` a `4.0.1`, che richiede l'aggiornamento di Redis alla versione `6.2`.
* Aggiornare da `4.0.1` a `4.2.8`.
* Aggiornare da `4.2.8` a `5.0.3`.
* Aggiornare da `5.0.3` a `5.2.1`, che richiede l'aggirnamento di MongoDB da `4.4` a `5.0` e poi a `6.0`.   

In reltà non è specificato che sia necessario di aggiornare alla prima versione della major version, quindi nulla impedirebbe di aggiornare da `3.5.13` a `4.2.8`, tuttavia non è specificato neanche se questa sia una pratica consigliata o in generale se sia una procedura possibile.     
Quindi per restare sul sicuro ho preferito aggiornare alla prima versione delle major release in modo da evitare evnetuali problemi.    
Per la major version `5.x.x` ho dovuto fare un eccezzione in quanto le versioni `5.0.1` e `5.0.2` sono state ritirate in quanto presentavano bug che portavano a una eventuale perdita di dati.   

## Partenza
Per prima cosa ho eseguito il backup completo in modo da poter, in caso non vada a buon fine, tornare alla versione iniziale.
Inoltre ho scelto per ora di non eseguire altri backup in quanto prima di poter cancellare i file del primo backup dovrei controllare la piena funzionalità di Overleaf e siccome è un processo oneroso ho deciso di non volerlo eseguire a ogni step ma solo una volta completato tutto l'aggiornamento.
### Backup:
Per prima cosa ho fatto in modo ???????? di non avere utenti online, dopodiché per impedire a nuovi utenti di connettersi ho direttamente fermato nginx con il comando:    
`sudo bin/stop nginx`    
Poi ho creato le cartelle per i backup:    
`sudo mkdir ../backups ../backups/mongo ../backups/redis ../backups/sharelatex`    
Ho eseguito il backup di mongo:     
`sudo bin/docker-compose exec -T mongo  mongodump --archive --gzip  > ../backups/mongo/dump.gz`
Ho spento tutti i servizi (mongo, redis e sharelatex):    
`sudo bin/stop`    
Ho eseguito il backup di redis:      
`sudo tar data/redis/* ../backups/redis/`  ??????      
Ho eseguito il backup di `config/` e `data/sharelatex/`:      
`tar --create --file ../backups/sharelatex/backup.tar config/ data/sharelatex/`     
Eseguiti tutti i backup ora posso proseguire con l'aggiornamento.

### Preparazione per aggiornamento:
Nel mio caso nell'installazione, nel file `config/docker-compose.override.yml`, è stato indicata un'imamgine per Overleaf chiamata `sharelatex/sharelatex-full` la quale è stata creata dalla persona che ha installato Overleaf sul server.   
Questa immagine contiene, oltre alla versione di base di Overleaf, l'installazione completa di TeX Live. Quseto permette di avere accesso a moltissimi pacchetti per scrivere LaTeX. Di base in Overleaf è installata solo una versione ridotta di TeX Live siccome la versione completa occupa molto spazio e non tutti gli utenti hanno la necessità di avere tutti i pacchetti.   

Tuttavia per poter aggiornare Overleaf è necessario rimuovere questa impsotazione perché in caso contrario durante la procedura di aggiornamento, all'avvio di Overleaf, al posto di scaricare la nuova versione si andrebbe ad avviare l'immagine indicata nel file.    
Per risolvere questo problema si può rinominare il file compiandolo con un nome diverso per poi rimuovere l'originale:   
`sudo cp config/docker-compose.override.yml config/old.docker-compose.override.yml`    
`sudo rm config/docker-compose.override.yml`    

## Aggiornamento da `3.0.1` a `3.5.13`:
Come descritto nelle release notes della versione [`4.0.1`](https://github.com/overleaf/overleaf/wiki/Release-Notes--4.x.x#server-pro-401) prima di aggiornare da `3.x.x` a `4.0.1` si deve passare dalla versione `3.5.13` (in reltà nelle release notes parla della versione `3.5.10` ma ho assunto che sia scritto così solo perché non hanno aggiornato il file dopo le ultime releases della `3.5.x`).     
La versione `3.5.x` è una versione molto importante perché, introduce il processo di [Full Project History Migration](https://github.com/overleaf/overleaf/wiki/Full-Project-History-Migration) che sarebbe la migrazione al nuovo metodo di cronologia dei progetti, maggiori dettagli si possono trovare in [Full Project History](https://www.overleaf.com/learn/latex/Using_the_History_feature).      
Oltre alla Full Project History Migration nelle release notes si può notare che dalla versione `3.1.0` è richiesto l'aggiornamento da `MongoDB 4.0` a `MongoDB 4.2` e dalla versione `3.2.0` è richiesto l'aggiornamento a `Mongo 4.4`.         
L'aggiornamento di MongoDB deve essere eseguito prima dell'aggiornamento alla nuova versione di Overleaf, mentre il processo di Full Project History Migration può essere eseguito solo una volta aggiornato Overleaf. 

Quindi procediamo in ordine.    

### Aggiornamento `MongoDB` da `4.0` a `4.4`:
La procedura eseguita in questa sezione è descritta in dettaglio nella sezione [Aggiornamento MongoDB](https://github.com/SimoSera/sharelatex/wiki/Update#aggiornamento-mongodb).    
Per controllare la versione corrente di MongoDB possiamo usare:   
`sudo bin/docker-compose exec mongo mongo -version`    
Una volta controllato che questa sia `4.0` è necessario controllare se si può aggiornare direttamente alla versione `4.4` nella sezione [Update Process](https://github.com/overleaf/overleaf/wiki/Updating-Mongo-version#update-process); in questo caso non si può aggiornare direttamente in quanto bisogna prima passare per la versione `4.2`.     

La procedura di upgrade alla versione `4.2` è descritta in [questa pagina](https://www.mongodb.com/docs/v5.3/release-notes/4.2-upgrade-standalone/) della documentazione ufficiale.    
Dopo essere entrati nella console di `mongo` all'interno del container `mongo` con il comando:    
`sudo bin/docker-compose exec mongo mongo`    
Il primo passo è quello di controllolare che il paramentro `featureCompatibilityVersion` sia impostato a `4.0`:    
`db.adminCommand( { getParameter: 1, featureCompatibilityVersion: 1 } )`    
Se non lo fosse può essere impostato con il comando:     
`db.adminCommand( { setFeatureCompatibilityVersion: "4.0" } )`     
Eseguita questa operazione possiamo uscire dalla console in quanto la prossima operazione sarà di fermare il container mongo:    
`exit`    
`sudo bin/stop mongo`   
Una volta che il container si è fermato è necessario cambiare la versione di mongo all'interno del file `config/overleaf.rc` da `4.0` a `4.2`, il parametro si chiama "MONGODB_VERSION".    
Per completare l'aggiornamento infine è necessario avviare il container mongo, per controllare se ci sono eventuali problemi suggerisco di eseguire in modo verboso con il comando `sudo bin/up mongo` e solo una volta sicuri che l'aggiornamento sia andato a buon fine usare il comando in modalità detached `sudo bin/up mongo -d`.    
Ora per aggiornare dalla versione `4.2` alla versione `4.4` è sufficente ripetere gli stessi passaggi.    

### Aggiornamento Overleaf da `3.0.1` a `3.5.13`:
CAmbiare versione è abbstanza semplice in quanto gli unici passaggi necessari sono:   
* Fermare i container con il comando `sudo bin/stop`   
* Cambiare la versione nel file `config/version` a `3.5.13`   
* Avviare i container con il comando `sudo bin/up` o `sudo bin/up -d`   

Eseguiti questi passaggi e verficato il funzionamento si può proseguire con la Full Project History Migration.

### Full Project History Migration:
Le istruzioni per questa sezione posso essere trovate nella [pagina ufficiale](https://github.com/overleaf/overleaf/wiki/Full-Project-History-Migration).   

Per eseguire la procedura i container devono essere avviati.   
Usando il seguente comando si può verificare se Overleaf sta funzionando correttamente:   
`sudo bin/docker-compose exec sharelatex /bin/bash -c "curl http://localhost:3000/status"`     
Se l'output del comando è qualcosa come `web is alive (api)` allora Overleaf sta funzionando correttamente.   

A questo punto si può procedere eseguendo lo script che esegue la migrazione:   
`sudo bin/docker-compose exec sharelatex /bin/bash -c "cd /overleaf/services/web; VERBOSE_LOGGING=true node scripts/history/migrate_history.js --force-clean --fix-invalid-characters --convert-large-docs-to-file"`     
Questa procedura richiederà qualche minuto e alla fine dovrebbe stampare in output quanti file sono stati migrati con successo e quanti hanno avuto problemi, se tutti sono stati migrati correttamente allora si può proseguire, altrimenti consiglio di consultare la pagina ufficiale menzionata in precedenza.     

In qualche release successiva all'introduzione dello script per la full history migration è stato introdotto anche uno script che ripulisce qualche file inutile:   
`sudo bin/docker-compose exec sharelatex /bin/bash -c "cd /overleaf/services/web; node scripts/history/clean_sl_history_data.js"`    

## Aggiornamento da `3.5.13` a `4.0.1`:
Aggiornare alla versione `4.0.1` partendo dalla versione 3.5.13 è più sempllice siccome gli unici due passaggi sono:   
* cambiare la versione di Redis    
* aggiornare overleaf alla versione `4.0.1`
### Cambiamento della versione di Redis alla verisone `6.2`
Siccome prima della versione `4.0.1`, nel file `overleaf.rc`, non veniva specificata né l'immagine di Redis né la sua versione è necessarrio aggiungere una riga al file:    
`REDIS_IMAGE=redis:6.2`   
dove `redis` è il nome dell'immagine docker e `6.2` è la versione di Redis.

### Aggiornamento Overleaf da 3.5.13 a 4.0.1:
La procedura per cambiare la versione di Overleaf è sempre la stessa per qualsiasi versione quindi sarà sufficente scrivere nel file `config/overleaf.rc`:   
`4.0.1`   
per poi avviare overleaf con il comando:    
`sudo bin/up -d`    
e una volta finita l'installazione Overleaf sarà aggiornato.   

Questo passo d'ora in poi lo rissumerò in quanto è sempre uguale, sarà sufficente cambiare il numero della versione.   



## Aggiornamento da `4.0.1` a `4.2.8`:
Aggiornare mongo da 4.4 a 5.0 + aggiornamento + eseguire lo script per liberare più spazio
Per questo salto di versione non è necessario aggiornare MongoBD o altre cose, sarà sufficente aggiornare l'imamgine.      
Nella versione 4.2.x è stato aggiunto uno script per rimuovere altri file inutili relativi alla Full Project History Migration (una parte erano già stati tolti nella versione 3.5.13).     
Quindi, dopo aver aggiornato l'immagine come al solito, si può eseguire lo scrcipt con il seguente comando:    
`	sudo bin/docker-compose exec sharelatex /bin/bash -c "cd /overleaf/services/web; node scripts/history/clean_sl_history_data.js"
`

## Aggiornamento da 4.2.8 a 5.0.3:
bin/rename-env-vars-5-0 + aggiornare + rimuovi da variables.env la linea TEXMFVAR=/var/lib/sharelatex/tmp/texmf-var (richiesto se provi a eseguire sudo bin/up) + mongo a 5.0
Per la versione `5.x.x`, prima di aggiornare è assolutamente necessario eseguire il file `bin/rename-env-vars-5-0` che cambia i nomi ad alcune variabili nei file di configurazione (dentro la directory `config/`). Inoltre è necessario anche rimuovere la varaibile `TEXMFVAR=..` dal file `config/variables.env`.    

Una volta eseguitoa anche l'aggiornamento dell'immagine nel solito modo, si dovrebbe anche aggiornare MongoDB alla versione 
Per aggiornare dall'immagine versione `4.0.1` all'immagine versione `4.2.8` è prima necessario aggiornare MongoDB nel container mongo dalla versione `4.4` alla `5.0`.    
Per questo cambio di versione di MongoDB non è necessario fare nessun salto di versione nel mezzo.   

Quindi si può proseguire con il solito metodo all'aggiornamento di MongoDB.    
## Aggiornamento da 5.0.3 a 5.2.1:
aggiornare mongo da 5.0 a 6.0 + aggiornamento


## Instalalzione texlive full
