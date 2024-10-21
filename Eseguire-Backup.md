## Backup ([ref](https://github.com/overleaf/overleaf/wiki/Data-and-Backups)):   
Il backup deve comprendere 3 componenti:
* MongoDB
* Redis
* Overleaf Filesystem data


Prima di fare il backup bisogna assicurarsi che nessun utente stia utilizzando Overleaf, ???(parte da verificare) per fare questo possiamo semplicemente chiedere a tutti gli utenti di disconnettersi e poi fermare il container nginx `sudo bin/stop nginx` ???

### MongoDB:   
I dati del database MongoDB sono facili da salvare, dalla directory `overleaf/` possiamo creare un dump del database con il tool mongodump eseguendo il seguente comando    
`sudo bin/docker-compose exec -T mongo  mongodump --archive --gzip  > ../backups/dump.gz`   
`../backups/dump.gz` è il percorso che ho scelto io per il backup.

**Dopo questo update dovresti fermare i servizi usando:**   
**`sudo bin/stop`**

### Redis:
Prima di fare questo assicurati di aver fermato i servizi come scritto nel passo precedente.    
Per informazioni su Redis in overleaf leggi la [pagina ufficiale](https://github.com/overleaf/overleaf/wiki/Data-and-Backups#redis).  

Per prima cosa controlla la versione di Overleaf (`cat config/version`) se è sopra a `5.1.0` allora dovresti star usando Redis con la modalità AOF come di default. In generale per verificare se la stai usando controlla in `config/overleaf.rc` se il paramentro `REDIS_AOF_PERSISTENCE` è `=true `o `=false`. Se non la stai usando (`REDIS_AOF_PERSISTENCE=false`) ma sei interessato ad usarla leggi le procedure dalla [pagina ufficiale](https://github.com/overleaf/overleaf/wiki/Data-and-Backups#redis).

Per il backup di Redis possiamo seguire la [Guida ufficiale](https://redis.io/docs/latest/operate/oss_and_stack/management/persistence/#how-i-can-switch-to-aof-if-im-currently-using-dumprdb-snapshots). Questa specifica due casi completamente separati:
* Se stiamo usando RDB (quindi non stiamo usando AOF oppure stiamo usando entrambi): è necessario copiare il file `dump.rdb` che si trova in `data/redis/`
* Se stiamo usando AOF: è necessario copiare il file `appendonly.aof` che si trova in `data/redis/`.
Attenzione nel momento in cui sto scrivendo questo l'ultima versione di overleaf usa Redis 6.2, se la versione che stai usando utilizza una versione >= 7.0.0 guarda la [guida ufficiale ](https://redis.io/docs/latest/operate/oss_and_stack/management/persistence/#backing-up-aof-persistence). La versione di Redis è scritta in `overleaf.rc`.

### Overleaf Filesystem data:
Prima di questo assiurati di aver fermato i servizi.   
[Qua](https://github.com/overleaf/overleaf/wiki/Data-and-Backups#folders-in-detail) possiamo trovare la lista dei file di cui andrebbe fatto il backup.    
Inoltre nella [guida](https://github.com/overleaf/overleaf/wiki/Data-and-Backups#filesystem-data) scrive anche che il filesystem di Overleaf si trova in `/var/lib/overleaf` tuttavia nel mio caso questo percorso non esiste quindi quello che sto per scrivere di seguito potrebbe non valere per tutti.    

In questa guida non mostro come fare il backup solo dei file necessari come indicati nella guida in quanto sarebbe abbastanza codice e si può risparmiare tempo semplicemnte copiando tutta la cartella `data/` e `config/`, che può essere fatto eseguendo il comando:   
`tar --create --file ../backup/backup-old-server.tar config/ data/`