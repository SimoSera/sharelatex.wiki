# Aggiornamento con bin/upgrade
Il toolkit fornisce un eseguibile per aggiornare `bin/upgrade`.  
Questo comando per prima cosa cerca eventuali aggiornamenti del toolkit e poi eventuali aggiornamenti di Overleaf ma bisogna fare molta attenzione nell'usarlo, leggi i paragrafi seguenti.

# Aggiornamento Toolkit: 
Il toolkit in generale può essere aggiornato senza problemi dato che la versione del toolkit è separata riseptto a Overleaf, come scritto nella [documentazione upgrade](https://github.com/overleaf/toolkit/blob/master/doc/upgrading.md).

Consiglio comunque di eseguire un backup dei file di configurazione in quanto non fa mai male.  
Questo può essere fatto eseguendo il comando `sudo bin/backup-config ../<backup folder>/<backup file name>`.
Per risparmiare spazio si può usare l'opzione `-m` che supporta tar/zip/copy(default), per più informazioni usa `sudo bin/backup-config --help`.

# Aggiornamento Overleaf:

Dopo aver aggiornato il toolkit verrà chiesto anche se si vuole aggiornare la versione di Overleaf.
Questo passaggio può sembrare semplice a prima vista ma spesso per fare un aggiornamento da una versione ad un altra bisogna fare molti step nel mezzo; infatti se proviamo ad aggiornare partendo dalla versione 3.*.* o 4.*.* ci uscirà un warning che ci avverte di leggere le release notes prima di aggiornare in quanto potrebbero essere necessari altri passaggi.

Mi raccomando **NON** ignorare il warning, leggendo le [release notes](https://github.com/overleaf/overleaf/wiki#release-notes) si può capire facilmente che saranno di sicuro necessari altri passaggi.

In generale la regola da seguire è quelle che se stai aggiornando da una versione N.* a una versione N.* non ci dovrebbero essere problemi ma se si prova ad aggiornare a una versione N.*.* a una N+1.*.* (major release) sono necessari altri passaggi.

In ogni caso prima di fare un aggiornamento è necessario fare un Backup.

## Backup ([ref](https://github.com/overleaf/overleaf/wiki/Data-and-Backups)):   
Il backup deve comprendere 3 componenti:
* MongoDB
* Redis
* Overleaf Filesystem data


Prima di fare il backup bisogna assicurarsi che nessun utente stia utilizzando Overleaf, ???(parte da verificare) per fare questo possiamo semplicemente chiedere a tutti gli utenti di disconnettersi e poi fermare il container nginx `sudo bin/stop nginx` ???

### MongoDB:   
I dati del database MongoDB sono facili da salvare, dalla directory `overleaf/` possiamo creare un dump del database con il tool mongodump eseguendo il seguente comando `sudo bin/docker-compose exec -T mongo  mongodump --archive --gzip  > ../backups/dump.gz` (`../backup/dump.gz` è il percorso che ho scelto io).

### Redis:
Per prima cosa controlla la versione di Overleaf (`cat config/version`) se è sopra a `5.1.0` allora dovresti star usando la??????????????????
Per il backup di Redis possiamo seguire la [Guida ufficiale](https://redis.io/docs/latest/operate/oss_and_stack/management/persistence/#how-i-can-switch-to-aof-if-im-currently-using-dumprdb-snapshots) 
