# Il mio processo di Update da 3.0.1 a 5.1.1(latest)

In questo file son descritti tutti i passaggi e i comandi che ho eseguito per effettuare l'aggiornamento.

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

## Da `3.0.1` a `3.5.13`:
Come descritto nelle release notes della versione `4.0.1` prima di aggiornare da `3.x.x` a `4.0.1` si deve passare dalla versione `3.5.13` (in reltà nelle release notes parla della versione `3.5.10` ma ho assunti che sia così solo perché non hanno aggiornato il file dopo le ultime releases della `3.5.x`)
